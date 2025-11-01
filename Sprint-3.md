<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-markdown"># Eventual Connectivity Strategy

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

| Principle     | Example Behavior                        | User Value                           |
|---------------|-----------------------------------------|--------------------------------------|
| Continuity    | Browse menu and access orders offline   | The app feels reliable and responsive |
| Communication | Clear offline messages                  | Users understand what’s happening     |
| Consistency   | Data saved and synced later             | No data loss, smooth recovery         |

---

# Kotlin App

## Business Questions (Kotlin)

### (Andres Chaparro) – Type 2: UX Optimization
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
</code></pre>
<ul>
<li>
<p><strong>Criterio de éxito:</strong> reducción ≥15–25% (p50) y ≥10–20% (p95) en dispositivos gama media/baja.</p>
</li>
<li>
<p><strong>Rollout:</strong> si B gana, mantener prefetch paralelo detrás de <em>kill-switch</em>; ajustar TTL/cota de caché de imágenes.</p>
</li>
</ul>
<hr>
<h2>Caching Strategy (Kotlin)</h2>
<p><strong>Multi-tier cache</strong> para velocidad, confiabilidad y modo offline:</p>
<ol>
<li>
<p><strong>LRU Memory Cache (API)</strong></p>
<ul>
<li>
<p><code inline="">LruCache&lt;String, Any&gt;</code> (o por repos) para productos, categorías, conversión de moneda.</p>
</li>
<li>
<p>TTL corto (1–6 h) y <em>stale-while-revalidate</em> en <code inline="">Dispatchers.IO</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Disk Cache (Images)</strong></p>
<ul>
<li>
<p><strong>Coil</strong> + OkHttp cache (p.ej. 128–256 MB).</p>
</li>
<li>
<p>Políticas por colección: banners (7 d), productos (2 d).</p>
</li>
<li>
<p><code inline="">allowHardware(true)</code> en Android 8+ para reducir presión de RAM.</p>
</li>
</ul>
</li>
<li>
<p><strong>Database Cache (Structured)</strong></p>
<ul>
<li>
<p><strong>Room</strong> para órdenes, ítems, QR, snapshots de catálogo y <strong>outbox</strong>.</p>
</li>
<li>
<p>Sincronización diferida con <strong>WorkManager</strong>.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Eventual Connectivity Strategy (Kotlin)</h2>
<h3>Design Principles</h3>
<ol>
<li>
<p><strong>Graceful Degradation</strong> – navegación offline.</p>
</li>
<li>
<p><strong>Clear Communication</strong> – avisos cuando se necesita internet.</p>
</li>
<li>
<p><strong>Zero Data Loss</strong> – carrito y analítica preservados.</p>
</li>
</ol>
<p><strong>Problema:</strong> completar telemetría/acciones offline.<br>
<strong>Solución:</strong> <strong>events/outbox</strong> local + sincronización automática al reconectar.</p>
<h3>Protected Views</h3>
<p><strong>Require Internet (Shows Messages):</strong></p>
<ul>
<li>
<p>Login screen</p>
</li>
<li>
<p>Registration screen</p>
</li>
<li>
<p>Checkout/payment screen</p>
</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/7cae6245-d828-40db-80b2-c94591ca9361" alt="requires-internet"></p>
<p><strong>Work Offline:</strong></p>
<ul>
<li>
<p>Product browsing</p>
</li>
<li>
<p>Cart management</p>
</li>
<li>
<p>Order history</p>
</li>
<li>
<p>QR code display</p>
</li>
</ul>
<hr>
<h2>Local Storage Strategy (Kotlin)</h2>
<p>Almacenamiento en <strong>tres capas</strong>: <strong>Room (relacional)</strong>, <strong>DataStore (key/value)</strong> y <strong>Coil/OkHttp (imágenes)</strong>. Replica la lógica de Flutter (SQLite/Hive) adaptada a Android.</p>
<h3>1) Order Summary (confirmación)</h3>
<ul>
<li>
<p><strong>Room</strong><br>
Tablas: <code inline="">orders</code>, <code inline="">order_items</code>.<br>
Guarda órdenes confirmadas e ítems; consulta offline.<br>
Esquema sugerido:</p>
<ul>
<li>
<p><code inline="">orders(id, status, total, createdAt, readyAt, deliveredAt)</code></p>
</li>
<li>
<p><code inline="">order_items(orderId, productId, name, qty, price)</code></p>
</li>
</ul>
</li>
<li>
<p><strong>DataStore (Preferences)</strong><br>
Clave <code inline="">last_order_id</code> para reapertura rápida + snapshot ligero de totales.</p>
</li>
<li>
<p><strong>Outbox (Room)</strong><br>
<code inline="">order_outbox(id, payload_json, createdAt, retries)</code> para colas sin red.<br>
<strong>WorkManager</strong> reintenta con <em>backoff</em> exponencial.</p>
</li>
</ul>
<h3>2) Orders (historial)</h3>
<ul>
<li>
<p><strong>Room</strong><br>
Persistencia de órdenes del backend; fallback primario cuando falla la red.</p>
</li>
<li>
<p><strong>DataStore</strong><br>
<code inline="">orders_list_digest</code> como 2º fallback si DB está vacío (primer arranque).</p>
</li>
</ul>
<h3>3) Order Pickup (QR y estados)</h3>
<ul>
<li>
<p><strong>Room</strong><br>
Actualiza <code inline="">orders.status</code> (READY/DELIVERED), guarda <code inline="">readyAt</code>, <code inline="">deliveredAt</code> para métricas Ready→Pickup.</p>
</li>
<li>
<p><strong>DataStore</strong><br>
<code inline="">last_active_pickup_order_id</code> para re-abrir rápido la pantalla de QR.</p>
</li>
</ul>
<h3>4) Home y Categorías (catálogo)</h3>
<ul>
<li>
<p><strong>Room (snapshots versionados)</strong><br>
<code inline="">catalog_pages(key TEXT PRIMARY KEY, json TEXT, expiresAt INTEGER)</code></p>
<ul>
<li>
<p>Claves:<br>
<code inline="">home:feed:v1</code>, <code inline="">home:layout:v1</code>, <code inline="">categories:list:v1</code>,<br>
<code inline="">category:{id}:products:page:{n}:v1</code>,<br>
<code inline="">home:recommended:v1</code>, <code inline="">category:{id}:recommended:v1</code></p>
</li>
</ul>
</li>
<li>
<p><strong>TTL</strong><br>
30 min → feed/layout/recommended; 10 min → páginas de categoría.</p>
</li>
<li>
<p><strong>Lectura</strong><br>
<em>Read-before-network</em>: primero Room; si expirado, mostrar y refrescar en background; <em>persist-after-success</em> al completar.</p>
</li>
<li>
<p><strong>Imágenes (Coil/OkHttp)</strong><br>
Banners 7 d, productos 2 d; <em>prefetch</em> en background (clave para el experimento paralelo).</p>
</li>
</ul>
<hr>
<h2>Multi-Threading Strategy (Kotlin)</h2>
<p>Uso de <strong>Kotlin Coroutines</strong>, <strong>Flow</strong>, <strong>WorkManager</strong> y <code inline="">Dispatchers.IO/Main</code>.</p>
<h3>1) Order Summary</h3>
<ul>
<li>
<p>Subtotales en <code inline="">Dispatchers.Default</code> con <code inline="">withContext</code> para listas grandes.</p>
</li>
<li>
<p>Confirmación con <code inline="">suspend</code> use case; guarda en Room y encola en <strong>outbox</strong> si no hay red.</p>
</li>
</ul>
<h3>2) Orders (historial)</h3>
<ul>
<li>
<p>Loader con <code inline="">viewModelScope.launch { ... }</code> → primero Room, luego red; <code inline="">pull-to-refresh</code> reutiliza el loader.</p>
</li>
</ul>
<h3>3) Order Pickup</h3>
<ul>
<li>
<p>Polling con <code inline="">flow { emitAll(tickerFlow(5.seconds)) }</code> → fetch de estado periódico.</p>
</li>
<li>
<p>Side-effects (brillo/hápticos/sonidos) asíncronos, no bloqueantes.</p>
</li>
</ul>
<h3>4) Home (feed/recomendados)</h3>
<ul>
<li>
<p><strong>Parallel load</strong> (para la BQ de performance) vía <code inline="">async {}</code> en <code inline="">coroutineScope</code>.</p>
</li>
<li>
<p><strong>Central error handler</strong> mapea excepciones a mensajes de UI consistentes.</p>
</li>
</ul>
<h3>5) Cart Badge (AppBar)</h3>
<ul>
<li>
<p><strong>StateFlow</strong> del total de ítems; la AppBar colecta y renderiza en tiempo real.</p>
</li>
</ul>
<h3>6) Categorías (filtros pesados)</h3>
<ul>
<li>
<p>Filtros en <code inline="">Dispatchers.Default</code>; render en Main con resultados ya filtrados.</p>
</li>
</ul>
<p><strong>Snippet control vs tratamiento</strong></p>
<pre><code class="language-kotlin">// Sequential (control)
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
</code></pre>
<hr>
<h1>All Features (Common)</h1>
<h3>a) Uses at least one phone sensor</h3>
<p><strong>Feature:</strong> Camera photo for Profile<br>
The app uses the Android Camera service to provide a user profile photo.</p>
<p><img src="https://github.com/user-attachments/assets/ccf243fa-5373-4c2d-bcaa-7d3216d4c54d" alt="camera-profile"></p>
<h3>b) Answers a Type 2 question</h3>
<p><strong>Feature:</strong> Waiting time measurement (Order Ready → Order Pickup)<br>
Records timestamps for ready and pickup, computing median wait time (peak vs off-peak).</p>
<p><img src="https://github.com/user-attachments/assets/26f5bafb-2575-4d45-a5a9-0f7a4ee44e9e" alt="wait-time"></p>
<h3>c) Context-aware functionality</h3>
<p><strong>Feature:</strong> Adaptive brightness for QR pickup<br>
Increases brightness when showing the QR to improve scan reliability.</p>
<p><img src="https://github.com/user-attachments/assets/65732606-1dcf-4538-a2c5-49386a7440fe" alt="adaptive-brightness"></p>
<h3>d) Smart feature</h3>
<p><strong>Feature:</strong> Personalized recommendations<br>
Suggests frequently re-ordered products for each user.</p>
<p><img src="https://github.com/user-attachments/assets/42264d5b-2c2d-44aa-914d-c15167bc78f8" alt="recommendations"></p>
<h3>e) Authentication</h3>
<p><strong>Feature:</strong> Account creation and login<br>
Tokens (HS256) with secure login, logout, and session persistence.</p>
<p><img src="https://github.com/user-attachments/assets/65fb147b-07b8-44d8-b778-1c85d3db5d86" alt="auth"></p>
<h3>f) External service</h3>
<p><strong>Feature:</strong> Currency conversion (ExchangeRate-API)<br>
Real-time USD/EUR/COP conversions in catalog browsing.</p>
<p><img src="https://github.com/user-attachments/assets/94950d4c-31ef-4c8c-9af8-8941f746fca7" alt="fx"></p>
<hr>
<h1>Flutter App</h1>
<h2>Features for Sprint 2</h2>

