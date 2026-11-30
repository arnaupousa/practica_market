# SDD PARA IA — ARNAU 05: Pruebas de Integración, Red y Memoria (Parte Arnau)

## Contexto para la IA
Ayúdame a verificar la integración de mi parte (MySQL + PHP + Network + Catálogo) con la parte de Nil (MainActivity + SQLite + Carrito + Historial) y a redactar mi mitad de la memoria técnica.

## Tarea 1: Script de Pruebas de la API
Genera comandos `curl` (o colección JSON para Postman) para probar los 3 endpoints en `http://localhost/freshmarket_api/`:
1. `GET /productos.php` y `GET /productos.php?categoria=Lácteos&q=leche`.
2. `POST /crear_pedido.php` con un JSON válido (verificar que devuelve HTTP 201 y resta stock en MySQL).
3. `POST /crear_pedido.php` con cantidad mayor al stock (verificar que hace `rollBack` y devuelve error).
4. `GET /historial_pedidos.php` (verificar que devuelve el pedido recién creado con sus líneas).

## Tarea 2: Checklist de Compatibilidad con Nil
Verifica antes de hacer Merge en Git:
- [ ] `CatalogoFragment` está en `com.freshmarket.app.ui.fragments.CatalogoFragment`.
- [ ] `ApiClient` está en `com.freshmarket.app.network.ApiClient`.
- [ ] Ningún archivo de Nil (`MainActivity`, `FreshMarketDbHelper`, `CarritoFragment`, `PedidosFragment`) ha sido modificado por error.
- [ ] `backend_php/` contiene los 4 `.php` y el `freshmarket_db.sql`.

## Tarea 3: Borrador de Memoria Técnica (Máx. 2 páginas para Arnau)
Redacta en formato limpio y directo:
1. **Guía de instalación del Backend:** XAMPP, importación de `freshmarket_db.sql`, ruta `htdocs/freshmarket_api/`, IP `10.0.2.2` y `usesCleartextTraffic`.
2. **Resumen de la API REST:** Tabla con los 3 endpoints y explicación de la transacción SQL.
3. **Huecos marcados** para insertar las capturas de pantalla del Catálogo y de phpMyAdmin.