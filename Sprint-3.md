<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Eventual Connectivity Strategy</h1>
<h2>Introduction</h2>
<p>Our application is designed to work smoothly in environments where internet connectivity may be unstable or temporarily unavailable. Because users often access the app in places like cafeterias, campuses, or transportation areas with unreliable connections, we aim to ensure that the core experience remains functional even when offline.</p>
<p>This document describes our overall strategy for handling eventual connectivity, the main offline scenarios we will manage, and how the app behaves in each case.</p>
<hr>
<h2>Design Principles</h2>
<p>Our connectivity approach is based on three main principles:</p>
<ol>
<li>
<p><strong>Continuity of Experience</strong><br>
The app should remain usable even when offline, allowing users to continue their main activities without interruption.</p>
</li>
<li>
<p><strong>Transparent Communication</strong><br>
When an action requires internet, the app clearly explains why it cannot be completed and what the user can do once connectivity is restored.</p>
</li>
<li>
<p><strong>Data Consistency</strong><br>
User data and actions are never lost. Information is safely stored locally and synchronized automatically when the device reconnects.</p>
</li>
</ol>
<hr>
<h2>Eventual Connectivity Scenarios</h2>
<h3>Scenario 1: Browsing the Menu Offline</h3>
<p><strong>Situation:</strong> A user opens the app in a cafeteria with poor Wi-Fi.<br>
<strong>Behavior:</strong> The app shows cached products, prices, and images so users can explore and add items to their cart.<br>
<strong>Requires Internet:</strong> Only for completing a purchase or updating real-time prices.<br>
<strong>Goal:</strong> Allow users to plan and decide what to order without needing a stable connection.</p>
<h3>Scenario 2: Viewing Past Orders and QR Codes Offline</h3>
<p><strong>Situation:</strong> A user wants to check their last order or show a QR code while offline.<br>
<strong>Behavior:</strong> The app displays stored order details and QR codes from local memory.<br>
<strong>Requires Internet:</strong> Only to refresh the order status or retrieve new orders.<br>
<strong>Goal:</strong> Ensure users can still complete pickups and view their past activity even without internet access.</p>
<h3>Scenario 3: Attempting a Purchase Without Internet</h3>
<p><strong>Situation:</strong> A user tries to checkout when the network is unavailable.<br>
<strong>Behavior:</strong> The app notifies the user that payment requires internet but keeps the cart saved locally.<br>
<strong>Goal:</strong> Prevent data loss while providing clear feedback and allowing quick recovery once the connection returns.</p>
<h3>Scenario 4: Staff Order Validation Without Internet</h3>
<p><strong>Situation:</strong> Staff members scan QR codes during network interruptions.<br>
<strong>Behavior:</strong> The app blocks offline validation and displays a clear message to avoid errors or duplicate deliveries.<br>
<strong>Goal:</strong> Maintain operational accuracy and prevent inconsistencies in order tracking.</p>
<h3>Scenario 5: New User Registration Without Internet</h3>
<p><strong>Situation:</strong> A new user tries to sign up without connectivity.<br>
<strong>Behavior:</strong> The form remains filled, and the app explains that internet is required to complete registration.<br>
<strong>Goal:</strong> Preserve user input and reduce frustration when retrying later.</p>
<hr>
<h2>General Behavior Across Platforms</h2>
<p>Both Android and iOS applications follow the same principles:</p>
<ul>
<li>
<p>Use cached data to maintain offline functionality.</p>
</li>
<li>
<p>Synchronize local changes automatically once online.</p>
</li>
<li>
<p>Communicate connectivity status clearly and consistently.</p>
</li>
<li>
<p>Prioritize reliability and user trust over technical complexity.</p>
</li>
</ul>
<hr>
<h2>Summary of the Strategy</h2>

Principle | Example Behavior | User Value
-- | -- | --
Continuity | Browse menu and access orders offline | The app feels reliable and responsive
Communication | Clear offline messages | Users understand what’s happening
Consistency | Data saved and synced later | No data loss, smooth recovery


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
<p><strong>Imagenes</strong> cacheadas en memoria + disco para render incluso sin red.</p>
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
<p><em>Última actualización: 2025-11-01</em></p></body></html><!--EndFragment-->
</body>
</html>