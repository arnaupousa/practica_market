# SDD 05 (Nil): Favoritos (Opcional), Pruebas Offline y Memoria Técnica

## 1. Objetivo
Implementar la ampliación opcional de Favoritos (si hay tiempo), ejecutar las pruebas de persistencia offline y completar la memoria técnica final y el empaquetado del proyecto.

## 2. Ampliación Opcional: `FavoritosFragment`
- Añadir los métodos CRUD de `favoritos_local` en `FreshMarketDbHelper` (`agregarFavorito`, `eliminarFavorito`, `esFavorito`, `obtenerFavoritos`).
- Mostrar la lista de favoritos en `FavoritosFragment` (leyendo desde SQLite, 100% offline) con un botón rápido para añadir al carrito con un solo toque.

## 3. Plan de Pruebas (QA - Parte Nil)
1. **Prueba de Persistencia:** Añadir 3 productos, cerrar la app desde el gestor de tareas de Android, volver a abrirla y verificar que el carrito y el *badge* siguen intactos.
2. **Prueba Offline:** Apagar XAMPP, entrar al Carrito, modificar cantidades y eliminar un ítem -> debe funcionar sin errores. Intentar confirmar pedido -> debe avisar de falta de conexión sin borrar el carrito ni crashear.
3. **Prueba End-to-End (con Arnau):** Catálogo -> Añadir -> Carrito -> Confirmar Pedido -> Comprobar vaciado de SQLite -> Ver pedido en Historial.

## 4. Entregables de Documentación y Empaquetado (Parte Nil)
Completar la memoria técnica (uniendo la parte de Arnau, máx. 4 páginas PDF):
- Explicación de la arquitectura de Fragments y la persistencia local con SQLite.
- Capturas de pantalla de:
  - `CarritoFragment` con productos y resumen económico.
  - `AlertDialog` de confirmación de pedido.
  - `PedidosFragment` y su diálogo de detalle.
  - *(Opcional)* `FavoritosFragment`.
- **Entrega final:** Eliminar carpetas `build` innecesarias del proyecto Android Studio, incluir `/backend_php` y la memoria PDF en el `.zip` o repositorio Git final.

## 5. Criterios de Aceptación
- [ ] Memoria técnica completa, limpia y dentro del límite de 4 páginas.
- [ ] El proyecto compila desde cero sin errores en Android Studio.