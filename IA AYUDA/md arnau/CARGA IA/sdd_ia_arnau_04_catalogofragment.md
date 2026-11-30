# SDD PARA IA — ARNAU 04: CatalogoFragment y ProductoAdapter

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa el Fragment 1 (Catálogo) usando ViewBinding, `RecyclerView`, `CardView` y **Glide**.

## Contratos de Nil que DEBES usar (sin modificarlos)
1. Base de datos local:
   - `val dbHelper = FreshMarketDbHelper(requireContext())`
   - `dbHelper.insertarOSumarProducto(producto, cantidad)`
   - *(Opcional favoritos)*: `dbHelper.esFavorito(producto.id)`, `dbHelper.toggleFavorito(producto)`
2. Actualizar Badge del carrito en `MainActivity`:
   - `(activity as? CartBadgeUpdater)?.actualizarBadgeCarrito()`

## Archivos a Crear (Exclusivos de Arnau)
1. `res/layout/fragment_catalogo.xml`:
   - `SearchView` superior para filtrar por nombre.
   - `HorizontalScrollView` con `ChipGroup` para categorías (`Todos`, `Lácteos`, `Frutería`, `Panadería`, `Bebidas`).
   - `RecyclerView` (`rvProductos`).
   - `ProgressBar` centrado (`progressBar`).
   - `LinearLayout` de error (`layoutError`) con texto y botón `btnReintentar`.
2. `res/layout/item_producto.xml`:
   - `CardView` con `ConstraintLayout`: `ImageView` (Glide), nombre, categoría, precio formateado (`String.format("%.2f €", precio)`), stock, icono favorito (`ImageButton`), botones `-` y `+`, `TextView` cantidad (mínimo 1, máximo `stock`), botón `Añadir`.
3. `ui/adapters/ProductoAdapter.kt`:
   - Gestiona la lista de `Producto` y un `MutableMap<Int, Int>` para recordar la cantidad seleccionada por `producto.id`.
   - Callbacks en el constructor: `onAddToCart: (Producto, Int) -> Unit` y `onToggleFav: (Producto) -> Unit`.
4. `ui/fragments/CatalogoFragment.kt`:
   - Llama a `ApiClient.service.obtenerProductos(categoria, query).enqueue(...)`.
   - Muestra `ProgressBar` al cargar y gestiona `onFailure` mostrando `layoutError` (cero crashes si XAMPP está apagado).
   - Al pulsar `Añadir`: llama a `dbHelper.insertarOSumarProducto(producto, cantidad)`, muestra `Snackbar` y llama a `(activity as? CartBadgeUpdater)?.actualizarBadgeCarrito()`.

## Criterio de Aceptación
- [ ] No toca `MainActivity.kt` ni `FreshMarketDbHelper.kt`.
- [ ] Si XAMPP está apagado, muestra el error y permite reintentar sin cerrar la app.