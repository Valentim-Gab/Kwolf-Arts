<div align="center">

# Kwolf Arts

Português | [English](README.en.md)

Marketplace de artes digitais feito com **Java Servlets, JSP e JDBC**, sem framework: artistas publicam suas obras e compradores as adquirem.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Servlets/JSP](https://img.shields.io/badge/Servlets_%2B_JSP-007396?style=for-the-badge&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

## Sobre o projeto

Projeto acadêmico do curso de Sistemas para Internet da UFSM. A plataforma tem dois tipos de conta: o **artista**, que cadastra artes com nome, valor, copyright e imagem, e o **comprador**, que navega pelas artes disponíveis e as compra. Uma arte comprada sai da vitrine e passa a aparecer na lista de compras do comprador.

Esta é a primeira versão, escrita com a API de Servlets "pura". O mesmo sistema foi depois reescrito com Spring Boot em [Kwolf-Arts_with_Framework](https://github.com/Valentim-Gab/Kwolf-Arts_with_Framework).

## Funcionalidades

- Cadastro e login de artistas e compradores, com sessão HTTP.
- Perfil do usuário com edição e exclusão da conta.
- Artista: registrar, editar e excluir artes; a imagem é lida no navegador com `FileReader` e enviada em Base64.
- Comprador: ver as artes disponíveis, abrir os detalhes, comprar e consultar as artes compradas.

## Arquitetura

```mermaid
flowchart LR
    Browser["Navegador<br/>JSP + Bootstrap"] --> Servlets["Servlets<br/>@WebServlet"]
    Servlets --> Service["Service"] --> DAO["DAO (JDBC)"] --> DB[("PostgreSQL")]
    Servlets -- "forward" --> JSP["JSPs em WEB-INF"]
```

```mermaid
erDiagram
    ARTISTA ||--o{ ARTE : publica
    COMPRADOR ||--o{ ARTE : compra
```

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Java + Servlet API 3.1 | Controllers com `@WebServlet`, roteamento por parâmetro `opcao`, `forward` e `redirect` |
| HttpSession | Login, usuário logado e logout |
| JSP + JSTL | Páginas com fragmentos compartilhados (`head`, `header`) e laços sobre listas |
| JDBC + PreparedStatement | Padrão DAO com consultas parametrizadas e joins |
| PostgreSQL | Tabelas `ARTISTA`, `COMPRADOR` e `ARTE` com chaves estrangeiras |
| Bootstrap 5, CSS e JavaScript | Layout responsivo e conversão da imagem para Base64 |
| Maven | Build do `.war` para o Tomcat |

## Estrutura do projeto

```
├── Kwolf_Arts.sql                  # criação do banco
└── src/main/
    ├── java/br/csi/
    │   ├── controller/             # Index, Login, Cadastro, Arte, Caminho
    │   ├── service/
    │   ├── dao/                    # UsuarioDAO, ArteDAO, conexão
    │   └── model/                  # Usuario, Arte
    └── webapp/
        ├── WEB-INF/                # JSPs (sections, shared) e web.xml
        └── resources/              # css, js, imagens
```

## Como executar

1. Crie o banco PostgreSQL com `Kwolf_Arts.sql` e ajuste a conexão em `dao/ConectaDBPostgres.java`.
2. Gere o pacote e publique no Tomcat:

```bash
mvn package
# copie target/*.war para a pasta webapps do Tomcat
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
