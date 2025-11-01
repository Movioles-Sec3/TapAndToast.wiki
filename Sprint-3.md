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

Storage in **three layers**: **Room (relational)**, **DataStore (key/value)**, and **Coil/OkHttp (images)**. Mirrors Flutter’s logic (SQLite/Hive) adapted for Android.

### 1) Order Summary (confirmation)
- **Room**  
  Tables: `orders`, `order_items`.  
  Stores confirmed orders and items; allows offline queries.  
  Suggested schema:
  - `orders(id, status, total, createdAt, readyAt, deliveredAt)`
  - `order_items(orderId, productId, name, qty, price)`
- **DataStore (Preferences)**  
  Key `last_order_id` for quick reopening + lightweight totals snapshot.
- **Outbox (Room)**  
  `order_outbox(id, payload_json, createdAt, retries)` for offline queues.  
  **WorkManager** retries with exponential *backoff*.

### 2) Orders (history)
- **Room**  
  Persists backend orders; acts as the primary fallback when the network fails.
- **DataStore**  
  `orders_list_digest` as a secondary fallback if the DB is empty (first launch).

### 3) Order Pickup (QR and states)
- **Room**  
  Updates `orders.status` (READY/DELIVERED), stores `readyAt`, `deliveredAt` for Ready→Pickup metrics.
- **DataStore**  
  `last_active_pickup_order_id` for fast reopening of the QR screen.

### 4) Home and Categories (catalog)
- **Room (versioned snapshots)**  
  `catalog_pages(key TEXT PRIMARY KEY, json TEXT, expiresAt INTEGER)`  
  - Keys: `home:feed:v1`, `home:layout:v1`, `categories:list:v1`,  
    `category:{id}:products:page:{n}:v1`, `home:recommended:v1`, `category:{id}:recommended:v1`
- **TTL**  
  30 min → feed/layout/recommended; 10 min → category pages.
- **Read**  
  *Read-before-network*: first from Room; if expired, display and refresh in background; *persist-after-success* when completed.
- **Images (Coil/OkHttp)**  
  Banners 7 days, products 2 days; background *prefetch* (key for parallel experiment).

---

## Multi-Threading Strategy (Kotlin)

Use of **Kotlin Coroutines**, **Flow**, **WorkManager**, and `Dispatchers.IO/Main`.

### 1) Order Summary
- Subtotals computed in `Dispatchers.Default` with `withContext` for large lists.
- Confirmation via a `suspend` use case; saves to Room and enqueues in **outbox** if offline.

### 2) Orders (history)
- Loader using `viewModelScope.launch { ... }` → first Room, then network; `pull-to-refresh` reuses the same loader.

### 3) Order Pickup
- Polling with `flow { emitAll(tickerFlow(5.seconds)) }` → periodic state fetching.
- Side effects (brightness/haptics/sounds) are asynchronous and non-blocking.

### 4) Home (feed/recommended)
- **Parallel load** (for performance benchmarking) using `async {}` inside `coroutineScope`.
- **Central error handler** maps exceptions to consistent UI messages.

### 5) Cart Badge (AppBar)
- **StateFlow** of total items; the AppBar collects and renders it in real time.

### 6) Categories (heavy filters)
- Filters run on `Dispatchers.Default`; rendering happens on Main with pre-filtered results.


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

| **Feature** | **Description** |
|--------------|----------------|
| **Functionality that uses at least one sensor in the phone** | Vibration feedback when the order is ready. When the backend notifies that an order is ready for pickup, the app triggers vibration using the vibration package. This ensures tactile feedback even if the screen is off or the user is multitasking. |
| **Functionality that answers a Type 2 question** | Analytics for waiting time (Ready → Pickup). Implemented a timestamp-based tracking system that records user pickup times. Data is then processed in the backend to calculate the median waiting time and displayed in the admin dashboard. |
| **Functionality that is context-aware** | Adaptive screen brightness for QR pickup screen. The app automatically adjusts the screen brightness to 100% when showing the pickup QR code, ensuring optimal readability under any light condition. |
| **Functionality considered a smart feature** | Recommended products for each user. Based on order history, the app recommends the most frequently purchased products by the same user. This helps personalize the experience and increase order frequency. |
| **Functionality that allows user authentication** | Account creation, login, and logout. The Flutter app integrates with the backend authentication API. |
| **Functionality that uses an external service** | Dynamic currency conversion. Integrated ExchangeRate API to show updated prices in different currencies (USD, EUR, COP). Rates are fetched and displayed dynamically on app load. |


