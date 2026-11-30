# SDD 02 (Nil): Persistencia Local con SQLite

## 1. Objetivo
Diseñar e implementar la base de datos local `freshmarket_local.db` mediante `SQLiteOpenHelper` para garantizar un funcionamiento **Offline-First** del carrito de la compra (y opcionalmente favoritos).

## 2. Especificación de `FreshMarketDbHelper` (Paquete `database`)
- Nombre de BD: `freshmarket_local.db`
- Versión: `1`

### Tabla `carrito_local`
- `id_local`: `INTEGER PRIMARY KEY AUTOINCREMENT`
- `producto_id`: `INTEGER UNIQUE NOT NULL`
- `nombre`: `TEXT NOT NULL`
- `precio`: `REAL NOT NULL`
- `cantidad`: `INTEGER NOT NULL`
- `imagen_url`: `TEXT`

### Tabla `favoritos_local` (Opcional / Ampliación)
- `producto_id`: `INTEGER PRIMARY KEY`
- `nombre`: `TEXT NOT NULL`
- `precio`: `REAL NOT NULL`
- `categoria`: `TEXT`
- `imagen_url`: `TEXT`

## 3. Operaciones CRUD Requeridas
Implementar métodos seguros (cerrando `Cursor` correctamente) para:
1. `insertarOSumarProducto(producto, cantidad)`:
   - Si `producto_id` ya existe en `carrito_local`, ejecuta un `UPDATE` sumando la nueva cantidad.
   - Si no existe, ejecuta un `INSERT`.
   - *(Contrato clave para Arnau).*
2. `obtenerCarrito(): List<ItemCarrito>`: Ejecuta `SELECT * FROM carrito_local`.
3. `actualizarCantidad(productoId, nuevaCantidad)`: Ejecuta `UPDATE`. Si `nuevaCantidad <= 0`, elimina el registro.
4. `eliminarProducto(productoId)`: Ejecuta `DELETE FROM carrito_local WHERE producto_id = ?`.
5. `vaciarCarrito()`: Ejecuta `DELETE FROM carrito_local` (tras confirmar pedido).
6. `obtenerCantidadTotalArticulos(): Int`: Para actualizar el *badge* del carrito.

## 4. Criterios de Aceptación
- [ ] Al cerrar completamente la app y volver a abrirla, los productos del carrito siguen intactos.
- [ ] Añadir el mismo producto dos veces suma las cantidades en lugar de duplicar la fila.