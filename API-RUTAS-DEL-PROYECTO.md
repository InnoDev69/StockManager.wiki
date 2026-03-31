# 🛣️ RUTAS DEL PROYECTO - StockManager

Documentación completa de todas las rutas web y API endpoints del sistema.

---

## 📑 Tabla de Contenidos

1. [Mapa de Rutas ↔ Templates HTML](#mapa-de-rutas--templates-html)
2. [Estructura de Templates](#estructura-de-templates)
3. [Rutas de Autenticación](#rutas-de-autenticación)
4. [Rutas Web (Vistas)](#rutas-web-vistas)
5. [API Endpoints - Ventas](#api-endpoints---ventas)
6. [API Endpoints - Productos](#api-endpoints---productos)
7. [API Endpoints - Usuarios](#api-endpoints---usuarios)
8. [API Endpoints - Métricas](#api-endpoints---métricas)
9. [API Endpoints - Salud](#api-endpoints---salud)
10. [Índice de Templates por Archivo HTML](#índice-de-templates-por-archivo-html)
11. [Referencia: Rutas ↔ Funciones en Código](#referencia-rutas--funciones-en-código)
12. [Endpoints (url_for) Utilizados en Templates](#endpoints-url_for-utilizados-en-templates)

---

## 🎨 MAPA DE RUTAS ↔ TEMPLATES HTML

Referencia rápida que mapea cada ruta web a su archivo HTML correspondiente.

| Ruta Web | Método | Template HTML | Descripción |
|----------|--------|---------------|-------------|
| `/login` | GET | `login.html` | Formulario de inicio de sesión |
| `/login` | POST | - | Procesa login (redirección) |
| `/register` | GET | `login.html` | Formulario de registro (modo registro=True) |
| `/register` | POST | - | Procesa registro (redirección) |
| `/logout` | GET | - | Cierra sesión (redirección) |
| `/reset-password` | GET | `reset_password.html` | Formulario de recuperación de contraseña |
| `/` | GET | `dashboard.html` | Dashboard principal |
| `/settings` | GET | `settings.html` | Configuración de perfil de usuario |
| `/settings/profile` | POST | - | Actualiza perfil (redirección) |
| `/settings/password` | POST | - | Cambia contraseña (redirección) |
| `/sales` | GET | `sales.html` | Historial de ventas |
| `/sales/new` | GET | `sale_form.html` | Formulario para nueva venta |
| `/sales/new` | POST | - | Procesa venta (redirección) |
| `/products/new` | GET | `product_form.html` | Formulario para nuevo producto |
| `/products/new` | POST | - | Crea producto (redirección) |
| `/product_management` | GET | `product_management.html` | Panel de gestión de productos |
| `/import` | GET | `import.html` | Formulario de importación CSV |
| `/import` | POST | - | Vista previa CSV (JSON response) |
| `/import/confirm` | POST | - | Confirma importación (redirección) |
| `/users` | GET | `users.html` | Panel de gestión de usuarios |
| `/metrics` | GET | `metrics.html` | Dashboard de análisis y métricas |

---

## 📂 ESTRUCTURA DE TEMPLATES

**Ubicación:** `/templates/`

### Archivos HTML del Proyecto

```
templates/
├── base.html                 # Template base con navegación y estilos globales
├── components.html          # Componentes reutilizables (modales, formularios, etc)
├── login.html              # Autenticación (login/register)
├── reset_password.html     # Recuperación de contraseña
├── dashboard.html          # Dashboard principal (/) 
├── settings.html           # Configuración de usuario (/settings)
├── sales.html              # Historial de ventas (/sales)
├── sale_form.html          # Formulario nueva venta (/sales/new)
├── product_form.html       # Formulario crear/editar producto (/products/new)
├── product_management.html # Panel gestión productos (/product_management)
├── import.html             # Importador CSV (/import)
├── users.html              # Panel gestión usuarios (/users)
├── metrics.html            # Dashboard de métricas (/metrics)
├── 404.html                # Página no encontrada
├── 500.html                # Error interno del servidor
└── under_development.html  # Página en desarrollo
```

### Jerarquía de Templates

```
base.html (template base)
├── login.html              (hereda de base.html)
├── reset_password.html     (hereda de base.html)
├── dashboard.html          (hereda de base.html)
├── settings.html           (hereda de base.html)
├── sales.html              (hereda de base.html)
├── sale_form.html          (hereda de base.html)
├── product_form.html       (hereda de base.html)
├── product_management.html (hereda de base.html)
├── import.html             (hereda de base.html)
├── users.html              (hereda de base.html)
└── metrics.html            (hereda de base.html)

components.html            (componentes compartidos/includes)
```

---

## 🔐 RUTAS DE AUTENTICACIÓN

#### `GET /login`
Muestra el formulario de inicio de sesión.
- **Requiere autenticación:** No
- **Template:** `login.html`
- **Ruta en código:** `routes/auth.py` → `auth_bp.route("/login", methods=["GET"])`
- **Descripción:** Página de acceso al sistema

#### `POST /login`
Procesa el inicio de sesión del usuario.
- **Requiere autenticación:** No
- **Parámetros (form-data):**
  - `user` (string): Nombre de usuario o correo
  - `password` (string): Contraseña
- **Retorna:** 
  - ✅ Si es válido: Redirecciona al dashboard (`/`)
  - ❌ Si falla: Redirecciona al login con error
- **Validaciones:**
  - Compara contraseña contra hash en BD
  - Valida que ambos campos estén completos

#### `GET /register`
Muestra el formulario de registro de nuevos usuarios.
- **Requiere autenticación:** No
- **Template:** `login.html` (con `register=True`)
- **Ruta en código:** `routes/auth.py` → `auth_bp.route("/register", methods=["GET"])`
- **Descripción:** Página para crear nueva cuenta

#### `POST /register`
Crea un nuevo usuario en el sistema.
- **Requiere autenticación:** No
- **Parámetros (form-data):**
  - `user` (string): Nombre de usuario único
  - `email` (string): Correo electrónico
  - `password` (string): Contraseña
  - `role` (string): Rol del usuario (default: `'user'`)
- **Retorna:**
  - ✅ Éxito: Redirecciona a login con flash success
  - ❌ Fallo: Redirecciona al formulario con error
- **Validaciones:**
  - Usuario/email no deben existir
  - Ambos campos requeridos

#### `GET /logout`
Cierra la sesión del usuario.
- **Requiere autenticación:** Sí
- **Retorna:** Redirecciona a `/login`
- **Acción:** Limpia todos los datos de sesión

#### `GET /reset-password`
Muestra el formulario de recuperación de contraseña.
- **Requiere autenticación:** No
- **Template:** `reset_password.html`
- **Ruta en código:** `routes/auth.py` → `auth_bp.route("/reset-password", methods=["GET"])`

#### `POST /users/reset-password` (API)
Solicita restablecimiento de contraseña.
- **Método:** POST
- **Requiere autenticación:** No
- **Body (JSON):**
  ```json
  {
    "email": "usuario@ejemplo.com"
  }
  ```
- **Retorna:** 
  - ✅ 200: `{"message": "Codigo enviado al correo"}`
  - ❌ 400: `{"error": "Faltan campos requeridos"}`
  - ❌ 404: `{"error": "Usuario no encontrado"}`
- **Acción:** Envía código de recuperación por email

#### `POST /users/validate-code` (API)
Verifica el código de recuperación.
- **Método:** POST
- **Requiere autenticación:** No
- **Body (JSON):**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "code": "123456"
  }
  ```
- **Retorna:**
  - ✅ 200: `{"message": "Código verificado, puedes restablecer tu contraseña"}`
  - ❌ 401: `{"error": "Código inválido o expirado"}`

#### `POST /users/reset-password/change-password` (API)
Cambia la contraseña después de verificar código.
- **Método:** POST
- **Requiere autenticación:** No
- **Body (JSON):**
  ```json
  {
    "email": "usuario@ejemplo.com",
    "code": "123456",
    "new_password": "nueva_contraseña"
  }
  ```
- **Retorna:**
  - ✅ 200: `{"message": "Contraseña restablecida exitosamente"}`
  - ❌ 401: `{"error": "Código no verificado o expirado"}`

---

## 🖥️ RUTAS WEB (VISTAS)

#### `GET /`
**Dashboard principal del sistema.**
- **Requiere autenticación:** Sí
- **Template:** `dashboard.html`
- **Ruta en código:** `routes/dashboard.py` → `dashboard_bp.route("/")`
- **Retorna:** Template `dashboard.html`
- **Contenido:**
  - Total de productos en inventario
  - Productos con stock bajo
  - Ventas del día
  - Gráficos y estadísticas

#### `GET /settings`
**Página de configuración de perfil del usuario.**
- **Requiere autenticación:** Sí
- **Template:** `settings.html`
- **Ruta en código:** `routes/settings.py` → `settings_bp.route("/settings", methods=["GET"])`
- **Retorna:** Template `settings.html` con datos del usuario
- **Datos disponibles:** username, email

#### `POST /settings/profile`
**Actualiza información de perfil.**
- **Requiere autenticación:** Sí
- **Parámetros (form-data):**
  - `email` (string): Nuevo correo electrónico
- **Retorna:** Redirecciona a `/settings`
- **Flash messages:** 
  - ✅ "Perfil actualizado correctamente"
  - ❌ "Email inválido"

#### `POST /settings/password`
**Cambia la contraseña del usuario.**
- **Requiere autenticación:** Sí
- **Parámetros (form-data):**
  - `current_password` (string): Contraseña actual
  - `new_password` (string): Nueva contraseña
  - `confirm_password` (string): Confirmación
- **Retorna:** Redirecciona a `/settings`
- **Validaciones:**
  - La contraseña actual debe ser correcta
  - Las contraseñas nuevas deben coincidir

#### `GET /sales`
**Historial de ventas.**
- **Requiere autenticación:** Sí
- **Template:** `sales.html`
- **Ruta en código:** `routes/sales.py` → `sales_bp.route("/sales", methods=["GET"])`
- **Retorna:** Template `sales.html`
- **Contenido:**
  - Tabla de todas las ventas registradas
  - Filtros por fecha, producto, etc.
  - Detalles de vendedor y método de pago

#### `GET /sales/new`
**Formulario para crear nueva venta.**
- **Requiere autenticación:** Sí
- **Template:** `sale_form.html`
- **Ruta en código:** `routes/sales.py` → `sales_bp.route("/sales/new", methods=["GET", "POST"])`
- **Retorna:** Template `sale_form.html`
- **Contenido:** Formulario vacío para nueva venta

#### `POST /sales/new`
**Procesa y registra una nueva venta.**
- **Requiere autenticación:** Sí
- **Template:** `sale_form.html` (si hay error) o redirección
- **Ruta en código:** `routes/sales.py` → `sales_bp.route("/sales/new", methods=["GET", "POST"])`
- **Parámetros (form-data):**
  - `barcode` (string): Código de barras del producto
  - `quantity` (integer): Cantidad a vender
- **Retorna:** Redirecciona a dashboard si éxito
- **Validaciones:**
  - Producto debe existir
  - Stock suficiente
  - Cantidad debe ser número válido
- **Flash messages:**
  - ✅ "Venta registrada: {name} x{qty}"
  - ❌ "Stock insuficiente"
  - ❌ "Producto no encontrado"

#### `GET /products/new`
**Formulario para crear nuevo producto (Admin only).**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Template:** `product_form.html`
- **Ruta en código:** `routes/products.py` → `products_bp.route("/products/new", methods=["GET", "POST"])`
- **Retorna:** Template `product_form.html` vacío
- **Redirige a dashboard si no es admin**

#### `POST /products/new`
**Crea y almacena un nuevo producto.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Template:** `product_form.html` (si hay error) o redirección
- **Ruta en código:** `routes/products.py` → `products_bp.route("/products/new", methods=["GET", "POST"])`
- **Parámetros (form-data):**
  - `barrs_code` (string): Código de barras
  - `name` (string): Nombre del producto
  - `description` (string): Descripción
  - `quantity` (integer): Stock inicial
  - `min_quantity` (integer): Stock mínimo de alerta
  - `price` (float): Precio de venta
- **Retorna:** Redirecciona a dashboard
- **Validaciones:** Mediante `ItemValidator`
- **Flash message:** "Producto agregado"

#### `GET /product_management`
**Panel de gestión de productos.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin (muestra error sino)
- **Template:** `product_management.html`
- **Ruta en código:** `routes/products.py` → `products_bp.route("/product_management")`
- **Retorna:** Template `product_management.html`
- **Contenido:**
  - Tabla de todos los productos
  - Opciones de editar/eliminar
  - Búsqueda y filtros

#### `GET /import`
**Formulario para importar productos desde CSV.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Template:** `import.html`
- **Ruta en código:** `routes/products.py` → `products_bp.route("/import", methods=["GET"])`
- **Retorna:** Template `import.html`
- **Contenido:**
  - Selector de archivo CSV
  - Opciones de delimitador
  - Vista previa de columnas

#### `POST /import` (Legacy)
**Procesa vista previa del CSV.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Ruta en código:** `routes/products.py` → `products_bp.route("/import", methods=["POST"])` (Legacy)
- **Nota:** Mantiene compatibilidad; normalmente usa `/import/confirm`
- **Parámetros (form-data):**
  - `file` (file): Archivo CSV
  - `delimiter` (string): Delimitador (default: ',')
  - `has_header` (boolean): Si tiene encabezado
- **Retorna:** JSON con vista previa de datos

#### `POST /import/confirm`
**Confirma e importa los productos del CSV.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Parámetros (form-data):**
  - `temp_key` (string): UUID del archivo temporal
  - `col_barcode` (integer): Índice columna código de barras
  - `col_name` (integer): Índice columna nombre
  - `col_description` (integer): Índice columna descripción
  - `col_quantity` (integer): Índice columna cantidad
  - `col_min_quantity` (integer): Índice columna stock mínimo
  - `col_price` (integer): Índice columna precio
- **Retorna:** Redirecciona a dashboard
- **Flash message:** "N productos importados exitosamente"

#### `GET /users`
**Panel de gestión de usuarios.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Template:** `users.html`
- **Ruta en código:** `routes/users.py` → `users_bp.route("/users")`
- **Retorna:** Template `users.html`
- **Contenido:**
  - Tabla de usuarios (username, email, role, estado)
  - Opciones crear/editar/eliminar
  - Búsqueda y paginación

#### `GET /metrics`
**Dashboard de análisis y métricas.**
- **Requiere autenticación:** Sí
- **Template:** `metrics.html`
- **Ruta en código:** `routes/metrics.py` → `metrics_bp.route("/metrics")`
- **Retorna:** Template `metrics.html`
- **Contenido:**
  - Gráficos de ventas
  - Indicadores KPI
  - Análisis por período
  - Comparativas año/mes

---

## 💰 API ENDPOINTS - VENTAS

**Prefijo:** `/api`

#### `POST /api/sales`
**Registra una nueva venta de un producto.**
- **Requiere autenticación:** Sí
- **Body (JSON):**
  ```json
  {
    "barcode": "123456789",
    "quantity": 2,
    "payment_method": "Efectivo"  // opcional
  }
  ```
- **Retorna (201):**
  ```json
  {
    "message": "Venta registrada: Producto X x2",
    "product": "Producto X",
    "quantity": 2,
    "total": 999.99
  }
  ```
- **Errores:**
  - 400: Campos faltantes o stock insuficiente
  - 401: No autenticado
  - 404: Producto no encontrado

#### `POST /api/sales/bulk`
**Registra venta con múltiples productos.**
- **Requiere autenticación:** Sí
- **Body (JSON):**
  ```json
  {
    "items": [
      { "item_id": 1, "quantity": 2 },
      { "item_id": 3, "quantity": 5 }
    ],
    "payment_method": "Tarjeta"  // opcional
  }
  ```
- **Retorna (201):**
  ```json
  {
    "ok": true,
    "sale_id": 42,
    "items": [
      {
        "item_id": 1,
        "name": "Producto A",
        "quantity": 2,
        "unit_price": 100.00,
        "subtotal": 200.00
      }
    ],
    "total": 700.00
  }
  ```
- **Errores:**
  - 400: Formato inválido o stock insuficiente
  - 401: No autenticado

#### `GET /api/sales`
**Lista ventas con paginación server-side.**
- **Requiere autenticación:** Sí
- **Query Parameters:**
  - `from` (string): Fecha inicio YYYY-MM-DD
  - `to` (string): Fecha fin YYYY-MM-DD
  - `product` (string): Filtro por nombre de producto
  - `page` (integer): Página (default: 1)
  - `limit` (integer): Registros por página, máx 100 (default: 10)
- **Retorna (200):**
  ```json
  {
    "data": [
      {
        "id": 1,
        "date": "2026-03-30 14:30:00",
        "products": [
          {
            "name": "Producto A",
            "quantity": 2,
            "price": 100.00
          }
        ],
        "total_quantity": 2,
        "total": 200.00,
        "vendedor": "juan",
        "payment_method": "Efectivo"
      }
    ],
    "total": 50,
    "page": 1,
    "pages": 5,
    "limit": 10
  }
  ```

#### `GET /api/sales/<sale_id>`
**Obtiene detalles de una venta específica.**
- **Requiere autenticación:** Sí
- **Parámetro URL:** `sale_id` (integer)
- **Retorna (200):**
  ```json
  {
    "id": 1,
    "date": "2026-03-30 14:30:00",
    "products": [
      {
        "name": "Producto A",
        "quantity": 2,
        "price": 100.00
      }
    ],
    "total": 200.00
  }
  ```
- **Errores:**
  - 401: No autenticado
  - 404: Venta no encontrada

---

## 📦 API ENDPOINTS - PRODUCTOS

**Prefijo:** `/api`

#### `GET /api/products_all`
**Obtiene todos los productos (incluyendo deshabilitados).**
- **Requiere autenticación:** Sí
- **Query Parameters:**
  - `search` (string): Búsqueda por nombre, código o descripción
  - `view_mode` (string): "all" | "in_stock" | "low_stock" | "out_of_stock"
  - `sort` (string): "name" | "stock" | "price" (default: "name")
  - `order` (string): "asc" | "desc" (default: "asc")
  - `page` (integer): Página (default: 1)
  - `limit` (integer): Registros por página, máx 250 (default: 50)
- **Retorna (200):**
  ```json
  {
    "data": [
      {
        "id": 1,
        "barcode": "123456",
        "name": "Producto A",
        "description": "Descripción",
        "stock": 50,
        "min_stock": 10,
        "price": 99.99,
        "status": 1
      }
    ],
    "total": 100,
    "page": 1,
    "pages": 2,
    "limit": 50
  }
  ```

#### `GET /api/products`
**Obtiene productos activos (status=1).**
- **Requiere autenticación:** Sí
- **Query Parameters:** (Iguales a `/api/products_all`)
  - Diferencia: Solo retorna productos con `status = 1`
  - `limit` default: 24
- **Retorna:** Estructura igual a `/api/products_all`

#### `GET /api/products/<product_id>`
**Obtiene un producto específico.**
- **Requiere autenticación:** Sí
- **Parámetro URL:** `product_id` (integer)
- **Retorna (200):**
  ```json
  {
    "id": 1,
    "barcode": "123456",
    "name": "Producto A",
    "description": "Descripción",
    "stock": 50,
    "min_stock": 10,
    "price": 99.99
  }
  ```
- **Errores:**
  - 401: No autenticado
  - 404: Producto no encontrado

#### `POST /api/products`
**Crea un nuevo producto.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Body (JSON):**
  ```json
  {
    "barcode": "123456",
    "name": "Nuevo Producto",
    "description": "Descripción opcional",
    "quantity": 100,
    "min_quantity": 10,
    "price": 99.99
  }
  ```
- **Retorna (201):** `{"message": "Producto creado exitosamente"}`
- **Errores:**
  - 400: Faltan campos requeridos
  - 401: No autenticado
  - 403: No es admin
  - 500: Error en BD

#### `PUT /api/products/<product_id>`
**Actualiza un producto existente.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Body (JSON):** (Todos los campos opcionales)
  ```json
  {
    "name": "Nombre actualizado",
    "description": "Nueva descripción",
    "quantity": 150,
    "min_quantity": 15,
    "price": 109.99,
    "status": 1
  }
  ```
- **Retorna (200):** `{"message": "Producto actualizado"}`
- **Errores:**
  - 400: No hay datos para actualizar
  - 401: No autenticado
  - 403: No es admin

#### `DELETE /api/products/<product_id>`
**Elimina un producto (deshabilita).**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Retorna (200):** `{"message": "Producto eliminado"}`
- **Errores:**
  - 401: No autenticado
  - 403: No es admin

#### `GET /api/items`
**Búsqueda rápida de productos (autocompletado).**
- **Requiere autenticación:** Sí
- **Query Parameters:**
  - `q` (string): Término de búsqueda
- **Retorna (200):** Array con máximo 10 resultados
  ```json
  [
    {
      "id": 1,
      "barcode": "123456",
      "name": "Producto A",
      "description": "...",
      "stock": 50,
      "price": 99.99
    }
  ]
  ```

#### `POST /api/products/<item_id>/attributes`
**Crea un tipo de atributo para un producto.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Body (JSON):**
  ```json
  {
    "name": "Color",
    "data_type": "text",  // text, date, number, select
    "required": false
  }
  ```
- **Retorna (201):**
  ```json
  {
    "ok": true,
    "data": {
      "name": "Color",
      "code": "color",
      "data_type": "text",
      "required": false
    }
  }
  ```

#### `GET /api/products/<item_id>/attributes`
**Obtiene atributos de un producto.**
- **Requiere autenticación:** Sí
- **Retorna (200):**
  ```json
  {
    "ok": true,
    "data": [
      {
        "attribute_id": 1,
        "name": "Color",
        "code": "color",
        "data_type": "text",
        "required": false,
        "value": "Rojo"
      }
    ]
  }
  ```

#### `PUT /api/products/<item_id>/attributes`
**Actualiza valores de atributos.**
- **Requiere autenticación:** Sí
- **Body (JSON):**
  ```json
  {
    "attributes": [
      { "attribute_id": 1, "value": "Azul" },
      { "attribute_id": 2, "value": "2026-12-31" }
    ]
  }
  ```
- **Retorna (200):** `{"ok": true, "message": "Atributos guardados"}`

#### `GET /api/product-attributes`
**Lista todos los tipos de atributos disponibles.**
- **Requiere autenticación:** Sí
- **Retorna (200):**
  ```json
  {
    "ok": true,
    "data": [
      {
        "id": 1,
        "name": "Color",
        "code": "color",
        "data_type": "text",
        "required": false
      }
    ]
  }
  ```

#### `DELETE /api/attributes/<attribute_id>`
**Elimina un tipo de atributo.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Retorna (200):** `{"ok": true, "message": "Atributo eliminado"}`

---

## 👥 API ENDPOINTS - USUARIOS

**Prefijo:** `/api`

#### `GET /api/users`
**Lista todos los usuarios (Admin only).**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Query Parameters:**
  - `search` (string): Busca por username o email
  - `page` (integer): Página (default: 1)
  - `limit` (integer): Registros por página, máx 100 (default: 10)
- **Retorna (200):**
  ```json
  {
    "data": [
      {
        "id": 1,
        "username": "juan",
        "email": "juan@ejemplo.com",
        "role": "admin",
        "status": 1,
        "created_at": "2026-01-15 10:30:00"
      }
    ],
    "total": 25,
    "page": 1,
    "pages": 3,
    "limit": 10
  }
  ```

#### `GET /api/users/<user_id>`
**Obtiene detalles de un usuario específico.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Parámetro URL:** `user_id` (integer)
- **Retorna (200):** Objeto usuario completo

#### `POST /api/users`
**Crea un nuevo usuario.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Body (JSON):**
  ```json
  {
    "username": "nuevo_user",
    "email": "nuevo@ejemplo.com",
    "password": "contraseña_segura",
    "role": "user"  // o "admin"
  }
  ```
- **Retorna (201):** `{"message": "Usuario creado exitosamente"}`
- **Errores:**
  - 400: Faltan campos requeridos o email inválido
  - 409: Email ya registrado

#### `PUT /api/users/<user_id>`
**Actualiza un usuario existente.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Body (JSON):** (Todos opcionales)
  ```json
  {
    "username": "nuevo_nombre",
    "email": "nuevo@email.com",
    "role": "admin",
    "status": 1,
    "password": "nueva_contraseña"  // opcional
  }
  ```
- **Retorna (200):** `{"message": "Usuario actualizado"}`

#### `DELETE /api/users/<user_id>`
**Deshabilita un usuario (baja lógica).**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Retorna (200):** `{"message": "Usuario dado de baja"}`
- **Errores:**
  - 400: No puedes desactivar tu propia cuenta
  - 403: No es admin

#### `GET /api/users/<user_id>/activity`
**Obtiene actividad/ventas de un usuario.**
- **Requiere autenticación:** Sí
- **Requiere rol:** admin
- **Query Parameters:**
  - `page` (integer): Página (default: 1)
  - `limit` (integer): Registros por página, máx 100 (default: 10)
- **Retorna (200):**
  ```json
  {
    "username": "juan",
    "data": [
      {
        "sale_id": 42,
        "date": "2026-03-30 14:30:00",
        "payment_method": "Efectivo",
        "items": 5,
        "total": 500.00
      }
    ],
    "total": 50,
    "page": 1,
    "pages": 5,
    "limit": 10
  }
  ```

---

## 📊 API ENDPOINTS - MÉTRICAS

**Prefijo:** `/api`

#### `GET /api/stats`
**Obtiene estadísticas del dashboard.**
- **Requiere autenticación:** Sí
- **Retorna (200):**
  ```json
  {
    "products": 250,
    "low_stock": 15,
    "sales_today": 42,
    "low_stock_list": [
      {
        "id": 5,
        "name": "Producto Critical",
        "sku": "SKU-005",
        "stock": 2
      }
    ]
  }
  ```

#### `GET /api/metrics`
**Obtiene métricas de negocio para análisis.**
- **Requiere autenticación:** Sí
- **Query Parameters:**
  - `period` (integer): Días (7, 30, 90, 365) - default: 7
  - `from` (string): Fecha inicio YYYY-MM-DD (opcional)
  - `to` (string): Fecha fin YYYY-MM-DD (opcional)
- **Retorna (200):**
  ```json
  {
    "kpis": {
      "revenue": 25000.00,
      "total_sales": 150,
      "units_sold": 500,
      "avg_ticket": 166.67
    },
    "changes": {
      "revenue": 12.5,      // % cambio respecto periodo anterior
      "total_sales": 8.3,
      "units_sold": 15.2,
      "avg_ticket": -3.5
    },
    "series": [
      { "date": "2026-03-24", "revenue": 2000, "sales": 15 },
      { "date": "2026-03-25", "revenue": 2500, "sales": 18 }
    ]
  }
  ```

---

## 🏥 API ENDPOINTS - SALUD

**Prefijo:** `/api`

#### `GET /api/health`
**Verifica el estado del servidor.**
- **Requiere autenticación:** No
- **Retorna (200):** `{"status": "Ok"}`
- **Uso:** Health check para monitoreo

---

## 🔑 CONVENCIONES GLOBALES

### Autenticación Requerida
Cuando una ruta requiere autenticación, se valida mediante:
- Sesión en el servidor (`session["user_id"]`)
- La ausencia retorna redirección a `/login` (web) o error 401 (API)

### Roles y Permisos
- **Admin:** Acceso total, puede crear/editar/eliminar productos y usuarios
- **User:** Solo lectura y creación de ventas

### Códigos HTTP Estándar
| Código | Significado |
|--------|-------------|
| 200 | Éxito (GET, PUT, DELETE) |
| 201 | Creado (POST exitoso) |
| 400 | Solicitud inválida (datos faltantes/malformados) |
| 401 | No autenticado |
| 403 | Autenticado pero sin permisos |
| 404 | Recurso no encontrado |
| 409 | Conflicto (ej: recursos duplicados) |
| 500 | Error interno del servidor |

### Paginación
Todas las rutas que retornan listas incluyen:
- `total`: Total de registros sin considerar paginación
- `page`: Página actual (1-based)
- `pages`: Total de páginas
- `limit`: Registros por página usados

### Validaciones
- **Emails:** Formato estándar (usuario@dominio.com)
- **Contraseñas:** Almacenadas como hash (Werkzeug)
- **Precios:** Números decimales con 2 posiciones
- **Cantidades:** Números enteros positivos
- **Códigos de barras:** Strings únicos

---

## 📝 NOTAS IMPORTANTES

1. **Stock Management:** Las ventas automáticamente decrementan el stock
2. **Flash Messages:** Mensajes temporales en web (éxito/error)
3. **Logging:** Todas las acciones críticas se registran en logs
4. **Seguridad:** Protección contra XSS, SQL injection y CSRF
5. **Base de Datos:** SQLite con transacciones para mantener integridad

---

## 🔍 ÍNDICE DE TEMPLATES POR ARCHIVO HTML

Referencia rápida: ¿Dónde se usa cada archivo HTML?

### `login.html`
Archivos de rutas que la usan:
- `routes/auth.py` → `/login` (GET/POST), `/register` (GET/POST)
- Maneja tanto login como registro con condicional `register` parameter

### `reset_password.html`
Archivos de rutas que la usan:
- `routes/auth.py` → `/reset-password` (GET)
- API companion: `/api/users/reset-password` (POST)

### `dashboard.html`
Archivos de rutas que la usan:
- `routes/dashboard.py` → `/` (GET - página principal)
- Requiere autenticación

### `settings.html`
Archivos de rutas que la usan:
- `routes/settings.py` → `/settings` (GET)
- Formularios POST: `/settings/profile`, `/settings/password`

### `sales.html`
Archivos de rutas que la usan:
- `routes/sales.py` → `/sales` (GET - historial)
- API companion: `/api/sales` (GET/POST)

### `sale_form.html`
Archivos de rutas que la usan:
- `routes/sales.py` → `/sales/new` (GET - formulario, POST - procesa)

### `product_form.html`
Archivos de rutas que la usan:
- `routes/products.py` → `/products/new` (GET - nuevo, POST - guarda)
- Usado para crear y editar productos

### `product_management.html`
Archivos de rutas que la usan:
- `routes/products.py` → `/product_management` (GET)
- API companion: `/api/products*` (GET/POST/PUT/DELETE)

### `import.html`
Archivos de rutas que la usan:
- `routes/products.py` → `/import` (GET)
- Form actions → `/import` (POST - preview), `/import/confirm` (POST - ejecuta)
- Blueprint: `products_bp.route("/import")`
- Nota: Se llama `products.import_preview` en el contexto de Flask

### `users.html`
Archivos de rutas que la usan:
- `routes/users.py` → `/users` (GET)
- API companion: `/api/users*` (GET/POST/PUT/DELETE)

### `metrics.html`
Archivos de rutas que la usan:
- `routes/metrics.py` → `/metrics` (GET)
- API companion: `/api/stats`, `/api/metrics` (GET)

### `base.html` (Template Base)
Usado por:
- TODOS los templates web heredan de este
- Contiene: navegación, estilos globales, estructura HTML base

### `components.html`
Partes reutilizables incluidas en:
- Modales, formularios, alertas
- Utilizado mediante `{% include %}` en otros templates

### `404.html`
- Página de error 404 (recurso no encontrado)
- No tiene ruta asociada, es manejado por Flask automáticamente

### `500.html`
- Página de error 500 (error interno del servidor)
- No tiene ruta asociada, es manejado por Flask automáticamente

### `under_development.html`
- Página en desarrollo
- Reservada para futuras funcionalidades

---

## 🔗 REFERENCIA: RUTAS ↔ FUNCIONES EN CÓDIGO

Mapeo de rutas a sus funciones definidoras en el código Python:

| Ruta | Archivo | Función | Blueprint |
|------|---------|---------|-----------|
| `/login` (GET/POST) | `routes/auth.py` | `login()` / `login_post()` | `auth_bp` |
| `/register` (GET/POST) | `routes/auth.py` | `register()` / `register_post()` | `auth_bp` |
| `/logout` | `routes/auth.py` | `logout()` | `auth_bp` |
| `/reset-password` | `routes/auth.py` | `reset_password()` | `auth_bp` |
| `/` | `routes/dashboard.py` | `index()` | `dashboard_bp` |
| `/settings` (GET/POST) | `routes/settings.py` | `settings()` | `settings_bp` |
| `/settings/profile` (POST) | `routes/settings.py` | `update_profile()` | `settings_bp` |
| `/settings/password` (POST) | `routes/settings.py` | `change_password()` | `settings_bp` |
| `/sales` | `routes/sales.py` | `sales()` | `sales_bp` |
| `/sales/new` (GET/POST) | `routes/sales.py` | `sale_new()` | `sales_bp` |
| `/products/new` (GET/POST) | `routes/products.py` | `product_new()` | `products_bp` |
| `/product_management` | `routes/products.py` | `product_management()` | `products_bp` |
| `/import` (GET) | `routes/products.py` | `import_preview()` | `products_bp` |
| `/import` (POST) | `routes/products.py` | `import_preview()` | `products_bp` |
| `/import/confirm` (POST) | `routes/products.py` | `confirm_import()` | `products_bp` |
| `/users` | `routes/users.py` | `users()` | `users_bp` |
| `/metrics` | `routes/metrics.py` | `metrics()` | `metrics_bp` |

---

## 🔗 ENDPOINTS (url_for) UTILIZADOS EN TEMPLATES

Referencia de todos los `url_for('endpoint')` usados en los archivos HTML del proyecto.

**¿Qué es un endpoint `url_for`?**
- En Flask, cada función de ruta tiene un nombre (endpoint) compuesto por: `blueprint_name.function_name`
- Se usan en templates con `{{ url_for('endpoint_name') }}` para generar URLs dinámicas
- Evita hardcodear rutas y mantiene consistencia si cambian

### Tabla de url_for

| `url_for()` Endpoint | Ruta Real | Archivo Python | Blueprint | Usado en Templates |
|----------------------|-----------|-----------------|-----------|-------------------|
| `dashboard.index` | `/` | `routes/dashboard.py` | `dashboard_bp` | `base.html`, `dashboard.html`, `404.html`, `under_development.html` |
| `auth.login` | `/login` | `routes/auth.py` | `auth_bp` | `base.html` |
| `auth.logout` | `/logout` | `routes/auth.py` | `auth_bp` | `base.html`, `settings.html` |
| `products.product_new` | `/products/new` | `routes/products.py` | `products_bp` | `base.html`, `settings.html`, `product_management.html` |
| `products.import_preview` | `/import` | `routes/products.py` | `products_bp` | `base.html`, `settings.html`, `import.html` |
| `products.confirm_import` | `/import/confirm` | `routes/products.py` | `products_bp` | `import.html` |
| `sales.sales` | `/sales` | `routes/sales.py` | `sales_bp` | `base.html`, `sales.html` |
| `metrics.metrics` | `/metrics` | `routes/metrics.py` | `metrics_bp` | `base.html` |
| `settings.update_profile` | `/settings/profile` | `routes/settings.py` | `settings_bp` | `settings.html` |
| `settings.change_password` | `/settings/password` | `routes/settings.py` | `settings_bp` | `settings.html` |
| `static` | `/static/...` | N/A (Flask builtin) | N/A | `base.html` (CSS y JS) |

### Desglose por Template HTML

#### `base.html` (Template Base)
Endpoints usados:
- `url_for('dashboard.index')` - Link al dashboard (3x usado)
- `url_for('products.product_new')` - Link agregar producto (2x usado)
- `url_for('sales.sales')` - Link historial ventas (2x usado)
- `url_for('metrics.metrics')` - Link a métricas
- `url_for('auth.logout')` - Link cerrar sesión (2x usado)
- `url_for('auth.login')` - Link iniciar sesión
- `url_for('products.import_preview')` - Link importar CSV
- `url_for('static', filename='css/style.css')` - CSS principal
- `url_for('static', filename='js/notifications.js')` - Sistema de notificaciones
- `url_for('static', filename='js/app.js')` - Script principal

#### `login.html`
Endpoints usados:
- Heredados de `base.html`:
  - `url_for('dashboard.index')`
  - `url_for('auth.logout')`
  - `url_for('auth.login')`

#### `settings.html`
Endpoints usados:
- `url_for('settings.update_profile')` - Guardar cambios de perfil
- `url_for('settings.change_password')` - Guardar cambio de contraseña
- `url_for('products.import_preview')` - Botón rápido importar
- `url_for('products.product_new')` - Botón rápido nuevo producto
- `url_for('dashboard.index')` - Botón volver
- `url_for('auth.logout')` - Botón cerrar sesión
- Heredados de `base.html`

#### `import.html`
Endpoints usados:
- `url_for('products.import_preview')` - Procesar vista previa (POST)
- `url_for('products.confirm_import')` - Confirmar importación (POST)
- Heredados de `base.html`

Ejemplo de uso:
```html
<form action="{{ url_for('products.import_preview') }}" method="POST">
  <!-- form content -->
</form>

<form action="{{ url_for('products.confirm_import') }}" method="POST">
  <!-- form content -->
</form>
```

#### `sales.html`
Endpoints usados:
- `url_for('sales.sales')` - Actualizar tabla (2x usado para redirect con parámetros)
- Heredados de `base.html`

Ejemplo de uso:
```javascript
window.location.href = '{{ url_for("sales.sales") }}?' + params.toString();
```

#### `product_management.html`
Endpoints usados:
- `url_for('products.product_new')` - Agregar producto (2x usado)
- Heredados de `base.html`

#### `404.html` (Error Page)
Endpoints usados:
- `url_for('dashboard.index')` - Botón volver al dashboard

#### `under_development.html` (En Desarrollo)
Endpoints usados:
- `url_for('dashboard.index')` - Botón volver al dashboard

#### `dashboard.html`
Endpoints usados:
- Heredados de `base.html`

#### `sale_form.html`
Endpoints usados:
- Heredados de `base.html`

#### `product_form.html`
Endpoints usados:
- Heredados de `base.html`

#### `users.html`
Endpoints usados:
- Heredados de `base.html`

#### `metrics.html`
Endpoints usados:
- Heredados de `base.html`

#### `reset_password.html`
Endpoints usados:
- Heredados de `base.html`

---

### Patrones de Uso Comunes

#### 1. Links de Navegación
```html
<!-- Link simple -->
<a href="{{ url_for('dashboard.index') }}">Dashboard</a>

<!-- Link con clase activa según ruta -->
<a href="{{ url_for('sales.sales') }}" class="sb__item" data-match="/sales">
  Ventas
</a>
```

#### 2. Acciones de Formulario
```html
<!-- Form que actualiza perfil -->
<form method="POST" action="{{ url_for('settings.update_profile') }}">
  <input type="email" name="email">
  <button type="submit">Guardar</button>
</form>

<!-- Form multipaso (preview + confirm) -->
<form action="{{ url_for('products.import_preview') }}" method="POST">
  <input type="file" name="file" accept=".csv">
</form>

<form action="{{ url_for('products.confirm_import') }}" method="POST">
  <input type="hidden" name="temp_key" value="...">
</form>
```

#### 3. Redirecciones desde JavaScript
```javascript
// Redirect simple
window.location.href = '{{ url_for("dashboard.index") }}';

// Redirect con parámetros
const params = new URLSearchParams({ page: 2, search: 'producto' });
window.location.href = '{{ url_for("sales.sales") }}?' + params.toString();
```

#### 4. Recursos Estáticos
```html
<!-- CSS -->
<link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">

<!-- JavaScript -->
<script src="{{ url_for('static', filename='js/app.js') }}"></script>

<!-- Imágenes -->
<img src="{{ url_for('static', filename='images/logo.png') }}">
```

---

### Endpoints Agrupados por Blueprint

#### Blueprint: `auth_bp` (Autenticación)
- `auth.login` → `/login`
- `auth.logout` → `/logout`

#### Blueprint: `dashboard_bp` (Dashboard)
- `dashboard.index` → `/`

#### Blueprint: `products_bp` (Productos)
- `products.product_new` → `/products/new`
- `products.import_preview` → `/import`
- `products.confirm_import` → `/import/confirm`
- `products.product_management` → `/product_management` (no usado en url_for, es ruta directa)

#### Blueprint: `sales_bp` (Ventas)
- `sales.sales` → `/sales`

#### Blueprint: `settings_bp` (Configuración)
- `settings.update_profile` → `/settings/profile`
- `settings.change_password` → `/settings/password`

#### Blueprint: `metrics_bp` (Métricas)
- `metrics.metrics` → `/metrics`

#### Flask Built-in
- `static` → `/static/...`

---

## ⚠️ NOTAS IMPORTANTES

1. **Cambios en Rutas:** Si cambias una ruta en `routes/`, actualiza también:
   - El decorador `@bp.route(...)`
   - El nombre de la función (que es el endpoint)
   - TODOS los `url_for()` en templates que usen ese endpoint

2. **Naming Convention:** Los endpoints siempre siguen: `blueprint.function_name`
   - No uses hyphens, usa underscores: `import_preview` ✅, `import-preview` ❌

3. **Typos en url_for:** Si cometes un typo en `url_for()`, obtendrás error:
   ```
   jinja2.exceptions.UndefinedError: 'products.import' is undefined
   ```
   Verifica el nombre exacto en esta tabla

4. **Parámetros Dinámicos:** Algunos endpoints aceptan parámetros:
   ```
   url_for('sales.sales', page=2, product_id=5)
   ```
   Se convierten en query parameters: `?page=2&product_id=5`

**Última actualización:** 30 de marzo de 2026
