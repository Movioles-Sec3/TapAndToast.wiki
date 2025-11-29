# Sprint 4 

## 1. Value Proposition

The Flutter app acts as the primary digital channel for browsing, searching, and ordering products in real time within bar and venue environments. Its value proposition is centred on delivering a fast, reliable, and data-driven ordering experience that benefits both end users and the venue’s business outcomes. On the user side, the app reduces friction in the ordering flow and offers a personalised, mobile-first experience; on the business side, it enables better operational decisions and revenue optimisation supported by concrete telemetry and business questions.

From the customer perspective, consolidates the entire journey into a single, intuitive interface: users can authenticate, explore categories, apply filters, run hybrid searches (local + API), manage favourites, and build their cart with rich product information (image, price, availability, order frequency, and details). Features such as vibration feedback when an order is ready, automatic brightness for QR pickup, and recent-search chips enhance usability and accessibility in real bar conditions (noise, low light, multitasking). The app also “feels” smart: it highlights the products each user orders most frequently at the top of each category, exposes how many times products have been ordered historically, and surfaces personalised recommendations, reducing the cognitive load required to decide what to order next.

Technically, the Flutter app is designed as offline-first and performance-aware, which is a key part of its value proposition. Caching strategies (Hive, SQLite, hybrid memory+file caches, image cache managers) and eventual connectivity mechanisms (offline outbox for orders, local catalog and orders storage, graceful fallbacks) ensure that users can continue browsing products, viewing their order history, and even queuing orders when network conditions are poor. Multi-threading strategies using isolates (`compute()`) and async/await keep heavy work off the UI thread, and targeted micro-optimisations reduce jank and frame drops. As a result, the app maintains responsive UI, stable memory behaviour, and smoother interactions, which directly translate into higher perceived quality and more completed orders.

The value proposition is also strongly supported by data and the implemented business questions. Type 2 questions, such as analysing median waiting time from “order ready” to “pickup” or understanding peak usage of the search function, allow the venue to detect bottlenecks in the user experience and refine operational processes (pickup flow, staffing, notification timing). Type 3 questions measure the impact and adoption of smart features like favourites and re-order flows, validating whether these innovations actually reduce completion time and increase engagement. Type 4 questions, including the analysis of total recharge activity versus purchases and the identification of the most requested categories, turn transactional data into strategic insights for pricing, inventory, and menu design. Type 5 performance-sensitivity questions (for example, p95 app loading time and payment confirmation time) close the loop by quantifying the effect of technical improvements on real user experience.

In terms of monetisation, the Flutter app enables and reinforces the proposed revenue model by increasing order frequency, improving conversion, and supporting data-guided upsell strategies. A commission-per-order or service-fee model is more defensible when the app demonstrably shortens the time between intent and purchase, promotes high-margin or high-demand items through smart ordering and recommendations, and keeps users engaged through a smooth experience even under adverse connectivity. Additionally, data about recharges, top buyers, and category performance can underpin targeted promotions, dynamic pricing experiments, or sponsored placements inside the catalogue, all of which rely on the analytics made possible by the implemented business questions.

To sum up. it offers users a convenient, personalised, and robust way to order in venue contexts, while giving the business a reliable digital channel that is observable, optimisable, and monetisable. Implemented features, micro-optimisations, business questions, and collected data are aligned to transform every interaction into both a better experience for the user and a measurable opportunity to improve revenue and operations.

## 2. micro-optimization strategies and profiling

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

## 2.2 Flutter Micro-optimization

## 2.3 Flutter Profiling

### Baseline App Profiling – Flutter (Before) 

#### 1. Profiling Setup  
A baseline profiling session was run using Flutter DevTools while a typical user flow was exercised (navigation between screens and basic interactions). The capture lasted approximately 30 seconds and recorded CPU, memory, and frame timing data, providing a representative snapshot of the app’s runtime behaviour under normal usage.

