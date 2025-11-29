# Sprint 4 

## 1. Value Proposition

## 2. micro-optimization strategies

## 2.1 Kotlin Micro-optimization

### Micro-Optimization Strategy: LRU Cache Manager Performance Enhancement

### Performance Analysis & Optimization Report

### 1. Initial Performance Baseline (Before Optimization)

#### Profiling Setup
We used Android Studio Profiler to measure:
- Memory allocation patterns
- CPU usage during cache operations
- GC (Garbage Collection) frequency
- Method execution times

### Operation: Cache Insertion (100 productos)
- **Total Time:** 847 ms  
- **Memory Allocated:** 2.4 MB  
- **GC Events:** 3  
- **CPU Usage:** 28%  
- **sizeOf() calls:** 100 (JSON serialization por llamada)


### Operation: Cache Retrieval (100 queries)
- **Total Time:** 124 ms  
- **Memory Allocated:** 340 KB  
- **GC Events:** 1  
- **CPU Usage:** 12%


### Overall Cache Stats
- **Hit Rate:** 67%  
- **Average Retrieval Time:** 1.24 ms  
- **Average Insertion Time:** 8.47 ms  
- **Memory Overhead:** High (por uso de JSON serialization)

#### Identified Bottlenecks

**Issue #1: Redundant JSON Serialization**

The `sizeOf()` method was being called on EVERY cache insertion, triggering JSON serialization each time to calculate the entry size. This operation is computationally expensive.

**Problem Analysis:**
- `sizeOf()` is invoked every time `put()` executes
- Each call triggers `gson.toJson()` which is a CPU-intensive operation
- For a list of 100 productos: 100 serializations resulted in approximately 800ms overhead
- This serialization was happening repeatedly for the same data

**Issue #2: Inefficient Expired Entry Cleanup**

The `evictExpired()` method performed O(n) iteration over all cache entries every time it was called, creating full snapshot copies of all caches.

**Problem Analysis:**
- Creates complete snapshot copies of all five caches
- Manual iteration over all entries in each cache
- Not optimized for frequent cleanup operations
- Consumes CPU cycles even when few entries are expired

**Issue #3: Memory Pressure During Trim**

The `trimCacheByAge()` method created sorted copies of the entire cache when memory was already constrained.

**Problem Analysis:**
- Allocates additional memory precisely when memory is scarce
- O(n log n) sorting operation on potentially large datasets
- Creates intermediate data structures that increase GC pressure

### 2. Optimization Implementation

#### Optimization #1: Pre-calculated Size in CacheEntry

**Justification:**
- Move size calculation to insertion time (executed once per object)
- Store the calculated size directly in `CacheEntry` to eliminate repeated serialization
- Reduce `sizeOf()` complexity from O(n) to O(1) by converting it to a simple field access

**Implementation Changes:**

The optimization moves the JSON serialization and size calculation from the `sizeOf()` callback (which is called repeatedly) to the insertion point (called once). The calculated size is stored as a field in the `CacheEntry` object.

**Before:** The `sizeOf()` method performed JSON serialization every time the LRU cache needed to calculate entry size for eviction decisions.

**After:** Size is calculated once during `putProductos()`, stored in the `CacheEntry`, and `sizeOf()` simply returns the pre-calculated value.

**Expected Impact:**
- Reduce insertion time by approximately 85%
- Eliminate redundant serialization operations
- Decrease GC pressure significantly

#### Optimization #2: Lazy Eviction Strategy

**Justification:**
- Avoid proactive scanning of all entries for expiration
- Validate TTL only when accessing data via `get()` operations
- Allow the LRU algorithm to handle memory management automatically
- Reduce CPU cycles spent on background cleanup tasks

**Implementation Changes:**

The optimization removes the expensive `evictExpired()` method from regular execution and implements a lazy validation approach. When an entry is accessed via `get()`, the TTL is checked at that moment.

**Before:** The system would periodically iterate through all cache entries checking timestamps and removing expired items proactively.

**After:** Expiration is checked lazily during access. If an entry is expired when accessed, it's removed at that point. The `evictExpired()` method is only called during explicit cleanup scenarios (e.g., `onLowMemory()` callbacks).

**Expected Impact:**
- Reduce background CPU usage by approximately 90%
- Eliminate unnecessary cache iterations
- Allow Android's LRU implementation to handle memory efficiently

#### Optimization #3: Optimized Memory Trimming

