# UNAJIngSoftware

Microservicios con Spring Cloud (Spring Boot 4.1.2, Spring Cloud 2025.1.4, Java 17) para el curso de Ingeniería de Software, Universidad Nacional de Juliaca.

Implementa las guías prácticas:

1. **Guía 1**: Config Server y microservicio de catálogo con PostgreSQL y Swagger.
2. **Guía 2**: Registro y descubrimiento con Eureka Server y Gateway Server.

## Componentes

| Componente | Puerto | Rol |
|---|---|---|
| `ms-config-server` | 7070 | Configuración centralizada, lee `config-data` desde este repositorio |
| `ms-eureka-server` | 8761 | Registro y descubrimiento de servicios |
| `ms-catalogo-service` | 8081 | CRUD de Categoría + Swagger |
| `ms-producto-service` | 8082 | CRUD de Producto + Swagger, base MySQL `ms_producto` |
| `ms-gateway-server` | 8080 | Único punto de entrada, enruta con `lb://` |
| PostgreSQL | 5432 | Base de datos `ms_catalogo` |
| MySQL | 3306 | Base de datos `ms_producto` (usuario `root`, clave `123456`) |

La carpeta `config-data/` contiene los archivos `{nombre-del-servicio}-development.yml` que sirve el Config Server.

## Cómo ejecutar

1. Levantar PostgreSQL (usuario `postgres`, clave `123456`) y crear la base: `CREATE DATABASE ms_catalogo;`
2. Levantar MySQL (usuario `root`, clave `123456`) y crear la base: `CREATE DATABASE ms_producto;`
3. Levantar en este orden: `ms-config-server` → `ms-eureka-server` → `ms-catalogo-service` → `ms-producto-service` → `ms-gateway-server`.

## Probar

- Configuración: http://localhost:7070/ms-catalogo-service/development (usuario `root`, clave `123456`)
- Eureka: http://localhost:8761
- Swagger: http://localhost:8081/doc/swagger-ui.html
- Swagger de producto: http://localhost:8082/doc/swagger-ui.html
- Por el Gateway: `GET/POST http://localhost:8080/categoria`, `http://localhost:8080/producto` y las rutas automáticas `/ms-catalogo-service/categoria` y `/ms-producto-service/producto`
