# SDD PARA IA — NIL 02: Base de Datos Local SQLite (Contrato Compartido)

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa `FreshMarketDbHelper` heredando de `SQLiteOpenHelper` en `database/FreshMarketDbHelper.kt`.
**IMPORTANTE:** Arnau llamará a `insertarOSumarProducto`, `esFavorito` y `toggleFavorito` desde `CatalogoFragment`. Respeta las firmas exactas.

## Especificación de `database/FreshMarketDbHelper.kt`
- Nombre BD: `"freshmarket_local.db"`, Versión: `1`.
- **Tabla `carrito_local`:**
  - `id_local INTEGER PRIMARY KEY AUTOINCREMENT`
  - `producto_id INTEGER UNIQUE NOT NULL`
  - `nombre TEXT NOT NULL`
  - `precio REAL NOT NULL`
  - `cantidad INTEGER NOT NULL`
  - `imagen_url TEXT`
- **Tabla `favoritos_local`:**
  - `producto_id INTEGER PRIMARY KEY`
  - `nombre TEXT NOT NULL`
  - `precio REAL NOT NULL`
  - `categoria TEXT`
  - `imagen_url TEXT`

## Firmas de Métodos Obligatorias
```kotlin
fun insertarOSumarProducto(producto: Producto, cantidad: Int)
fun obtenerCarrito(): List<ItemCarrito>
fun actualizarCantidad(productoId: Int, nuevaCantidad: Int) // Si <= 0, elimina el ítem
fun eliminarProducto(productoId: Int)
fun vaciarCarrito()
fun obtenerCantidadTotalArticulos(): Int

// Opcional Favoritos:
fun esFavorito(productoId: Int): Boolean
fun toggleFavorito(producto: Producto): Boolean // Devuelve true si se añadió, false si se quitó
fun obtenerFavoritos(): List<Producto>
```

## Reglas de Implementación
- Usa `ContentValues` y sentencias parametrizadas (`?`).
- Cierra siempre los `Cursor` con `.use { ... }` para evitar fugas de memoria.
- En `insertarOSumarProducto`: comprueba primero si existe `producto_id`; si existe suma `cantidad` con `UPDATE`, si no hace `INSERT`.

## Criterio de Aceptación
- [ ] Todas las firmas coinciden 100% con lo que llama Arnau en `sdd_ia_arnau_04`.