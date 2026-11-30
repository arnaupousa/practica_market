# SDD 04 (Arnau): Fragment 1 - Catálogo de Productos

## 1. Objetivo
Implementar `CatalogoFragment` y su `ProductoAdapter` (`RecyclerView`) para mostrar los productos obtenidos de MySQL, permitir filtrar/buscar y añadir artículos al carrito local de SQLite.

## 2. Diseño de UI/UX (Material Design)
- **Layout del Fragment (`fragment_catalogo.xml`):**
  - Barra superior con `SearchView` (búsqueda en tiempo real por nombre).
  - Contenedor horizontal de `ChipGroup` o `Spinner` para filtrar por categoría (`Todos`, `Lácteos`, `Frutería`, etc.).
  - `RecyclerView` con `LinearLayoutManager` (o `GridLayoutManager`).
  - `ProgressBar` centrado visible durante la petición HTTP.
  - Vista de estado vacío/error (con botón "Reintentar" si falla la red).
- **Diseño de cada tarjeta (`item_producto.xml`):**
  - `CardView` con `ConstraintLayout` y márgenes consistentes.
  - `ImageView` cargado de forma asíncrona con **Glide**, **Picasso** o **Coil** (con imagen *placeholder* y de error).
  - Textos: Nombre, categoría, precio formateado (`2,45 €`) e indicador de stock disponible.
  - Icono de favorito (corazón/estrella) en una esquina.
  - Controles interactivos por fila: botón `-`, `TextView` contador (valor inicial y mínimo `1`, máximo el `stock`), botón `+` y botón `Añadir`.

## 3. Lógica e Interacción
- Al cargar el fragmento, lanzar petición `GET /productos.php`.
- Al pulsar `+` / `-`, actualizar el contador local de esa fila (sin perder el estado al hacer scroll si es posible).
- Al pulsar `Añadir`:
  1. Invocar el método de Nil: `dbHelper.insertarOSumarProducto(producto, cantidad)`.
  2. Mostrar `Toast` o `Snackbar` confirmando la adición.
  3. Notificar a `MainActivity` para actualizar el *badge* del carrito.
  4. Resetear el contador de la tarjeta a `1`.

## 4. Criterios de Aceptación
- [ ] El scroll del `RecyclerView` es fluido y las imágenes cargan sin bloquear la UI.
- [ ] El buscador y el filtro por categoría funcionan correctamente.
- [ ] Si XAMPP está apagado, muestra mensaje de error sin hacer crash.