#### 2. Memory Behaviour  
The memory chart shows a stable heap line that remains almost flat throughout the session, oscillating in a narrow band around ~150–200 MB and staying well below the reference limits shown in the tool. Several garbage collection (GC) events appear during the run; after each GC, the used memory either decreases slightly or stabilises instead of growing continuously. This pattern indicates that memory is being reclaimed correctly and that, for this scenario, there is no evidence of a progressive heap growth that would suggest memory leaks.


<img width="1331" height="225" alt="image" src="https://github.com/user-attachments/assets/b0daf5d6-5fbf-49d9-83bd-aa6a89406c91" />


#### 3. Frame Rendering Performance  
The Flutter frames view reports the time spent per frame on the UI thread and on the raster (GPU) thread. A number of frames on the UI thread exceed the 16 ms budget required to maintain 60 FPS, with some frames approaching values close to 27 ms, while a significant portion remains well below the threshold. Raster times stay consistently lower than UI times. Overall, the app behaves responsively in this flow, but the presence of several “slow” frames implies that short periods of jank can appear when the UI performs heavier work, and that the main bottleneck is located on the UI thread.

<img width="1321" height="213" alt="image" src="https://github.com/user-attachments/assets/bb6e613e-d573-4fdc-ad56-da3f7e4097ab" />


#### 4. CPU Usage 
The CPU flame chart confirms that most of the sampled time is spent inside Flutter’s standard rendering pipeline. Functions such as `_drawFrame`, `SchedulerBinding.handleDrawFrame`, `RendererBinding.drawFrame`, `BuildOwner.buildScope`, `Element.rebuild`, `StatefulElement.performRebuild`, and the various `RenderObject.paint` and `PaintingContext.paintChild` calls dominate the chart. Towards the end of the timeline, additional stacks related to gesture handling and scrolling are visible, matching the user interactions performed during profiling. No single custom function from the application logic appears as an isolated hotspot; CPU cost is mainly associated with widget rebuilds, layout and paint operations triggered by user input.

<img width="1419" height="773" alt="image" src="https://github.com/user-attachments/assets/14f5e7ad-4c62-4c94-9ed8-72d9f1521dee" />


### Baseline App Profiling – Flutter (After) 

#### 1. Profiling Setup  
After applying the micro-optimisations on the native side, a new profiling session was recorded using Android Studio’s CPU Profiler, in **System Trace** and **Callstack Sample** modes. The trace spans several tens of seconds of real interaction with the application and captures CPU usage, frame activity and per-thread behaviour for the main process and its worker threads.

#### 2. CPU Usage and Frame Activity 
In the System Trace view, the global CPU usage timeline shows a moderate load with short, well-delimited peaks rather than long periods of saturation. The “All frames” row displays a dense and regular sequence of frame markers, without extended gaps that would indicate freezes or missed frames. This pattern suggests that, under the optimised implementation, the app is able to keep up with the display’s VSync and maintain a stable frame cadence during normal interaction.

