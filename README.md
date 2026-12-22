# 📚 Acervo Literário API

API REST desenvolvida em **Java** com **Spring Boot** e **MySQL** para o gerenciamento de um acervo literário, permitindo o cadastro e a consulta de livros, autores, biografias e categorias.

Projeto construído durante a formação full stack com foco em boas práticas de arquitetura back-end e modelagem de bancos de dados relacionais.

## 🚀 Tecnologias Utilizadas
* **Java**
* **Spring Boot** (Spring Web, Spring Data JPA)
* **MySQL**
* **Maven**

## 🏗️ Arquitetura e Conceitos Aplicados
* **Arquitetura em Camadas:** Separação clara de responsabilidades entre `Controller`, `Service`, `Repository`, `Model` (Entidades), `DTO` e `Mapper`.
* **Java Records (DTOs):** Utilizados para transferir dados de entrada e saída com segurança, evitando exposição direta das entidades e prevenindo loops de recursão infinita em JSON.
* **Mapeamento Objeto-Relacional (JPA):** Implementação de relacionamentos entre entidades (`@OneToOne`, `@OneToMany` e `@ManyToMany`).
* **Controle Transacional:** Uso de `@Transactional` nas camadas de serviço para garantir consistência nas operações com o banco de dados.

## 📌 Funcionalidades e Entidades
* **Livros:** Cadastro, listagem, busca por ID, atualização e remoção.
* **Autores e Biografias:** Gerenciamento de autores e seus respectivos resumos biográficos.
* **Categorias:** Organização e vínculo de obras por gênero ou categoria literária.

## ⚙️ Como Executar o Projeto Localmente
1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Configure as credenciais do seu banco de dados **MySQL** no arquivo `src/main/resources/application.properties`.
3. Execute a aplicação pela sua IDE (VS Code / IntelliJ) ou via terminal com Maven:
   ```bash
   ./mvnw spring-boot:run
   ```

---
Desenvolvido por **Sylvia Almeida**