## Other features

| **Feature** | **Description** |
|--------------|----------------|
| **Auto day/night theming** | Automatically switches between light and dark themes based on local time, with scheduled updates at 07:00 and 19:00. |
| **Promotions carousel on Home** | Displays promotional banners with smooth loading and persistent offline image caching. |
| **Categories navigation** | Presents categories and navigates to product listings by category. |
| **Nearby venues section** | Shows a “Near Me” section with cached images for quick reloading. |
| **Inline search bar (UI)** | Provides a Home search input for quick product discovery (UI placeholder). |
| **Offline status banner** | Displays an inline banner when offline using connectivity monitoring. |
| **Products by category (offline-first)** | Loads products per category, preferring cached data with graceful error handling and fallback. |
| **Add to cart from listings** | Adds products to the cart directly from category lists with feedback. |
| **Editable cart in Order Summary** | Lets users increase, decrease, or remove items before checkout. |
| **Fast subtotal calculation** | Computes subtotal in a background isolate and caches results for snappy updates. |
| **Order creation flow** | Submits orders and transitions to the pickup screen upon success. |
| **Offline outbox for orders** | Queues orders when offline and auto-submits once connectivity is restored. |
| **Orders list with resiliency** | Shows past orders with status; falls back to local cache/SQLite when offline. |
| **Reorder from past order** | Re-adds items from a previous order into the cart in one tap. |
| **QR-based pickup screen** | Renders a scannable QR code for order pickup with clear order details. |
| **Live order status polling** | Periodically refreshes order status while online for timely updates. |
| **SQLite persistence for orders** | Persists orders and items locally to allow offline browsing of history. |
| **Catalog caching (Hive)** | Caches home, categories, and product pages with TTL to speed up browsing. |
| **Tuned image caching** | Uses dedicated cache managers for banners and product images; increases Flutter image cache limits. |
| **Centralized API client** | Standardizes GET/POST with JSON parsing and optional auth header injection. |
| **Dependency injection (GetIt)** | Wires repositories, use cases, and strategy contexts for modularity. |
| **Session token storage** | Stores and retrieves auth tokens in Hive with simple helpers. |
| **Profile screen** | Displays user info (ID, email, balance) with clean UI cards. |
| **Add funds flow** | Adds balance via a backend use case with success/error feedback. |
| **Seat-delivery survey** | Collects and submits user interest and feedback for a potential feature. |
| **Profile photo update** | Captures a new profile photo via front camera and keeps it in memory while the app runs. |
| **Offline notice components** | Reusable OfflineNotice widget and contextual headers in lists. |
| **Strategy-based caching** | LRU, memory, file, and hybrid caches selected by key prefix; unified CacheContext. |
| **Strategy-based error handling** | Normalizes exceptions into user-friendly messages across views. |



## Business Questions for Sprint 3

### Type 1 - App’s Telemetry *(Sergio Gonzalez)*

**How many unique users top up their account each week?**

**Objective:**  
Measure the number of distinct users who perform a top-up transaction every week to monitor user activity and financial engagement. This helps assess the consistency of user interactions with the payment system and identify trends in recharge frequency.

**Justification:**  
This question provides insights into user behavior regarding account funding, which directly reflects engagement and potential revenue stability. It belongs to the telemetry domain since it measures internal app metrics related to user activity. Tracking this data over time supports retention analysis and helps evaluate the impact of promotional strategies or UX improvements on top-up behavior.

---

### Type 2 - User Experience Optimization *(Daniel Arias)*

**What are the peak order hours, and how do order volumes vary throughout the day?**

**Objective:**  
Identify the hours when users place the most orders to understand daily activity patterns and optimize backend resource allocation, notification timing, and staff availability during high-demand periods.

**Justification:**  
This question enhances operational efficiency and user satisfaction by revealing behavioral trends throughout the day. Understanding order peaks supports data-driven decisions such as adjusting promotions or improving service responsiveness. It focuses on improving the direct user experience by adapting system performance and communications to real usage cycles.

---

