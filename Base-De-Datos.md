# Modulo de Base de Datos (`bd/`)

## Indice

1. [Descripcion general](#descripcion-general)
2. [Estructura de archivos](#estructura-de-archivos)
3. [Inicializacion](#inicializacion)
4. [Clase BDConector](#clase-bdconector)
   - [Conexion y transacciones](#conexion-y-transacciones)
   - [Ejecucion de consultas](#ejecucion-de-consultas)
   - [Esquema y migraciones](#esquema-y-migraciones)
5. [Mixins](#mixins)
   - [UsersMixin](#usersmixin)
   - [ItemsMixin](#itemsmixin)
   - [SalesMixin](#salesmixin)
   - [MetricsMixin](#metricsmixin)
   - [PasswordResetMixin](#passwordresetmixin)
6. [Manejo de errores](#manejo-de-errores)
7. [Instancia global](#instancia-global)
8. [Ejemplos de uso](#ejemplos-de-uso)

---

## Descripcion general

El modulo `bd/` encapsula toda la interaccion con la base de datos SQLite del proyecto StockManager. Proporciona una clase central (`BDConector`) que gestiona conexiones, transacciones y migraciones, mientras que la logica de cada dominio (usuarios, productos, ventas, metricas, recuperacion de contrasena) se organiza en **mixins** independientes.

La arquitectura sigue este principio: `BDConector` provee la infraestructura (`_connect`, `_cursor`, `execute_query`) y cada mixin consume esa infraestructura para implementar operaciones de negocio especificas.

---

## Estructura de archivos

```
bd/
├── bdConector.py        Clase principal con conexion, transacciones y esquema
├── bdErrors.py          Excepciones personalizadas del modulo
├── bdInstance.py         Instancia global (singleton) de BDConector
└── mixins/
    ├── __init__.py      Re-exporta todos los mixins
    ├── users.py         Operaciones sobre la tabla `users`
    ├── items.py         Operaciones sobre la tabla `items`
    ├── sales.py         Operaciones sobre las tablas `sells` y `details`
    ├── metrics.py       Consultas de metricas y reportes
    └── password_reset.py Operaciones sobre la tabla `password_resets`
```

---

## Inicializacion

La instancia de base de datos se crea automaticamente al importar `bd.bdInstance`. El proceso es:

1. Se determina la ruta del archivo SQLite segun el entorno.
2. Se crea la instancia de `BDConector`.
3. Se ejecuta `init_db()` para crear las tablas si no existen.

### Determinacion de la ruta

| Entorno | Ruta resultante |
|---|---|
| Desarrollo | Variable `DB_PATH` del `.env`, o `./data/stock.db` por defecto |
| Produccion (Linux/macOS) | `~/.stock_manager/data/database.db` |
| Produccion (Windows) | `%APPDATA%/StockManager/data/database.db` |

El directorio se crea automaticamente si no existe.

### Codigo de inicio

```python
from bd.bdInstance import db

# `db` ya esta listo para usar. Las tablas fueron creadas en la importacion.
```

---

## Clase BDConector

Ubicacion: `bd/bdConector.py`

### Herencia

```
BDConector
  ├── UsersMixin
  ├── ItemsMixin
  ├── SalesMixin
  ├── MetricsMixin
  └── PasswordResetMixin
```

`BDConector` hereda de todos los mixins mediante herencia multiple. Los mixins no definen `__init__` ni estado propio; dependen de los metodos de infraestructura que `BDConector` provee.

### Constructor

```python
BDConector(db_path: str)
```

| Parametro | Tipo | Descripcion |
|---|---|---|
| `db_path` | `str` | Ruta absoluta o relativa al archivo SQLite |

### Conexion y transacciones

#### `_connect() -> sqlite3.Connection`

Crea una conexion a SQLite con la siguiente configuracion:

| PRAGMA | Valor | Proposito |
|---|---|---|
| `foreign_keys` | `ON` | Habilita validacion de claves foraneas |
| `journal_mode` | `WAL` | Permite lecturas concurrentes durante escrituras |
| `synchronous` | `NORMAL` | Balance entre rendimiento y durabilidad |
| `cache_size` | `-8000` | Cache de 8 MB en memoria |

Lanza `DatabaseError` si no puede abrir el archivo.

#### `_cursor() -> ContextManager[sqlite3.Cursor]`

Context manager que gestiona el ciclo de vida completo de una transaccion:

1. Abre conexion.
2. Crea cursor.
3. Ejecuta el bloque `yield`.
4. Si no hay error: `COMMIT`.
5. Si hay error: `ROLLBACK` y relanza como `DatabaseError`.
6. Siempre: cierra conexion.

```python
with self._cursor() as cur:
    cur.execute("SELECT * FROM users")
    rows = cur.fetchall()
# Al salir del bloque, se hizo commit automaticamente
```

Todas las operaciones dentro de un mismo bloque `_cursor()` son **atomicas**.

### Ejecucion de consultas

#### `execute_query(query, params=(), fetch=True)`

Metodo de proposito general para ejecutar consultas SQL con parametros seguros.

| Parametro | Tipo | Default | Descripcion |
|---|---|---|---|
| `query` | `str` | (requerido) | Consulta SQL con placeholders `?` |
| `params` | `tuple` | `()` | Valores para los placeholders |
| `fetch` | `bool` | `True` | `True` retorna filas, `False` retorna cantidad de filas afectadas |

**Retorno:**

- Si `fetch=True`: `list[tuple]` con los resultados.
- Si `fetch=False`: `int` con el numero de filas afectadas.

```python
# Lectura
rows = db.execute_query("SELECT * FROM items WHERE price > ?", (100.0,))

# Escritura
affected = db.execute_query(
    "UPDATE items SET price = ? WHERE id = ?",
    (200.0, 5),
    fetch=False
)
```

### Esquema y migraciones

#### `init_db()`

Crea las siguientes tablas si no existen:

| Tabla | Descripcion |
|---|---|
| `users` | Usuarios del sistema (id, username, password, email, role, status, created_at) |
| `items` | Productos del inventario (id, barrs_code, description, name, quantity, min_quantity, price, status) |
| `sells` | Registro de ventas (id, item_id, date, vendedor, payment_method) |
| `details` | Detalle de cada venta (id, sell_id, item_id, quantity, price, vendedor, payment_method) |
| `password_resets` | Codigos de recuperacion de contrasena (id, email, code, created_at) |

Despues de crear las tablas, ejecuta `_run_migrations()`.

#### `_run_migrations()`

Aplica migraciones idempotentes mediante `ALTER TABLE ADD COLUMN`. Si la columna ya existe, el error se ignora silenciosamente. Las migraciones registradas son:

| Tabla | Columna | Definicion |
|---|---|---|
| `sells` | `vendedor` | `TEXT NOT NULL DEFAULT 'unknown'` |
| `sells` | `payment_method` | `TEXT NOT NULL DEFAULT 'Efectivo'` |
| `details` | `vendedor` | `TEXT NOT NULL DEFAULT 'unknown'` |
| `details` | `payment_method` | `TEXT NOT NULL DEFAULT 'Efectivo'` |
| `users` | `status` | `INTEGER NOT NULL DEFAULT 1` |
| `users` | `created_at` | `TEXT DEFAULT NULL` |

#### `create_table(table_name, columns)`

Crea una tabla personalizada.

```python
db.create_table("logs", {
    "id": "INTEGER PRIMARY KEY AUTOINCREMENT",
    "message": "TEXT NOT NULL",
    "created_at": "TIMESTAMP DEFAULT CURRENT_TIMESTAMP"
})
```

---

## Mixins

Todos los mixins se encuentran en `bd/mixins/` y se re-exportan desde `bd/mixins/__init__.py`. Cada mixin accede a la base de datos mediante `self.execute_query()` o `self._cursor()`, que son proporcionados por `BDConector`.

### UsersMixin

Ubicacion: `bd/mixins/users.py`

Gestiona operaciones CRUD sobre la tabla `users`.

#### Metodos

**`user_exists(username, email) -> bool`**

Verifica si existe un usuario con el nombre o email indicado.

```python
if db.user_exists("admin", "admin@example.com"):
    print("Ya existe")
```

**`add_user(username, password, email, role="user")`**

Registra un nuevo usuario. La contrasena debe estar hasheada antes de llamar a este metodo.

```python
db.add_user("juan", hashed_password, "juan@mail.com", role="admin")
```

**`get_user_by_email(email) -> tuple | None`**

Retorna `(id, username, password_hash, role)` o `None`.

```python
user = db.get_user_by_email("juan@mail.com")
if user:
    user_id, username, pwd_hash, role = user
```

---

### ItemsMixin

Ubicacion: `bd/mixins/items.py`

Gestiona el inventario de productos.

#### Metodos

**`add_item(barrs_code, description, name, quantity, min_quantity, price)`**

Agrega un producto al inventario. Si `barrs_code` es una cadena vacia, se almacena como `NULL`.

```python
db.add_item("7891234567890", "Teclado mecanico RGB", "Teclado K70", 15, 3, 89.99)
```

**`get_item_by_barcode(barcode) -> tuple | None`**

Retorna `(id, barrs_code, name, description, quantity, price)` o `None`.

```python
item = db.get_item_by_barcode("7891234567890")
```

**`get_item_stock(item_id) -> int | None`**

Retorna la cantidad en stock o `None` si el producto no existe.

```python
stock = db.get_item_stock(42)
```

**`total_items() -> int`**

Cuenta los productos activos (`status = 1`).

```python
total = db.total_items()
```

**`get_item_details(item_id) -> dict | None`**

Retorna un diccionario con todos los campos del producto:

```python
details = db.get_item_details(42)
# {
#     "barrs_code": "789...",
#     "description": "...",
#     "name": "...",
#     "quantity": 15,
#     "min_quantity": 3,
#     "price": 89.99,
#     "status": 1
# }
```

**`get_item_status(item_id) -> int | None`**

Retorna `1` (habilitado), `0` (deshabilitado) o `None` (no existe).

**`disable_item(item_id)`**

Establece `status = 0` para el producto indicado.

**`enable_item(item_id)`**

Establece `status = 1` para el producto indicado.

---

### SalesMixin

Ubicacion: `bd/mixins/sales.py`

Registra y consulta ventas.

#### Metodos

**`get_dashboard_stats() -> dict`**

Obtiene estadisticas agregadas para el dashboard. Ejecuta todas las consultas en una sola transaccion.

Retorno:

```python
{
    "products": 128,          # Total de productos activos
    "low_stock": 7,           # Productos con stock bajo (>0 y <= min_quantity)
    "sales_today": 23,        # Ventas registradas hoy
    "low_stock_list": [       # Top 10 productos con stock bajo
        {"id": 5, "name": "...", "sku": "789...", "stock": 2},
        ...
    ]
}
```

**`record_product_sale(item_id, quantity, vendedor, payment_method="Efectivo")`**

Registra la venta de un producto individual. Opera de forma atomica:

1. Crea un registro en `sells`.
2. Verifica que el stock sea suficiente.
3. Crea el detalle en `details`.
4. Descuenta la cantidad del inventario.

Lanza `ValueError` si no hay stock suficiente.

```python
db.record_product_sale(item_id=42, quantity=2, vendedor="carlos", payment_method="Tarjeta")
```

**`record_bulk_sale(items, vendedor, payment_method="Efectivo") -> int`**

Registra una venta con multiples productos en una sola transaccion. Retorna el `sell_id` creado.

```python
sell_id = db.record_bulk_sale(
    items=[
        {"item_id": 1, "quantity": 3},
        {"item_id": 7, "quantity": 1},
    ],
    vendedor="ana",
    payment_method="Efectivo"
)
```

Lanza `ValueError` si la lista esta vacia o el stock es insuficiente. Lanza `DatabaseError` si un producto no existe.

---

### MetricsMixin

Ubicacion: `bd/mixins/metrics.py`

Consultas de metricas y reportes.

#### Metodos

**`get_metrics_data(start_date, end_date, prev_start_date, prev_end_date) -> dict`**

Obtiene todas las metricas del negocio en una sola conexion. Las fechas deben estar en formato `YYYY-MM-DD`.

```python
data = db.get_metrics_data("2026-03-01", "2026-03-12", "2026-02-01", "2026-02-28")
```

Retorno:

| Clave | Tipo | Descripcion |
|---|---|---|
| `kpis` | `tuple(3)` | (ingresos, num_ventas, unidades_vendidas) del periodo actual |
| `prev_kpis` | `tuple(3)` | Mismos KPIs del periodo anterior (para comparacion) |
| `sales_over_time` | `list[tuple]` | (fecha, ingresos, num_ventas) por dia |
| `top_products` | `list[tuple]` | (id, nombre, barcode, unidades, ingresos) top 10 |
| `weekday_sales` | `list[tuple]` | (dia_semana, num_ventas) agrupado por dia |
| `hourly_sales` | `list[tuple]` | (hora, num_ventas) agrupado por hora |
| `alerts` | `tuple(3)` | (sin_stock, stock_bajo, sin_ventas_30d) |
| `best_day_revenue` | `float` | Ingresos del mejor dia de la semana |
| `best_weekday_idx` | `int\|None` | Indice del mejor dia (0=lunes, 6=domingo) |

---

### PasswordResetMixin

Ubicacion: `bd/mixins/password_reset.py`

Operaciones de recuperacion de contrasena.

#### Metodos

**`save_reset_code(email, code)`**

Almacena un codigo de recuperacion con marca de tiempo.

```python
db.save_reset_code("juan@mail.com", "482917")
```

**`get_reset_code(email) -> tuple`**

Retorna `(code, created_at)` del codigo mas reciente, o `(None, None)` si no hay registros.

```python
code, timestamp = db.get_reset_code("juan@mail.com")
```

**`delete_reset_code(email)`**

Elimina todos los codigos de recuperacion asociados a un email.

```python
db.delete_reset_code("juan@mail.com")
```

**`update_user_password(email, new_password)`**

Actualiza la contrasena de un usuario. La contrasena debe estar hasheada.

```python
db.update_user_password("juan@mail.com", new_hashed_password)
```

**`verify_code(email, code) -> bool`**

Verifica que el codigo sea valido y tenga menos de 15 minutos de antiguedad.

```python
if db.verify_code("juan@mail.com", "482917"):
    # Codigo valido, proceder con el cambio
    pass
```

---

## Manejo de errores

Ubicacion: `bd/bdErrors.py`

```
Exception
  └── DatabaseError          Error general de base de datos
        └── StockError       Error especifico de inventario (reservado)
```

### DatabaseError

Lanzada automaticamente por `_cursor()` cuando ocurre un `sqlite3.Error`. Tambien la lanza `_connect()` si no puede abrir el archivo de base de datos.

```python
from bd.bdErrors import DatabaseError

try:
    db.add_item(...)
except DatabaseError as e:
    print(f"Error de base de datos: {e}")
```

### StockError

Subclase de `DatabaseError` reservada para errores especificos de inventario. Actualmente no se lanza en ningun metodo, pero esta disponible para uso futuro.

---

## Instancia global

Ubicacion: `bd/bdInstance.py`

Este modulo exporta una unica instancia `db` que se inicializa al momento de la importacion. Todos los modulos del proyecto deben usar esta instancia en lugar de crear conexiones propias.

```python
from bd.bdInstance import db
```

La instancia:

- Detecta automaticamente si la aplicacion se ejecuta en modo desarrollo o empaquetado (PyInstaller/AppImage).
- Crea el directorio de la base de datos si no existe.
- Ejecuta `init_db()` para garantizar que el esquema esta actualizado.

No se debe crear una segunda instancia de `BDConector` en ningun otro lugar del proyecto.

---

## Ejemplos de uso

### Registro completo de un usuario

```python
from bd.bdInstance import db
from bd.bdErrors import DatabaseError
from werkzeug.security import generate_password_hash

try:
    if db.user_exists("nuevo_user", "user@mail.com"):
        print("El usuario ya existe")
    else:
        hashed = generate_password_hash("contrasena123")
        db.add_user("nuevo_user", hashed, "user@mail.com", role="user")
        print("Usuario creado")
except DatabaseError as e:
    print(f"Error: {e}")
```

### Agregar producto y registrar una venta

```python
from bd.bdInstance import db

# Agregar producto
db.add_item("7890000000001", "Mouse inalambrico", "Mouse M300", 50, 5, 29.99)

# Buscar por codigo de barras
item = db.get_item_by_barcode("7890000000001")
if item:
    item_id = item[0]
    db.record_product_sale(item_id, quantity=2, vendedor="carlos")
```

### Venta con multiples productos

```python
from bd.bdInstance import db

try:
    sell_id = db.record_bulk_sale(
        items=[
            {"item_id": 1, "quantity": 3},
            {"item_id": 4, "quantity": 1},
            {"item_id": 7, "quantity": 2},
        ],
        vendedor="ana",
        payment_method="Tarjeta",
    )
    print(f"Venta registrada con ID: {sell_id}")
except ValueError as e:
    print(f"Error de stock: {e}")
```

### Flujo de recuperacion de contrasena

```python
from bd.bdInstance import db
import random
import string

email = "juan@mail.com"

# 1. Verificar que el usuario existe
user = db.get_user_by_email(email)
if not user:
    print("Email no registrado")
else:
    # 2. Generar y guardar codigo
    code = "".join(random.choices(string.digits, k=6))
    db.save_reset_code(email, code)
    # Aqui se enviaria el codigo por email

    # 3. Verificar codigo (cuando el usuario lo ingresa)
    if db.verify_code(email, code):
        from werkzeug.security import generate_password_hash
        db.update_user_password(email, generate_password_hash("nueva_contrasena"))
        db.delete_reset_code(email)
        print("Contrasena actualizada")
    else:
        print("Codigo invalido o expirado")
```

### Consultar metricas

```python
from bd.bdInstance import db

data = db.get_metrics_data(
    start_date="2026-03-01",
    end_date="2026-03-12",
    prev_start_date="2026-02-01",
    prev_end_date="2026-02-28",
)

ingresos, num_ventas, unidades = data["kpis"]
print(f"Ingresos: ${ingresos:.2f}")
print(f"Ventas: {num_ventas}")
print(f"Unidades vendidas: {unidades}")

sin_stock, stock_bajo, sin_movimiento = data["alerts"]
print(f"Alertas: {sin_stock} sin stock, {stock_bajo} stock bajo")
```