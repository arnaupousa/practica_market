# SDD 01 (Nil): Arquitectura Base, MainActivity y Navegación

## 1. Objetivo
Establecer la estructura base del proyecto Android Studio, configurar `MainActivity` con navegación modular mediante Fragments y definir los recursos visuales (Material Design y `strings.xml`).

## 2. Estructura de Paquetes Obligatoria
Crear y mantener limpia la siguiente jerarquía:
- `model/` (clases de datos compartidas con Arnau)
- `ui/fragments/` (`CatalogoFragment`, `CarritoFragment`, `PedidosFragment`, `FavoritosFragment`)
- `ui/adapters/` (adaptadores de `RecyclerView`)
- `database/` (`FreshMarketDbHelper` y DAO local)
- `network/` (cliente API de Arnau)

## 3. Especificación de `MainActivity` y Menú
- **Layout (`activity_main.xml`):**
  - `FragmentContainerView` ocupando el espacio superior.
  - `BottomNavigationView` (o `NavigationDrawer`) anclado en la parte inferior.
- **Ítems del Menú (`menu_bottom_nav.xml`):**
  1. Catálogo (pantalla inicial por defecto).
  2. Carrito (con soporte para **Badge** dinámico que muestre el número total de artículos en SQLite).
  3. Pedidos (Historial).
  4. *(Opcional)* Favoritos.
- **Gestión del Ciclo de Vida:** Intercambiar fragments correctamente con `supportFragmentManager` evitando apilar instancias duplicadas innecesariamente.

## 4. Recursos y Estilos
- Crear iconos vectoriales (*Vector Assets*) para el menú y botones (`ic_cart`, `ic_delete`, `ic_favorite`, `ic_history`, `ic_store`).
- Externalizar todos los textos de la interfaz en `res/values/strings.xml`.
- Configurar una paleta de colores coherente (Material Design) en `colors.xml` y `themes.xml`.

## 5. Criterios de Aceptación
- [ ] La navegación entre los 3 (o 4) fragments es fluida y no pierde el estado de la app.
- [ ] Método público en `MainActivity` (ej. `actualizarBadgeCarrito()`) disponible para ser llamado desde `CatalogoFragment` y `CarritoFragment`.