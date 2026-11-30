# SDD 03 (Nil): Fragment 2 - Carrito de la Compra y Tramitación

## 1. Objetivo
Implementar `CarritoFragment` leyendo los datos directamente desde SQLite, calculando totales en tiempo real y enviando el pedido confirmado al backend PHP.

## 2. Diseño de UI/UX (`fragment_carrito.xml` e `item_carrito.xml`)
- **Listado (`RecyclerView`):**
  - Cada fila muestra: imagen del producto (Glide/Picasso/Coil), nombre, precio unitario, **subtotal por línea** (`precio * cantidad`), botones `-` y `+`, y botón de papelera (o gesto *swipe* para eliminar).
- **Panel de Resumen Económico (parte inferior):**
  - Base Imponible (calculada).
  - IVA 10% (calculado).
  - **Total a pagar** (destacado).
  - Botón `Confirmar Pedido`.
- **Estado vacío:** Mostrar un mensaje amigable ("Tu carrito está vacío") cuando no haya ítems en SQLite.

## 3. Lógica de Negocio
- **Sincronización inmediata:** Cualquier pulsación en `+`, `-` o eliminar ejecuta el `UPDATE`/`DELETE` en SQLite, actualiza el `RecyclerView`, recalcula el resumen económico y actualiza el *badge* del menú.
- **Flujo de `Confirmar Pedido`:**
  1. Validar que el carrito no está vacío (si lo está, avisar con Toast/Snackbar).
  2. Abrir un `AlertDialog` solicitando `Nombre del cliente` y `Dirección` (validar que no estén vacíos).
  3. Construir el objeto `PedidoRequest` (JSON) y llamar a `apiService.crearPedido(...)` (capa de red de Arnau) mostrando un `ProgressBar`.
  4. **Si respuesta HTTP 200/201:** Llamar a `dbHelper.vaciarCarrito()`, refrescar la UI, actualizar el *badge* a 0 y mostrar un diálogo/mensaje de éxito con el **ID del pedido generado**.
  5. **Si error de red:** Mostrar mensaje de error indicando que no se pudo conectar con el servidor y **mantener intacto el carrito en SQLite**.

## 4. Criterios de Aceptación
- [ ] El carrito funciona al 100% sin conexión a internet (ver, modificar, eliminar).
- [ ] Los cálculos de Base Imponible, IVA (10%) y Total son exactos y se formatean a 2 decimales.