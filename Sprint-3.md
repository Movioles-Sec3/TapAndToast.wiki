# Eventual Connectivity Strategy

## Introduction

Our application is designed to work smoothly in environments where internet connectivity may be unstable or temporarily unavailable. Because users often access the app in places like cafeterias, campuses, or transportation areas with unreliable connections, we aim to ensure that the core experience remains functional even when offline.

This document describes our overall strategy for handling eventual connectivity, the main offline scenarios we will manage, and how the app behaves in each case.

---

## Design Principles

Our connectivity approach is based on three main principles:

1. **Continuity of Experience**  
   The app should remain usable even when offline, allowing users to continue their main activities without interruption.

2. **Transparent Communication**  
   When an action requires internet, the app clearly explains why it cannot be completed and what the user can do once connectivity is restored.

3. **Data Consistency**  
   User data and actions are never lost. Information is safely stored locally and synchronized automatically when the device reconnects.

---

## Eventual Connectivity Scenarios

### Scenario 1: Browsing the Menu Offline
**Situation:** A user opens the app in a cafeteria with poor Wi-Fi.  
**Behavior:** The app shows cached products, prices, and images so users can explore and add items to their cart.  
**Requires Internet:** Only for completing a purchase or updating real-time prices.  
**Goal:** Allow users to plan and decide what to order without needing a stable connection.

### Scenario 2: Viewing Past Orders and QR Codes Offline
**Situation:** A user wants to check their last order or show a QR code while offline.  
**Behavior:** The app displays stored order details and QR codes from local memory.  
**Requires Internet:** Only to refresh the order status or retrieve new orders.  
**Goal:** Ensure users can still complete pickups and view their past activity even without internet access.

### Scenario 3: Attempting a Purchase Without Internet
**Situation:** A user tries to checkout when the network is unavailable.  
**Behavior:** The app notifies the user that payment requires internet but keeps the cart saved locally.  
**Goal:** Prevent data loss while providing clear feedback and allowing quick recovery once the connection returns.

### Scenario 4: Staff Order Validation Without Internet
**Situation:** Staff members scan QR codes during network interruptions.  
**Behavior:** The app blocks offline validation and displays a clear message to avoid errors or duplicate deliveries.  
**Goal:** Maintain operational accuracy and prevent inconsistencies in order tracking.

### Scenario 5: New User Registration Without Internet
**Situation:** A new user tries to sign up without connectivity.  
**Behavior:** The form remains filled, and the app explains that internet is required to complete registration.  
**Goal:** Preserve user input and reduce frustration when retrying later.

---

## General Behavior Across Platforms

Both Android and iOS applications follow the same principles:
- Use cached data to maintain offline functionality.
- Synchronize local changes automatically once online.
- Communicate connectivity status clearly and consistently.
- Prioritize reliability and user trust over technical complexity.

---

## Summary of the Strategy

| Principle     | Example Behavior                        | User Value                            |
|---------------|-----------------------------------------|---------------------------------------|
| Continuity    | Browse menu and access orders offline   | The app feels reliable and responsive |
| Communication | Clear offline messages                  | Users understand what’s happening     |
| Consistency   | Data saved and synced later             | No data loss, smooth recovery         |

---

# Kotlin App

## Business Questions (Kotlin)

### (Andrés Chaparro) – Type 2: UX Optimization
**Question:** How often do users add products to their cart directly from the "Recommended" section on the main screen?  
**Signal:** `add_to_cart` with `source="home_recommended"` vs. other sources.  
**KPIs:** share %, absolute adds, conversion to checkout.

### (Andrés Caballero) – Type 5: Performance
**BQ – Parallel Home Load Speedup**  
**Pregunta (ES):** ¿Cuánto se reduce el tiempo (p50/p95) desde abrir la app hasta **menú usable** cuando catálogo e imágenes se cargan en **paralelo** vs. **secuencia**?

