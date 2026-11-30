# SDD PARA IA — NIL 05: FavoritosFragment (Opcional), QA Offline y Entrega Final

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa el Fragment opcional de Favoritos leyendo desde SQLite y ayúdame a cerrar las pruebas offline y la memoria técnica final.

## Tarea 1: `FavoritosFragment` (Opcional / Extra 10%)
1. `res/layout/fragment_favoritos.xml`: `RecyclerView` (`rvFavoritos`) y `TextView` de estado vacío (`tvSinFavoritos`).
2. `ui/fragments/FavoritosFragment.kt`:
   - Lee `dbHelper.obtenerFavoritos()` desde SQLite (100% offline).
   - Muestra cada producto con botón rápido `Añadir al carrito` (llama a `dbHelper.insertarOSumarProducto(producto, 1)` y actualiza el badge) y botón para quitar de favoritos.

## Tarea 2: Checklist de Integración y QA (Nil)
Verifica tras hacer Merge con la rama de Arnau:
- [ ] Compila en Android Studio sin errores de imports ni nombres duplicados.
- [ ] **Persistencia:** Añadir productos desde Catálogo -> Cerrar app del todo -> Reabrir -> El Carrito y el Badge siguen igual.
- [ ] **Offline:** Apagar XAMPP -> Carrito sigue funcionando -> Confirmar pedido avisa de error sin borrar SQLite ni crashear.
- [ ] **End-to-End:** Confirmar pedido con XAMPP encendido -> SQLite se vacía -> Aparece en `PedidosFragment` con su detalle.

## Tarea 3: Borrador de Memoria Técnica (Máx. 2 páginas para Nil)
Redacta en formato claro y conciso:
1. Arquitectura de navegación con `MainActivity` + `BottomNavigationView` + `Fragments`.
2. Diseño de la persistencia local Offline-First con `SQLiteOpenHelper`.
3. Huecos marcados para capturas de Carrito, AlertDialog de compra, Historial y Favoritos.
4. Recordatorio de empaquetado final: eliminar carpetas `build/`, incluir `/backend_php` y el PDF unido (máx. 4 páginas).