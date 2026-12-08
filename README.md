# Agenda Fácil — Barbearia
MVP acadêmico de gestão de agendamentos. ODS 8, meta 8.3.

## Executar localmente (Windows)
```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m flask --app app init-admin
.venv\Scripts\python -m flask --app app run
```
Abra http://127.0.0.1:5000 e entre com a conta criada. Cadastre clientes e serviços antes de agendar.

## Testes
```powershell
.venv\Scripts\python -m pytest -v --cov=app --cov-report=term-missing
```
O GitHub Actions executa os testes em push e pull request. A cobertura real aparece no relatório.

## Hospedagem
Em Linux, comando de build `pip install -r requirements.txt`; comando de início `gunicorn app:app`. Configure SECRET_KEY aleatória e persistente, HTTPS_ONLY=1 e DATABASE_PATH apontando para volume persistente. Crie a conta com `flask --app app init-admin` no ambiente de hospedagem. Use /health para monitoramento. Não publique banco, senhas ou dados pessoais. Configure backups, limitação de tentativas de login e monitoramento antes de uso público.

## Escopo e limitações
Cadastro de clientes e serviços, login, criação e cancelamento de agendamentos, bloqueio de sobreposição por profissional, alto contraste e texto ampliado. Usa sqlite3 com consultas parametrizadas em vez de ORM. Edição de agendamento, lembretes e relatórios não incluídos. Não há validação de acessibilidade com usuários nem auditoria de segurança concluída. O modo ampliado é 150%; o navegador permite zoom adicional. A aplicação não foi publicada automaticamente.


import os
import sqlite3
import secrets
import hmac
from datetime import date, datetime, timedelta
from functools import wraps
from flask import Flask, g, render_template, request, redirect, url_for, session, flash, abort
from werkzeug.security import generate_password_hash, check_password_hash


