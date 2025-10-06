# 🧩 BackEndCheckers

Este projeto é o **backend** do sistema **Checkers**, desenvolvido em **Laravel 10** e **PostgreSQL**.  
Atualmente, o projeto está configurado com o ambiente funcional de **banco de dados**, **migrações** e **autenticação base** (pronto para receber a lógica do jogo de damas e o frontend futuramente).

---

## 🚀 Tecnologias Utilizadas

- PHP 8.2+
- Laravel 10
- PostgreSQL
- Composer
- Artisan CLI

---

## ⚙️ Configuração do Projeto

### 1️⃣ Clonar o repositório
```bash
git clone https://github.com/JoaoLucio2865/BackEndCheckers.git
cd BackEndCheckers
```

### 2️⃣ Instalar as dependências do Laravel
```bash
composer install
```

### 3️⃣ Criar e configurar o arquivo `.env`
Copie o arquivo de exemplo e ajuste as variáveis de ambiente:

```bash
cp .env.example .env
```

Edite o `.env` com suas credenciais do PostgreSQL:

```ini
APP_NAME=BackEndCheckers
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=checkers_db
DB_USERNAME=postgres
DB_PASSWORD=123456
```
---


### 5️⃣ Criar o banco de dados
No terminal do PostgreSQL:

```bash
psql -U postgres -c "CREATE DATABASE checkers_db;"
```

---

### 6️⃣ Rodar as migrações
```bash
php artisan migrate
```

---

## 🧠 Estrutura Atual do Projeto

```
BackEndCheckers/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   ├── Models/
│   └── Providers/
├── database/
│   ├── migrations/
│   └── seeders/
├── routes/
│   ├── web.php
│   └── api.php
├── .env
├── composer.json
└── README.md
```

---

## 🧪 Executar o servidor local

```bash
php artisan serve
```

Acesse no navegador:
```
http://localhost:8000
```

---

## ✅ Status atual

✅ Laravel configurado  
✅ PostgreSQL conectado  
✅ Migrações executadas com sucesso  
⬜ Lógica de jogo ainda não implementada  
⬜ Front-end ainda não conectado  
