# SDD PARA IA — NIL 04: PedidosFragment y Detalle de Pedido

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa el Fragment 3 (Historial de Pedidos) consumiendo la API de Arnau.

## Contratos de Arnau que DEBES usar (sin modificarlos)
- Modelos: `PedidoHistorial`, `LineaPedidoHistorial`, `HistorialResponse` (en `com.freshmarket.app.model`).
- Red: `ApiClient.service.obtenerHistorial().enqueue(...)` (en `com.freshmarket.app.network`).

## Archivos a Crear (Exclusivos de Nil)
1. `res/layout/fragment_pedidos.xml`:
   - `RecyclerView` (`rvPedidos`).
   - `ProgressBar` centrado (`progressBar`).
   - `LinearLayout` de error/vacío (`layoutEstado`) con mensaje y botón `btnReintentar`.
2. `res/layout/item_pedido.xml`:
   - `CardView` mostrando: `Pedido #ID`, fecha y hora (`fechaPedido`), nombre del cliente, número total de artículos (`lineas.sumOf { it.cantidad }`) e importe total formateado (`%.2f €`).
3. `ui/adapters/PedidoAdapter.kt`:
   - Callback `onPedidoClick: (PedidoHistorial) -> Unit`.
4. `ui/fragments/DetallePedidoDialogFragment.kt` (o `BottomSheetDialog`):
   - Recibe un `PedidoHistorial` (o se instancia con un método `newInstance` / paso de datos simple).
   - Muestra dirección de entrega, fecha y el desglose de `lineas` (nombre, cantidad, precio unitario y subtotal) + total final.
5. `ui/fragments/PedidosFragment.kt`:
   - En `onViewCreated` llama a `ApiClient.service.obtenerHistorial().enqueue(...)`.
   - Gestiona `ProgressBar` y errores de red sin crashear.
   - Al pulsar un pedido abre el diálogo de detalle.

## Criterio de Aceptación
- [ ] Muestra correctamente los pedidos devueltos por `GET /historial_pedidos.php` sin modificar ningún archivo de Arnau.