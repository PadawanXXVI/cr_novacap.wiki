
---

## 🔍 Descrição das principais pastas

### `app/`  
Pasta principal da aplicação Flask.

#### Subpastas:

- `static/`  
  Arquivos estáticos: CSS, JS, imagens, ícones e fontes.

- `templates/`  
  Templates HTML renderizados via Jinja2.

- `routes/`  
  Arquivos de rotas organizadas por blueprint (ex: login, processos, protocolos).

- `models/`  
  Modelos de dados SQLAlchemy (ex: Usuario, Processo, Protocolo, Movimentacao).

- `controllers/`  
  Funções intermediárias entre rotas e modelos. Aplicação de regras de negócio.

- `utils/`  
  Funções utilitárias, como geradores de senha, exportadores, helpers, etc.

- `__init__.py`  
  Inicializa o app Flask, configurações, banco de dados e registro de blueprints.

---

### `scripts/`  
Scripts auxiliares (ex: gerar SECRET_KEY, backup do banco, limpeza).

### `tests/`  
Testes automatizados (unitários e de integração), escritos com `unittest` ou `pytest`.

### `docs/`  
Documentação técnica complementar (ex: diagramas UML, versões, PDFs de entrega).

### `wiki/`  
Espaço reservado para exportar ou manter versões offline da documentação da Wiki.

---

## 📄 Arquivos principais

- `run.py`  
  Ponto de entrada principal da aplicação Flask.

- `requirements.txt`  
  Lista de dependências Python para instalação via pip.

- `.env.example`  
  Modelo das variáveis de ambiente usadas no projeto (`SECRET_KEY`, `DATABASE_URL`).

- `cr_novacap.db`  
  Banco de dados SQLite gerado localmente (para ambiente de testes).

- `README.md`  
  Documentação principal do repositório GitHub.

---

## ✅ Observações

- A pasta `venv/` é ignorada pelo Git e serve apenas como ambiente local.
- O nome do banco de dados pode ser alterado no `.env`.
- A arquitetura é modular e segue boas práticas para aplicações Flask escaláveis.

---

📌 Última atualização: abril de 2025  
✍️ Autor: Anderson de Matos Guimarães
