# 📚 Acervo Literário API

API REST desenvolvida em **Java** com **Spring Boot** e **MySQL** para o gerenciamento de um acervo literário, permitindo o cadastro, consulta, atualização e remoção de livros, autores, biografias e categorias.

> **Nota sobre o projeto:** Esta aplicação foi desenvolvida como parte de um **desafio técnico proposto durante a formação full stack**, com o objetivo de colocar em prática a arquitetura em camadas, o mapeamento objeto-relacional e as boas práticas no desenvolvimento back-end.

## 🚀 Tecnologias Utilizadas
* **Java**
* **Spring Boot** (Spring Web, Spring Data JPA)
* **MySQL**
* **Maven**

## 🏗️ Arquitetura e Conceitos Aplicados
* **Arquitetura em Camadas:** Separação clara de responsabilidades entre `Controller`, `Service`, `Repository`, `Model` (Entidades), `DTO` e `Mapper`.
* **Java Records (DTOs):** Utilizados para transferir dados de entrada e saída com segurança, evitando a exposição direta das entidades e prevenindo loops de recursão infinita em JSON.
* **Mapeamento Objeto-Relacional (JPA):** Implementação de relacionamentos entre entidades (`@OneToOne`, `@OneToMany` e `@ManyToMany`).
* **Controle Transacional:** Uso de `@Transactional` nas camadas de serviço para garantir consistência e integridade nas operações com o banco de dados.

## 📌 Funcionalidades e Entidades
* **Livros:** Cadastro, listagem, busca por ID, atualização e remoção.
* **Autores e Biografias:** Gerenciamento de autores e seus respectivos resumos biográficos.
* **Categorias:** Organização e vínculo de obras por gênero ou categoria literária.

---
Desenvolvido por **Sylvia Almeida**
