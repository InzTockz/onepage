# OnePage · Panel de cobranzas y pedidos

**OnePage** es una aplicación web interna para el área de créditos y cobranzas de **Battilana**. Reúne en una sola página la información que antes había que buscar entre SAP Business One y los portales de cada banco:

- **Cartera por cobrar**: dashboard con la deuda por antigüedad, los clientes con mayor deuda y su evolución mes a mes.
- **Pedidos diarios**: los pedidos del día con la situación crediticia de cada cliente, para decidir si se aprueban.
- **Pagos bancarios**: carga los reportes en Excel de BBVA, BCP, Interbank y Scotiabank, y unifica en un solo formato las facturas y letras cobradas y las vigentes.
- **Reportes**: estado de cuenta por vendedor en Excel y PDF con gráficos, reporte general de facturas y exportación de pagos cancelados.

Los datos de SAP se obtienen del microservicio [sap-battilana](https://github.com/InzTockz/sap-battilana). OnePage guarda en su propia base de datos lo que SAP no tiene: el flujo de los pedidos, los cortes mensuales de cartera y los pagos de los bancos.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario] --> F[Frontend Angular<br/>Nginx]
    F --> B[Backend OnePage<br/>Spring Boot]
    B --> M[(MySQL<br/>onepage_db)]
    B -- OpenFeign --> E[Eureka]
    E -.-> S[sap-service<br/>sap-battilana]
    S --> H[(SAP Business One<br/>HANA)]
    X[Excel de los bancos] --> F
```

El backend no conoce la dirección del servicio de SAP: lo busca por su nombre (`sap-service`) en **Eureka** y lo consume con **OpenFeign**.

## Funcionalidades

### Dashboard de cartera (`/`)
- Resumen de cartera por antigüedad de deuda: no vencido, 0-30, 31-45, 46-60, 61-90, 91-180 y más de 180 días.
- Top 10 de clientes con mayor deuda y top 10 de deudas más vencidas.
- Filtros por vendedor y por periodo.
- **Cortes mensuales**: guarda una foto de las facturas por cobrar al cierre de un mes, para ver la evolución de la cartera y de la morosidad en el tiempo. No permite generar cortes de meses futuros.
- Descarga del estado de cuenta por vendedor (Excel o PDF) y del reporte general de facturas.

### Pedidos diarios (`/pedido-diario`)
- Importa desde SAP los pedidos en borrador del día con los datos de crédito del cliente: condición de pago, línea de crédito usada, deuda total, monto vencido, número de facturas vencidas y fecha de la más antigua.
- Sincroniza en dos pasadas: inserta los pedidos nuevos, actualiza los existentes y anula los que en SAP ya se cerraron.
- Tabla dinámica con columnas redimensionables, filtros y paginación.
- Permite agregar comentarios a cada pedido.

### Lotes y envíos por WhatsApp (`/lote-pedido`, `/historial-envios`)
- Agrupa en un **lote** los pedidos seleccionados y los marca como enviados.
- Genera una **tarjeta por pedido** como imagen JPG (con `html2canvas`) para compartirla por WhatsApp con quien aprueba.
- Historial de los lotes enviados.
- Estados de un pedido: `PEDIDO_REGISTRADO` → `LOTE_GENERADO` → `LOTE_ENVIADO` (además de `AUTORIZADO`, `RECHAZADO`, `FACTURADO` y `ANULADO`).

### Bitácora de pagos (`/facturas-canceladas`)
- Carga el Excel de facturas y letras **cobradas** que descarga cada banco.
- Exportación a CSV por banco.

### Facturas vigentes (`/facturas-vigentes`)
- Carga el Excel de facturas y letras **en cobranza** de cada banco.
- Cada carga reemplaza la foto anterior de ese banco, para que siempre refleje lo vigente.

### Lectura de los Excel de los bancos

Cada banco entrega un formato distinto, así que hay un **parser por banco y por tipo de reporte**: 8 en total, con una interfaz común `BancoParser`.

- **Detección del formato**: cada parser reconoce la "huella" de su banco. Si el usuario sube el archivo de BCP en la opción de BBVA, el sistema lo rechaza y le dice a qué banco parece pertenecer.
- **Archivos HTML disfrazados de `.xls`**: algunos bancos exportan una tabla HTML con extensión `.xls`. `WorkbookLoader` la detecta, la convierte con jsoup y el resto del sistema la trata como un Excel normal.
- **Homologación de estados**: códigos como `CAN`, `Cancelado` o `Cancelacion` se traducen a un estado común (`CANCELADO`, `PROTESTADO`, `DEVUELTO`, `RENOVADO`...). Se guarda también el estado original.
- **Sin duplicados**: una restricción `UNIQUE` en la base (banco, número de transacción, fecha e importe) impide registrar dos veces el mismo pago aunque se suba dos veces el mismo archivo. El error se responde como `409 Conflict`.

## Tecnologías

| Capa | Tecnologías |
|---|---|
| **Backend** | Java 21, Spring Boot 4, Spring Data JPA, Bean Validation, Spring Cloud OpenFeign, Eureka Client, MapStruct, Lombok |
| **Archivos y reportes** | Apache POI (Excel), OpenPDF (PDF), JFreeChart (gráficos en los reportes), Commons CSV, jsoup |
| **Base de datos** | MySQL |
| **Frontend** | Angular 20 (componentes standalone), Tailwind CSS 4, ECharts, ngx-charts, Angular CDK, ngx-toastr, Lucide, html2canvas |
| **Infraestructura** | Docker multi-etapa, Nginx para servir el frontend, Docker Compose |

## Estructura del proyecto

```
onepage/
├── docker-compose.yml
├── .env.example
├── backend-onepage/
│   └── src/main/java/com/battilana/onepage/
│       ├── client/          # Clientes Feign hacia sap-service
│       ├── controller/      # Endpoints REST (/api/v1/**)
│       ├── service/impl/    # Lógica de negocio
│       ├── entity/          # Tablas propias de OnePage (pedidos, pagos, bancos, usuarios)
│       ├── repository/
│       ├── dto/  mappers/   # DTOs y conversiones con MapStruct
│       ├── exception/       # Manejo global de errores
│       └── util/
│           ├── parser/      # Lectura de los Excel de cada banco
│           └── report/      # Generación de Excel y PDF
└── frontend-onepage/
    ├── nginx.conf
    └── src/app/
        ├── components/      # Pantallas: home, pedido-diario, lote-pedidos, facturas...
        ├── services/        # Llamadas HTTP al backend
        ├── models/
        └── directives/      # Columnas redimensionables
```

## Requisitos

- Java 21
- Node.js 20.19 o superior (requisito de Angular 20)
- MySQL 8
- Un servidor **Eureka** y el servicio **[sap-battilana](https://github.com/InzTockz/sap-battilana)** en ejecución. Sin ellos, las pantallas que leen de SAP (dashboard y pedidos) no tendrán datos. Las de pagos bancarios sí funcionan.
- (Opcional) Docker y Docker Compose

## Ejecución en desarrollo

### 1. Base de datos

Crea la base `onepage_db`. Las tablas se crean solas al arrancar el backend (`ddl-auto: update`). Después del primer arranque, registra los bancos que usan los parsers:

```sql
CREATE DATABASE onepage_db;

-- después del primer arranque del backend:
INSERT INTO tbl_banco (codigo, nombre) VALUES
  ('BBVA',   'BBVA'),
  ('BCP',    'Banco de Crédito del Perú'),
  ('IBK',    'Interbank'),
  ('SCOTIA', 'Scotiabank');
```

### 2. Backend

El perfil `dev` está activo por defecto y usa MySQL en `localhost:3306` y Eureka en `localhost:8761`. Ajusta el usuario y la contraseña en `src/main/resources/application-dev.yml` si los tuyos son distintos.

```bash
cd backend-onepage
./mvnw spring-boot:run        # En Windows: .\mvnw.cmd spring-boot:run
```

API en `http://localhost:8080/api/v1`.

### 3. Frontend

```bash
cd frontend-onepage
npm install
npm start
```

Aplicación en `http://localhost:4200`. En desarrollo apunta a `http://localhost:8080/api/v1` (`src/environments/environment.development.ts`).

## Despliegue con Docker

El `docker-compose.yml` levanta el backend y el frontend dentro de una red externa compartida con los demás servicios: MySQL, Eureka y sap-service.

```bash
cp .env.example .env          # completar los datos de conexión a MySQL
docker network create network-battilana   # solo si aún no existe
docker compose up -d --build
```

| Servicio | URL |
|---|---|
| Frontend (Nginx) | `http://localhost:4201` |
| Backend | `http://localhost:8085/api/v1` |

Antes de compilar el frontend para producción, ajusta `apiUrl` en `src/environments/environment.ts` a la dirección donde se publica el backend.

Variables del `.env`:

| Variable | Ejemplo |
|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://<host>:3306/onepage_db` |
| `SPRING_DATASOURCE_USERNAME` | usuario de MySQL |
| `SPRING_DATASOURCE_PASSWORD` | contraseña de MySQL |
| `SPRING_DATASOURCE_DRIVER_CLASS_NAME` | `com.mysql.cj.jdbc.Driver` |

## API

Todas las rutas empiezan con `/api/v1`.

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/borradores/pedido-diario` | Pedidos del día leídos directamente de SAP |
| `POST` | `/borradores/registro-pedidos` | Sincroniza los pedidos del día de SAP con la base local |
| `GET` | `/borradores/lista/pedidos-diarios` | Pedidos registrados |
| `GET` | `/borradores/lista/lote-generado` | Pedidos en un lote generado |
| `GET` | `/borradores/lista/lote-enviado` | Pedidos ya enviados |
| `PUT` | `/borradores/pedidos-diarios/generar-lote` | Agrupa los pedidos seleccionados en un lote |
| `PUT` | `/borradores/pedidos-diarios/enviar-lote` | Marca el lote como enviado |
| `PUT` | `/borradores/pedidos-diarios/comentario/{idBorrador}` | Agrega un comentario a un pedido |
| `GET` | `/clientes` | Clientes (desde SAP) |
| `GET` | `/clientes/vendedor/{idVendedor}` | Clientes de un vendedor |
| `GET` | `/clientes/deudor` | Clientes con deuda |
| `GET` | `/clientes/deudor/vendedor?idVendedor=` | Clientes con deuda de un vendedor |
| `GET` | `/vendedor` | Vendedores |
| `GET` | `/facturas-cliente/facturas-por-cobrar` | Facturas por cobrar actuales (desde SAP), también por `/cliente/{ruc}`, `/vendedor/{slpCode}` o ambos |
| `GET` | `/facturas-cliente/facturas-por-cobrar/top-diez` | Top 10 de deudas |
| `GET` | `/facturas-cliente/facturas-por-cobrar/vencidos/top-diez` | Top 10 de deudas más vencidas |
| `GET` | `/facturas-cliente/resumen-cartera` | Cartera actual por antigüedad |
| `POST` | `/factura/registro-facturas/mensual/{periodo}` | Genera el corte mensual de cartera |
| `GET` | `/factura/factura-cliente?anio=&periodo=` | Facturas de un corte |
| `GET` | `/factura/facturas-por-cobrar/anio/{anio}` | Facturas de los cortes de un año |
| `GET` | `/factura/resumen-cartera` | Cartera de los cortes (también `/periodo`, `/vendedor` y `/periodo-vendedor`) |
| `GET` | `/bancos/listar` | Pagos cobrados registrados |
| `POST` | `/bancos/cargar-excel` | Carga el Excel de pagos cobrados (`archivo`, `banco`) |
| `GET` | `/pagos-vigentes/listado` | Facturas vigentes en los bancos |
| `POST` | `/pagos-vigentes/cargar` | Carga el Excel de vigentes (`archivo`, `codigoBanco`) |
| `GET` | `/reportes/facturas-totales` | Reporte general de facturas (Excel) |
| `GET` | `/reportes/excel/estado-cuenta-por-vendedor?vendedor=` | Estado de cuenta de un vendedor (Excel) |
| `GET` | `/reportes/pdf/estado-cuenta-por-vendedor?vendedor=` | Estado de cuenta de un vendedor (PDF con gráficos) |
| `GET` | `/reportes/csv/reporte-fac-let-canceladas/{idBanco}` | Facturas y letras canceladas de un banco (CSV) |

## Decisiones técnicas

- **Microservicio consumidor, no acceso directo a SAP**: OnePage nunca se conecta a la base de SAP. Toda lectura pasa por `sap-service`, que es de solo lectura. Así, las reglas de acceso a SAP viven en un solo lugar.
- **Patrón Strategy para los bancos**: agregar un banco nuevo significa escribir un parser que implemente `BancoParser`, sin tocar el resto del flujo.
- **Integridad en la base, no solo en el código**: los duplicados se bloquean con restricciones `UNIQUE`, que funcionan aunque dos cargas ocurran al mismo tiempo.
- **Cortes mensuales**: SAP solo muestra la deuda de hoy. Guardar una foto al cierre de cada mes permite comparar periodos y medir la morosidad.
- **MapStruct** para convertir entre entidades y DTOs sin código repetitivo.
- **Perfiles `dev` y `prod`**: en producción, las credenciales se leen de variables de entorno.
- **Imágenes Docker multi-etapa**: la imagen final del backend solo tiene el JRE y el JAR, y la del frontend solo Nginx con los archivos compilados.

## Pendientes

- **Autenticación**: la pantalla de login es solo visual y la API no tiene seguridad. Ya existe la entidad de usuarios con roles (`ADMINISTRADOR`, `USUARIO`), pero falta implementar el inicio de sesión (por ejemplo, con Spring Security y JWT).
- Pruebas unitarias, sobre todo de los parsers de bancos con archivos de ejemplo.
- Programar el corte mensual automático: la tarea `@Scheduled` existe, pero está desactivada.
- Configurar el proxy `/api` en Nginx (está comentado) para no fijar la IP del backend en el frontend.
- Mover las credenciales del perfil `dev` a variables de entorno.

## Autor

**Fredy Hurtado** · [GitHub @InzTockz](https://github.com/InzTockz)