Feature | Description
-- | --
Phone sensor | Vibration feedback when an order is ready.
Type 2 question | Analytics for waiting time (Ready → Pickup); median in dashboard.
Context-aware | Screen brightness to 100% on QR pickup screen.
Smart feature | Recommended products per user based on history.
Authentication | Account creation, login, logout (backend auth API).
External service | ExchangeRate-API for USD/EUR/COP dynamic prices.


<hr>
<h2>Caching Strategy (Flutter)</h2>
<ol>
<li>
<p><strong>LRU Memory Cache (API Data)</strong><br>
Short TTL (1–6 h) for products, categories, FX.</p>
</li>
<li>
<p><strong>Hive Key/Value Cache (Catalog Snapshots)</strong><br>
Box <code inline="">catalog</code> con TTL envelopes <code inline="">{data, exp}</code>.</p>
<ul>
<li>
<p>TTL: 30 min (feed/layout/recommendations), 10 min (category pages).</p>
</li>
<li>
<p>Read-before-network + persist-after-success.</p>
</li>
</ul>
</li>
<li>
<p><strong>Disk Image Cache</strong><br>
<code inline="">cached_network_image</code> + dos <code inline="">CacheManager</code>s:</p>
<ul>
<li>
<p>Banners: 7 d, 150 objetos</p>
</li>
<li>
<p>Product images: 2 d, 400 objetos<br>
Mem cache ajustada con <code inline="">memCacheWidth/Height</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>Global Image Memory Cache</strong><br>
Límite ~300 imágenes / ~150 MB para prevenir OOM.</p>
</li>
<li>
<p><strong>Cache Key Prefix Routing</strong><br>
Prefijos: <code inline="">home:</code>, <code inline="">categories:</code>, <code inline="">category:</code>, <code inline="">products:</code> → golpean LRU primero.</p>
</li>
<li>
<p><strong>Stable Keys &amp; Versioning</strong><br>
Claves versionadas (<code inline="">home:feed:v1</code>, <code inline="">category:{id}:products:page:{n}:v1</code>) para invalidación segura.</p>
</li>
<li>
<p><strong>Offline-first Read Order</strong><br>
Cache → red; ante fallo, mantener UI con cache.</p>
</li>
</ol>
<hr>
<h2>Eventual Connectivity Strategy (Flutter)</h2>
<h3>Protected Views</h3>
<ul>
<li>
<p><strong>Order Summary:</strong> si no hay conexión al confirmar, se muestra aviso y se guarda en outbox para completar al restablecerse la red.<br>
<img src="https://github.com/user-attachments/assets/0c242a9e-4af8-4208-8177-49a4d99b175e" alt="orders-summary"></p>
</li>
<li>
<p><strong>Orders page:</strong> banner sin conexión y lista desde cache/SQLite.<br>
<img src="https://github.com/user-attachments/assets/f9194f25-f87c-4ba6-9d32-a10b226ddd80" alt="orders-page"></p>
</li>
<li>
<p><strong>Order pickup:</strong> banner sin conexión; el estado se actualizará automáticamente al volver la red.<br>
<img src="https://github.com/user-attachments/assets/4fbd889b-c9ae-49d4-95f9-3f27ad9e01af" alt="order-pickup"></p>
</li>
</ul>
<h3>Home Page</h3>
<ul>
<li>
<p><strong>Offline banner</strong> exclusivo en Home.</p>
</li>
<li>
<p><strong>Hive snapshots</strong> (<code inline="">home:feed</code>, <code inline="">home:layout</code>, <code inline="">home:recommended</code>).</p>
</li>
<li>
<p><strong>Imágenes</strong> cacheadas en memoria + disco para render incluso sin red.</p>
</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/bd1633bc-eb62-4a6e-bf09-7a490364c60b" alt="home"></p>
<h3>Category Products</h3>
<ul>
<li>
<p><strong>Offline banner</strong> y <strong>lista cacheada</strong> ante falla de red.</p>
</li>
<li>
<p><strong>Hive page snapshots</strong> (<code inline="">category:{id}:products:page:1</code>).</p>
</li>
<li>
<p><strong>Add to Cart</strong> funciona offline (persistencia local + sync).</p>
</li>
</ul>
<p><img src="https://github.com/user-attachments/assets/c7e28977-726b-47ee-bc8a-d30ca6d3f8f7" alt="category"></p>
<hr>
<h2>Local Storage Strategy (Flutter)</h2>
<p><strong>Relational DB (SQLite) + Key/Value/File cache (Strategy Cache Context)</strong>:</p>
<ul>
<li>
<p><strong>Order Summary Page</strong></p>
<ul>
<li>
<p>SQLite: <code inline="">orders</code>, <code inline="">order_items</code></p>
</li>
<li>
<p>Key/Value + File: <code inline="">last_order</code>, <code inline="">orders_list</code> (CacheContext)</p>
</li>
<li>
<p>Outbox de pedidos para envío diferido</p>
</li>
</ul>
</li>
<li>
<p><strong>Orders Page</strong></p>
<ul>
<li>
<p>SQLite como fuente principal offline</p>
</li>
<li>
<p>Key/Value como segundo fallback</p>
</li>
</ul>
</li>
<li>
<p><strong>Order Pickup</strong></p>
<ul>
<li>
<p>SQLite: estados/timestamps (READY/DELIVERED)</p>
</li>
<li>
<p>Key/Value: <code inline="">last_order</code> para reabrir rápido</p>
</li>
</ul>
</li>
<li>
<p><strong>Home y Categorías</strong></p>
<ul>
<li>
<p><strong>Hive</strong> (<code inline="">catalog</code> box) con TTL envelopes</p>
</li>
<li>
<p>Claves: <code inline="">home:feed:v1</code>, <code inline="">home:layout:v1</code>, <code inline="">categories:list:v1</code>, <code inline="">category:{id}:products:page:{n}:v1</code>, <code inline="">home:recommended:v1</code>, <code inline="">category:{id}:recommended:v1</code></p>
</li>
<li>
<p><strong>File cache (images):</strong> banners 7 d, productos 2 d</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>Multi-Threading Strategy (Flutter)</h2>
<p>Uso de <strong>Isolate</strong>, <strong>Future</strong>, <strong>Stream</strong>, <strong>async/await</strong>:</p>
<ul>
<li>
<p><strong>Order Summary</strong></p>
<ul>
<li>
<p>Subtotal en <code inline="">compute</code> (isolate)</p>
</li>
<li>
<p><code inline="">FutureBuilder</code> para FX rates</p>
</li>
<li>
<p><code inline="">async/await</code> para crear orden</p>
</li>
</ul>
</li>
<li>
<p><strong>Orders</strong></p>
<ul>
<li>
<p>Loader con <code inline="">then/catchError</code>; <em>pull-to-refresh</em> reutiliza loader</p>
</li>
<li>
<p>Reorder con <code inline="">async/await</code></p>
</li>
</ul>
</li>
<li>
<p><strong>Order Pickup</strong></p>
<ul>
<li>
<p><code inline="">Stream.periodic</code> para polling de estado</p>
</li>
<li>
<p>Side-effects asíncronos (brillo/haptics)</p>
</li>
</ul>
</li>
<li>
<p><strong>Home (Recommendations)</strong></p>
<ul>
<li>
<p><code inline="">Future</code> + <code inline="">async/await</code> + handler de errores central</p>
</li>
<li>
<p>Estados de loading/retry explícitos</p>
</li>
</ul>
</li>
<li>
<p><strong>Cart Badge (AppBar)</strong></p>
<ul>
<li>
<p>Broadcast stream con conteo de ítems → UI reactiva</p>
</li>
</ul>
</li>
<li>
<p><strong>Products by Category</strong></p>
<ul>
<li>
<p>Filtro en <code inline="">compute</code> (isolate)</p>
</li>
<li>
<p>Fetch/processing con <code inline="">async/await</code> y handler común</p>
</li>
</ul>
</li>
</ul>
<hr>
<p><em>Última actualización: 2025-11-01</em></p>
<pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>