def create_app(config=None):
    app = Flask(__name__)
    app.config.update(SECRET_KEY=os.getenv('SECRET_KEY') or secrets.token_hex(32), DATABASE=os.getenv('DATABASE_PATH', 'instance/agenda.db'), SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SAMESITE='Lax', SESSION_COOKIE_SECURE=os.getenv('HTTPS_ONLY') == '1')
    if config:
        app.config.update(config)
    os.makedirs(os.path.dirname(os.path.abspath(app.config['DATABASE'])), exist_ok=True)

    def db():
        if 'db' not in g:
            g.db = sqlite3.connect(app.config['DATABASE'], timeout=10)
            g.db.row_factory = sqlite3.Row
            g.db.execute('PRAGMA foreign_keys=ON')
        return g.db

    @app.teardown_appcontext
    def close(error):
        if 'db' in g:
            g.db.close()

    with app.app_context():
        db().executescript('''CREATE TABLE IF NOT EXISTS users (login TEXT PRIMARY KEY, password TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS clients (id INTEGER PRIMARY KEY, name TEXT NOT NULL, phone TEXT NOT NULL);
        CREATE TABLE IF NOT EXISTS services (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE, duration INTEGER NOT NULL CHECK(duration>0));
        CREATE TABLE IF NOT EXISTS bookings (id INTEGER PRIMARY KEY, client INTEGER REFERENCES clients(id) NOT NULL, service INTEGER REFERENCES services(id) NOT NULL, professional TEXT NOT NULL, start TEXT NOT NULL, end TEXT NOT NULL, status TEXT NOT NULL DEFAULT 'Agendado');''')
        db().commit()

    @app.cli.command('init-admin')
    def init_admin():
        import click
        login = click.prompt('Login').strip()
        password = click.prompt('Senha (mínimo 12 caracteres)', hide_input=True, confirmation_prompt=True)
        if not login or len(password) < 12:
            raise click.ClickException('Credenciais inválidas')
        db().execute('INSERT INTO users VALUES (?,?) ON CONFLICT(login) DO UPDATE SET password=excluded.password', (login, generate_password_hash(password)))
        db().commit()
        click.echo('Conta configurada.')

    @app.before_request
    def csrf():
        if 'csrf' not in session:
            session['csrf'] = secrets.token_hex(32)
        if request.method == 'POST' and not hmac.compare_digest(session['csrf'], request.form.get('csrf','')):
            abort(400)

    def protected(fn):
        @wraps(fn)
        def wrapped(*args, **kwargs):
            if not session.get('user'):
                return redirect(url_for('login'))
            return fn(*args, **kwargs)
        return wrapped

    @app.route('/health')
    def health():
        db().execute('SELECT 1')
        return {'status':'ok'}

    @app.route('/login', methods=['GET','POST'])
    def login():
        if request.method == 'POST':
            user = db().execute('SELECT * FROM users WHERE login=?',(request.form.get('login',''),)).fetchone()
            if user and check_password_hash(user['password'], request.form.get('password','')):
                session.clear(); session['user'] = user['login']
                return redirect(url_for('index'))
            flash('Credenciais inválidas.')
        return render_template('page.html', page='login')

    @app.post('/logout')
    def logout():
        session.clear()
        return redirect(url_for('login'))

    @app.route('/')
    @protected
    def index():
        rows = db().execute('SELECT b.*, c.name AS client_name, s.name AS service_name FROM bookings b JOIN clients c ON c.id=b.client JOIN services s ON s.id=b.service ORDER BY start').fetchall()
        return render_template('page.html', page='agenda', rows=rows)

    @app.route('/cadastros', methods=['GET','POST'])
    @protected
    def registrations():
        if request.method == 'POST':
            try:
                name = request.form.get('name','').strip()
                if not name or len(name)>120: raise ValueError()
                if request.form.get('kind') == 'client':
                    phone = request.form.get('phone','').strip()
                    if not phone or len(phone)>30: raise ValueError()
                    db().execute('INSERT INTO clients(name,phone) VALUES (?,?)',(name,phone))
                else:
                    duration = int(request.form.get('duration','0'))
                    if not 1<=duration<=480: raise ValueError()
                    db().execute('INSERT INTO services(name,duration) VALUES (?,?)',(name,duration))
                db().commit(); flash('Cadastro salvo.')
            except (ValueError, sqlite3.IntegrityError):
                db().rollback(); flash('Dados inválidos ou duplicados.')
            return redirect(url_for('registrations'))
        return render_template('page.html', page='cadastros', clients=db().execute('SELECT * FROM clients').fetchall(), services=db().execute('SELECT * FROM services').fetchall())

    @app.route('/agendamentos/novo', methods=['GET','POST'])
    @protected
    def booking():
        if request.method == 'POST':
            try:
                client = int(request.form['client']); service = int(request.form['service'])
                professional = request.form['professional'].strip().casefold()
                start = datetime.fromisoformat(request.form['start'])
                if not professional or len(professional)>100 or start.tzinfo or start.date()<date.today(): raise ValueError()
                conn = db(); conn.execute('BEGIN IMMEDIATE')
                item = conn.execute('SELECT duration FROM services WHERE id=?',(service,)).fetchone()
                if not item: raise ValueError()
                end = start + timedelta(minutes=item['duration'])
                if conn.execute("SELECT 1 FROM bookings WHERE professional=? AND status='Agendado' AND start<? AND end>?",(professional,end.isoformat(),start.isoformat())).fetchone():
                    conn.rollback(); flash('Horário indisponível: existe um conflito.'); return redirect(url_for('booking'))
                conn.execute('INSERT INTO bookings(client,service,professional,start,end) VALUES (?,?,?,?,?)',(client,service,professional,start.isoformat(),end.isoformat()))
                conn.commit(); flash('Agendamento confirmado!'); return redirect(url_for('index'))
            except (ValueError, KeyError, sqlite3.Error):
                db().rollback(); flash('Não foi possível salvar. Confira os dados e tente novamente.')
        return render_template('page.html', page='novo', clients=db().execute('SELECT * FROM clients').fetchall(), services=db().execute('SELECT * FROM services').fetchall())

    @app.post('/cancelar/<int:id>')
    @protected
    def cancel(id):
        db().execute("UPDATE bookings SET status='Cancelado' WHERE id=?",(id,)); db().commit()
        flash('Agendamento cancelado.'); return redirect(url_for('index'))

    return app


app = create_app()

