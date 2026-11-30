# SDD PARA IA — ARNAU 02: API REST en PHP 8 (PDO + JSON)

## Contexto para la IA
Crea los scripts PHP dentro de la carpeta `backend_php/` (que se copiará en `htdocs/freshmarket_api/` de XAMPP).
Usa **PHP 8 + PDO** con consultas parametrizadas y devuelve siempre JSON con `header('Content-Type: application/json; charset=UTF-8');`.

## Archivos a Generar

### 1. `backend_php/db_config.php`
- Conexión PDO a `mysql:host=localhost;dbname=freshmarket_db;charset=utf8mb4` (usuario `root`, contraseña `""`).
- Configurar `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` y `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC`.

### 2. `backend_php/productos.php` (`GET`)
- Acepta query params opcionales: `?categoria=...` y `?q=...`.
- Consulta `SELECT * FROM productos WHERE stock > 0` aplicando filtros con `LIKE` / `=` si vienen informados.
- Devuelve exactamente:
```json
{
  "estado": "ok",
  "productos": [
    { "id": 1, "nombre": "...", "descripcion": "...", "categoria": "...", "precio": 1.15, "stock": 42, "imagen_url": "..." }
  ]
}
```
- Asegurar que `id` y `stock` salgan como `int` y `precio` como `float` en JSON.

### 3. `backend_php/crear_pedido.php` (`POST`)
- Lee el JSON del body con `json_decode(file_get_contents('php://input'), true)`.
- Valida `cliente_nombre`, `direccion`, `total` y `lineas` (no vacío).
- Ejecuta una **transacción PDO**:
  1. `INSERT INTO pedidos (cliente_nombre, direccion, total) VALUES (?, ?, ?)`.
  2. Obtiene `$pedidoId = $pdo->lastInsertId()`.
  3. Por cada línea:
     - `UPDATE productos SET stock = stock - ? WHERE id = ? AND stock >= ?`. Si `rowCount() == 0`, lanza excepción (stock insuficiente).
     - `INSERT INTO lineas_pedido (pedido_id, producto_id, cantidad, precio_unitario) VALUES (?, ?, ?, ?)`.
  4. `commit()` y responde HTTP 201: `{"estado": "ok", "pedido_id": 12, "mensaje": "Pedido creado"}`.
  5. En `catch`: `rollBack()` y responde HTTP 400/500: `{"estado": "error", "mensaje": "..."}`.

### 4. `backend_php/historial_pedidos.php` (`GET`)
- Consulta `SELECT * FROM pedidos ORDER BY fecha_pedido DESC`.
- Para cada pedido, consulta sus líneas haciendo `JOIN` con `productos` para incluir `nombre`:
  `SELECT lp.producto_id, p.nombre, lp.cantidad, lp.precio_unitario FROM lineas_pedido lp INNER JOIN productos p ON lp.producto_id = p.id WHERE lp.pedido_id = ?`.
- Devuelve exactamente:
```json
{
  "estado": "ok",
  "pedidos": [
    {
      "id": 1,
      "cliente_nombre": "...",
      "direccion": "...",
      "total": 5.19,
      "fecha_pedido": "2026-11-30 15:00:00",
      "lineas": [ { "producto_id": 1, "nombre": "...", "cantidad": 2, "precio_unitario": 1.15 } ]
    }
  ]
}
```

## Criterio de Aceptación
- [ ] Todos los nombres de campos JSON coinciden 100% con los modelos Kotlin de `sdd_ia_arnau_01`.