### Type 4 - Benefits from Data *(Tomas Pardo)*

**Which product is most likely to experience a stockout?**

**Objective:**  
Detect products with the highest frequency or probability of running out of stock to improve inventory planning and ensure product availability during demand peaks.

**Justification:**  
This question addresses operational performance by anticipating supply chain or stock management issues. Identifying high-risk products for stockouts allows proactive measures such as dynamic restocking, supplier alerts, or safety stock adjustments. It contributes to minimizing lost sales and maintaining user trust through reliable product availability.


# Caching Strategy

### 1. LRU Memory Cache (API Data)
- **Purpose:** Store frequently accessed data such as products, categories, and price conversions in fast memory.
- **Mechanism:** Least Recently Used (LRU) algorithm automatically evicts old entries.
- **TTL:** Short-lived data (1–6 hours) refreshed periodically.
- **Benefit:** Instant data access and minimal network usage.

### 2. Hive Key/Value Cache (Catalog Snapshots)
- Purpose: Offline-fast snapshots for home feed/layout, categories list, category pages, and recommendations.
- Mechanism: Hive box (`catalog`) storing JSON envelopes `{ data, exp }` with TTL on read.
- TTL: 30m (feed/layout/recommendations), 10m (category pages).
- Benefit: Instant offline rendering with predictable expiry.

### 3. Disk Image Cache (CachedNetworkImage + CacheManager)
- Purpose: Persist banner and product images for fast/offline loads.
- Mechanism: `cached_network_image` with two `CacheManager`s:
  - Banners: 7d stale period, 150 objects
  - Product images: 2d stale period, 400 objects
  - Plus `memCacheWidth/Height` to reduce RAM per image.
- Benefit: Smoother scrolling, fewer network hits, robust offline experience.

### 4. Global Image Memory Cache (NSCache-like)
- Purpose: Bound image memory while keeping hot assets resident.
- Mechanism: Tuned Flutter `ImageCache` to ~300 images and ~150MB.
- Benefit: Prevents spikes/OOM while preserving performance.

### 5. Cache Key Prefix Routing (StrategyFactory)
- Purpose: Ensure hot catalog keys hit the in-memory LRU first.
- Mechanism: Extended LRU prefixes: `home:`, `categories:`, `category:`, `products:`.
- Benefit: Faster access for common lookups before falling back to disk/network.

### 6. Stable Keys & Versioning
- Purpose: Safe invalidation and evolvable cache schema.
- Mechanism: Versioned keys like `home:feed:v1`, `category:{id}:products:page:{n}:v1`.
- Benefit: Avoids stale data bleed during schema changes or feature flags.

### 7. Offline-first Read Order (Data + Images)
- Purpose: Keep UI responsive without connectivity.
- Mechanism: Read cache first (Hive/memory/disk), then network; on failures continue with cached content.
- Benefit: Predictable, low-latency UX under poor or no connectivity.

---

# Eventual Connectivity Strategy

## Design Principles

1. **Graceful Degradation** - App continues working offline for browsing
2. **Clear Communication** - Users know when internet is needed
3. **Zero Data Loss** - Carts and analytics are preserved

**Problem:** Need complete user behavior data even offline

**Solution:** Events queue locally, sync automatically when connected

## Protected Views

-Order Summary: The app shows a message that there is no connection when trying to put an order, and saves it to complete it as soon as the connection is restablished.