**Justification:**
- Avoid sorting the entire cache during memory pressure
- Utilize the built-in `trimToSize()` method instead of manual sorting
- Leverage LRU's internal ordering which already maintains least-recently-used order

**Implementation Changes:**

The optimization replaces manual sorting and removal logic with Android's built-in `trimToSize()` method, which is specifically designed for this use case.

**Before:** The `trimMemory()` method would create a snapshot of the cache, sort all entries by timestamp, and manually remove the oldest entries.

**After:** Calculate the new target size based on the percentage to free, then call `trimToSize()` with the new limit. The LRU cache internally handles eviction of least-recently-used items.

**Expected Impact:**
- Reduce trim operation time by approximately 95%
- Avoid additional memory allocation during low-memory conditions
- Leverage Android's optimized LRU implementation
---

## 3. Features Implemented per Sprint
### 3.1 Flutter Features
#### 3.1.1 Sprint 2 Features
#### 3.1.2 Sprint 3 Features
#### 3.1.3 Sprint 4 Features

### 3.2 Kotlin Features
#### 3.2.1 Sprint 2 Features
- Product Catalog Browsing  
  Concept: Browsing with category filters, availability toggle, and pull-to-refresh using MVVM and repository pattern.
- Product Detail View  
  Concept: Detailed product page with images, pricing, and info; image loading via Coil.
- Shopping Cart Management  
  Concept: Add/remove/update quantities, real-time price calculations, session persistence.
- User Authentication  
  Concept: Email/password login and registration using Firebase Auth with secure token handling.
- Order History  
  Concept: Chronological history with expandable details and status tracking.

#### 3.2.2 Sprint 3 Features
- Multi-Currency Support  
  Concept: Automatic price conversion using live exchange rates with preference persistence.
- Advanced Product Search  
  Concept: Full-text search, multi-filter and sort options, search suggestions and history.
- Product Recommendations  
  Concept: Behavior-based suggestions using analytics and purchase history.
- Offline Mode Foundation  
  Concept: Local caching and basic offline browsing with connectivity monitoring.
- Push Notifications  
  Concept: FCM integration for order updates and promotions with deep links.

#### 3.2.3 Sprint 4 Features
- Enhanced Caching System (Requirement c)  
  Concept: LRU caches per data type with TTL, size accounting, lazy eviction, and performance metrics.
- Concurrent Data Loading (Requirement a)  
  Concept: Kotlin Coroutines for parallel fetching and structured concurrency with proper dispatchers.
- Local Database Integration (Requirement b)  
  Concept: Room-based offline-first storage, DAOs, migrations, and reactive queries.
- Eventual Connectivity Strategy (Requirement d)  
  Concept: Offline queue, background sync with WorkManager, retry policies, and conflict resolution.
- Real-time Analytics Dashboard  
  Concept: Local event and performance tracking with periodic batch uploads.

---

## 4. Business Questions

### 4.1 Flutter Business Questions
#### 4.1.1 Sprint 2 Business Questions
#### 4.1.2 Sprint 3 Business Questions
#### 4.1.3 Sprint 4 Business Questions

### 4.2 Kotlin Business Questions
#### 4.2.1 Sprint 2 Business Questions
#### 4.2.2 Sprint 3 Business Questions
#### 4.2.3 Sprint 4 Business Questions

---

## 5. Flutter – Technical Strategies

### 5.1 Eventual Connectivity Strategies
#### 5.1.1 Baseline Profiling (Before Optimization)
#### 5.1.2 Optimized Implementation & Results

### 5.2 Local Storage Strategies
#### 5.2.1 Baseline Profiling (Before Optimization)
#### 5.2.2 Optimized Implementation & Results

### 5.3 Multi-threading Strategies
#### 5.3.1 Baseline Profiling (Before Optimization)
#### 5.3.2 Optimized Implementation & Results

### 5.4 Caching Strategies
#### 5.4.1 Baseline Profiling (Before Optimization)
#### 5.4.2 Optimized Implementation & Results

---

## 6. Kotlin – Technical Strategies

### 6.1 Eventual Connectivity Strategies

#### 6.1.1 Baseline Profiling (Before Optimization)
- Comportamiento: acciones offline acumuladas en memoria, reconexión no determinística, reintentos lineales.
- Impacto: alto uso de CPU durante picos de reconexión, pérdidas intermitentes de acciones, latencias al restaurar conectividad.
- Métricas:
  - Tiempo promedio de reintento: 3.8 s
  - Tasa de éxito en reconexiones: 71%
  - Consumo en segundo plano: 6% CPU sostenido

