<div align="center">

# Kwolf Arts

[Português](README.md) | English

A digital art marketplace built with **Java Servlets, JSP and JDBC**, no framework: artists publish their work and buyers purchase it.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Servlets/JSP](https://img.shields.io/badge/Servlets_%2B_JSP-007396?style=for-the-badge&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

</div>

## About

An academic project from the Internet Systems program at UFSM. The platform has two account types: the **artist**, who registers artworks with name, price, copyright and image, and the **buyer**, who browses available artworks and buys them. A purchased artwork leaves the showcase and appears in the buyer's purchases.

This is the first version, written with the plain Servlet API. The same system was later rewritten with Spring Boot in [Kwolf-Arts_with_Framework](https://github.com/Valentim-Gab/Kwolf-Arts_with_Framework).

## Features

- Artist and buyer sign-up and login, with an HTTP session.
- User profile with account editing and deletion.
- Artist: register, edit and delete artworks; the image is read in the browser with `FileReader` and sent as Base64.
- Buyer: see available artworks, open details, buy, and list purchased artworks.

## Architecture

```mermaid
flowchart LR
    Browser["Browser<br/>JSP + Bootstrap"] --> Servlets["Servlets<br/>@WebServlet"]
    Servlets --> Service["Service"] --> DAO["DAO (JDBC)"] --> DB[("PostgreSQL")]
    Servlets -- "forward" --> JSP["JSPs in WEB-INF"]
```

```mermaid
erDiagram
    ARTISTA ||--o{ ARTE : publishes
    COMPRADOR ||--o{ ARTE : buys
```

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Java + Servlet API 3.1 | `@WebServlet` controllers, routing by an `opcao` param, `forward` and `redirect` |
| HttpSession | Login, logged-in user and logout |
| JSP + JSTL | Pages with shared fragments (`head`, `header`) and loops over lists |
| JDBC + PreparedStatement | DAO pattern with parameterized queries and joins |
| PostgreSQL | `ARTISTA`, `COMPRADOR` and `ARTE` tables with foreign keys |
| Bootstrap 5, CSS and JavaScript | Responsive layout and converting the image to Base64 |
| Maven | Building the `.war` for Tomcat |

## Project structure

```
├── Kwolf_Arts.sql                  # database creation
└── src/main/
    ├── java/br/csi/
    │   ├── controller/             # Index, Login, Cadastro, Arte, Caminho
    │   ├── service/
    │   ├── dao/                    # UsuarioDAO, ArteDAO, connection
    │   └── model/                  # Usuario, Arte
    └── webapp/
        ├── WEB-INF/                # JSPs (sections, shared) and web.xml
        └── resources/              # css, js, images
```

## Getting started

1. Create the PostgreSQL database with `Kwolf_Arts.sql` and adjust the connection in `dao/ConectaDBPostgres.java`.
2. Build and deploy to Tomcat:

```bash
mvn package
# copy target/*.war to Tomcat's webapps folder
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
