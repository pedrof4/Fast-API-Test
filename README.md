# Fast-API-Test

API RESTful desenvolvida em **Python** com **FastAPI** e **MongoDB (PyMongo)** para gerenciamento de cadastro de estudantes, atuando como back-end da aplicação [ReactProject](https://github.com/pedrof4/ReactProject).

## Funcionalidades

- **CRUD completo de estudantes:** rotas dedicadas (`student_router`) para criar, listar, atualizar e remover registros no banco de dados.
- **Persistência NoSQL:** conexão e manipulação de documentos no MongoDB utilizando PyMongo.
- **Modelagem e serialização:** organização em camadas separadas de configuração (`config`), modelos (`models`), esquemas (`schemas`) e rotas (`routes`).
- **Suporte a CORS:** middleware configurado para permitir requisições da aplicação front-end em `http://localhost:3000`.
- **Documentação interativa:** interface Swagger UI gerada automaticamente pelo FastAPI em `/docs`.

## Tecnologias Utilizadas

- **Python 3**
- **FastAPI**
- **Uvicorn** (servidor ASGI)
- **PyMongo** (driver oficial do MongoDB)

## Estrutura do Projeto

```text
Fast-API-Test/
├── config/        # Configuração de conexão com o banco de dados MongoDB
├── models/        # Definição dos modelos de dados
├── routes/        # Endpoints da API (student.py)
├── schemas/       # Serialização e formatação dos documentos retornados
├── index.py       # Ponto de entrada da aplicação FastAPI e configuração de CORS
└── README.md      # Documentação do projeto