- **Menú usable:** primer frame donde Home muestra categorías + primera tanda de productos con imágenes visibles y el usuario puede tocar (categoría/“Add to cart”) sin placeholders bloqueantes.  
- **Métrica:** `t_app_open → t_home_usable` (ms), p50/p95 por brazo.  
- **Diseño técnico:**
  - **Secuencial (control):** fetch catálogo → render → prefetch imágenes → habilitar interacción.
  - **Paralelo (tratamiento):**
    ```kotlin
    suspend fun loadHomeParallel() = coroutineScope {
      val catalogDef = async { repo.fetchHomeCatalog() }
      val thumbsDef  = async { imagePrefetcher.prefetchHomeThumbs() }
      val catalog = catalogDef.await()
      ui.render(catalog)
      thumbsDef.await()        // asegura primer batch en caché
      ui.enableInteraction()
    }
    ```
  - **Prefetch imágenes:** Coil `ImageLoader.enqueue(ImageRequest.Builder(context).data(url).allowHardware(true).build())`.
  - **Instrumentación:** Jetpack Startup + Firebase Performance (custom trace `home_first_interactive_ms`), `androidx.tracing.Trace`, `FrameMetricsAggregator` (opcional).
  - **Experimento:** *feature flag* remoto (Remote Config/servidor) 50/50 → `arm ∈ {seq, par}`.
  - **Recolección:** eventos en Firebase Analytics → export a **BigQuery**.

- **Eventos (Firebase → BigQuery):**
  - `app_open` (ts0)
  - `home_first_contentful` (opcional)
  - `home_interactive` (ts1, params: `arm` = `seq|par`, `device_tier`, `cold_start`)
  - `image_prefetch_done` (diagnóstico)

- **Consulta BigQuery (ejemplo):**
  ```sql
  -- Reemplace `project.analytics.events_*` por su dataset de export.
  WITH events AS (
    SELECT
      user_pseudo_id,
      event_name,
      event_timestamp,
      (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'arm') AS arm
    FROM `project.analytics.events_*`
    WHERE event_name IN ('app_open','home_interactive')
  ),
  spans AS (
    SELECT
      user_pseudo_id,
      MAX(IF(event_name='home_interactive', event_timestamp, NULL)) AS t1,
      MAX(IF(event_name='app_open',        event_timestamp, NULL)) AS t0,
      ANY_VALUE(arm) AS arm
    FROM events
    GROUP BY user_pseudo_id
    HAVING t1 IS NOT NULL AND t0 IS NOT NULL
  ),
  times AS (
    SELECT
      arm,
      TIMESTAMP_DIFF(TIMESTAMP_MICROS(t1), TIMESTAMP_MICROS(t0), MILLISECOND) AS ms
    FROM spans
    WHERE arm IS NOT NULL
  )
  SELECT
    arm,
    APPROX_QUANTILES(ms, 100)[OFFSET(50)] AS p50_ms,
    APPROX_QUANTILES(ms, 100)[OFFSET(95)] AS p95_ms,
    COUNT(*) AS samples
  FROM times
  GROUP BY arm;
  ```

- **Criterio de éxito:** reducción ≥ 15–25% (p50) y ≥ 10–20% (p95) en dispositivos gama media/baja.  
- **Rollout:** si B gana, mantener prefetch paralelo detrás de *kill-switch*; ajustar TTL/cota de caché de imágenes.

---

## Caching Strategy (Kotlin)

**Multi-tier cache** para velocidad, confiabilidad y modo offline:

1. **LRU Memory Cache (API)**
   - `LruCache<String, Any>` (o por repos) para productos, categorías, conversión de moneda.
   - TTL corto (1–6 h) y *stale-while-revalidate* en `Dispatchers.IO`.

2. **Disk Cache (Images)**
   - **Coil** + OkHttp cache (p. ej. 128–256 MB).
   - Políticas por colección: banners (7 d), productos (2 d).
   - `allowHardware(true)` en Android 8+ para reducir presión de RAM.

3. **Database Cache (Structured)**
   - **Room** para órdenes, ítems, QR, snapshots de catálogo y **outbox**.
   - Sincronización diferida con **WorkManager**.

---

## Eventual Connectivity Strategy (Kotlin)

### Design Principles
1. **Graceful Degradation** – navegación offline.  
2. **Clear Communication** – avisos cuando se necesita internet.  
3. **Zero Data Loss** – carrito y analítica preservados.

**Problema:** completar telemetría/acciones offline.  
**Solución:** **events/outbox** local + sincronización automática al reconectar.

### Protected Views

**Require Internet (Shows Messages):**
- Login screen
- Registration screen
- Checkout/payment screen

