![JavaScript](https://img.shields.io/badge/JavaScript-yellow)
![CSS](https://img.shields.io/badge/CSS-purple)
![HTML](https://img.shields.io/badge/HTML-orange)
![PHP](https://img.shields.io/badge/PHP-blue)
![VUE](https://img.shields.io/badge/VUE-green)
![Laravel](https://img.shields.io/badge/Laravel-red)
![MongoDB](https://img.shields.io/badge/MongoDB-green)

# Trabalho: Aplicação de API

## 📖 Descrição

Aplicação full stack do **Tema 10 — Personagens de série**, usando a [Rick and Morty API](https://rickandmortyapi.com/) como fonte de dados.

O backend em Laravel lê os personagens da API de origem, grava cada documento no MongoDB e expõe o CRUD. O frontend em Vue 3 mostra a listagem, o formulário e o dashboard com indicadores e gráficos.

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

- Importação de 30 personagens da API de origem
- Cadastro, listagem, busca e exclusão de personagens
- Edição completa do documento com **PUT**
- Alteração de um único campo com **PATCH**
- Exclusão com confirmação na interface antes do **DELETE**
- Dashboard com indicadores, gráficos, ranking e agrupamento
- Busca por nome e filtro por status
- Layout responsivo

## 🗂️ Modelagem do documento

A coleção usada é `characters`, no banco `laravel`. Cada personagem é salvo como um documento único:

```json
{
  "_id": "66f1c2e8a1b2c3d4e5f6a7b8",
  "external_id": 1,
  "name": "Rick Sanchez",
  "status": "Alive",
  "species": "Human",
  "type": "",
  "gender": "Male",
  "origin": "Earth",
  "location": "Citadel of Ricks",
  "image": "https://rickandmortyapi.com/api/character/avatar/1.jpeg",
  "episode_count": 51,
  "episodes": [
    "https://rickandmortyapi.com/api/episode/1",
    "https://rickandmortyapi.com/api/episode/2"
  ],
  "api_url": "https://rickandmortyapi.com/api/character/1",
  "api_created_at": "2017-11-04T18:48:46.250Z",
  "synced_at": "2026-11-05T19:00:00.000000Z",
  "created_at": "2026-11-05T19:00:00.000000Z",
  "updated_at": "2026-11-05T19:00:00.000000Z"
}
```

> O exemplo mostra apenas 2 episódios para ficar curto; no banco entram todos os episódios retornados pela API.

**Campos numéricos:** `external_id` e `episode_count`.
**Campos de data:** `api_created_at` (data original da API) e `synced_at` (data da importação, gravada como data no MongoDB).
**Lista embutida:** `episodes`.
**Campos criados pelo grupo:** `synced_at` e os campos de controle do Laravel (`created_at` e `updated_at`).

**Embutido ou referenciado?** Optamos por **embutir** `episodes`, `origin` e `location` dentro do documento do personagem. O dashboard lê todos os personagens juntos e não precisa de consultas separadas, então não há vantagem em criar coleções de episódios, origens ou localizações. Isso deixa a leitura mais simples e rápida, sem joins. Não usamos referências entre coleções.

## 🔌 Endpoints

Base URL: `http://localhost:8000/api`

| Método | Endpoint | Status | Descrição |
| --- | --- | --- | --- |
| `GET` | `/characters/sync?count=30` | `200` | Lê a API de origem e grava os personagens no MongoDB |
| `POST` | `/characters` | `201` | Grava um novo documento |
| `GET` | `/characters` | `200` | Lista todos os documentos |
| `GET` | `/characters/{id}` | `200` / `404` | Busca um documento pelo id |
| `PUT` | `/characters/{id}` | `200` | Edita o documento inteiro (formulário de edição) |
| `PATCH` | `/characters/{id}` | `200` | Altera um único campo (ex.: status) |
| `DELETE` | `/characters/{id}` | `204` | Exclui o documento, com confirmação na interface |
| `GET` | `/dashboard` | `200` | Retorna os dados usados nos gráficos |

## 📮 Postman

A coleção está em `postman/aplicacao-mongodb.postman_collection.json`.

Ela contém:

- `GET` direto na API de origem (Rick and Morty)
- `GET` de importação para o MongoDB
- `POST` para gravar um documento
- `GET` para listar todos e `GET` para buscar por id
- `PUT` para editar o documento inteiro
- `PATCH` para alterar um único campo
- `DELETE` para excluir

Importe no Postman e confira a variável `baseUrl`. A variável `characterId` é preenchida automaticamente ao listar ou cadastrar um personagem.

## ▶️ Como executar

Você só precisa do **Docker Desktop** instalado. Não é necessário ter PHP, Composer ou Node na máquina.

Na raiz do projeto, execute:

```bash
docker compose up -d --build
```

Na primeira execução, o Docker vai baixar as imagens e construir o backend e o frontend. Isso pode levar alguns minutos.

O Compose faz tudo:

- baixa a imagem do MongoDB;
- instala as dependências PHP/Composer do backend;
- instala as dependências Node e gera o build do frontend;
- sobe os três containers.

Depois acesse:

- Frontend: `http://localhost:3000`
- API: `http://localhost:8000/api`
- MongoDB: `localhost:27017`

A `APP_KEY` do Laravel é gerada automaticamente quando o container do backend inicia. Nenhuma chave fica salva no repositório.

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

## 📊 Conclusão

Com os dados importados, o painel permite concluir que a maioria dos personagens é da espécie **Humana** e está com status **Alive**. A espécie humana é a mais frequente, seguida por Aliens, e os personagens com mais episódios são os protagonistas da série. O dashboard ajuda a comparar status e espécies e a identificar rapidamente os personagens mais recorrentes.

## 🤖 Uso de IA

A IA foi usada como ferramenta de apoio, não como substituta da equipe. Ela auxiliou para:

- revisar o projeto em relação ao PDF da atividade e apontar pendências;
- orientar os próximos passos (Docker Compose, métodos HTTP e organização da entrega);
- explicar as tecnologias em formato de aula e conteúdo de estudo para a equipe;
- revisar e gerar partes da documentação e da coleção Postman.

O código foi lido e testado pela equipe, que deve conseguir explicar cada parte durante a apresentação.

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
