![JavaScript](https://img.shields.io/badge/JavaScript-yellow)
![CSS](https://img.shields.io/badge/CSS-purple)
![HTML](https://img.shields.io/badge/HTML-orange)
![PHP](https://img.shields.io/badge/PHP-blue)
![VUE](https://img.shields.io/badge/VUE-green)
![Laravel](https://img.shields.io/badge/Laravel-red)
![MongoDB](https://img.shields.io/badge/MongoDB-green)

# Trabalho: Aplicação de API

## 📖 Descrição

Aplicação que consome a [Rick and Morty API](https://rickandmortyapi.com/), importa os dados para o MongoDB e disponibiliza um CRUD com dashboard e gráficos.

## 👥 Divisão da equipe

Cada integrante assumiu um papel principal, sem deixar de participar do restante:

| Integrante | Papel principal | Responsabilidades |
| --- | --- | --- |
| **Dionclei de Souza Pereira** | 🗄️ **Dados** | Modelagem, banco MongoDB e Docker. |
| **Rafael Jose da Cruz** | 🔌 **API** | Requisições HTTP e testes no Postman/Insomnia. |
| **Davi Augusto Gonçalves** | 🎨 **Interface** | Frontend em Vue e gráficos. |

## 🚀 Tecnologias

- **Backend:** PHP, Laravel e MongoDB
- **Frontend:** Vue 3, JavaScript, CSS, HTML e Chart.js
- **Banco:** MongoDB no Docker
- **Testes:** Postman

## 🎯 Funcionalidades

- Importar dados da API de origem
- Cadastrar, listar, buscar, editar e excluir personagens
- Alterar um único campo com PATCH
- Excluir com confirmação na interface
- Dashboard com gráficos

## 🔌 Endpoints

Base URL: `http://localhost:8000/api`

| Método | Endpoint | Descrição |
| --- | --- | --- |
| `GET` | `/characters/sync?count=30` | Importa os dados da API de origem |
| `POST` | `/characters` | Grava um novo documento |
| `GET` | `/characters` | Lista todos os documentos |
| `GET` | `/characters/{id}` | Busca um documento pelo id |
| `PUT` | `/characters/{id}` | Edita o documento inteiro |
| `PATCH` | `/characters/{id}` | Altera um único campo (ex.: status) |
| `DELETE` | `/characters/{id}` | Exclui o documento |
| `GET` | `/dashboard` | Dados dos gráficos |

## 📮 Postman

A coleção está em `postman/aplicacao-mongodb.postman_collection.json`.

Importe no Postman e confira a variável `baseUrl`. A variável `characterId` é preenchida automaticamente ao listar ou cadastrar um personagem.

## ▶️ Como executar

### 1. MongoDB no Docker

```bash
docker run -d --name mongodb-aplicacao -p 27017:27017 mongo:7
```

### 2. Backend

```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate
php artisan serve
```

No Windows, use `copy .env.example .env`.

O arquivo `backend/.env` deve ter:

```env
DB_CONNECTION=mongodb
MONGODB_URI=mongodb://127.0.0.1:27017
MONGODB_DATABASE=laravel
```

### 3. Importar os dados

```bash
curl "http://localhost:8000/api/characters/sync?count=30"
```

### 4. Frontend

```bash
cd frontend
npm install
npm run dev
```

Acesse `http://localhost:5173`.

## 🎨 Cores

- ![cor](https://singlecolorimage.com/get/39FF14/12x12) Verde portal
- ![cor](https://singlecolorimage.com/get/00D9FF/12x12) Azul de Rick
- ![cor](https://singlecolorimage.com/get/B8FF5C/12x12) Verde de Morty
- ![cor](https://singlecolorimage.com/get/8A2BE2/12x12) Roxo cósmico
- ![cor](https://singlecolorimage.com/get/111827/12x12) Preto Espacial

## 👤 Alunos

- Davi Augusto Gonçalves
- Dionclei de Souza Pereira
- Rafael Jose da Cruz
