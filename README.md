# Bodega — Warehouse Microservices

> Proyecto de arquitectura distribuida para gestión de bodega, catálogo, inventario y despachos.

![Java](https://img.shields.io/badge/Java-17-B45309?logo=openjdk) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.4-6DB33F?logo=springboot) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)

## Arquitectura

```mermaid
flowchart LR
  C[Cliente HTTP] --> G[API Gateway]
  G --> A[Auth]
  G --> P[Catalog]
  G --> I[Inventory]
  G --> D[Dispatch]
  I --> P
  D --> I
  A --> AD[(Auth DB)]
  P --> PD[(Catalog DB)]
  I --> ID[(Inventory DB)]
  D --> DD[(Dispatch DB)]
  G -. descubrimiento .-> E[Eureka]
```

El proyecto separa responsabilidades en seis módulos Maven: discovery, gateway, autenticación, catálogo, inventario y despacho. Los cuatro servicios de dominio cuentan con PostgreSQL independiente. Docker Compose configura una red interna y healthchecks para ordenar el arranque.

## Tecnologías

Java 17 · Spring Boot 3.3.4 · Spring Cloud 2023.0.3 · Maven · JWT · PostgreSQL 16 · Docker Compose.

## Ejecutar localmente

Requisitos: Docker y Compose, con recursos suficientes para los contenedores. Desde la raíz:

```bash
docker compose up --build
docker compose ps
```

Gateway: http://localhost:8080. Eureka: http://localhost:8761.

Para detener: `docker compose down`.

## Servicios

| Módulo | Responsabilidad | Puerto local |
|---|---|---|
| discovery-service | Registro Eureka | 8761 |
| api-gateway | Entrada HTTP y seguridad | 8080 |
| auth-service | Usuarios y JWT | 8081 |
| catalog-service | Productos y categorías | 8082 |
| inventory-service | Movimientos de inventario | 8083 |
| dispatch-service | Despachos | 8084 |

## Alcance y seguridad

Proyecto demostrativo; la configuración incluida utiliza valores de desarrollo. Antes de exponerlo a Internet, sustituir credenciales y secretos JWT, restringir puertos y configurar TLS. Los pasos anteriores describen la configuración del repositorio; no se garantiza un despliegue activo.

**Autor:** Esteban Bonilla Giraldo · [GitHub](https://github.com/estebanbonilla22)
