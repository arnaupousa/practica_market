# SDD 04 (Nil): Fragment 3 - Historial de Pedidos

## 1. Objetivo
Implementar `PedidosFragment` para consultar los pedidos ya tramitados en la base de datos externa MySQL y permitir ver el desglose detallado de cada compra.

## 2. Diseño de UI/UX
- **Layout (`fragment_pedidos.xml`):**
  - `RecyclerView` con la lista de pedidos realizados.
  - `ProgressBar` visible mientras se realiza la consulta remota.
  - Mensaje de estado vacío o de error de conexión (con opción de reintentar).
- **Tarjeta de Pedido (`item_pedido.xml`):**
  - `CardView` mostrando:
    - ID de pedido (ej. `Pedido #14`).
    - Fecha y hora formateada.
    - Nombre del cliente.
    - Número total de artículos.
    - Importe total pagado (ej. `15,40 €`).

## 3. Lógica e Interacción
- Al abrir el fragmento (`onViewCreated` / `onResume`), invocar `GET /historial_pedidos.php` mediante la capa de red de Arnau.
- **Detalle del Pedido:**
  - Al pulsar sobre cualquier tarjeta del `RecyclerView`, abrir un `DialogFragment` o `BottomSheetDialog`.
  - Mostrar dentro del diálogo la dirección de entrega y un listado (o `RecyclerView` interno) con el desglose de productos adquiridos: nombre, cantidad, precio unitario y subtotal.

## 4. Criterios de Aceptación
- [ ] Los pedidos aparecen ordenados del más reciente al más antiguo.
- [ ] Al confirmar un nuevo pedido en `CarritoFragment` y cambiar a `PedidosFragment`, el nuevo pedido aparece reflejado inmediatamente.
- [ ] Si XAMPP está apagado, muestra un aviso de error sin cerrar la app.