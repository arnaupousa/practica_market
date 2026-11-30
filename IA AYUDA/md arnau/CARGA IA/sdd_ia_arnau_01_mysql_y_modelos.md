# SDD PARA IA — ARNAU 01: Base de Datos MySQL y Modelos Kotlin (Contrato Compartido)

## Contexto para la IA
Estamos desarrollando **FreshMarket App** en **Android Studio (Kotlin + ViewBinding + Retrofit + Gson + Glide + SQLite)** y **Backend PHP 8 + MySQL (XAMPP)**.
- **Paquete base obligatorio:** `com.freshmarket.app`
- **Regla de compatibilidad:** No cambies ningún nombre de clase, campo ni firma de método definido en este documento, ya que el código de Nil depende exactamente de estos contratos.

## Tarea 1: Script SQL (`backend_php/freshmarket_db.sql`)
Genera un archivo SQL completo para importar en phpMyAdmin que:
1. Cree la base de datos `freshmarket_db` (`utf8mb4_unicode_ci`) y la seleccione (`USE freshmarket_db;`).
2. Cree las tablas:
   - `productos`: `id INT PK AI`, `nombre VARCHAR(100) NOT NULL`, `descripcion TEXT`, `categoria VARCHAR(50)`, `precio DECIMAL(10,2) NOT NULL`, `stock INT NOT NULL DEFAULT 0`, `imagen_url VARCHAR(255)`.
   - `pedidos`: `id INT PK AI`, `cliente_nombre VARCHAR(100) NOT NULL`, `direccion VARCHAR(200) NOT NULL`, `total DECIMAL(10,2) NOT NULL`, `fecha_pedido DATETIME DEFAULT CURRENT_TIMESTAMP`.
   - `lineas_pedido`: `id INT PK AI`, `pedido_id INT FK -> pedidos(id) ON DELETE CASCADE`, `producto_id INT FK -> productos(id)`, `cantidad INT NOT NULL`, `precio_unitario DECIMAL(10,2) NOT NULL`.
3. Inserte **15 productos** variados en 4 categorías (`Lácteos`, `Frutería`, `Panadería`, `Bebidas`) usando URLs públicas de imágenes reales (ej. Unsplash/Wikimedia que carguen sin auth). Incluye 1 producto con `stock = 0` para pruebas.

## Tarea 2: Clases Modelo Kotlin (Contrato Compartido con Nil)
Crea los siguientes archivos en `app/src/main/java/com/freshmarket/app/model/`:

1. `Producto.kt`:
```kotlin
package com.freshmarket.app.model
import com.google.gson.annotations.SerializedName

data class Producto(
    val id: Int,
    val nombre: String,
    val descripcion: String,
    val categoria: String,
    val precio: Double,
    val stock: Int,
    @SerializedName("imagen_url") val imagenUrl: String
)

data class ProductosResponse(
    val estado: String,
    val productos: List<Producto>
)
```

2. `ItemCarrito.kt`:
```kotlin
package com.freshmarket.app.model

data class ItemCarrito(
    val idLocal: Int = 0,
    val productoId: Int,
    val nombre: String,
    val precio: Double,
    var cantidad: Int,
    val imagenUrl: String
)
```

3. `PedidoModels.kt`:
```kotlin
package com.freshmarket.app.model
import com.google.gson.annotations.SerializedName

data class LineaPedidoRequest(
    @SerializedName("producto_id") val productoId: Int,
    val cantidad: Int,
    @SerializedName("precio_unitario") val precioUnitario: Double
)

data class PedidoRequest(
    @SerializedName("cliente_nombre") val clienteNombre: String,
    val direccion: String,
    val total: Double,
    val lineas: List<LineaPedidoRequest>
)

data class PedidoResponse(
    val estado: String,
    @SerializedName("pedido_id") val pedidoId: Int? = null,
    val mensaje: String? = null
)

data class LineaPedidoHistorial(
    @SerializedName("producto_id") val productoId: Int,
    val nombre: String,
    val cantidad: Int,
    @SerializedName("precio_unitario") val precioUnitario: Double
)

data class PedidoHistorial(
    val id: Int,
    @SerializedName("cliente_nombre") val clienteNombre: String,
    val direccion: String,
    val total: Double,
    @SerializedName("fecha_pedido") val fechaPedido: String,
    val lineas: List<LineaPedidoHistorial>
)

data class HistorialResponse(
    val estado: String,
    val pedidos: List<PedidoHistorial>
)
```

## Criterio de Aceptación
- [ ] `freshmarket_db.sql` se importa sin errores en phpMyAdmin.
- [ ] Los 3 archivos en `model/` compilan y se comparten en Git para que Nil los use tal cual.