# School Management API · API de Gestão Escolar

![Java](https://img.shields.io/badge/Java-21-blue.svg) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5.5-brightgreen.svg) ![Maven](https://img.shields.io/badge/Maven-red.svg) ![H2 Database](https://img.shields.io/badge/Database-H2-orange.svg)

[English](#english) · [Português](#português)

## English

REST API for a simple school management system, built with Java and Spring Boot. It manages courses, students and teachers in a layered architecture.

### Features

- Courses: full CRUD, with title and workload.
- Students: full CRUD, each linked to an existing course.
- Teachers: full CRUD, with multiple classes and subjects.
- A static page (`index.html`) to test the API from the browser.
- Layered code: interface (controllers), application (services and DTOs) and domain (entities and repositories).

### Tech stack

Java 21, Spring Boot 3.5.5, Spring Data JPA / Hibernate, H2 (in memory), Lombok, Maven. Front-end page in plain HTML, CSS and JavaScript.

### Running

Requirements: JDK 21+. Maven is optional; the project ships with the Maven Wrapper.

```bash
git clone https://github.com/vmordachini/api-escola-spring.git
cd api-escola-spring
./mvnw spring-boot:run        # Linux / macOS
./mvnw.cmd spring-boot:run    # Windows
```

The API runs at `http://localhost:8080`. The web page is at `http://localhost:8080/index.html`.

### Endpoints

All three resources follow the same pattern:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/{resource}` | List all |
| `GET` | `/{resource}/{id}` | Get one |
| `POST` | `/{resource}` | Create |
| `PUT` | `/{resource}/{id}` | Update |
| `DELETE` | `/{resource}/{id}` | Delete |

`{resource}` is `curso` (course), `aluno` (student) or `professor` (teacher). Example bodies:

```json
// curso
{ "titulo": "Desenvolvimento Web com Spring Boot", "cargaHoraria": 120 }

// aluno
{ "nome": "Maria Silva", "cpf": 12345678900, "turma": "2B", "idCurso": "uuid-do-curso-aqui" }

// professor
{ "nome": "João Souza", "cpf": 98765432100, "turmas": ["2A", "2B"], "disciplinas": ["Matemática", "Algoritmos"] }
```

### Project structure

```text
com.senai.projeto_escola
├── application
│   ├── dto          # Data Transfer Objects
│   └── service      # Business logic
├── domain
│   ├── entity       # JPA entities
│   └── repository   # Spring Data JPA repositories
└── interface_ui
    └── controller   # REST controllers
```

## Português

API REST para um sistema simples de gestão escolar, feita com Java e Spring Boot. Gerencia cursos, alunos e professores em uma arquitetura em camadas.

### Funcionalidades

- Cursos: CRUD completo, com título e carga horária.
- Alunos: CRUD completo, cada aluno associado a um curso existente.
- Professores: CRUD completo, com várias turmas e disciplinas.
- Uma página estática (`index.html`) para testar a API pelo navegador.
- Código em camadas: interface (controllers), aplicação (services e DTOs) e domínio (entities e repositories).

### Tecnologias

Java 21, Spring Boot 3.5.5, Spring Data JPA / Hibernate, H2 (em memória), Lombok, Maven. Página de front-end em HTML, CSS e JavaScript puro.

### Como rodar

Pré-requisitos: JDK 21+. O Maven é opcional, o projeto usa o Maven Wrapper.

```bash
git clone https://github.com/vmordachini/api-escola-spring.git
cd api-escola-spring
./mvnw spring-boot:run        # Linux / macOS
./mvnw.cmd spring-boot:run    # Windows
```

A API fica em `http://localhost:8080`. A página web fica em `http://localhost:8080/index.html`.

### Endpoints

Os três recursos seguem o mesmo padrão:

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/{recurso}` | Lista todos |
| `GET` | `/{recurso}/{id}` | Busca um |
| `POST` | `/{recurso}` | Cria |
| `PUT` | `/{recurso}/{id}` | Atualiza |
| `DELETE` | `/{recurso}/{id}` | Exclui |

`{recurso}` é `curso`, `aluno` ou `professor`. Os exemplos de corpo JSON estão na seção em inglês.

### Estrutura do projeto

```text
com.senai.projeto_escola
├── application
│   ├── dto          # Data Transfer Objects
│   └── service      # Regras de negócio
├── domain
│   ├── entity       # Entidades JPA
│   └── repository   # Repositórios Spring Data JPA
└── interface_ui
    └── controller   # Controllers REST
```
