# 🚀 Instalação passo a passo

Esta página descreve como instalar e executar o sistema da Central de Relacionamento da NOVACAP em ambiente local (Windows), utilizando Python + Flask.

---

## 📦 Pré-requisitos

- Python 3.11+ instalado e configurado no PATH
- Git instalado
- Editor de código (ex: VS Code)
- Terminal Git Bash (recomendado)
- Acesso ao repositório GitHub

---

## 📁 1. Clonar o repositório

```bash
git clone https://github.com/PadawanXXVI/cr_novacap.git
cd cr_novacap
```

---

🧪 2. Criar o ambiente virtual

```bash
python -m venv venv
source venv/Scripts/activate  # Windows (Git Bash)
```
Se estiver usando Prompt do Windows (cmd), use:

```cmd
venv\Scripts\activate
```

---

📄 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

🔑 4. Configurar o arquivo .env

Crie o arquivo .env a partir do modelo:

```bash
cp .env.example .env
```

Abra o .env e preencha com uma chave real e caminho do banco:

```env
FLASK_APP=run.py
FLASK_ENV=development
SECRET_KEY=sua_chave_gerada_com_script
DATABASE_URL=sqlite:///cr_novacap.db
```
---

🗄️ 5. Executar a aplicação

```bash
flask run
```

---

Abra o navegador e acesse:

http://127.0.0.1:5000/

--- 

🛠️ 6. Primeira configuração (opcional)

Para gerar uma SECRET_KEY com segurança, execute:

```bash
python scripts/gerar_secret.py
```

Copie o resultado para o campo SECRET_KEY no seu .env.

---

📌 Observações

O banco SQLite será criado automaticamente após a primeira migração (via Flask-Migrate)

Em futuras versões, o banco será migrado para MySQL

Para iniciar o desenvolvimento, consulte o [README.md](https://github.com/PadawanXXVI/cr_novacap)

---

📌 Última atualização: abril de 2025
✍️ Autor: Anderson de Matos Guimarães


