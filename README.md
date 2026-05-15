# 📚 Livraria API

API REST de gerenciamento de livros e autores desenvolvida com Spring Boot.

## 🚀 Funcionalidades

Cadastrar autores  
Buscar autores  
Buscar autores por ID  
Alterar autores  
Deletar autores

Cadastrar livros  
Buscar livros  
Buscar livros por ID  
Alterar livros  
Deletar livros

## 🧪 Endpoints

### Autor

```http
POST /autor

GET /autor

GET /autor/{id}

PUT /autor/{id}

DELETE /autor/{id}
```

### Livro

```http
POST /livros

GET /livros

GET /livros/{id}

PUT /livros/{id}

DELETE /livros/{id}
```

## 📦 Exemplo de resposta

```json
[
  {
    "id": 1,
    "nome": "Senho dos Aneis",
    "autor": {
      "id": 1,
      "nome": "Carlos"
    }
  }
]
```

## 📚 Tecnologias

- Java
- Spring Boot
- Spring Data JPA
- H2 Database
- Lombok