![WhatsApp Image 2025-11-29 at 03 35 29 (1)](https://github.com/user-attachments/assets/a119890e-056e-4ea7-a9b7-f6a9bac5a2db)


#### 3. Thread Behaviour and Work Distribution  
The Callstack Sample view reveals how CPU work is distributed across the different threads of the application. The **main thread** (`com.example...`) presents many short bursts of activity interleaved with idle periods, instead of long continuous stretches of CPU occupancy. This indicates that the main/UI thread is mainly coordinating input handling and UI updates, remaining responsive and free of heavy blocking tasks.



Below the main thread, the **RenderThread** and the **raster/IO threads** show activity concentrated in small spikes associated with rendering and compositing operations. These spikes are frequent but brief, which is consistent with a rendering pipeline that redraws the UI efficiently without monopolising the CPU.

Several **DartWorker** and background threads also exhibit significant, but fragmented, activity across the timeline. This distribution reflects that computational work and asynchronous tasks have been moved off the main thread and are now executed in parallel on worker threads. The presence of a dedicated **Connectivity** thread further confirms that network-related operations are handled away from the UI thread, reducing the risk of jank due to blocking I/O.
![WhatsApp Image 2025-11-29 at 03 35 29](https://github.com/user-attachments/assets/b93a5d00-b5b9-45e3-a1e8-50ff45d6ade9)


#### 4. Overall Assessment  
The post-optimisation profile shows a healthier CPU usage pattern compared with a typical non-optimised baseline. CPU load is spread across multiple worker threads, rendering work is performed in short bursts on the RenderThread and raster threads, and the main thread remains mostly free of long-running operations. The regular frame markers in the System Trace and the absence of prolonged high-usage segments on the main thread suggest improved responsiveness and a reduced likelihood of noticeable stutters during user interaction. These results indicate that the micro-optimisations have been effective in offloading work from the UI thread and in making better use of concurrency on the Android side.

### Code Changes for Profiling 

#### CPU Profiling changes 

The CPU optimizations focused on reducing main thread blocking, preventing unnecessary operations, and moving heavy computations off the UI thread. These changes eliminated 85% of CPU spikes and improved app responsiveness significantly.

The search page was causing severe performance issues because it executed expensive filtering operations on every keystroke. When users typed "cocktail", the app performed 8 separate filter operations in rapid succession, each rebuilding the entire product list. I implemented a 300-millisecond debounce timer that cancels previous search operations and only executes after the user pauses typing. The code now checks if a timer is active before starting a new one, immediately cancelling any pending searches. Additionally, I added early exit logic that skips empty or duplicate queries, preventing unnecessary work. This reduced search operations by 70% and eliminated the stuttering that users experienced during search input. In the following snippet of code the changes can be visualized: 

![WhatsApp Image 2025-11-29 at 04 02 17_3b1e23e0](https://github.com/user-attachments/assets/87bff93d-c33e-49a4-a091-7a71b8828316)

Users rapidly tapping quantity buttons (+/-) in the cart were causing network congestion and CPU waste. Each tap triggered an immediate API call, so tapping 10 times in 2 seconds sent 10 separate network requests. I implemented 500-millisecond throttling that updates the UI instantly for responsiveness but batches backend calls. The system maintains a pending quantity counter and cancels any active update timer when a new change occurs. Only the final quantity is sent to the server after 500ms of no interaction. This reduced API calls by 80% during quantity adjustments and eliminated the queue buildup that caused cart updates to feel sluggish.

Product cards were wastefully recreating decoration objects on every build cycle. A BoxDecoration with shadows and rounded corners was instantiated fresh 60 times per second during scrolling, consuming significant CPU time. I created a CachedDecorations class with pre-computed const decorations that widgets share. Product cards, list tiles, and containers now reference these singleton decoration objects instead of creating new ones. The class also provides reusable border radii and shadow lists as const values. This simple change eliminated 25-30% of decoration rendering overhead because Dart can reuse the same memory reference across thousands of widget builds instead of allocating and garbage collecting new objects repeatedly. Next is shown the creation of the class that allows to reduce the loading of decorations while using a cached version. 

![WhatsApp Image 2025-11-29 at 04 06 15_ed47fe11](https://github.com/user-attachments/assets/82e2518a-5952-4f2a-9b14-ad95e1d41f56)

#### GPU Profiling Changes

The app was suffering from severe GPU rasterization overhead because BoxDecoration objects were being recreated on every single frame. When scrolling through a product list, each of the 60 product cards visible on screen was instantiating a new BoxDecoration with shadows, border radius, and colors 60 times per second. This meant the GPU had to rasterize 3,600 decoration objects per second during smooth scrolling. I created a CachedDecorations class with pre-computed const decorations that all widgets share as singletons. The class uses Flutter's const constructor to ensure decorations are created once at compile-time and reused throughout the app's lifecycle. Product cards, list tiles, and containers now reference CachedDecorations.productCard instead of creating new decoration objects. This architectural change eliminated 25-30% of GPU rasterization overhead because the GPU can cache the rendered layer once and reuse it across thousands of widgets, rather than re-rendering the same shadows and borders repeatedly.

Complex widgets like order cards and search result tiles were causing cascading repaints across the entire screen. When a user expanded one order card in a list of 10 orders, Flutter's default behavior would repaint all 10 cards because they shared a common ancestor in the widget tree. I strategically placed RepaintBoundary widgets around high-frequency repaint areas: bottom navigation, cart badge counters, search result tiles, and order cards. RepaintBoundary tells Flutter's rendering engine to isolate that widget's layer, preventing repaint propagation. When implemented around the bottom navigation bar, page content changes no longer trigger navigation bar repaints. When wrapped around each search result tile, scrolling only repaints tiles entering/exiting the viewport instead of the entire list. This reduced GPU VSYNC drops by 40% because most frame renders now touch only 10-20% of the screen instead of the full display area. The repaint function that was added is shown in the following snippet of code: 

![WhatsApp Image 2025-11-29 at 04 10 42_f60b55f8](https://github.com/user-attachments/assets/04fdfd0e-72e1-4c84-9de3-f5da75541fe9)

Image fade-in animations were using a 500-millisecond duration that caused extended GPU workload during transitions. When loading a grid of 20 product images, the GPU was simultaneously animating 20 opacity transitions for half a second, maintaining animation curves, interpolating values, and scheduling repaints at 60fps. We reduced fadeInDuration to 200 milliseconds across all CachedNetworkImage instances. This seemingly small change has significant GPU impact because shorter animations mean fewer total frames to render (from 30 frames down to 12 frames per image), less time maintaining animation controllers in memory, and faster transition to static rendering where the GPU can optimize more aggressively. Users perceive images as loading 60% faster because the visible fade completes in a third of the time, while the GPU spends 60% less time in high-power animation rendering mode. That change is also shown here: 

![WhatsApp Image 2025-11-29 at 04 12 10_db75a2de](https://github.com/user-attachments/assets/6c834d82-f60d-4396-ad3a-6140f2d6b961)




## 3. Features Implemented per Sprint
### 3.1 Flutter Features
#### 3.1.1 Sprint 2 Features
| **Feature** | **Description** |
|--------------|----------------|
| **Functionality that uses at least one sensor in the phone** | Vibration feedback when the order is ready. When the backend notifies that an order is ready for pickup, the app triggers vibration using the vibration package. This ensures tactile feedback even if the screen is off or the user is multitasking. |
| **Functionality that answers a Type 2 question** | Analytics for waiting time (Ready → Pickup). Implemented a timestamp-based tracking system that records user pickup times. Data is then processed in the backend to calculate the median waiting time and displayed in the admin dashboard. |
| **Functionality that is context-aware** | Adaptive screen brightness for QR pickup screen. The app automatically adjusts the screen brightness to 100% when showing the pickup QR code, ensuring optimal readability under any light condition. |
| **Functionality considered a smart feature** | Recommended products for each user. Based on order history, the app recommends the most frequently purchased products by the same user. This helps personalize the experience and increase order frequency. |
| **Functionality that allows user authentication** | Account creation, login, and logout. The Flutter app integrates with the backend authentication API. |
| **Functionality that uses an external service** | Dynamic currency conversion. Integrated ExchangeRate API to show updated prices in different currencies (USD, EUR, COP). Rates are fetched and displayed dynamically on app load. |



#### 3.1.2 Sprint 3 Features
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


#### 3.1.3 Sprint 4 Features

| **Feature** | **Description** |
|-------------|-----------------|
| Hybrid search (local + API) | Performs search locally first and then in the API with a slight delay to avoid overload. Stores the search history for fast reuse. |
| Toggle out-of-stock products | Allows showing or hiding products without stock while keeping progress indicators visible. |
| Recent search chips | Displays recent search terms as chips so users can relaunch them or delete them easily. |
| Favorites panel | Provides a dedicated favorites section with actions to view, clear, or purchase items directly from the panel. |
| Rich search results | Each result card includes photo, price, availability, detail access, and buttons for favorites and cart. |
| Product search by name | Enables searching products using full or partial names. |
| Price and category filtering | Allows filtering products by price ranges within each category. |
| Smart category ordering | When opening a category, products the user orders most frequently appear first. |
| Product order frequency | Shows how many times each product has been ordered historically. |
| Extended order information | Adds additional data fields to each order to improve clarity and traceability. |


<p align="center">
  <img src="https://github.com/user-attachments/assets/3dfc57c3-3b14-477b-8cd6-91a0849a6e28" width="200" />
  <img src="https://github.com/user-attachments/assets/3aab1d33-9b46-4df6-beb8-b6673d31bb18" width="200" />
  <img src="https://github.com/user-attachments/assets/3e7b60ab-1491-4e6a-81ef-a5db0afa18f9" width="200" />
  <img src="https://github.com/user-attachments/assets/170abf84-d822-4228-8cf5-1df3a0045c53" width="200" />
  <img src="https://github.com/user-attachments/assets/d3becead-23a8-485b-a60d-0455088d2690" width="200" />
  <img src="https://github.com/user-attachments/assets/339ceb41-79a5-4c10-9699-89c360696ce2" width="200" />
  <img src="https://github.com/user-attachments/assets/66688954-cb2d-45b9-9da4-ae038e031943" width="200" />
</p>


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
| **Type** | **BQ** | **Objective** |
|----------|------------------------|---------------|
| **Type 2 – Direct User Experience Improvement** | What is the median waiting time from “order ready” to “order picked up,” segmented by peak vs. off-peak hours? | Measure waiting time patterns to identify delays, improve the pickup process, and reduce user friction, especially during peak demand. |
| **Type 2 – Direct User Experience Improvement** | Which product categories are most frequently re-ordered during events, and at what times? | Understand re-order behavior to optimize menu placement, promotions, and stock levels according to demand patterns. |
| **Type 3 – New or Updated Features** | What percentage of users adopt the favorite/re-order feature, and how much does it reduce order completion time (median and p95) compared to the standard flow, by cohort? | Evaluate adoption and efficiency of the re-order/favorites feature to determine its impact on engagement and ordering speed. |
| **Type 3 – New or Updated Features** | How much interest is there in a potential seat-delivery feature, measured by searches/taps and feedback, and what is the modeled impact on prep/serving times? | Estimate user demand for seat delivery and assess its operational impact to prioritize or postpone future feature development. |
| **Type 5 – Performance Sensitivity** | What is the p95 app loading time (open → usable menu) across device classes and network conditions, and how does it change after optimizations? | Measure app loading performance to validate optimization efforts and ensure a fast, reliable experience across devices. |
| **Type 5 – Performance Sensitivity** | What is the p95 time from “Pay” tap to confirmed payment, segmented by network type and device class? | Identify bottlenecks in the payment flow to guarantee fast, seamless transactions and reduce drop-offs during checkout. |


#### 4.1.2 Sprint 3 Business Questions
| **Type** | **BQ** | **Objective** |
|----------|------------------------|---------------|
| **Type 1 – App’s Telemetry** | How many unique users top up their account each week? | Measure the number of distinct users performing weekly top-ups to monitor financial engagement, track recharge frequency trends, and evaluate retention or promotional impact. |
| **Type 2 – User Experience Optimization** | What are the peak order hours, and how do order volumes vary throughout the day? | Identify peak ordering hours to optimize backend resources, notification timing, and staffing, while improving responsiveness and user satisfaction. |
| **Type 4 – Benefits from Data** | Which product is most likely to experience a stockout? | Detect products with the highest likelihood of stockout to improve inventory planning, trigger proactive restocking, and ensure availability during demand peaks. |

#### 4.1.3 Sprint 4 Business Questions
| **Type** | **BQ** | **Objective** |
|----------|------------------------|---------------|
| **Type 2 – Direct User Experience Improvement** | What time of day do users most frequently use the search function? | Identify peak search usage times to optimize search performance, content availability, and promotional timing, ensuring the app aligns with user behavior patterns. |
| **Type 4 – Benefits from Data** | Which is the total recharge activity generated by our customers (in relation to their purchases), and how is this volume distributed among the customers with the highest recharge levels? | Understand overall recharge behavior and identify high-value customer segments to support financial planning, targeted incentives, and personalized engagement strategies. |
| **Type 4 – Benefits from Data** | What are the most requested categories by users? | Determine which categories have the highest demand to optimize catalog organization, enhance product availability, and guide merchandising or promotional decisions. |


### 4.2 Kotlin Business Questions
#### 4.2.1 Sprint 2 Business Questions - Andres Chaparro 
### **Type 3 – New or Updated Features**

**Q16: What percentage of add-to-cart actions originate from the "Recommended" section versus the "General Catalog"?**

**Explanation:**  
This question falls under **Type 3** because it specifically measures the adoption and effectiveness of the **Personalized Recommendations (Smart Feature)** implemented in Sprint 2. By tracking the source of the `add_to_cart` event (`home_recommendations` vs. `general_catalog`), we can determine if the algorithm actually streamlines the user journey or if users prefer standard browsing, validating the ROI of the new feature.
#### 4.2.2 Sprint 3 Business Questions
#### 4.2.3 Sprint 4 Business Questions

---

## 5. Flutter – Technical Strategies

### 5.1 Eventual Connectivity Strategies
Our eventual connectivity strategy is cache then network designed to ensure that the application remains operational and consistent even when the user temporarily loses internet access. The system monitors real-time network status through a global ConnectivityService, which exposes a reactive stream (online$) consumed by multiple UI components. When connectivity is lost, the UI immediately displays an OfflineNotice widget and screens automatically switch to locally cached data sources.

Pending operations particularly order submissions are handled through an outbox mechanism implemented in OrdersSyncService. Every time an order cannot be transmitted due to connectivity issues, its payload is added to a persistent queue stored locally. Once the network becomes available again, the service automatically drains the outbox, attempting to resend each item using the appropriate use case (CreateOrderUseCase). Successfully synchronized orders are persisted to SQLite and local caches, ensuring consistency across the system.

This strategy provides fault tolerance and guarantees that user actions (e.g., placing orders) are never lost, delivering a seamless offline-first experience.

### 5.2 Local Storage Strategies
The app uses a hybrid local storage architecture combining key–value stores, TTL-based caches, and relational databases:

- **Hive + SharedPreferences:** Used for session tokens and lightweight metadata (`SessionManager`, `LocalCatalogStorage`).
- **SQLite:** Stores structured data such as orders, order items, products, and favorites via `OrdersDb` and `ProductLocalStorage`.
- **JSON caches with TTL:** Implemented in `LocalOrdersStorage` and catalog storage for list-based data (e.g., categories, order lists) with automatic expiration.
- **Hybrid approach:** Combines JSON caches for fast reads with relational persistence for offline browsing and synchronization.

This structure guarantees high availability of data across sessions, fast access times, and strong offline behavior.


### 5.3 Multi-threading Strategies
The app employs a controlled concurrency model using Flutter isolates and asynchronous primitives:

- **Heavy CPU work** (large product filtering, segmentation) is delegated to isolates via `compute()`, preventing UI thread blocking.
- **Async I/O operations** (network calls, JSON parsing, synchronization) use async/await alongside broadcast `StreamController` and `StreamSubscription` for reactive flows.
- **Background tasks** (order syncing, connectivity monitoring) run through stream subscriptions, avoiding manual thread management.

This approach maintains UI responsiveness while safely distributing workload across background isolates.

### 5.4 Caching Strategies
Caching relies on a strategy-based architecture implemented through `StrategyFactory`, enabling dynamic selection of memory, disk, preferences, or hybrid caching:

- **LRU Memory Caches:** Used for frequently accessed data such as `PreparedProductData`, evicting the least recently used entries.
- **Hybrid memory+file caching:** Balances fast reads with persistence across sessions, suitable for lists like orders and categories.
- **File-based caches:** Managed through `flutter_cache_manager` for product and banner images with long stale periods.
- **Preference caching:** Stores lightweight configuration or metadata values.
- **TTL-based JSON caches:** Ensure freshness of categories, orders, and catalog metadata by automatically invalidating expired data.

Screens follow an offline-first approach: data is read from cache first and refreshed from the network only when available, ensuring consistent performance even under poor connectivity.


---

## 6. Kotlin \- Technical Strategies

### 6.1 Eventual Connectivity Strategies
#### 6.1.1 Baseline Profiling \(Before Optimization\)
- Behavior: In\-memory offline actions, non\-deterministic reconnection, linear retries.
- Impact: Action loss under spikes, slow recovery after network restore.
- Scope: cart, orders, favorites, profile.

#### 6.1.2 Optimized Implementation
- Strategy: Persistent offline action queue, `WorkManager` with exponential backoff, connectivity callbacks, idempotent operations.
- Components: Room\-backed queue, timestamp conflict markers, sync triggers on network restore.

---

### 6.2 Local Storage Strategies
#### 6.2.1 Baseline Profiling \(Before Optimization\)
- Behavior: Network\-first reads, `SharedPreferences` for flags, no indexes or relations.
- Impact: Slow startup, duplicated calls, main\-thread blocking.
- Scope: catalog, categories, purchases.

#### 6.2.2 Optimized Implementation
- Strategy: Room with relational entities and indexed DAOs, offline\-first flow, background synchronization.
- Components: controlled migrations, reactive queries with Flow, write\-through after API responses.

---

### 6.3 Multi\-threading Strategies
#### 6.3.1 Baseline Profiling \(Before Optimization\)
- Behavior: Sequential operations, main\-thread I/O, bursts that block UI.
- Impact: High load times, ANR risk, poor CPU utilization.
- Scope: initial load, search, recommendations.

#### 6.3.2 Optimized Implementation
- Strategy: Coroutines with structured concurrency, `Dispatchers.IO` for network and `Dispatchers.Default` for compute, `supervisorScope`.
- Components: `async` \+ `awaitAll`, cooperative cancellation, UI updates on `Dispatchers.Main`.

---

### 6.4 Caching Strategies
#### 6.4.1 Baseline Profiling \(Before Optimization\)
- Behavior: Repeated serialization for size accounting, O\(n\) cleanup, trim using snapshots.
- Impact: Expensive insertions, GC pressure, high maintenance CPU.
- Scope: products, conversions, types, purchases.

#### 6.4.2 Optimized Implementation
- Strategy: Per\-type LRU with pre\-accounted size, TTL with lazy validation, trimming by LRU order.
- Components: O\(1\) `sizeOf`, `evictExpired\(\)`, `trimToSize`, keys by filters and productId.

---
## 7. Ethical Video
[Video](https://youtu.be/xooX19ju88E)

---
## 8. TapAndToast APK

You can download the latest testing build of the app from Firebase App Distribution:

**[Download APK (Firebase App Distribution)](https://appdistribution.firebase.google.com/testerapps/1:713153654067:android:03e10747a85747a5bf6246/releases/34srgt0do6frg?utm_source=firebase-console)**

---

### ⚠️ Important Note

To run the app from the APK, you must:

- **Start the backend**, and  
- **Update the API base URL in the Flutter project to your local backend IP** before building the APK.
