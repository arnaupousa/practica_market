# SDD 03 (Arnau): Capa de Red y Modelos en Android

## 1. Objetivo
Implementar la comunicación asíncrona entre Android y la API PHP dentro del paquete `network`, exponiendo métodos limpios que puedan consumir tanto `CatalogoFragment` (Arnau) como `CarritoFragment` y `PedidosFragment` (Nil).

## 2. Configuración del Proyecto
- En `AndroidManifest.xml`:
  - Añadir `<uses-permission android:name="android.permission.INTERNET" />`
  - Añadir `android:usesCleartextTraffic="true"` dentro de `<application>`.
- URL Base:
  - Emulador Android Studio: `http://10.0.2.2/freshmarket_api/`
  - Dispositivo físico (opcional): IP local del PC (ej. `http://192.168.1.X/freshmarket_api/`).

## 3. Contratos de Datos (Paquete `model`)
Asegurar que los modelos coinciden exactamente con el JSON de la API (usando `@SerializedName` si se usa Gson):
- `Producto`: `id`, `nombre`, `descripcion`, `categoria`, `precio`, `stock`, `imagenUrl`.
- `PedidoRequest`: `clienteNombre`, `direccion`, `total`, `lineas: List<LineaPedidoRequest>`.
- `PedidoResponse`: `estado`, `pedidoId`, `mensaje`.
- `PedidoHistorial`: `id`, `clienteNombre`, `direccion`, `total`, `fechaPedido`, `lineas`.

## 4. Especificación del Cliente HTTP (Paquete `network`)
- Usar **Retrofit + Gson** (con `enqueue` o Corrutinas) o **Volley**.
- **Prohibido** ejecutar llamadas de red en el hilo principal (`Main/UI Thread`).
- Definir la interfaz `FreshMarketApiService`:
  - `obtenerProductos(categoria: String?, query: String?)`
  - `crearPedido(pedido: PedidoRequest)`
  - `obtenerHistorial()`

## 5. Gestión de Errores y Conectividad
- Capturar excepciones de timeout, servidor caído (XAMPP apagado) o falta de internet (`IOException` / `onFailure`).
- Devolver un estado de error controlado a la UI para mostrar un mensaje amigable sin cerrar la aplicación (cero crashes).

## 6. Criterios de Aceptación
- [ ] La app conecta con `10.0.2.2` y deserializa correctamente los productos.
- [ ] Nil tiene acceso a los métodos `crearPedido()` y `obtenerHistorial()` listos para invocar desde sus Fragments.