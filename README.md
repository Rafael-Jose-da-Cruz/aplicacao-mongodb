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
- **Infraestrutura:** Docker Compose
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

Você só precisa do **Docker Desktop** instalado. Não é necessário ter PHP, Composer ou Node na máquina.

Na raiz do projeto, execute:

```bash
docker compose up --build
```

O Docker Compose faz tudo:

- baixa a imagem do MongoDB;
- instala as dependências PHP/Composer do backend;
- instala as dependências Node e gera o build do frontend;
- sobe os três containers.

Depois acesse:

- Frontend: `http://localhost:5173`
- API: `http://localhost:8000/api`
- MongoDB: `localhost:27017`

Para importar os dados, use o botão **Sincronizar com a API** no frontend ou execute:

```bash
curl "http://localhost:8000/api/characters/sync?count=30"
```

Para parar os containers:

```bash
docker compose down
```

Para parar e apagar também os dados do banco:

```bash
docker compose down -v
```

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
