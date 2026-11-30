# SDD 05 (Arnau): Pruebas de Red, Integración y Memoria Técnica

## 1. Objetivo
Validar la integración completa entre el Backend PHP/MySQL y la app Android, verificar la robustez ante fallos de red y redactar la mitad correspondiente de la memoria técnica (PDF).

## 2. Plan de Pruebas (QA - Parte Arnau)
1. **Prueba de Catálogo:** Verificar que los 12-15 productos se muestran con sus imágenes y precios correctos.
2. **Prueba de Stock:** Comprar 2 unidades de un producto desde la app (parte de Nil) y comprobar en phpMyAdmin que el stock ha disminuido en 2 y existen registros en `pedidos` y `lineas_pedido`.
3. **Prueba de Resiliencia (Modo Offline):** Detener Apache en XAMPP, abrir el Catálogo y verificar que aparece el mensaje de error controlado y el botón de reintentar, sin cierre forzado.
4. **Limpieza de Código:** Verificar que no quedan URLs hardcoded dispersas, ni logs de depuración innecesarios, ni textos sin pasar a `strings.xml`.

## 3. Entregables de Documentación (Parte Arnau)
Contribuir a la memoria técnica (máximo 4 páginas en total entre los dos):
- **Guía de Instalación Rápida:**
  - Cómo importar `freshmarket_db.sql` en phpMyAdmin.
  - Dónde copiar la carpeta `/backend_php` en XAMPP (`htdocs/freshmarket_api/`).
  - Nota sobre `10.0.2.2` y `usesCleartextTraffic`.
- **Explicación de la API:** Breve tabla con los 3 endpoints y cómo se gestiona la transacción SQL.
- **Capturas de Pantalla:**
  - `CatalogoFragment` mostrando productos, imágenes y buscador/filtros funcionando.
  - Captura de phpMyAdmin mostrando el stock actualizado tras un pedido.

## 4. Criterios de Aceptación
- [ ] Carpeta `/backend_php` lista y verificada con `freshmarket_db.sql` incluido.
- [ ] Parte de la memoria redactada y entregada a Nil para unificar el PDF final.