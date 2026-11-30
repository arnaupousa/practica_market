# SDD PARA IA — ARNAU 03: Capa de Red Android (Retrofit + Gson)

## Contexto para la IA
Paquete base: `com.freshmarket.app`.
Implementa la capa de red en `network/` usando **Retrofit 2 + Gson**. Nil llamará directamente a `ApiClient.service` desde `CarritoFragment` y `PedidosFragment`, así que respeta las firmas exactas.

## Archivos a Modificar / Crear

### 1. `app/src/main/AndroidManifest.xml`
- Añadir `<uses-permission android:name="android.permission.INTERNET" />`.
- Añadir `android:usesCleartextTraffic="true"` en `<application>`.

### 2. `app/src/main/java/com/freshmarket/app/network/FreshMarketApiService.kt`
```kotlin
package com.freshmarket.app.network

import com.freshmarket.app.model.*
import retrofit2.Call
import retrofit2.http.*

interface FreshMarketApiService {
    @GET("productos.php")
    fun obtenerProductos(
        @Query("categoria") categoria: String? = null,
        @Query("q") query: String? = null
    ): Call<ProductosResponse>

    @POST("crear_pedido.php")
    fun crearPedido(
        @Body pedido: PedidoRequest
    ): Call<PedidoResponse>

    @GET("historial_pedidos.php")
    fun obtenerHistorial(): Call<HistorialResponse>
}
```

### 3. `app/src/main/java/com/freshmarket/app/network/ApiClient.kt`
- Singleton `object ApiClient`.
- `private const val BASE_URL = "http://10.0.2.2/freshmarket_api/"` (con comentario indicando cómo cambiar a IP local para móvil físico).
- Configurar `OkHttpClient` con timeouts razonables (10 segundos) para que si XAMPP está apagado falle rápido sin congelar la UI.
- Exponer `val service: FreshMarketApiService by lazy { ... }`.

## Criterio de Aceptación
- [ ] `ApiClient.service.obtenerProductos()`, `crearPedido()` y `obtenerHistorial()` están listos para usar con `.enqueue(...)` fuera del hilo principal.