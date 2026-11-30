# SDD 01 (Arnau): Base de Datos Externa (MySQL / MariaDB)

## 1. Objetivo
Diseñar, crear y poblar la base de datos relacional `freshmarket_db` en XAMPP (phpMyAdmin) para dar soporte al catálogo de productos y al registro persistente de pedidos.

## 2. Especificación del Esquema Relacional

### Tabla `productos`
Almacena el catálogo maestro del supermercado.
- `id`: `INT` (PRIMARY KEY, AUTO_INCREMENT)
- `nombre`: `VARCHAR(100)` (NOT NULL)
- `descripcion`: `TEXT`
- `categoria`: `VARCHAR(50)` (Ej: Lácteos, Frutería, Panadería, Bebidas)
- `precio`: `DECIMAL(10,2)` (NOT NULL)
- `stock`: `INT` (NOT NULL, DEFAULT 0)
- `imagen_url`: `VARCHAR(255)` (URL pública y válida para carga con Glide/Picasso/Coil)

### Tabla `pedidos`
Almacena la cabecera de los pedidos confirmados desde la app Android.
- `id`: `INT` (PRIMARY KEY, AUTO_INCREMENT)
- `cliente_nombre`: `VARCHAR(100)` (NOT NULL)
- `direccion`: `VARCHAR(200)` (NOT NULL)
- `total`: `DECIMAL(10,2)` (NOT NULL)
- `fecha_pedido`: `DATETIME` (DEFAULT CURRENT_TIMESTAMP)

### Tabla `lineas_pedido`
Almacena el desglose de productos por cada pedido.
- `id`: `INT` (PRIMARY KEY, AUTO_INCREMENT)
- `pedido_id`: `INT` (FOREIGN KEY -> `pedidos(id)` ON DELETE CASCADE)
- `producto_id`: `INT` (FOREIGN KEY -> `productos(id)`)
- `cantidad`: `INT` (NOT NULL)
- `precio_unitario`: `DECIMAL(10,2)` (NOT NULL)

## 3. Requisitos de Datos Iniciales (Seed)
- Insertar un mínimo de **12 a 15 productos** repartidos en al menos 4 categorías distintas.
- Verificar manualmente que todas las `imagen_url` devuelven una imagen válida (HTTP 200) y no requieren autenticación.
- Incluir al menos 1 producto con `stock = 0` para probar que el filtro de la API lo excluye.

## 4. Criterios de Aceptación
- [ ] Base de datos `freshmarket_db` creada con cotejamiento `utf8mb4_unicode_ci`.
- [ ] Claves foráneas configuradas correctamente en `lineas_pedido`.
- [ ] Archivo `freshmarket_db.sql` exportado (estructura + datos) y guardado en la carpeta `/backend_php`.