# Patrón Mixin en BDConector

## Resumen

`BDConector` utiliza el patrón **Mixin** para separar la lógica de negocio en módulos independientes sin romper la interfaz pública.

## Estructura

```
bd/
├── bdConector.py          # Infraestructura (conexión, cursor, transacciones)
├── bdErrors.py            # Excepciones personalizadas
├── bdInstance.py           # Instancia global de BDConector
└── mixins/
    ├── __init__.py         # Re-exporta todos los mixins
    ├── users.py            # Gestión de usuarios
    ├── items.py            # Gestión de productos/inventario
    ├── sales.py            # Registro y consulta de ventas
    ├── metrics.py          # Métricas y reportes
    └── password_reset.py   # Recuperación de contraseña
```

## ¿Qué es un Mixin?

Un mixin es una clase que aporta métodos a otra clase mediante herencia múltiple. No se instancia por sí sola ni define `__init__`.

```python
class UsersMixin:
    """No tiene __init__, no tiene estado propio."""

    def add_user(self, username, password, email, role="user"):
        # Usa self.execute_query() que está definido en BDConector
        self.execute_query(
            "INSERT INTO users (...) VALUES (?, ?, ?, ?)",
            (username, password, email, role),
            fetch=False,
        )
```

## Composición en BDConector

`BDConector` hereda todos los mixins y provee la infraestructura que ellos necesitan:

```python
class BDConector(
    UsersMixin,        # → add_user(), get_user_by_email(), user_exists()
    ItemsMixin,        # → add_item(), get_item_stock(), disable_item(), ...
    SalesMixin,        # → record_product_sale(), record_bulk_sale(), ...
    MetricsMixin,      # → get_metrics_data()
    PasswordResetMixin # → save_reset_code(), verify_code(), ...
):
    def __init__(self, db_path):
        self.db_path = db_path

    def _connect(self):
        """Crea conexión SQLite con PRAGMAs de seguridad."""
        ...

    def _cursor(self):
        """Context manager con commit/rollback automático."""
        ...

    def execute_query(self, query, params=(), fetch=True):
        """Ejecuta SQL con parámetros seguros."""
        ...
```

## Flujo de una llamada

```
db.add_user("ana", "hash123", "ana@mail.com")
 │
 ▼
UsersMixin.add_user(self, ...)          ← Mixin define la lógica
 │
 │ llama self.execute_query(...)
 ▼
BDConector.execute_query(self, ...)     ← Clase base ejecuta SQL
 │
 │ llama self._cursor()
 ▼
BDConector._cursor(self)               ← Gestión de transacciones
 │
 │ llama self._connect()
 ▼
BDConector._connect(self)              ← Conexión SQLite
```

## Contrato implícito

Cada mixin asume que la clase base provee estos métodos:

| Método | Proveído por | Usado en |
|---|---|---|
| `execute_query(query, params, fetch)` | `BDConector` | Todos los mixins |
| `_cursor()` | `BDConector` | `SalesMixin`, `MetricsMixin` |

Si un mixin necesita una consulta simple, usa `execute_query()`. Si necesita varias operaciones en una sola transacción (ej: registrar venta + actualizar stock), usa `_cursor()` directamente.

## Resolución de métodos (MRO)

Python resuelve las llamadas siguiendo el **Method Resolution Order**:

```python
print(BDConector.__mro__)
# (BDConector, UsersMixin, ItemsMixin, SalesMixin, MetricsMixin, PasswordResetMixin, object)
```

Si dos mixins definieran un método con el mismo nombre, ganaría el que aparece primero en la lista de herencia. Por eso cada mixin tiene métodos con **nombres únicos** dentro de su dominio.

## Retrocompatibilidad

El patrón garantiza que toda la interfaz pública se mantiene intacta:

```python
from bd.bdInstance import db

# Antes y después de la refactorización, estas llamadas funcionan igual:
db.add_user(...)
db.add_item(...)
db.record_product_sale(...)
db.get_metrics_data(...)
db.verify_code(...)
```

Ningún archivo externo necesita cambios.

## Reglas para agregar un nuevo mixin

1. Crear el archivo en `bd/mixins/nuevo_mixin.py`
2. Definir la clase `NuevoMixin` **sin `__init__`**
3. Usar solo `self.execute_query()` o `self._cursor()` para acceder a la BD
4. Agregarlo a la herencia de `BDConector`:

```python
class BDConector(
    UsersMixin,
    ItemsMixin,
    SalesMixin,
    MetricsMixin,
    PasswordResetMixin,
    NuevoMixin,         # ← agregar aquí
):
```

5. Re-exportarlo en `bd/mixins/__init__.py`