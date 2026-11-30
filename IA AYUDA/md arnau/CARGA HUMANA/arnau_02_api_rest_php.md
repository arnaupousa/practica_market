# SDD 02 (Arnau): API REST en PHP 8

## 1. Objetivo
Desarrollar los endpoints RESTful en `/backend_php` (desplegados en `htdocs/freshmarket_api/`) usando **PDO** o **mysqli** con consultas parametrizadas para comunicar la app Android con MySQL mediante JSON.

## 2. Reglas Globales de la API
- Cabecera obligatoria en todos los scripts:
  `header('Content-Type: application/json; charset=UTF-8');`
- Archivo centralizado `db_config.php` para la conexión a `freshmarket_db`.
- Prevención estricta de inyección SQL mediante sentencias preparadas (*Prepared Statements*).

## 3. Especificación de Endpoints

### 3.1. `GET /productos.php`
- **Parámetros opcionales (Query String):** `?categoria=Lacteos` y/o `?q=leche`.
- **Lógica:** Consultar `productos` donde `stock > 0`. Aplicar filtros dinámicos si llegan parámetros.
- **Respuesta (HTTP 200):**
```json
{
  "estado": "ok",
  "productos": [
    {
      "id": 1,
      "nombre": "Leche Entera Asturiana 1L",
      "descripcion": "Brick de leche entera UHT.",
      "categoria": "Lácteos",
      "precio": 1.15,
      "stock": 42,
      "imagen_url": "https://..."
    }
  ]
}
```

### 3.2. `POST /crear_pedido.php`
- **Entrada (JSON Body):**
```json
{
  "cliente_nombre": "Laura Martínez",
  "direccion": "Calle Mayor 14, 3ºB",
  "total": 5.19,
  "lineas": [
    { "producto_id": 1, "cantidad": 2, "precio_unitario": 1.15 }
  ]
}
```
- **Lógica (Transacción SQL obligatoria):**
  1. `beginTransaction()`.
  2. Insertar cabecera en `pedidos` y obtener `lastInsertId()`.
  3. Recorrer `lineas`: insertar en `lineas_pedido` y ejecutar `UPDATE productos SET stock = stock - ? WHERE id = ? AND stock >= ?`.
  4. Si todo va bien, `commit()` y devolver HTTP 201 con `{"estado": "ok", "pedido_id": X}`.
  5. Si falla algo o no hay stock suficiente, `rollBack()` y devolver HTTP 400/500 con mensaje de error.

### 3.3. `GET /historial_pedidos.php`
- **Parámetros opcionales:** `?cliente=Nombre`.
- **Lógica:** Obtener pedidos ordenados por `fecha_pedido DESC`, anidando el array de `lineas` (con nombre de producto, cantidad y precio unitario) para cada pedido.
- **Respuesta (HTTP 200):** JSON con el listado completo de pedidos y sus detalles.

## 4. Criterios de Aceptación
- [ ] Los 3 endpoints probados con Postman o Thunder Client antes de conectar con Android.
- [ ] Al ejecutar `POST /crear_pedido.php`, el stock se descuenta realmente en phpMyAdmin.