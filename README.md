# PymeFlow ERP — Sistema de Gestión Comercial e Inventario

[![PHP Version](https://img.shields.io/badge/PHP-8.2%20%7C%208.3-777bb4?logo=php&logoColor=white)](https://www.php.net/)
[![Laravel Framework](https://img.shields.io/badge/Laravel-11.x-ff2d20?logo=laravel&logoColor=white)](https://laravel.com/)
[![Database](https://img.shields.io/badge/Database-MySQL%208.0%20%7C%20SQLite-00758f?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-3.4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**PymeFlow ERP** es una aplicación web desarrollada con Laravel 11 y Tailwind CSS para la gestión comercial, operativa y de inventario de pequeñas y medianas empresas en **Perú**. Incluye catálogo de productos con afectación tributaria (**Gravado 18%, Exonerado 0%, Inafecto 0%**), Kardex de movimientos de stock, órdenes de compra con recepción física en almacén, directorio de clientes y proveedores (**RUC / DNI / CE / Pasaporte**), punto de venta (POS) en **Soles (`S/` / `PEN`)**, anulación de ventas con reversión de inventario, reportes exportables a CSV y una API RESTful v1 autenticada con Laravel Sanctum.

> **Alcance del sistema:** PymeFlow ERP implementa la lógica comercial y el desglose tributario interno (**IGV 18%**, operaciones gravadas, exoneradas e inafectas) generando **comprobantes internos de venta y órdenes de compra**. No incluye integración directa con OSE/SUNAT, firma digital XML UBL 2.1 ni emisión oficial de Comprobantes de Pago Electrónicos (CPE).

---

## Arquitectura

La aplicación sigue una arquitectura por capas sobre Laravel 11, separando validación de entrada (`Form Requests`), orquestación HTTP (`Controllers`), reglas de negocio (`Services`) y persistencia (`Models`):

```mermaid
graph TD
    User([Operador / Navegador]) -->|HTTP / Blade| WebRoutes[Rutas Web]
    ApiClient([Cliente API]) -->|Bearer Token / JSON| ApiRoutes[Rutas API v1]

    subgraph Seguridad y Autorización
        WebRoutes --> WebAuth[Middleware Authenticate]
        ApiRoutes --> SanctumAuth[Middleware Sanctum]
        WebAuth --> RoleMiddleware{Control de Roles}
        SanctumAuth --> RoleMiddleware
        RoleMiddleware -->|admin / seller| Controllers[Controladores Web & API]
    end

    subgraph Validación
        Controllers --> FormRequests[Form Requests]
    end

    subgraph Servicios de Dominio
        FormRequests --> TaxService[TaxService: Cálculo IGV 18%]
        FormRequests --> SaleService[SaleService: Ventas, Idempotencia y Anulación]
        FormRequests --> PurchaseService[PurchaseService: Compras y Recepción]
        FormRequests --> InventoryService[InventoryService: Kardex y Bloqueos]
        FormRequests --> ReportService[ReportService: Analítica y CSV]
    end

    subgraph Persistencia
        SaleService --> TaxService
        SaleService --> InventoryService
        PurchaseService --> TaxService
        PurchaseService --> InventoryService
        InventoryService --> Database[(MySQL 8.0 / SQLite)]
    end
```

### Principios de Diseño

1. **Cálculo tributario centralizado (`TaxService`)**
   - Moneda (`PEN` / `S/`) y tasa general de **IGV (18%)** configurables en `config/erp.php`.
   - Soporte para afectaciones **`gravado`** (18%), **`exonerado`** (0%) e **`inafecto`** (0%).
   - Cálculo compatible con **precios con IGV incluido** (`prices_include_tax = true`: `Base = round(Total / 1.18, 2)`, `IGV = Total - Base`) y **precios más IGV** (`prices_include_tax = false`: `IGV = round(Base * 0.18, 2)`, `Total = Base + IGV`), manteniendo `tax_base + tax_amount == line_total` con redondeo `PHP_ROUND_HALF_UP`.
   - Los precios unitarios se obtienen siempre desde la base de datos en el servidor y cada línea de venta o compra conserva una instantánea (`tax_type`, `tax_rate`, `unit_value`, `tax_base`, `tax_amount`, `line_total`).
2. **Transacciones atómicas, concurrencia e idempotencia (`SaleService`, `InventoryService`)**
   - Todas las operaciones de venta, anulación, compra y ajuste manual se ejecutan dentro de `DB::transaction()`.
   - Las filas de `products` se bloquean con `lockForUpdate()` ordenando los IDs de forma ascendente para prevenir condiciones de carrera y *deadlocks* en operaciones concurrentes.
   - Soporte de `idempotency_key` para evitar ventas duplicadas ante reenvíos de formulario o reintentos de red en la API.
3. **Anulación de ventas con trazabilidad (`cancelSale`)**
   - Un administrador puede anular una venta completada registrando motivo, usuario y fecha (`cancelled_at`, `cancelled_by`, `cancellation_reason`).
   - El stock se restituye mediante un movimiento en el Kardex (`reference_type = 'SaleCancellation'`) y el bloqueo sobre la venta evita reversiones duplicadas.
4. **Separación entre orden de compra y recepción (`PurchaseService`)**
   - Una orden creada en estado `ordered` registra el compromiso con el proveedor sin alterar el inventario.
   - El stock aumenta únicamente al confirmar la recepción física (`receivePurchase` -> estado `received`), generando el ingreso en el Kardex (`reference_type = 'Purchase'`) y actualizando el costo unitario del producto.
5. **Seeders idempotentes**
   - `DatabaseSeeder` utiliza `updateOrCreate` y claves determinísticas para poder ejecutarse repetidamente sin duplicar registros ni alterar el stock acumulado.

---

## Módulos Principales

- **Dashboard operativo:** KPIs de ventas diarias y mensuales, catálogo activo, alertas de stock crítico, gráfico de ventas de los últimos 7 días y ranking de productos.
- **Punto de Venta (POS) y ventas:** Búsqueda rápida por nombre o SKU (`F2`), filtrado por categoría, soporte para múltiples medios de pago (`efectivo`, `yape`, `plin`, `tarjeta`, `transferencia`), selección de modalidad de IGV, emisión de comprobante interno imprimible y anulación con trazabilidad.
- **Compras y recepción:** Creación de órdenes de compra asociadas a proveedores, control de estados (`ordered`, `received`, `cancelled`) y confirmación de ingreso al almacén.
- **Inventario y Kardex:** Registro histórico de entradas, salidas y ajustes con stock previo, variación, saldo resultante y referencia de origen.
- **Clientes y proveedores:** Gestión de contactos con tipo y número de documento (`DNI`, `RUC`, `CE`, `PASAPORTE`).
- **Reportes:** Resumen por rango de fechas, desglose de base imponible e IGV y exportación a CSV de ventas e inventario.

---

## Ejemplo de Cálculo Tributario (`TaxService`)

Para una venta mixta con **precios que incluyen IGV (`prices_include_tax = true`)**:

- **Ítem 1 (Gravado 18%):** 2 unidades a `S/ 118.00` c/u
  - Total línea (`line_total`): `2 × S/ 118.00 = S/ 236.00`
  - Base imponible (`tax_base`): `round(236.00 / 1.18, 2) = S/ 200.00`
  - IGV 18% (`tax_amount`): `236.00 - 200.00 = S/ 36.00`
- **Ítem 2 (Exonerado 0%):** 2 unidades a `S/ 50.00` c/u
  - Total línea (`line_total`): `2 × S/ 50.00 = S/ 100.00`
  - Base exonerada (`tax_base`): `S/ 100.00`
  - IGV (`tax_amount`): `S/ 0.00`
- **Totales en cabecera (`Sale`):**
  - `taxable_amount` (Op. Gravada): `S/ 200.00`
  - `exempt_amount` (Op. Exonerada): `S/ 100.00`
  - `subtotal` (Valor de Venta): `S/ 300.00`
  - `tax` (IGV 18%): `S/ 36.00`
  - `total` (Importe Total): `S/ 336.00`

---

## Instalación y Puesta en Marcha

### Requisitos Previos

- PHP 8.2 o superior
- Composer 2.x
- Node.js 18+ y npm
- MySQL 8.0 o SQLite

### Ejecución Local

```bash
# 1. Instalar dependencias de backend y frontend
composer install
npm install

# 2. Configurar variables de entorno
cp .env.example .env
php artisan key:generate

# 3. Ejecutar migraciones y datos de ejemplo
php artisan migrate:fresh --seed

# 4. Compilar assets (Vite + Tailwind CSS)
npm run build

# 5. Iniciar servidor de desarrollo
php artisan serve
```

### Ejecución con Docker

El proyecto incluye `Dockerfile`, `docker-compose.yml` y configuración de Nginx (`docker/nginx/default.conf`) con servicios para PHP-FPM, Nginx, MySQL 8.0 y phpMyAdmin:

```bash
cp .env.example .env
docker-compose up -d --build
docker-compose exec app composer install
docker-compose exec app php artisan key:generate
docker-compose exec app php artisan migrate --seed
```

- Aplicación web: `http://localhost:8000`
- phpMyAdmin: `http://localhost:8080`

---

## Cuentas de Demostración

El seeder inicial carga dos cuentas con permisos diferenciados:

| Rol | Correo Electrónico | Contraseña | Alcance |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin@pymeflow.com` | `password` | Acceso completo: productos, categorías, proveedores, compras, recepción de mercadería, Kardex, anulación de ventas y reportes |
| **Vendedor** | `vendedor@pymeflow.com` | `password` | Operación comercial: dashboard, POS, historial de ventas, clientes y consulta de catálogo e inventario |

---

## API REST (`/api/v1`)

Todas las rutas protegidas utilizan autenticación Bearer mediante Laravel Sanctum (`Authorization: Bearer <TOKEN>`).

| Método | Endpoint | Rol | Descripción |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/login` | Público | Emite token Sanctum |
| `GET` | `/api/v1/auth/user` | Autenticado | Retorna usuario autenticado |
| `POST` | `/api/v1/auth/logout` | Autenticado | Revoca el token actual |
| `GET` | `/api/v1/dashboard/metrics` | Autenticado | Métricas operativas y resumen semanal |
| `GET` | `/api/v1/products` | Autenticado | Lista paginada de productos con filtros |
| `GET` | `/api/v1/products/{id}` | Autenticado | Detalle de producto |
| `POST` | `/api/v1/products` | Admin | Crea producto y registra stock inicial |
| `PUT` | `/api/v1/products/{id}` | Admin | Actualiza producto |
| `GET` | `/api/v1/customers` | Autenticado | Lista de clientes |
| `GET` | `/api/v1/customers/{id}` | Autenticado | Detalle de cliente |
| `POST` | `/api/v1/customers` | Admin | Registra cliente |
| `PUT` | `/api/v1/customers/{id}` | Admin | Actualiza cliente |
| `GET` | `/api/v1/sales` | Autenticado | Historial de ventas |
| `GET` | `/api/v1/sales/{id}` | Autenticado | Detalle de venta y comprobante |
| `POST` | `/api/v1/sales` | Autenticado | Registra venta con cálculo de IGV e idempotencia |
| `POST` | `/api/v1/sales/{id}/cancel` | Admin | Anula venta y restituye stock |
| `GET` | `/api/v1/inventory/movements` | Autenticado | Historial de movimientos de inventario |
| `GET` | `/api/v1/purchases` | Admin | Lista de órdenes de compra |
| `GET` | `/api/v1/purchases/{id}` | Admin | Detalle de orden de compra |
| `POST` | `/api/v1/purchases` | Admin | Crea orden de compra (`ordered`) |
| `POST` | `/api/v1/purchases/{id}/receive` | Admin | Confirma recepción de compra e ingresa stock |

---

## Pruebas Automatizadas

Ejecutar la suite completa con PHPUnit:

```bash
php artisan test
```

Suites incluidas en `tests/Feature/`:
- **`AuthTest`:** redirecciones, inicio de sesión válido/inválido y usuarios inactivos.
- **`AuthorizationTest`:** control de acceso por rol (`admin` vs `seller`).
- **`ProductValidationTest`:** unicidad de SKU, consistencia de precios y auditoría de stock inicial.
- **`SaleTransactionTest`:** flujo transaccional de ventas, validación de stock, rollback y cálculo en servidor.
- **`PeruTaxAndSaleIntegrityTest`:** cálculos de IGV (`gravado`, `exonerado`, `inafecto`), redondeo multi-ítem, idempotencia y anulación de ventas sin doble reversión.
- **`PurchaseAndSeederTest`:** ciclo `ordered` -> `received`, bloqueo de doble recepción, permisos y repetibilidad de `DatabaseSeeder`.
- **`ApiV1Test`:** autenticación Sanctum, permisos en API, creación de productos/ventas y métricas.

---

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