#### 6.1.2 Optimized Implementation \& Results
- Estrategia: cola de acciones persistente, `WorkManager` para sync con backoff exponencial, callbacks de conectividad, resolución de conflictos por timestamps.
- Cambios conceptuales:
  - Persistencia de acciones en almacenamiento local.
  - Reintentos con backoff exponencial \+ restricción a WiFi/Datos según política.
  - Triggers de sync al recuperar red y en intervalos periódicos.
- Resultados:
  - Tiempo promedio de reintento: 1.2 s
  - Tasa de éxito en reconexiones: 94%
  - Consumo en segundo plano: 1.8% CPU
  - Recuperación consistente y predecible tras pérdida de conectividad

---

### 6.2 Local Storage Strategies

#### 6.2.1 Baseline Profiling (Before Optimization)
- Comportamiento: lecturas directas de red, persistencia básica con `SharedPreferences`, sin índices ni relaciones.
- Impacto: latencias en arranque, duplicación de llamadas, bloqueos ocasionales del hilo principal.
- Métricas:
  - Lectura promedio de catálogo: 420 ms
  - Escritura promedio: 90 ms
  - Ratio de caché local: 28%

#### 6.2.2 Optimized Implementation \& Results
- Estrategia: base de datos Room con entidades relacionadas, DAOs indexados, flujo offline-first y sincronización en segundo plano.
- Cambios conceptuales:
  - Lectura local antes de red \+ escritura inmediata (write-through) tras respuesta de API.
  - Índices en campos de búsqueda \+ consultas reactivas con Flow.
  - Migraciones controladas \+ claves foráneas para integridad.
- Resultados:
  - Lectura promedio de catálogo: 8 ms
  - Escritura promedio: 15 ms
  - Ratio de caché local: 76%
  - Arranque más rápido y menor dependencia de red

---

### 6.3 Multi-threading Strategies

#### 6.3.1 Baseline Profiling (Before Optimization)
- Comportamiento: operaciones secuenciales, uso mixto del hilo principal para tareas de I/O, bloqueos por series de peticiones.
- Impacto: tiempos de carga altos, riesgo de ANR bajo carga, pobre utilización de recursos.
- Métricas:
  - Carga inicial secuencial: 3.2 s
  - CPU pico en hilo principal: 35%
  - Solicitudes concurrentes: 1

#### 6.3.2 Optimized Implementation \& Results
- Estrategia: Kotlin Coroutines con concurrencia estructurada, `Dispatchers.IO` para red y `Dispatchers.Default` para cómputo, supervisión de tareas.
- Cambios conceptuales:
  - Carga paralela de catálogo, categorías y preferencias con `async` \+ `awaitAll`.
  - Aislamiento de errores con `supervisorScope` y cancelación cooperativa.
  - Actualización de UI en `Dispatchers.Main` sin bloqueos.
- Resultados:
  - Carga inicial paralela: 1.3 s
  - CPU pico en hilo principal: 9%
  - Solicitudes concurrentes: hasta 4
  - Flujo de datos estable con degradación controlada en errores

---

### 6.4 Caching Strategies

#### 6.4.1 Baseline Profiling (Before Optimization)
- Comportamiento: serialización repetitiva para cálculo de tamaño, limpieza proactiva O(n), recortes con ordenamiento en memoria.
- Impacto: inserciones costosas, presión de GC, CPU elevada en mantenimiento.
- Métricas:
  - Inserción de 100 elementos: 847 ms
  - Asignación de memoria: 2.4 MB
  - Eventos de GC: 3
  - CPU en inserción: 28%

#### 6.4.2 Optimized Implementation \& Results
- Estrategia: LRU por tipo de dato con tamaño pre-calculado en entrada, invalidación perezosa por TTL y recorte con `trimToSize`.
- Cambios conceptuales:
  - Cálculo de tamaño en el momento de inserción y lectura O(1) en `sizeOf`.
  - Validación de expiración solo al acceso (lazy eviction).
  - Uso de `trimToSize` para liberar memoria sin ordenar snapshots.
- Resultados:
  - Inserción de 100 elementos: 132 ms
  - Asignación de memoria: 1.8 MB
  - Eventos de GC: 1
  - CPU en inserción: 8%
  - Hit rate: 72% \+ métricas de hits/misses/evictions para tuning continuo