![requires-internet](https://github.com/user-attachments/assets/7cae6245-d828-40db-80b2-c94591ca9361)

**Work Offline:**
- Product browsing
- Cart management
- Order history
- QR code display

---

## Local Storage Strategy (Kotlin)

Almacenamiento en **tres capas**: **Room (relacional)**, **DataStore (key/value)** y **Coil/OkHttp (imágenes)**. Replica la lógica de Flutter (SQLite/Hive) adaptada a Android.

### 1) Order Summary (confirmación)
- **Room**  
  Tablas: `orders`, `order_items`.  
  Guarda órdenes confirmadas e ítems; consulta offline.  
  Esquema sugerido:
  - `orders(id, status, total, createdAt, readyAt, deliveredAt)`
  - `order_items(orderId, productId, name, qty, price)`
- **DataStore (Preferences)**  
  Clave `last_order_id` para reapertura rápida + snapshot ligero de totales.
- **Outbox (Room)**  
  `order_outbox(id, payload_json, createdAt, retries)` para colas sin red.  
  **WorkManager** reintenta con *backoff* exponencial.

### 2) Orders (historial)
- **Room**  
  Persistencia de órdenes del backend; fallback primario cuando falla la red.
- **DataStore**  
  `orders_list_digest` como 2º fallback si DB está vacío (primer arranque).

### 3) Order Pickup (QR y estados)
- **Room**  
  Actualiza `orders.status` (READY/DELIVERED), guarda `readyAt`, `deliveredAt` para métricas Ready→Pickup.
- **DataStore**  
  `last_active_pickup_order_id` para re-abrir rápido la pantalla de QR.

### 4) Home y Categorías (catálogo)
- **Room (snapshots versionados)**  
  `catalog_pages(key TEXT PRIMARY KEY, json TEXT, expiresAt INTEGER)`
  - Claves: `home:feed:v1`, `home:layout:v1`, `categories:list:v1`,  
    `category:{id}:products:page:{n}:v1`, `home:recommended:v1`, `category:{id}:recommended:v1`
- **TTL**  
  30 min → feed/layout/recommended; 10 min → páginas de categoría.
- **Lectura**  
  *Read-before-network*: primero Room; si expirado, mostrar y refrescar en background; *persist-after-success* al completar.
- **Imágenes (Coil/OkHttp)**  
  Banners 7 d, productos 2 d; *prefetch* en background (clave para el experimento paralelo).

---

## Multi-Threading Strategy (Kotlin)

Uso de **Kotlin Coroutines**, **Flow**, **WorkManager** y `Dispatchers.IO/Main`.

### 1) Order Summary
- Subtotales en `Dispatchers.Default` con `withContext` para listas grandes.
- Confirmación con `suspend` use case; guarda en Room y encola en **outbox** si no hay red.

### 2) Orders (historial)
- Loader con `viewModelScope.launch { ... }` → primero Room, luego red; `pull-to-refresh` reutiliza el loader.

### 3) Order Pickup
- Polling con `flow { emitAll(tickerFlow(5.seconds)) }` → fetch de estado periódico.
- Side-effects (brillo/hápticos/sonidos) asíncronos, no bloqueantes.

### 4) Home (feed/recomendados)
- **Parallel load** (para la BQ de performance) vía `async {}` en `coroutineScope`.
- **Central error handler** mapea excepciones a mensajes de UI consistentes.

### 5) Cart Badge (AppBar)
- **StateFlow** del total de ítems; la AppBar colecta y renderiza en tiempo real.

### 6) Categorías (filtros pesados)
- Filtros en `Dispatchers.Default`; render en Main con resultados ya filtrados.

**Snippet control vs tratamiento**
```kotlin
// Sequential (control)
suspend fun loadHomeSequential() {
  val catalog = repo.fetchHomeCatalog()
  ui.render(catalog)
  imagePrefetcher.prefetch(catalog.thumbnails) // espera
  ui.enableInteraction()
}

// Parallel (treatment)
suspend fun loadHomeParallel() = coroutineScope {
  val catalogDef = async { repo.fetchHomeCatalog() }
  val thumbsDef  = async { imagePrefetcher.prefetchHomeThumbs() }
  val catalog = catalogDef.await()
  ui.render(catalog)
  thumbsDef.await()
  ui.enableInteraction()
}
```

---

# All Features (Common)

### a) Uses at least one phone sensor
**Feature:** Camera photo for Profile  
The app uses the Android Camera service to provide a user profile photo.

![camera-profile](https://github.com/user-attachments/assets/ccf243fa-5373-4c2d-bcaa-7d3216d4c54d)

### b) Answers a Type 2 question
**Feature:** Waiting time measurement (Order Ready → Order Pickup)  
Records timestamps for ready and pickup, computing median wait time (peak vs off-peak).

![wait-time](https://github.com/user-attachments/assets/26f5bafb-2575-4d45-a5a9-0f7a4ee44e9e)

### c) Context-aware functionality
**Feature:** Adaptive brightness for QR pickup  
Increases brightness when showing the QR to improve scan reliability.

![adaptive-brightness](https://github.com/user-attachments/assets/65732606-1dcf-4538-a2c5-49386a7440fe)

### d) Smart feature
**Feature:** Personalized recommendations  
Suggests frequently re-ordered products for each user.

![recommendations](https://github.com/user-attachments/assets/42264d5b-2c2d-44aa-914d-c15167bc78f8)

### e) Authentication
**Feature:** Account creation and login  
Tokens (HS256) with secure login, logout, and session persistence.

![auth](https://github.com/user-attachments/assets/65fb147b-07b8-44d8-b778-1c85d3db5d86)

### f) External service
**Feature:** Currency conversion (ExchangeRate-API)  
Real-time USD/EUR/COP conversions in catalog browsing.

![fx](https://github.com/user-attachments/assets/94950d4c-31ef-4c8c-9af8-8941f746fca7)

---

# Flutter App

## Features for Sprint 2

| Feature          | Description                                                       |
|------------------|-------------------------------------------------------------------|
| Phone sensor     | Vibration feedback when an order is ready.                        |
| Type 2 question  | Analytics for waiting time (Ready → Pickup); median in dashboard. |
| Context-aware    | Screen brightness to 100% on QR pickup screen.                    |
| Smart feature    | Recommended products per user based on history.                   |
| Authentication   | Account creation, login, logout (backend auth API).               |
| External service | ExchangeRate-API for USD/EUR/COP dynamic prices.                  |

## Other Features

| Feature                              | Description                               |
|--------------------------------------|-------------------------------------------|
| Auto day/night theming               | Switches themes at 07:00 and 19:00.       |
| Promotions carousel                  | Offline image caching, smooth loading.    |
| Categories navigation                | Category list + product navigation.       |
| Nearby venues                        | “Near Me” with cached images.             |
| Inline search bar (UI)               | Home search input (placeholder).          |
| Offline status banner                | Connectivity monitoring + inline banner.  |
| Products by category (offline-first) | Cache-first with graceful fallback.       |
| Add to cart from listings            | Direct add from category lists.           |
| Editable cart                        | Increase/decrease/remove before checkout. |
| Fast subtotal                        | Background isolate + cached totals.       |
| Order creation flow                  | Submit order → pickup screen.             |
| Offline outbox for orders            | Queue & auto-submit on reconnection.      |
| Orders list resiliency               | Falls back to SQLite when offline.        |
| Reorder from past order              | One-tap re-add of previous items.         |
| QR-based pickup                      | Scannable QR with order details.          |
| Live status polling                  | Periodic refresh while online.            |
| SQLite persistence                   | Orders/items stored locally.              |
| Catalog caching (Hive)               | TTL snapshots for speed.                  |
| Tuned image caching                  | Cache managers for banners/products.      |
| Centralized API client               | Standardized GET/POST + auth header.      |
| Dependency injection                 | GetIt wiring of repos/use cases.          |
| Session token storage                | Tokens persisted in Hive.                 |
| Profile screen                       | ID, email, balance cards.                 |
| Add funds flow                       | Balance top-up with feedback.             |
| Seat-delivery survey                 | Interest & feedback capture.              |
| Profile photo update                 | Front camera capture (in-memory).         |
| Offline notice components            | Reusable `OfflineNotice` + headers.       |
| Strategy-based caching               | LRU/memory/file/hybrid via key prefix.    |
| Strategy-based errors                | Friendly, normalized error messages.      |

---

## Caching Strategy (Flutter)

1. **LRU Memory Cache (API Data)**  
   Short TTL (1–6 h) for products, categories, FX.

2. **Hive Key/Value Cache (Catalog Snapshots)**  
   Box `catalog` con TTL envelopes `{data, exp}`.
   - TTL: 30 min (feed/layout/recommendations), 10 min (category pages).
   - Read-before-network + persist-after-success.

3. **Disk Image Cache**  
   `cached_network_image` + dos `CacheManager`s:
   - Banners: 7 d, 150 objetos
   - Product images: 2 d, 400 objetos  
     Mem cache ajustada con `memCacheWidth/Height`.

4. **Global Image Memory Cache**  
   Límite ~300 imágenes / ~150 MB para prevenir OOM.

5. **Cache Key Prefix Routing**  
   Prefijos: `home:`, `categories:`, `category:`, `products:` → golpean LRU primero.

6. **Stable Keys & Versioning**  
   Claves versionadas (`home:feed:v1`, `category:{id}:products:page:{n}:v1`) para invalidación segura.

7. **Offline-first Read Order**  
   Cache → red; ante fallo, mantener UI con cache.

---

## Eventual Connectivity Strategy (Flutter)

### Protected Views

- **Order Summary:** si no hay conexión al confirmar, se muestra aviso y se guarda en outbox para completar al restablecerse la red.  
  ![orders-summary](https://github.com/user-attachments/assets/0c242a9e-4af8-4208-8177-49a4d99b175e)

- **Orders page:** banner sin conexión y lista desde cache/SQLite.  
  ![orders-page](https://github.com/user-attachments/assets/f9194f25-f87c-4ba6-9d32-a10b226ddd80)

- **Order pickup:** banner sin conexión; el estado se actualizará automáticamente al volver la red.  
  ![order-pickup](https://github.com/user-attachments/assets/4fbd889b-c9ae-49d4-95f9-3f27ad9e01af)

### Home Page

- **Offline banner** exclusivo en Home.  
- **Hive snapshots** (`home:feed`, `home:layout`, `home:recommended`).  
- **Imágenes** cacheadas en memoria + disco para render incluso sin red.

![home](https://github.com/user-attachments/assets/bd1633bc-eb62-4a6e-bf09-7a490364c60b)

### Category Products

- **Offline banner** y **lista cacheada** ante falla de red.  
- **Hive page snapshots** (`category:{id}:products:page:1`).  
- **Add to Cart** funciona offline (persistencia local + sync).

![category](https://github.com/user-attachments/assets/c7e28977-726b-47ee-bc8a-d30ca6d3f8f7)

---

## Local Storage Strategy (Flutter)

**Relational DB (SQLite) + Key/Value/File cache (Strategy Cache Context):**

- **Order Summary Page**
  - SQLite: `orders`, `order_items`
  - Key/Value + File: `last_order`, `orders_list` (CacheContext)
  - Outbox de pedidos para envío diferido

- **Orders Page**
  - SQLite como fuente principal offline
  - Key/Value como segundo fallback

- **Order Pickup**
  - SQLite: estados/timestamps (READY/DELIVERED)
  - Key/Value: `last_order` para reabrir rápido

- **Home y Categorías**
  - **Hive** (`catalog` box) con TTL envelopes
  - Claves: `home:feed:v1`, `home:layout:v1`, `categories:list:v1`, `category:{id}:products:page:{n}:v1`, `home:recommended:v1`, `category:{id}:recommended:v1`
  - **File cache (images):** banners 7 d, productos 2 d

---

## Multi-Threading Strategy (Flutter)

Uso de **Isolate**, **Future**, **Stream**, **async/await**:

- **Order Summary**
  - Subtotal en `compute` (isolate)
  - `FutureBuilder` para FX rates
  - `async/await` para crear orden

- **Orders**
  - Loader con `then/catchError`; *pull-to-refresh* reutiliza loader
  - Reorder con `async/await`

- **Order Pickup**
  - `Stream.periodic` para polling de estado
  - Side-effects asíncronos (brillo/haptics)

- **Home (Recommendations)**
  - `Future` + `async/await` + handler de errores central
  - Estados de loading/retry explícitos

- **Cart Badge (AppBar)**
  - Broadcast stream con conteo de ítems → UI reactiva

- **Products by Category**
  - Filtro en `compute` (isolate)
  - Fetch/processing con `async/await` y handler común

---

# Ethical Video

Video:https://youtu.be/FhGIteyzAnY

Canva: https://www.canva.com/design/DAGyHug-65I/Tr6jAFlkRf0RJJ8XcmmB4A/edit?utm_content=DAGyHug-65I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

