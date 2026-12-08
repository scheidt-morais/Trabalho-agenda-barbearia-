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
