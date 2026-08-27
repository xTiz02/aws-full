# microffull — Mini e-commerce en microservicios sobre AWS

Proyecto de demostración de una arquitectura de microservicios reactiva en Java/Spring,
desplegada en AWS con ECS Fargate y con un pipeline de CI/CD real en Jenkins (self-hosted en
EC2, sin servicios gestionados de build).

El dominio es deliberadamente simple —**catálogo de productos y pedidos**— para que el foco
esté donde importa: el patrón BFF, OAuth2/JWT, persistencia reactiva con migraciones
versionadas, service discovery interno en ECS, y un pipeline de CI/CD que realmente construye,
prueba y despliega, con los problemas reales (y sus fixes) que aparecen al hacerlo de verdad
contra una cuenta de AWS, no en teoría.

> Este documento describe la implementación **tal como quedó desplegada**, incluyendo las
> decisiones de costo/alcance tomadas conscientemente (sin NAT Gateway, sin HTTPS todavía, sin
> Terraform) y los problemas reales de infraestructura que se encontraron y resolvieron durante
> el despliegue — se documentan a propósito porque son la parte más honesta de un proyecto de
> portafolio.

---

## Tabla de contenidos

1. [El caso de negocio](#1-el-caso-de-negocio)
2. [Arquitectura de servicios](#2-arquitectura-de-servicios)
3. [Diseño de endpoints](#3-diseño-de-endpoints)
4. [Stack técnico](#4-stack-técnico)
5. [Seguridad — OAuth2 / JWT](#5-seguridad--oauth2--jwt)
6. [Persistencia — R2DBC + Flyway](#6-persistencia--r2dbc--flyway)
7. [Infraestructura AWS](#7-infraestructura-aws)
8. [Gestión de secretos](#8-gestión-de-secretos)
9. [Service discovery interno — ECS Service Connect](#9-service-discovery-interno--ecs-service-connect)
10. [`starter-common` — librería compartida vía GitHub Packages](#10-starter-common--librería-compartida-vía-github-packages)
11. [CI/CD — Jenkins](#11-cicd--jenkins)
12. [Dónde vive Jenkins (y por qué)](#12-dónde-vive-jenkins-y-por-qué)
13. [Observabilidad](#13-observabilidad)
14. [Problemas reales encontrados al desplegar (y sus fixes)](#14-problemas-reales-encontrados-al-desplegar-y-sus-fixes)
15. [Estructura del repositorio](#15-estructura-del-repositorio)
16. [Ejecución local](#16-ejecución-local)
17. [Decisiones de diseño y trade-offs](#17-decisiones-de-diseño-y-trade-offs)
18. [Limitaciones conocidas](#18-limitaciones-conocidas)
19. [Roadmap](#19-roadmap)
20. [Qué demuestra este proyecto](#qué-demuestra-este-proyecto)

---

## 1. El caso de negocio

Un mini e-commerce con dos líneas de servicio de criticidad **distinta**. Esa asimetría es
intencional: permite justificar técnicamente por qué un servicio necesita más cuidado que otro,
en vez de tratar todo por igual.

| Componente | Rol | Criticidad |
|---|---|---|
| `micro-aws-catalog` | Consulta de productos (lectura mayoritaria) | **Baja.** Si cae, el checkout puede degradar (ver §3) sin perder la venta. |
| `micro-aws-order` | Crear y consultar pedidos | **Alta.** Si cae, se pierden ventas. |
| `micro-aws-bff` | Orquesta el flujo de compra: valida token, consulta catálogo, crea el pedido | **Alta.** Único punto de entrada del cliente. |
| `micro-aws-oauth` | Emite JWT vía `client_credentials` | **Alta.** Sin él, nadie se autentica ni contra el BFF ni internamente. |

**El principio rector:** la inversión en disponibilidad se asigna según el costo de la
indisponibilidad, no de forma uniforme. En esta demo eso se refleja en el diseño (BFF como único
punto de entrada, degradación explícita del catálogo), aunque por costo cada servicio corre hoy
con `desiredCount=1` — ver §18.

---

## 2. Arquitectura de servicios

```
                          Internet
                              │
                              ▼
                   ┌────────────────────┐
                   │   app-alb (HTTP)   │   listener :80, sin HTTPS todavía (§18)
                   └─────────┬──────────┘
              /oauth2/*, /.well-known/*   │  todo lo demás (default)
                              │           │
                              ▼           ▼
                   ┌──────────────┐  ┌───────────────┐
                   │ oauth-server │  │  bff-client   │
                   │  (Fargate)   │  │  (Fargate)    │
                   └──────┬───────┘  └───────┬───────┘
                          │   ECS Service Connect (namespace microffull.local)
                          │◄─────────────────┼──────────────────┐
                          │                  ▼                  ▼
                          │          ┌───────────────┐  ┌───────────────┐
                          │          │catalog-server │  │ order-server  │
                          │          │  (Fargate)    │  │  (Fargate)    │
                          │          └───────┬───────┘  └───────┬───────┘
                          │                  │                  │
                          └──────────────────┴────────┬─────────┘
                                                       ▼
                                          ┌──────────────────────┐
                                          │  RDS PostgreSQL       │
                                          │  DB: microffull        │
                                          │  schemas: catalog,     │
                                          │           orders       │
                                          └──────────────────────┘
```

### Por qué el ALB solo expone bff-client (y oauth-server)

`catalog-server` y `order-server` **no tienen target group público** — se descubren y consumen
únicamente vía **ECS Service Connect** por DNS interno. Su Security Group solo acepta tráfico
desde el SG de `bff-client` y desde sí mismos (para que puedan validar el JWT contra
`oauth-server`), nunca desde `0.0.0.0/0`. Aunque alguien conociera su IP privada, el firewall lo
bloquea igual — no es "seguridad por oscuridad" a través de la red interna, es una regla de
Security Group explícita.

`oauth-server` sí necesita salida pública, porque el flujo de este proyecto usa `client_credentials`:
quien pide el token (cliente tipo API/Postman en esta demo, no un navegador) debe poder llegar a
él directamente — ver §5.

---

## 3. Diseño de endpoints

### `oauth-server`

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/oauth2/token` | `grant_type=client_credentials` → devuelve JWT (scopes `catalog.read`, `orders.read`, `orders.write`) |
| `GET` | `/oauth2/jwks` | Claves públicas para validación de firma por los resource servers |
| `GET` | `/.well-known/openid-configuration` | Discovery OIDC — lo consumen `catalog-server`, `order-server` y `bff-client` para configurar su `ReactiveJwtDecoder` |
| `GET` | `/ping` | Público, sin auth — health-check trivial para confirmar despliegues nuevos vía CI |

### `bff-client` — orquestación real, no passthrough

| Método | Ruta | Qué hace | Servicios que orquesta |
|---|---|---|---|
| `GET` | `/checkout/products` | Lista productos con stock disponible | `catalog-server` |
| `GET` | `/checkout/products/{id}` | Detalle de producto enriquecido | `catalog-server` |
| `POST` | `/checkout/orders` | Flujo crítico de checkout (ver abajo) | `catalog-server` + `order-server` |
| `GET` | `/checkout/orders/{id}` | Pedido enriquecido con el nombre del producto actual (que `order-server` no almacena) | `order-server` + `catalog-server` |
| `GET` | `/checkout/orders` | Historial de pedidos del cliente autenticado | `order-server` |
| `GET` | `/ping` | Público, sin auth | — |

**`POST /checkout/orders`:**

1. Valida el JWT entrante y extrae el `sub` como `customerId`.
2. Llama a `catalog-server` en paralelo por cada línea del carrito: existe, activo, stock.
3. **Calcula el total en el servidor** a partir de los precios reales del catálogo — el DTO de
   entrada (`CheckoutItemRequest`) deliberadamente **no tiene campo de precio**; nunca se confía
   en lo que envía el cliente.
4. Si alguna línea falla la validación → `422` con el detalle, sin tocar `order-server`.
5. Si todo pasa → crea el pedido en `order-server` (idempotente vía `Idempotency-Key`).
6. Cada llamada downstream pasa por Resilience4j (circuit breaker + timeout).

**Degradación documentada:** si `catalog-server` está caído, la respuesta de un pedido cae a un
mapa vacío de enriquecimiento (`.onErrorResume` en `CheckoutService`) en vez de fallar la
petición completa — el pedido existe en `order-server`, el catálogo solo aporta el nombre.

### `catalog-server` (interno)

| Método | Ruta |
|---|---|
| `GET` | `/products` (paginado) |
| `GET` | `/products/{id}` |
| `GET` | `/ping` |

### `order-server` (interno)

| Método | Ruta |
|---|---|
| `POST` | `/orders` (idempotente vía cabecera `Idempotency-Key`) |
| `GET` | `/orders/{id}` |
| `GET` | `/orders?customerId=` |
| `GET` | `/ping` |

---

## 4. Stack técnico

| Capa | Tecnología |
|---|---|
| Lenguaje / runtime | Java 17 |
| Framework | Spring Boot 4.x (4.0.7 en `oauth-server`, 4.1.0 en el resto) |
| Reactivo | Spring WebFlux en `catalog-server`, `order-server`, `bff-client`. `oauth-server` usa Spring MVC clásico porque Spring Authorization Server no tiene variante reactiva |
| Cliente HTTP interno | `WebClient` sobre nombres DNS de ECS Service Connect (ver §9 sobre un problema real con el resolver de reactor-netty) |
| Resiliencia | Resilience4j (circuit breaker + timeout) en `bff-client` |
| Seguridad | Spring Authorization Server (`oauth-server`) · Spring Security Resource Server / JWT (los otros 3) |
| Persistencia | R2DBC (`r2dbc-postgresql`) — driver no bloqueante |
| Migraciones | Flyway sobre una `DataSource` JDBC dedicada, embebido en el arranque de cada app (no como task standalone — ver §6) |
| Build | Maven, multi-repo (no monorepo) |
| Tests | JUnit 5 · Testcontainers (PostgreSQL) · WireMock — **corren localmente, todavía no están enganchados al pipeline de Jenkins** (ver §18) |
| Contenedores | Docker multi-stage · build stage `maven:3.9-eclipse-temurin-17` · runtime `eclipse-temurin:17-jre-alpine`, usuario no-root |
| Cloud | ECS Fargate · ALB · RDS PostgreSQL · ECR · Secrets Manager · CloudWatch Logs · ECS Service Connect |
| IaC | Ninguna — toda la infraestructura se creó a mano vía consola AWS + AWS CLI (ver §18, es una limitación reconocida, no un olvido) |
| CI/CD | Jenkins (declarative pipeline), self-hosted en EC2 |

---

## 5. Seguridad — OAuth2 / JWT

- **Flujo:** `client_credentials` únicamente. No hay login de usuario ni frontend — el "cliente"
  es una aplicación/consumidor tipo API (Postman, un script, otro backend), que pide el token
  directo a `oauth-server` con `client_id`/`client_secret` y lo presenta a `bff-client` como
  `Authorization: Bearer <jwt>`.

  Esto es una elección de alcance consciente: `client_credentials` es el patrón correcto para un
  consumidor de confianza, pero **no sería seguro** para un navegador/SPA real (expondría el
  `client_secret`). Un frontend real necesitaría `authorization_code` + PKCE — no implementado,
  ver §19.

- **Validación:** `bff-client`, `catalog-server` y `order-server` son cada uno su propio
  *resource server* — validan firma, `exp` e `iss` de forma independiente (defensa en
  profundidad, no solo perímetro). `bff-client` reenvía el mismo token recibido a los servicios
  internos vía un `ExchangeFilterFunction` en el `WebClient`.

- **Firma:** RSA, par de claves generado **en memoria al arrancar** `oauth-server`
  (`JwtConfig.java`). Esto es una simplificación de demo con una consecuencia real: **cada
  restart de `oauth-server` invalida todos los tokens emitidos antes** (rota las claves). En un
  diseño real, la clave privada viviría en Secrets Manager. Documentado como limitación
  conocida, no como descuido — ver §18.

- **Cliente único registrado** (`AuthorizationServerConfig.java`): `client_id=client`,
  con scopes `catalog.read`, `orders.read`, `orders.write`. En un diseño real, `bff-client`
  tendría su propio `client_id` distinto del que usan los servicios internos entre sí, cada uno
  con solo los scopes que necesita.

- **`issuer` — el detalle que rompió la integración dos veces:** el valor de
  `app.auth-server.issuer` (perfil `prod`) queda grabado **literal** en el claim `iss` de cada
  JWT. Los 3 consumidores deben usar exactamente ese mismo string como
  `spring.security.oauth2.resourceserver.jwt.issuer-uri`, y además esa URL tiene que ser
  **resoluble por DNS** desde donde corra el validador. Terminó siendo
  `http://oauth-server.microffull.local:8080` — el **FQDN completo** de Service Connect, no el
  nombre corto (`http://oauth-server:8080` parecía más limpio pero no resuelve — ver §14).

---

## 6. Persistencia — R2DBC + Flyway

Una sola instancia RDS PostgreSQL (`microffull-db`), una base de datos (`microffull`), **dos
esquemas** (`catalog`, `orders`), **un único usuario maestro** (`postgres`, credenciales
generadas y gestionadas por Secrets Manager vía "Manage master credentials"). Es la separación
lógica del patrón *database-per-service* sin el costo de dos instancias RDS — un usuario propio
por servicio con `GRANT` acotado a su esquema queda como mejora pendiente (§19).

**Flyway corre embebido en el arranque de cada aplicación**, no como task standalone — decisión
tomada por simplicidad de alcance (la separación migración/arranque descrita en versiones
anteriores de este documento no se implementó). Cada servicio tiene su propia `DataSource` JDBC
dedicada solo para Flyway (`spring.flyway.*`), separada del pool R2DBC de la app en runtime.

**`create-schemas: false` a propósito:** ni la base `microffull` ni los esquemas `catalog`/`orders`
se crean solos — Flyway/la app fallan si no existen de antemano. Se crearon una vez a mano por
`psql` (conectando temporalmente desde la EC2 de Jenkins, dentro de la misma VPC, sin exponer RDS
a internet). Es una elección deliberada de quién gestiona el schema en un entorno real, no un
paso que falte automatizar.

**RDS exige TLS.** Las URLs de conexión llevan `sslMode=require` (R2DBC) / `sslmode=require`
(JDBC de Flyway) — sin esto, RDS rechaza la conexión con `no pg_hba.conf entry ... no
encryption` (encontrado en producción, no en teoría — ver §14).

---

## 7. Infraestructura AWS

### Red

**VPC default** de la cuenta, sin VPC propia ni subredes privadas. Decisión de costo explícita:
subredes privadas + NAT Gateway cuestan ~$30+/mes fijos solo por existir, sin importar el
tráfico — no se justifica para una demo que se prende y apaga.

En su lugar: **todos los servicios (excepto RDS) corren en subredes públicas con IP pública
asignada** (necesaria para poder hacer `pull` de ECR y mandar logs a CloudWatch sin NAT), pero
**el aislamiento real lo hacen los Security Groups**, no la topología de red — un servicio con
IP pública pero sin ninguna regla de entrada permitida desde `0.0.0.0/0` es tan inalcanzable
externamente como uno en subred privada.

### Security Groups (los reales, no genéricos)

| Security Group | Para qué | Reglas de entrada clave |
|---|---|---|
| `app-alb-sg` | El ALB de la aplicación | `80` desde `0.0.0.0/0` |
| `bff-client-sg` | `bff-client-service` | `8083` desde `app-alb-sg` |
| `microffull-internal-sg` | `oauth-server`, `catalog-server`, `order-server` (compartido) | `8080` desde sí mismo + `bff-client-sg` + `app-alb-sg`; `8081`/`8082` desde sí mismo + `bff-client-sg` |
| `rds-sg` | La instancia RDS | `5432` desde `microffull-internal-sg` únicamente |
| `jenkins-alb-sg` | ALB dedicado a Jenkins (solo para uso personal) | `8080` desde la IP del desarrollador |
| `jenkins-controller-sg` | EC2 de Jenkins | `8080` desde `jenkins-alb-sg` únicamente (sin SSH abierto — acceso por SSM Session Manager) |

**Por qué `microffull-internal-sg` se referencia a sí mismo** (regla de "self-reference"): así
`catalog-server` y `order-server` pueden hablarle a `oauth-server` (para validar JWT) sin tener
que crear reglas cruzadas explícitas entre cada par de servicios — cualquier miembro del SG
puede hablarle a cualquier otro miembro en esos puertos.

### ALB de aplicación (`app-alb`)

Un único ALB HTTP (sin HTTPS todavía, ver §18) sirve tanto a `oauth-server` como a `bff-client`
— evita pagar dos ALBs (~$16-20/mes cada uno) para una demo:

- Listener `HTTP:80`, acción por defecto → target group de `bff-client` (tipo `IP`, health check
  `/actuator/health`).
- Regla adicional: `/oauth2/*` y `/.well-known/*` → target group de `oauth-server`.

Ambos target groups son tipo **IP** (no "Instance") porque las tareas de Fargate son ENIs, no
instancias EC2 — un error común al crearlos por primera vez.

### Cómputo — ECS Fargate

Un clúster ECS único (`microffull-cluster`), un Service por microservicio, `desiredCount=1` en
cada uno (decisión de costo — en un entorno real serían ≥2 con autoescalado, ver §18). Cada
Task Definition:

- `0.25 vCPU` / `1 GB` de memoria (1 GB, no el mínimo de 0.5 GB posible con esa CPU, para
  evitar OOM-kills del JVM bajo carga real, incluso siendo liviano).
- `Execution Role`: `ecsTaskExecutionRole` (compartido por los 4 servicios) — pull de ECR,
  logs, y lectura del secreto de RDS.
- `Task Role`: `ecsExecTaskRole` solo cuando se necesitó habilitar **ECS Exec** para depurar
  conectividad interna en vivo (`aws ecs execute-command`) — no lo usa el código de la
  aplicación en runtime.

### Base de datos

- RDS PostgreSQL, instancia única (sin Multi-AZ — decisión de costo documentada, no omisión).
- `Public access: No` — alcanzable solo desde dentro de la VPC.
- Credenciales maestras gestionadas por Secrets Manager (`rds!db-...`), no en texto plano.

---

## 8. Gestión de secretos

- Único secreto real: las **credenciales maestras de RDS**, autogeneradas por Secrets Manager al
  crear la instancia (`rds!db-a7c808f1-...`).
- Se inyectan a `catalog-server`/`order-server` vía el campo **`secrets`** de la Task Definition
  (no `environment`), referenciando el ARN + la clave JSON específica (`:username::`,
  `:password::`). Requiere que el Execution Role tenga `secretsmanager:GetSecretValue` acotado a
  ese ARN — no viene incluido en la policy administrada `AmazonECSTaskExecutionRolePolicy`, hay
  que agregarlo aparte.
- El `client_secret` de OAuth2 (`"secret"`, hasheado con BCrypt) está **hardcodeado** en
  `AuthorizationServerConfig.java` — aceptable para esta demo, documentado como algo a mover a
  Secrets Manager si el proyecto creciera más allá de portafolio.

---

## 9. Service discovery interno — ECS Service Connect

Namespace único: `microffull.local` (Cloud Map, asociado a `microffull-cluster`). `oauth-server`,
`catalog-server`, `order-server` y `bff-client` están registrados en modo **"Cliente y
servidor"** — cada uno publica un alias (`oauth-server`, `catalog-server`, etc.) y a la vez puede
resolver los alias de los demás.

**El gotcha real (documentado en detalle en §14):** Service Connect solo puebla `/etc/hosts` de
cada tarea con el **FQDN completo** (`oauth-server.microffull.local`), nunca con el nombre corto
(`oauth-server`) — a pesar de que suele funcionar en tutoriales/ejemplos simples. Todas las URLs
internas de este proyecto (`AUTH_ISSUER_URI`, `CATALOG_SERVICE_URL`, `ORDER_SERVICE_URL`) usan el
FQDN completo por esta razón.

---

## 10. `starter-common` — librería compartida vía GitHub Packages

Módulo Maven aparte (repo `micro-aws-common`) con clases reutilizadas por los otros 3 servicios
(no por `oauth-server`, que no depende de él): constantes de seguridad, DTOs de paginación/error,
excepciones de dominio, y el soporte de correlation-id para logging (`CorrelationIdSupport`,
`CorrelationIdWebFilter`).

**Por qué no un monorepo ni un submódulo Git:** cada servicio es un repo independiente con su
propio pipeline de despliegue — el punto de los microservicios es que cada uno se despliega solo.
Eso implica que `starter-common` necesita ser un **artefacto Maven versionado** que los otros
repos consuman por coordenadas (`groupId:artifactId:version`), no código fuente compartido.

- Publicado en **GitHub Packages** (no AWS CodeArtifact — requería activar facturación completa
  de la cuenta AWS, bloqueante para este proyecto; GitHub Packages es gratis en el plan de GitHub
  y reutiliza el mismo PAT que ya se usa para los webhooks, con el scope `packages` agregado).
- Versión fija real (`1.0.0`, no `1.0-SNAPSHOT`) — cada cambio se versiona explícitamente
  (semver) y cada consumidor fija en su `pom.xml` la versión exacta que quiere usar. Nunca se
  actualiza "solo": subir de versión en un consumidor es una decisión explícita, no automática.
- **Requiere un classic PAT, no fine-grained** — GitHub todavía no soporta el scope `packages`
  en tokens fine-grained (limitación de la plataforma, confirmada en la documentación de GitHub
  al momento de este proyecto).
- El `Dockerfile` de cada uno de los 3 consumidores resuelve `starter-common` **dentro** del
  build de la imagen, usando `--mount=type=secret` de BuildKit para pasar el token sin que quede
  grabado en ninguna capa de la imagen final.

---

## 11. CI/CD — Jenkins

El código vive en **GitHub** (poly-repo, 5 repos), Jenkins se dispara por **webhook**
(`/github-webhook/`, plugin de GitHub) — no por polling.

### Pipeline real (`Jenkinsfile` en cada uno de los 4 servicios de aplicación)

```
1. Configure Maven   → genera settings.xml con el token de GitHub Packages
                        (solo en catalog/order/bff, que dependen de starter-common)
2. Test               → mvn -B test (unitarios; Testcontainers/IT NO están enganchados
                         todavía a este pipeline, ver §18)
3. Package            → mvn -B package -DskipTests
4. Docker Build & Push → docker build (BuildKit --secret si aplica) · tag = SHA corto de git
                         · push a ECR
5. Deploy to ECS       → describe-task-definition actual → jq cambia solo el campo image
                         → register-task-definition (nueva revisión, nunca pisa la anterior)
                         → update-service apuntando a esa revisión
```

Post-build: `docker rmi` + `docker image prune` de la imagen recién construida — sin esto, la
EC2 de Jenkins acumula imágenes locales indefinidamente (la imagen "real" ya vive en ECR, no
hace falta conservarla en el disco del controller).

### Decisiones no obvias

- **Tags = SHA corto del commit, nunca `:latest`.** Los repos ECR están en modo
  `imageTagMutability=IMMUTABLE` — un tag reutilizable fallaría al re-subir. Con el SHA siempre
  se sabe exactamente qué commit corre en cada Task Definition.
- **Nunca se edita una Task Definition existente** — cada deploy registra una revisión nueva.
  El historial de revisiones de ECS **es** el historial de despliegues; volver a una versión
  anterior es apuntar el Service a la revisión de antes.
- **`Test` y `Package` corren directo en el agente** (la EC2 de Jenkins), no dentro de un
  contenedor — requirió instalar Java/Maven/git/Docker/jq/`docker-buildx-plugin` en esa
  instancia. `Docker Build & Push` sí necesita BuildKit (por el flag `--secret`), que no viene
  integrado por default en el paquete `docker` de `dnf` en Amazon Linux 2023.

### Permisos IAM de Jenkins (`jenkins-ec2-role`, instance profile de la EC2)

| Permiso | Para qué |
|---|---|
| `ecr:GetAuthorizationToken`, `ecr:PutImage`, `ecr:BatchCheckLayerAvailability`, ... | Push de imágenes |
| `ecs:RegisterTaskDefinition`, `ecs:DescribeTaskDefinition`, `ecs:DescribeServices`, `ecs:UpdateService` | Desplegar |
| `iam:PassRole` | **Acotado por `Resource` solo a `ecsTaskExecutionRole` y `ecsExecTaskRole`**, nunca `"Resource": "*"` |

`iam:PassRole` sin acotar es una escalada de privilegios encubierta: quien pueda pasar cualquier
rol a una tarea puede lanzar un contenedor con permisos de administrador. Se restringe
explícitamente a los dos ARNs que Jenkins realmente necesita pasar.

**Nunca se usan las credenciales admin del desarrollador (`prd-admin`) para Jenkins** — el EC2
tiene su propio rol dedicado con estos permisos acotados, separado del usuario personal usado
para crear la infraestructura a mano.

---

## 12. Dónde vive Jenkins (y por qué)

| Opción | Veredicto | Razonamiento |
|---|---|---|
| **EC2** | ✅ Elegida | `JENKINS_HOME` es estado en disco con I/O de archivos pequeños — encaja con un volumen EBS persistente, separado del volumen raíz (para poder recrear la instancia sin perder configuración). El *instance profile* IAM elimina la necesidad de access keys en Jenkins. |
| **ECS Fargate** | ⚠️ Más complejo, no elegido | Requeriría EFS para persistir `JENKINS_HOME`, que penaliza justo el patrón de acceso de Jenkins (muchos archivos pequeños). |
| **Elastic Beanstalk** | ❌ Descartada | Diseñado para apps stateless con artefactos versionados; Jenkins es un servidor con estado y plugins persistentes. |

**Estado real vs. el diseño original con agentes efímeros en Fargate:** el plan inicial
contemplaba un controller pequeño en EC2 que delega los builds a agentes Fargate efímeros (vía
el plugin de Amazon ECS para Jenkins). **Eso no se implementó** — hoy el controller ejecuta los
builds directamente (`agent any`), con Maven/Docker instalados en la misma EC2. Es una
simplificación de alcance reconocida, no un olvido: para 4-5 repos con builds ocasionales, un
agente único es operativamente más simple, y migrar a agentes Fargate queda en el roadmap
(§19) cuando el volumen de builds lo justifique.

**Exposición y acceso — lo que sí se implementó:**

- ALB dedicado (`jenkins-alb`) delante del controller, con el Security Group restringido a la
  IP del desarrollador (no público).
- Acceso administrativo a la EC2 por **SSM Session Manager** — sin SSH ni puerto 22 abierto.
- `JENKINS_HOME` en un volumen EBS separado del root.

**Lo que quedó pendiente del diseño original** (ver §18/§19): HTTPS con ACM (requiere dominio
propio, no se compró uno para esta demo), WAF, autenticación vía GitHub OAuth, JCasC, y los
agentes Fargate mencionados arriba.

---

## 13. Observabilidad

### Logs

Driver `awslogs` en cada Task Definition → un log group de CloudWatch por servicio
(`/ecs/<servicio>`), creado automáticamente (`awslogs-create-group: true`). Sin retención
explícita configurada todavía (limitación conocida — por default los logs no expiran, lo que
infla el costo con el tiempo).

### Correlation ID / tracking de requests

Cada request que entra a `bff-client` recibe (o hereda del header `X-Correlation-Id` si ya
viene) un UUID, que se propaga:
- Al **MDC de Logback** (vía `io.micrometer:context-propagation` + un `WebFilter` propio,
  `CorrelationIdWebFilter` en `starter-common`), para que el patrón de log
  (`[%X{correlationId:-}]`) lo muestre en cada línea.
- A las llamadas downstream, como header HTTP, vía un `ExchangeFilterFunction` en el `WebClient`
  de `bff-client`.

Permite grepear el mismo `correlationId` en los logs de `bff-client` y de `catalog-server`/`order-server`
para una única request de punta a punta, sin tracing distribuido completo (X-Ray/OpenTelemetry
no están implementados — ver §19).

### Métricas y alarmas

**No implementado todavía.** No hay alarmas de CloudWatch configuradas (CPU, memoria,
`HealthyHostCount`, latencia de ALB) — queda en el roadmap.

---

## 14. Problemas reales encontrados al desplegar (y sus fixes)

Esta sección documenta el proceso real de debugging durante el despliegue — se deja explícita a
propósito porque es la parte más honesta (y más útil para quien lea el proyecto) de un ejercicio
de portafolio.

| # | Síntoma | Causa real | Fix |
|---|---|---|---|
| 1 | Tareas de ECS no arrancaban: timeout al hacer `pull` de ECR | El Security Group tenía una regla de **salida** rota (`TCP puerto 0-0` en vez de "todo el tráfico") | Reemplazar por una regla de egress `-1` (todos los protocolos/puertos) |
| 2 | `AccessDeniedException: logs:CreateLogGroup` | La policy administrada `AmazonECSTaskExecutionRolePolicy` no incluye `logs:CreateLogGroup`, solo `CreateLogStream`/`PutLogEvents` | Policy inline adicional en `ecsTaskExecutionRole` |
| 3 | `database "microffull" does not exist` / luego `schema "catalog" does not exist` | RDS no crea la base ni los schemas solo; `create-schemas: false` es intencional | Crear ambos a mano vía `psql`, conectando temporalmente desde la EC2 de Jenkins (misma VPC) |
| 4 | `DB_USERNAME`/`DB_PASSWORD` llegaban como el ARN literal, no como el valor real | Se cargaron en la sección **"Environment variables"** (texto plano) en vez de como **"ValueFrom"** (Secrets Manager) en la misma tabla de la Task Definition | Cambiar el "Tipo de valor" de esas filas a ValueFrom |
| 5 | ALB devolvía 503 / target "unhealthy" con "AZ no habilitada" | Las tareas de ECS caían en una subred de una AZ que el ALB no tenía agregada a sus subredes | Alinear las subredes del ECS Service con las mismas AZs configuradas en el ALB (pasó 2 veces, con servicios distintos) |
| 6 | `bff-client` no podía resolver `oauth-server`/`catalog-server` (`UnknownHostException`, luego `Name does not resolve`) | El resolver DNS asíncrono por defecto de reactor-netty no respeta de forma confiable las entradas que Service Connect inyecta en `/etc/hosts` | Forzar `DefaultAddressResolverGroup` (resolver nativo de la JVM) en cada `HttpClient`/`WebClient` interno — incluyendo el `ReactiveJwtDecoder`, que también hace llamadas HTTP internas |
| 7 | Igual que el #6 pero con "Name does not resolve" en vez de NXDOMAIN | Service Connect solo puebla `/etc/hosts` con el **FQDN completo** (`oauth-server.microffull.local`), nunca el nombre corto | Cambiar todas las URLs internas (`AUTH_ISSUER_URI`, `CATALOG_SERVICE_URL`, etc.) al FQDN completo — lo que a su vez obligó a cambiar el `issuer` que `oauth-server` graba en cada JWT, para que siguiera coincidiendo exactamente |
| 8 | `oauth-server` devolvía `403` en `/.well-known/openid-configuration` | Spring Authorization Server no tenía el módulo **OIDC** habilitado (`.oidc(Customizer.withDefaults())`) — sin él, ese endpoint no queda registrado como público y cae en la regla `anyRequest().authenticated()` | Agregar `authorizationServerConfigurer.oidc(Customizer.withDefaults())` |
| 9 | `no pg_hba.conf entry for host ... no encryption` | RDS exige TLS por default en versiones recientes de PostgreSQL administradas por AWS | Agregar `sslMode=require` (R2DBC) / `sslmode=require` (JDBC de Flyway) a las URLs de conexión |
| 10 | Después de #6/#7, `catalog-server`/`order-server` seguían sin poder validar el JWT contra `oauth-server` | Las reglas de **auto-referencia** del Security Group compartido (`microffull-internal-sg` → sí mismo, en los puertos 8080/8081/8082) se habían borrado por accidente durante ediciones manuales previas | Volver a agregarlas explícitamente |
| 11 | `mvn test` fallaba con `401 Unauthorized` al resolver `starter-common` en Jenkins, aunque el `docker build` sí tenía el token | El token de GitHub Packages solo estaba inyectado dentro del bloque que envolvía el stage de Docker; la fase `Test`/`Package` corre Maven directo en el agente, sin ningún `settings.xml` | Generar `settings.xml` con el token al inicio del pipeline (stage `Configure Maven`) y usarlo en todas las fases que invocan `mvn` |

---

## 15. Estructura del repositorio

Poly-repo: cada carpeta de abajo es, en realidad, un repositorio Git independiente en GitHub
(no un módulo de un monorepo).

```
oauth-server/          → repo micro-aws-oauth
├── Dockerfile
├── Jenkinsfile
└── src/main/java/com/prd/oauthserver/
    ├── AuthorizationServerConfig.java
    ├── DefaultSecurityConfig.java
    ├── JwtConfig.java
    └── web/PingController.java

catalog-server/         → repo micro-aws-catalog
order-server/           → repo micro-aws-order
bff-client/             → repo micro-aws-bff
    (los 3 con la misma forma: Dockerfile, Jenkinsfile, config/{SecurityConfig,GlobalExceptionHandler},
     web/, service/, domain/ o client/ según el servicio)

starter-common/         → repo micro-aws-common (librería, no se despliega)
├── pom.xml             (distributionManagement → GitHub Packages)
└── src/main/java/com/prd/common/
    ├── constant/{SecurityConstants,ApiConstants}.java
    ├── dto/{ApiError,PageResponse}.java
    ├── exception/{BusinessException,ResourceNotFoundException}.java
    └── logging/{CorrelationIdSupport,CorrelationIdWebFilter}.java
```

---

## 16. Ejecución local

Cada servicio tiene perfiles `local` (Postgres local, `postgres`/`root`) y `prod` (AWS, R2DBC
con `sslMode=require`, credenciales desde variables de entorno inyectadas por ECS).

```bash
# oauth-server (puerto 8080)
cd oauth-server && mvn spring-boot:run

# catalog-server / order-server (necesitan tu Postgres local corriendo)
cd catalog-server && mvn spring-boot:run   # puerto 8081
cd order-server && mvn spring-boot:run     # puerto 8082

# bff-client (puerto 8083, necesita los 3 anteriores corriendo)
cd bff-client && mvn spring-boot:run

# Obtener un token
curl -X POST http://localhost:8080/oauth2/token \
  -u client:secret \
  -d "grant_type=client_credentials&scope=catalog.read orders.write orders.read"

# Crear un pedido a través del BFF
curl -X POST http://localhost:8083/checkout/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{"items":[{"productId":1,"quantity":2}]}'
```

`starter-common` debe estar instalado en el `.m2` local (`mvn install`) o resolverse desde
GitHub Packages (requiere el `settings.xml` con el token — ver §10) antes de compilar
`catalog-server`, `order-server` o `bff-client`.

---

## 17. Decisiones de diseño y trade-offs

| Decisión | Alternativa descartada | Razón |
|---|---|---|
| ALB expone solo `bff-client` (+ `oauth-server` para tokens) | Target group por servicio | Preserva el patrón BFF; nadie salta la orquestación |
| ECS Service Connect | AWS App Mesh | App Mesh añade sidecars Envoy y complejidad operativa que 4 servicios no justifican |
| Una RDS, dos esquemas, un usuario maestro | Una RDS o un usuario por servicio | Costo. La separación lógica por esquema mantiene el aislamiento y deja abierta la migración |
| Flyway embebido en el arranque | Flyway como ECS task standalone | Simplicidad de alcance — el riesgo de que réplicas concurrentes compitan por el lock de Flyway es bajo con `desiredCount=1` |
| Poly-repo + `starter-common` en GitHub Packages | Monorepo | Cada microservicio se despliega de forma independiente, con su propio pipeline — es el punto de tener microservicios |
| Subredes públicas + Security Groups estrictos | Subredes privadas + NAT Gateway | NAT Gateway cuesta ~$30+/mes fijos; el aislamiento real lo dan los SGs, no la topología |
| GitHub Packages para `starter-common` | AWS CodeArtifact | CodeArtifact requería activar facturación completa de la cuenta AWS — bloqueante real, no preferencia |
| Jenkins controller ejecuta builds directo | Agentes efímeros en Fargate | Simplicidad para el volumen de builds actual (4-5 repos); migrar a agentes Fargate es el primer ítem del roadmap |
| `client_credentials` únicamente | `authorization_code` + PKCE | El "cliente" de esta demo es una aplicación/API, no un usuario final con navegador |
| Tags de imagen = SHA corto de git | `:latest` | Trazabilidad y rollback determinista — además el repo ECR está en modo `IMMUTABLE`, `:latest` fallaría igual |
| RDS single-AZ | Multi-AZ | Duplica el costo; decisión consciente y documentada para una demo, no un olvido |

---

## 18. Limitaciones conocidas

Se listan de forma explícita porque un proyecto de portafolio honesto reconoce sus bordes:

- **Sin HTTPS.** Ni el ALB de la app ni el de Jenkins tienen certificado — requeriría un dominio
  propio (ACM no emite certificados públicos sin uno). Los ALBs sirven HTTP plano hoy.
- **`desiredCount=1` en todos los servicios.** Sin redundancia real ni autoescalado — decisión
  de costo para una demo, no reflejo de cómo se haría en producción.
- **Sin IaC.** Toda la infraestructura (VPC default, Security Groups, ALB, target groups, ECS,
  RDS, IAM) se creó a mano vía consola AWS + AWS CLI, siguiendo el proceso descrito en §14. No
  hay Terraform/CloudFormation — reproducir el entorno hoy requiere repetir esos pasos.
- **Jenkins sin agentes Fargate.** El controller ejecuta los builds directamente — ver §12.
- **Tests de integración (Testcontainers, WireMock) no están en el pipeline de Jenkins**, solo
  corren localmente. El stage `Test` de cada `Jenkinsfile` solo ejecuta `mvn test` (unitarios).
- **`client_secret` de OAuth2 hardcodeado** en el código de `oauth-server`, no en Secrets
  Manager.
- **Clave de firma JWT en memoria**, se regenera en cada restart de `oauth-server` — invalida
  todos los tokens emitidos antes de ese restart.
- **Sin transacciones distribuidas.** Si `order-server` crea el pedido pero algo falla del lado
  de `catalog-server`, no hay compensación automática (patrón Saga no implementado).
- **Sin caché, sin rate limiting, sin alarmas de CloudWatch, sin tracing distribuido** (X-Ray/OpenTelemetry).
- **Single region**, sin DR.

---

## 19. Roadmap

- [ ] HTTPS con ACM + dominio propio, tanto para el ALB de la app como para Jenkins
- [ ] Agentes de build efímeros en Fargate para Jenkins (diseño original, no implementado)
- [ ] Enganchar los tests de integración (Testcontainers) al pipeline de Jenkins
- [ ] IaC con Terraform para poder reconstruir el entorno reproduciblemente
- [ ] `client_secret` y clave de firma JWT en Secrets Manager en vez de hardcodeados/en memoria
- [ ] Usuario de base de datos propio por servicio (en vez del usuario maestro compartido)
- [ ] Autoescalado + `desiredCount>=2` en los servicios críticos
- [ ] Alarmas de CloudWatch (CPU, memoria, `HealthyHostCount`, 5XX del ALB)
- [ ] Patrón Saga con outbox transaccional para consistencia entre pedidos y stock
- [ ] `authorization_code` + PKCE si en algún momento se agrega un frontend real

---

## Qué demuestra este proyecto

- Arquitectura de microservicios con **BFF real** (orquestación, validación server-side,
  degradación explícita), no un proxy
- **OAuth2/JWT** con validación independiente en cada servicio (defensa en profundidad)
- Stack **reactivo** (WebFlux + R2DBC) aplicado de forma consistente
- **Poly-repo real** con una librería compartida versionada y publicada como artefacto Maven
- **CI/CD funcional de punta a punta** en Jenkins self-hosted: build, test, imagen Docker,
  push a ECR con tags inmutables, y despliegue a ECS registrando revisiones nuevas de Task
  Definition (nunca editando in-place)
- **IAM acotado**: `PassRole` limitado por ARN, Execution Role separado de Task Role
- Decisiones de infraestructura **explícitas y con trade-offs documentados**, incluyendo
  cuándo se optó por lo más barato en vez de lo "correcto" en teoría
- Un registro honesto de **problemas reales de infraestructura encontrados y resueltos** en el
  camino (§14) — la parte del trabajo que normalmente no se documenta, y que demuestra
  capacidad real de debugging en AWS, no solo de seguir un tutorial
