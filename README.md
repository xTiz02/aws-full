# microffulldemo — Mini e-commerce en microservicios sobre AWS

Proyecto de portafolio: un mini e-commerce (catálogo + pedidos) construido como microservicios
reactivos en Spring Boot, desplegado en AWS (ECS Fargate) con CI/CD real en Jenkins.

El detalle completo — arquitectura, seguridad, infraestructura AWS, pipeline de Jenkins,
decisiones de diseño y los problemas reales que aparecieron al desplegarlo — está en
[`README_CONTEXT.md`](./README_CONTEXT.md).

## Servicios

| Repo | Rol | Puerto |
|---|---|---|
| [`micro-aws-oauth`](https://github.com/xTiz02/micro-aws-oauth) | Authorization Server (OAuth2 `client_credentials`, emite JWT) | 8080 |
| [`micro-aws-catalog`](https://github.com/xTiz02/micro-aws-catalog) | Catálogo de productos (interno, no expuesto) | 8081 |
| [`micro-aws-order`](https://github.com/xTiz02/micro-aws-order) | Pedidos, creación idempotente (interno, no expuesto) | 8082 |
| [`micro-aws-bff`](https://github.com/xTiz02/micro-aws-bff) | BFF — único punto de entrada público, orquesta catálogo + pedidos | 8083 |
| [`micro-aws-common`](https://github.com/xTiz02/micro-aws-common) | Librería compartida (constantes, DTOs, excepciones, tracking de requests), versionada y publicada vía GitHub Packages | — |

## Stack

Java 17 · Spring Boot 4 · WebFlux (reactivo) · Spring Authorization Server · R2DBC + Flyway ·
PostgreSQL (RDS) · Docker · ECS Fargate · ECS Service Connect · ALB · Jenkins (CI/CD propio,
sin servicios gestionados de build).

## Estructura

Cada servicio es un repo Git independiente (poly-repo), cada uno con su propio `Jenkinsfile`
que hace build, test, empaqueta la imagen Docker, la sube a ECR y despliega a ECS. `micro-aws-common`
no se despliega — se publica como artefacto Maven versionado que los otros 4 consumen.


<img width="886" height="467" alt="imagen" src="https://github.com/user-attachments/assets/e17c39bb-55cd-4d05-8cf1-3aeff05f822e" />
<img width="886" height="284" alt="imagen" src="https://github.com/user-attachments/assets/9d113ae3-f530-4c57-9589-57e27c4cc62c" />
<img width="886" height="151" alt="imagen" src="https://github.com/user-attachments/assets/dd907834-f91f-44f4-b88b-80ea493da1ec" />
<img width="886" height="323" alt="imagen" src="https://github.com/user-attachments/assets/b4d18323-8d15-45da-8aa8-c3c99ba10b62" />
<img width="886" height="469" alt="imagen" src="https://github.com/user-attachments/assets/7ed17025-b638-49f7-829d-9b2a8757d54d" />