![ordsumec](https://github.com/user-attachments/assets/0c242a9e-4af8-4208-8177-49a4d99b175e)


-Orders page: The app shows a message saying there is no internet connection and also shows the orders that are cached.

![ordersec](https://github.com/user-attachments/assets/f9194f25-f87c-4ba6-9d32-a10b226ddd80)

-Order pickup: The app shows a message saying there is no internet connection and that the status of the order will be updated as soon as there is connection again. 

![ordpuec](https://github.com/user-attachments/assets/4fbd889b-c9ae-49d4-95f9-3f27ad9e01af)

---

### **Home Page**
Displays an **offline banner** exclusively on this screen while continuing to render cached content such as **banners, categories, and recommendations**.  
Uses **Hive snapshots** (`home:feed`, `home:layout`, and `home:recommended`) with a *read-before-network* approach for instant offline loading and *persist-after-success* behavior to update cache on successful requests.  
**Images** are cached both in **memory and disk**, allowing the visual content to load even without an internet connection.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bd1633bc-eb62-4a6e-bf09-7a490364c60b" alt="Home Page Screenshot" width="350">
</p>

---

### **Category Products**
Shows an **offline banner** only on this screen and displays the **cached product list** when the network is unavailable or fails.  
Uses **Hive page snapshots** (`category:{id}:products:page:1`) with the same *read-before-network* and *persist-after-success* caching pattern.  
**Images** are cached (memory + disk), and **Add to Cart** continues to work offline to preserve user interaction consistency.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7e28977-726b-47ee-bc8a-d30ca6d3f8f7" alt="Category Products Screenshot" width="350">
</p>

---
### **The login and sign-up**
views were protected, informing users that even without an internet connection, the credentials they entered will be saved.

<p align="center">
<img width="350"  alt="image" src="https://github.com/user-attachments/assets/c74e063d-30a1-4edb-9df0-f5379f9b91d7" />
</p>
<p align="center">
<img width="350"  alt="image" src="https://github.com/user-attachments/assets/8e4172ba-887b-4997-9eae-38becd6d1b85" />
</p>

---
### **Profile Page**
The user is informed that they are viewing saved data. In this context, the profile-picture upload button and the add-funds button are also disabled. 


<p align="center">
<img width="350" alt="image" src="https://github.com/user-attachments/assets/99986302-c8db-4f98-be83-b08728dfa325" />
</p>
<p align="center">
<img width="350" alt="image" src="https://github.com/user-attachments/assets/fbfafcb5-79c4-4d84-a17f-8d0c53c92639" />
</p>
---

# Local Storage Strategy

This application implements a multi-layered caching approach combining **Relational DB (SQLite)** and **Key/Value + File cache (Strategy Cache Context)** to ensure offline functionality and data persistence.

### 1. Order Summary Page

 #### Relational DB (sqflite)
- Saves confirmed orders and items to `orders` and `order_items` tables
- Provides offline retention and enables future order lookups

 #### Key/Value + File Cache (Strategy Cache Context)
- Stores `last_order` for quick access
- Updates `orders_list` via `CacheContext`
- Supports interchangeable strategies: Preferences, File, Memory, and Hybrid
- Enables fast data restoration

### 2. Orders Page

 #### Relational DB (sqflite)
- Persists successfully fetched orders to `orders` table
- Acts as primary fallback on network failures
- Displays offline orders when online fetch fails

#### Key/Value + File Cache (Strategy Cache Context)
- Serves as secondary fallback when DB contains no data
- Uses `orders_list` for offline order display

### 3. Order Pickup Page

 #### Relational DB (sqflite)
- Updates order status (e.g., LISTO/ENTREGADO) in `orders` table
- Persists latest timestamps for status changes

 #### Key/Value Cache (Strategy Cache Context)
- Maintains `last_order` for quick screen reopening
- Ensures continuity during active pickup sessions


### 4. Home and Categories

#### Key/Value (Hive)
- Migrated catalog snapshots to **Hive (catalog box)** with **TTL envelopes** for automatic expiration.
- **Keys:**
  - `home:feed:v1`, `home:layout:v1`
  - `categories:list:v1`
  - `category:{id}:products:page:{n}:v1`
  - `home:recommended:v1`, `category:{id}:recommended:v1`
- **Behavior:**
  - *Read-before-network* for fast offline rendering.
  - *Persist-after-success* to store successful fetches for future offline access.
  - **TTLs:**
    - 30 min → feed, layout, and recommendations  
    - 10 min → category pages



#### File Cache (Images)
- Cached images stored on disk via dedicated cache managers:
  - **Banners:** 7 days → `bannersCache`
  - **Product images:** 2 days → `productImagesCache`
- **Benefits:**
  - Smooth offline image rendering  
  - Reduced network usage and improved loading performance

### 5. profile Page
#### Relational DB (SQLite)
- SQLite stores the latest profile data so the screen can show that cached version when the next API call fails or the device is offline.
- **Benefits:**
 - Ensures consistent profile data in offline mode and prevents redundant network calls while connectivity is recovering, displaying a  “profile saved” snackbar when appropriate.
- **TTl:**
  - No automatic expiration; the record is replaced on the next successful synchronization.

### 5. Session management
#### Key/Value (Hive)
- After a successful login, the access_token and token_type pair is stored in Hive
- **Benefits:**
  - Faster app startup and reduced authentication requests.
- **Porpouse:**
  - Cache credentials to reuse the session without requiring repeated logins.
- **Mechanism:**
  - Encrypted Hive key-value storage with lazy access.
- **TTL:**
  - Permanent until logout or manual data clearing..

# Multi-Threading Strategy

This application leverages Flutter's asynchronous primitives (**Isolate**, **Future**, **Stream**, **async/await**) to maintain UI responsiveness and handle background tasks efficiently.

### 1. Order Summary (order_summary_page.dart)

#### Isolate (compute)
- Subtotal calculation runs in a background isolate using `compute`
- Keeps UI thread responsive while summing potentially large carts
- Uses `FutureBuilder` to render subtotal/total once the isolate returns the result

 #### Future + FutureBuilder
- Currency conversion dialog calls `ExchangeRateService.getRates()` (returns `Future<Map<String,double>>`)
- Displays results with `FutureBuilder`, showing a spinner until rates arrive

 #### Async/await (order creation)
- On "Confirm Order", awaits `CreateOrderUseCase` to create the order
- Navigates to the pickup page on success

### 2. Orders (orders_page.dart)

#### Future with handlers (then/catchError)
- The `_load()` method uses `useCase().then(...).catchError(...)` to fetch user's orders
- Updates loading/error states without `async/await`
- Pull-to-refresh reuses the same loader
- Other actions like "reorder" use `async/await` where appropriate

### 3. Order Pickup (order_pickup_page.dart)

#### Stream + StreamSubscription
- Polling for order status implemented with `Stream.periodic(Duration(seconds: 5))`
- `StreamSubscription` triggers a fetch method on each tick to get the latest order
- Updates UI when status changes

#### Async side-effects
- Uses async calls for brightness boost/restore
- Triggers haptics when the order becomes ready
- Operations don't block the UI

### 4. Home (Recommendations)

#### Future + async/await + handler
- Loads recommendations asynchronously using `Future` and `async/await`, ensuring the main UI thread remains free.
- Wraps potential failures with a **centralized error handler** to display friendly and consistent error messages.
- Implements explicit **loading** and **retry** states to maintain a smooth user experience during network fluctuations.
- Integrates seamlessly with the existing **Strategy Cache Context**, without requiring structural changes to the Home page.

---

### 5. Cart Badge (Home AppBar)

#### Stream
- The cart’s total item count is exposed as a **broadcast stream** and consumed reactively by the AppBar badge.
- Automatically updates in real time as cart operations emit new values, eliminating manual state wiring.
- Ensures **instant, jank-free updates** and keeps the UI **decoupled** from cart internals.
- Scales efficiently as more cart-driven UI elements (e.g., mini-cart, quick actions) are introduced.

---

### 6. Products by Category

#### Isolate (compute)
- Offloads **category filtering** of the complete product list to a background isolate using `compute`.
- Prevents UI hitches on large datasets by running heavy logic off the main thread.
- Uses a **pure, top-level function** with serializable arguments for cross-device safety and performance.
- Returns only the filtered subset to the main isolate, minimizing main-thread processing before rendering.

#### Future + async/await + handler
- Fetches and processes category results asynchronously using `async/await` combined with a **common error handler**.
- Provides **consistent error messages**, structured **loading/retry flows**, and ensures smooth rendering without blocking the UI.

---

### 6. Porfile photo

#### Isolate
- spins up a separate background isolate to read the photo file bytes. This keeps the heavy disk I/O off the main isolate so the UI stays responsive while the photo loads.
-The rest of the logic (fetching profile data, updating state) relies on async/await Futures

---

### 6. Log-In

#### Future
- To repopulate the email and password text controllers, the restored cache is defined as a Future<void> and the method awaits it, allowing the event loop to run while the cached draft is retrieved. Once the future completes, execution resumes on the UI thread and the controllers are populated with the restored values.


---

# Ethical Video

Video:https://youtu.be/FhGIteyzAnY

Canva: https://www.canva.com/design/DAGyHug-65I/Tr6jAFlkRf0RJJ8XcmmB4A/edit?utm_content=DAGyHug-65I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

