# Entrega: CRUD en un Framework — VitalLogix (Spring Boot + MySQL 8.0 + React)

Esta carpeta contiene todos los entregables de la actividad **CRUD en un framework** basados en la arquitectura de **VitalLogix**.

## Integrantes del Equipo (Grupo G4)

- **Osorio Muñoz, Jaime Armando** (`@jaimeo13`)
- **Dzib Pech, Luis Gilberto** (`@LuisGilDzib`)
- **Solis Chen, Wimon Rafael**

## Contenido de la Entrega

| Elemento | Ruta | Descripción |
| :--- | :--- | :--- |
| **Documento PDF** | [`Documentacion_VitalLogix_CRUD.pdf`](Documentacion_VitalLogix_CRUD.pdf) | Documentación completa: Funcionalidades, Componentes (con interfaces de entrada/salida, dependencias, artefactos y diagrama UML), Clases (con atributos, funciones, servicios y diagrama UML), Secuencias (6 diagramas UML) y Caso de Uso con enlace al video. |
| **Documentación Javadoc** | [`javadoc/index.html`](javadoc/index.html) | Documentación HTML generada a partir de los comentarios Javadoc en español del código fuente Java. |
| **Diagramas UML** | [`diagramas/README.md`](diagramas/README.md) | Índice organizado con diagramas Astah (`.asta`), Diagrama de Componentes, Clases y 6 Secuencias UML en alta resolución (PNG/SVG). |
| **Código Fuente** | [`codigo-fuente/`](codigo-fuente/) | Backend Spring Boot 4 (Java 21 + MySQL 8.0 + Javadoc), Frontend React 19 + Vite + Tailwind (`ProductCrudTable.jsx`) y despliegue Docker (`docker-compose.yml`, `Dockerfile`, `.env.example`). |

## Funcionalidades Implementadas

- **Tabla CRUD conectada a MySQL:** Al iniciar sesión como administrador (`admin1` / `admin123`), muestra en la vista **📦 Modificar en masa** los registros de la tabla `products` (`id`, `code`, `name`, `category`, `price`, `stock`, `expiration_date`), con 12 productos sembrados automáticamente en el primer arranque.
- **Selección múltiple, edición y eliminación masiva:** Casilla de verificación por fila + casilla maestra + botones superiores **Editar seleccionados** (`PATCH /api/products/batch`) y **Eliminar (N)** (`DELETE /api/products/batch`).
- **CRUD completo:** Botón superior verde **+ Nuevo Producto** y acciones por fila (**Ver detalle**, **Editar**, **Eliminar**).
- **Manejo de excepciones:** `ResourceNotFoundException` (404), `DuplicateResourceException` (409), `BusinessConflictException` (409), `InvalidOperationException` (400), validación `@Valid` (400) y violaciones de integridad de MySQL (409) centralizadas en `GlobalExceptionHandler` (`ApiError`).
- **Funcionalidades extra:** Paginación real en servidor (`Spring Data Pageable`), búsqueda en vivo y filtro por categoría, sesiones y autenticación JWT (`ADMIN`/`USER`), ventanas flotantes (modales), tarjetas KPI, notificaciones toast y módulos adicionales de farmacia (Ventas, Clientes, Categorías, Campañas).

## Ejecución Rápida con Docker + MySQL

```bash
cd codigo-fuente
cp .env.example .env
docker compose up -d --build
npm --prefix frontend install
npm --prefix frontend run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:8080/api/products`
- Credenciales Admin por defecto: `admin1` / `admin123` (Usuario estándar: `user1` / `user123`)

## Video del Funcionamiento Total del Proyecto

- [Ver video completo en YouTube](https://youtu.be/YbSmT7mUzmM?si=nM90kD-OWyUGdvQZ)
- **Nota:** Saltar a la **Parte 2 en el [minuto 22:00](https://youtu.be/YbSmT7mUzmM?t=1320)** para ver la **PARTE 2** correspondiente a esta entrega (CRUD sobre MySQL, casillas de verificación, modificar en masa, eliminar seleccionados, manejo de excepciones y funcionalidades extra).
