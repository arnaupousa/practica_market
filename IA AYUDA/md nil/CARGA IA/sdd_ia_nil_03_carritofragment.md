# SDD PARA IA — NIL 03: CarritoFragment y Tramitación de Pedido

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa el Fragment 2 (Carrito Offline-First con SQLite + envío POST a la API de Arnau).

## Contratos de Arnau que DEBES usar (sin modificarlos)
- Modelos: `ItemCarrito`, `PedidoRequest`, `LineaPedidoRequest`, `PedidoResponse` (en `com.freshmarket.app.model`).
- Red: `ApiClient.service.crearPedido(pedidoRequest).enqueue(...)` (en `com.freshmarket.app.network`).

## Archivos a Crear (Exclusivos de Nil)
1. `res/layout/fragment_carrito.xml`:
   - `RecyclerView` (`rvCarrito`).
   - `TextView` de estado vacío (`tvCarritoVacio`).
   - Panel inferior (`CardView`) con: `tvBaseImponible`, `tvIva` (10%), `tvTotal`, `ProgressBar` y botón `btnConfirmarPedido`.
2. `res/layout/item_carrito.xml`:
   - `CardView` con: imagen (Glide), nombre, precio unitario, subtotal (`precio * cantidad`), botones `-`, `+`, cantidad y botón papelera (`btnEliminar`).
3. `ui/adapters/CarritoAdapter.kt`:
   - Callbacks: `onCantidadCambiada: (ItemCarrito, Int) -> Unit` y `onEliminar: (ItemCarrito) -> Unit`.
4. `ui/fragments/CarritoFragment.kt`:
   - Carga inicial desde `FreshMarketDbHelper(requireContext()).obtenerCarrito()`.
   - Cada cambio (`+`, `-`, eliminar) actualiza SQLite, refresca la lista, recalcula:
     - `total = items.sumOf { it.precio * it.cantidad }`
     - `baseImponible = total / 1.10`
     - `iva = total - baseImponible`
     - Llama a `(activity as? CartBadgeUpdater)?.actualizarBadgeCarrito()`.
   - Al pulsar `btnConfirmarPedido`:
     1. Si carrito vacío -> `Toast` aviso.
     2. Mostrar `AlertDialog` con dos `EditText` (`Nombre del cliente` y `Dirección`).
     3. Al confirmar, construir `PedidoRequest` y llamar a `ApiClient.service.crearPedido(request).enqueue(...)`.
     4. Si `response.isSuccessful && response.body()?.estado == "ok"`: llamar a `dbHelper.vaciarCarrito()`, refrescar UI, actualizar badge y mostrar `AlertDialog` con el número de pedido (`pedidoId`).
     5. Si `onFailure` o error HTTP: mostrar mensaje de error **sin vaciar SQLite** y sin crashear.

## Criterio de Aceptación
- [ ] Funciona 100% offline para ver, editar y borrar productos.