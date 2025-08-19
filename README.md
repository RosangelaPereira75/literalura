# 📚 Projeto Literalura

Aplicação Java com Spring Boot que consome a API Gutendex e constrói um catálogo de livros e autores, com persistência em banco de dados PostgreSQL.

## 🔧 Tecnologias
- Java 17
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Jackson
- Maven

## 🚀 Funcionalidades
- Buscar livro por título na API Gutendex
- Salvar livro e autor no banco de dados
- Listar todos os livros
- Listar autores
- Listar autores vivos em determinado ano
- Listar livros por idioma
- Estatísticas por idioma

## 📦 Estrutura
- `controller`: endpoints REST
- `service`: lógica de negócio
- `model`: entidades JPA
- `repository`: interfaces de acesso ao banco
- `dto`: mapeamento da resposta JSON

## 🛠️ Como rodar
1. Clone o repositório
2. Configure o `application.properties`
3. Execute com `mvn spring-boot:run`
4. Use o menu interativo no console

## 🧠 Autor
Rosângela — desafio final do programa ONE da Alura

## 📎 Link do curso
[Desafio Spring Boot Literalura](https://cursos.alura.com.br/course/spring-boot-challenge-literalura/task/155333)
