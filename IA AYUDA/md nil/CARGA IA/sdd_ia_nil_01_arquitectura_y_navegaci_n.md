# SDD PARA IA — NIL 01: MainActivity, Navegación y Contrato de Badge

## Contexto para la IA
Estamos desarrollando **FreshMarket App** en **Android Studio (Kotlin + ViewBinding + Material Design + SQLite)**.
- **Paquete base obligatorio:** `com.freshmarket.app`
- **Regla de compatibilidad:** Arnau está desarrollando `CatalogoFragment` y `network/` en paralelo. Respeta los nombres exactos de clases e interfaces para que al hacer merge todo compile a la primera.

## Archivos a Crear (Exclusivos de Nil)

### 1. `ui/CartBadgeUpdater.kt` (Interfaz compartida con Arnau)
```kotlin
package com.freshmarket.app.ui

interface CartBadgeUpdater {
    fun actualizarBadgeCarrito()
}
```

### 2. `res/menu/menu_bottom_nav.xml`
Menú con 4 ítems (usando Vector Assets):
- `nav_catalogo` (Catálogo)
- `nav_carrito` (Carrito)
- `nav_pedidos` (Pedidos)
- `nav_favoritos` (Favoritos - opcional)

### 3. `res/layout/activity_main.xml`
- `ConstraintLayout` con `FragmentContainerView` (`fragmentContainer`) arriba y `BottomNavigationView` (`bottomNavigation`) abajo.

### 4. `MainActivity.kt` (`com.freshmarket.app.MainActivity`)
- Implementa `CartBadgeUpdater`.
- Carga `CatalogoFragment()` por defecto al iniciar (`savedInstanceState == null`).
- Cambia entre `CatalogoFragment`, `CarritoFragment`, `PedidosFragment` y `FavoritosFragment` usando `supportFragmentManager.beginTransaction().replace(...)`.
- Implementa `actualizarBadgeCarrito()`:
  - Consulta `FreshMarketDbHelper(this).obtenerCantidadTotalArticulos()`.
  - Usa `bottomNavigation.getOrCreateBadge(R.id.nav_carrito)`: si total > 0 muestra el número; si es 0 oculta el badge (`removeBadge`).

### 5. `res/values/strings.xml` y `colors.xml`
- Externalizar textos comunes de la app y definir paleta Material Design (verde supermercado `#2E7D32`, acento `#FF6F00`, fondo limpio).

## Criterio de Aceptación
- [ ] `MainActivity` implementa `CartBadgeUpdater` exactamente como espera Arnau.