# Sprint 2

*   [MS6: Aspects of the UI/UX desig](MS6)
*   [MS7: Aspects of the UI/UX implementation](MS7)

# Sprint 2 (Delivery)

## Repositories
- **Analytics Pipeline and Dashboard:** [Analytics](https://github.com/Movioles-Sec3/Analytics)
- **Kotlin Front:** [Frontend-Kotlin](https://github.com/Movioles-Sec3/Frontend-Kotlin)
- **Flutter Front:** [Frontend-Flutter](https://github.com/Movioles-Sec3/Frontend-Flutter)
- **Backend:** [Backend](https://github.com/Movioles-Sec3/Backend)

## 1. Business Questions (BQs) Implemented

Below are the Business Questions implemented for Sprint 2, categorized by their respective type and accompanied by a rationale explaining their relevance to TapAndToast’s problem and value proposition.

| **ID** | **Business Question** | **Type** | **Rationale** |
|:------:|-----------------------|:---------:|----------------|
| **Q4** | What is the median waiting time from “order ready” notification to “order picked up,” segmented by peak vs. off-peak hours? | **Type 2 – Direct User Experience Improvement** | This question measures one of the main pain points in event venues: long waiting times. Understanding when delays occur helps us improve the pickup process and overall user satisfaction by reducing friction during peak hours. |
| **Q5** | Which product categories are most frequently re-ordered during events, and at what times? | **Type 2 – Direct User Experience Improvement** | Re-order frequency reveals user preferences and peak demand patterns. By tracking which items are most often re-ordered, we can support event organizers in optimizing menu placement, promotions, and stock management. |
| **Q7** | What percentage of users adopt the favorite/re-order feature, and by how much does it reduce order completion time versus the standard flow (median and p95), by cohort? | **Type 3 – New or Updated Features** | This question evaluates adoption and efficiency of new features, particularly the “favorite/re-order” option. It helps validate whether these improvements actually speed up the order process and increase user engagement. |
| **Q9** | How much interest is there in a potential seat-delivery feature, measured by in-app searches/taps for it and feedback requests, and what is the modeled impact on prep/serving times? | **Type 3 – New or Updated Features** | This BQ explores user demand for a future enhancement (seat delivery). Understanding this demand allows us to prioritize new functionalities and assess their potential operational impact before full development. |
| **Q13** | What is the p95 app loading time (from open to usable menu) across device classes and network conditions, and how does it shift after performance optimizations? | **Type 5 – Performance Sensitivity** | Since performance directly affects user retention, this metric identifies how fast the app becomes usable on different devices and networks. Tracking improvements after optimizations validates the technical quality of the app. |
| **Q14** | What is the p95 time from “Pay” tap to confirmed payment, segmented by network type (Wi-Fi/4G/5G) and device class? | **Type 5 – Performance Sensitivity** | The payment stage is critical for conversion. Measuring delays between tapping “Pay” and confirmation helps ensure a seamless transaction flow, reduce user frustration, and detect network-related bottlenecks. |

## 2. Analytics pipeline
![WhatsApp Image 2025-10-04 at 18 36 25_542f097d](https://github.com/user-attachments/assets/90f64a5b-bb66-434d-adff-dffd943334cc)


1. Data Producers

In this stage, the data that powers the entire system is generated. In a Flutter app, the sources include internal databases, application servers, logs, APIs, and user devices. For example, usage metrics, errors, response times, or banking information are collected through APIs. All this information represents the events that occur within the app.

 2. Data Pipeline (Using Firebase)

Here, the collected data is processed, transformed, and centralized using Firebase as the main operational platform. Firebase Analytics gathers user interaction events, crash data, and performance metrics directly from the Flutter app. This data is then stored and synced in real time, allowing integration with BigQuery or other Google Cloud services for deeper analysis. The pipeline cleans, structures, and prepares the data to be distributed for different analytical needs.

 3. Data Lake and Data Warehouse

The processed data is stored in two types of repositories:

Data Lake: stores raw or semi-structured data, useful for machine learning or advanced analytics.

Data Warehouse: organizes structured data, ready for fast queries and the creation of reports or dashboards.

 4. Data Consumers

Finally, the data consumers use the information to generate value. Analytics teams apply machine learning on the data lake, business partners and vendors access relevant insights, and analysts or managers visualize results in dashboards or Business Intelligence (BI) tools such as Looker Studio or Google Data Studio to make data-driven decisions.

## 3. Architectural Design — 6 Patterns/Architectures
### 🧩 Kotlin Subgroup

#### 1) MVVM (Architecture) -> Asigned to: Andrés Camilo Caballero Ayala

**Views → ViewModels**

* `LoginActivity` → `LoginViewModel` (handles authentication with JWT tokens)
* `RegisterActivity` → `RegisterViewModel` (user registration flow)
* `HomeActivity` → `HomeViewModel` (user profile, recommended products, logout)
* `CategoryActivity` → `CategoryViewModel` (product categories navigation)
* `ProductActivity` → `ProductoViewModel` (product listing and search)
* `OrderSummaryActivity` → `CompraViewModel` (cart management and checkout)
* `OrderPickupActivity` → `OrderPickupViewModel` (QR code generation and order status)
* `OrderHistoryActivity` → `CompraViewModel` (order history retrieval)
* `StaffValidationActivity` → `OrderPickupViewModel` (QR validation for staff)

**Repositories**

* `UsuarioRepository` (authentication, user profile, balance management)
* `ProductoRepository` (categories, products, search functionality)  
* `CompraRepository` (order creation, history, QR validation, status updates)

**Data Models**

* API Models: `Usuario`, `Producto`, `TipoProducto`, `Compra`, `DetalleCompra`, `QR`
* Enums: `EstadoCompra`, `EstadoQR`
* Request/Response DTOs for all API endpoints

**Rationale**

* Separates UI logic from business logic and data access
* ViewModels survive configuration changes (screen rotations)
* Reactive UI updates through LiveData/StateFlow
* Clean testable architecture with clear separation of concerns
* Scales cleanly per screen with independent ViewModels

**Diagram implementation MVMM** 

<img width="609" height="287" alt="{103122EF-ED70-4586-9D66-A2EE332D515D}" src="https://github.com/user-attachments/assets/e014f58a-3102-4e3b-bf19-15d0cadc4285" />

**Diagram Description:** This diagram shows the MVVM architecture implementation in our TapAndToast mobile app. The View layer (Activities) communicates only with ViewModels, which handle business logic and state management. ViewModels interact with the Model layer (Repositories) that abstract data access from REST APIs and local storage. This separation ensures testability, maintainability, and lifecycle-aware UI updates through LiveData observations.

**Respository + MVVMM + Data Sources**

<img width="460" height="305" alt="image" src="https://github.com/user-attachments/assets/7b1061b9-6034-4271-8dea-a639c908b466" />

**Diagram Description:**
The MVVM architecture is reflected in the clear separation of Views (Activities), ViewModels, and Repositories layers. Each Activity observes the state of its corresponding ViewModel through LiveData/StateFlow, while ViewModels act as intermediaries that expose processed data from Repositories. This structure completely decouples presentation logic from the UI, allowing ViewModels to survive configuration changes and facilitating independent unit testing. The unidirectional data flow from Repositories to ViewModels and finally to Views ensures a reactive and maintainable architecture.

---

#### 2) Repository Pattern (Architectural) -> Andrés Chaparro

**Implementation Details**

* `UsuarioRepository` 
  - Login/register with JWT authentication
  - User profile management
  - Balance recharge functionality
  
* `ProductoRepository` 
  - Product catalog with categories
  - Search and filtering capabilities
  - Product recommendations
  
* `CompraRepository` 
  - Shopping cart to order conversion
  - Order history retrieval
  - QR code generation and validation
  - Order status tracking

**Data Sources Integration**

* **Remote**: REST API via Retrofit (`UsuarioApiService`, `ProductoApiService`, `CompraApiService`)
* **Local**: SharedPreferences for session management (`SessionManager`)
* **Cache**: In-memory cart management (`CartManager`)

**Diagramn implementation Repository**

<img width="626" height="282" alt="{855DAE00-2A3E-4E8B-BE6C-CFDD4934E1E4}" src="https://github.com/user-attachments/assets/20833be0-59eb-4077-81f2-5604f3c175a2" />

**Diagram Description:** This class diagram illustrates the Repository pattern implementation that abstracts data access from ViewModels. Each repository (UsuarioRepository, ProductoRepository, CompraRepository) implements a common interface and encapsulates the logic for accessing different data sources (REST APIs, local storage). ViewModels depend only on repository interfaces, not concrete implementations, making the code more testable and flexible. The repositories handle error management and provide a consistent Result<t> API to ViewModels.

**Respository + MVVMM + Data Sources**

<img width="460" height="305" alt="image" src="https://github.com/user-attachments/assets/7b1061b9-6034-4271-8dea-a639c908b466" />

**Diagram Description:** The Repository pattern centralizes data access through three main repositories (AuthRepository, CatalogRepository, and OrdersRepository) that abstract the underlying data sources. The Data Sources showcase a multi-layered strategy: RemoteAuthDataSource and RemoteCatalogSource for API calls, and LocalCache for local persistence of preferences and cart. This abstraction allows ViewModels to obtain data without knowing its origin (network, cache, or local database), facilitating the change of data source implementations without affecting business logic. The External Services (Auth Service, Catalog API, Orders API) represent the REST APIs consumed by the remote data sources.

---

#### 3) Observer Pattern (Reactive with LiveData/Flow) (David Mateo Barbosa Monsalve)

<img width="462" height="410" alt="image" src="https://github.com/user-attachments/assets/a1d2d1de-8326-41ba-b7e8-476923d80034" />

**What observes**

* **All Activities observe ViewModel state**: `vm.uiState.observe(this)` pattern implemented across:
  - `LoginActivity` observes authentication state and validation errors
  - `HomeActivity` observes user profile data and recommended products list
  - `CategoryActivity` observes product categories and navigation state
  - `ProductActivity` observes product lists for RecyclerView updates
  - `OrderSummaryActivity` observes cart items, total calculations, and checkout status
  - `OrderHistoryActivity` observes order history list and loading states
  - `OrderPickupActivity` observes QR code generation and order status updates
  - `StaffValidationActivity` observes QR validation results

* **RecyclerView Lists observe data changes**:
  - `ProductActivity` → `RecommendedProductsAdapter` observes product list updates
  - `OrderSummaryActivity` → `CartItemsAdapter` observes cart modifications (add/remove items)
  - `OrderHistoryActivity` → `OrderHistoryAdapter` observes order list refreshes
  - Dynamic UI updates for quantity changes, item removal, and status changes

* **Global State Observers**:
  - `CartManager` state observed across multiple activities for cart count updates
  - `SessionManager` token expiration observed for automatic logout
  - `AnalyticsLogger` events triggered on state changes

<img width="313" height="440" alt="{94F8775B-E50F-4664-BC78-95CE39EC43B6}" src="https://github.com/user-attachments/assets/6906e361-4a77-4265-ac9e-a36f116e13d1" />

**Diagram Description:** This sequence diagram demonstrates the Observer pattern implementation using LiveData in our Android app. Activities observe ViewModels' LiveData objects to receive automatic UI updates. When data changes (user actions, API responses), the ViewModel updates the LiveData, which automatically notifies all active observers. The pattern is lifecycle-aware, meaning observations are automatically paused/resumed based on the Activity lifecycle, preventing memory leaks and ensuring UI updates only occur when the Activity is in an active state. This creates a reactive UI that automatically reflects data changes without manual polling or callback management.

---

### 💡 Flutter Subgroup

#### 4) Clean Architecture (Architectural)
<img width="567" height="384" alt="imagen" src="https://github.com/user-attachments/assets/9e5e39df-4f9b-48b9-a209-f4c98c05e374" />

Extract from [The Clean Code Blog](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

**Layers Implemented**

- **Core** → `core/api_client.dart`, `core/result.dart`  
  Centralizes all HTTP communication, authentication headers, and unified error handling.  
- **Domain** → Entities and use cases (`user.dart`, `product.dart`, `order.dart`, `login_usecase.dart`, etc.).  
  Encapsulates business logic and abstract repositories.  
- **Data** → Concrete repositories that consume the API and map responses to domain entities.  
- **Dependency Injection (DI)** → `di/injector.dart` using *get_it* for dependency registration and initialization.  
- **UI (Presentation)** → Pages consume use cases instead of calling HTTP directly. Example:  
  - `login_page.dart` → `LoginUseCase`  
  - `products_by_category_page.dart` → `GetProductsByCategoryUseCase`  
  - `order_summary_page.dart` → `CreateOrderUseCase`  
  - `profile_page.dart` → `GetMeUseCase`, `RechargeUseCase`  

**Rationale**

Clean Architecture was essential to decouple UI from networking and authentication logic.  
Previously, pages mixed widget rendering, JSON parsing, and API calls, leading to duplicated code and low testability.  
Now, each layer has a single responsibility:  
- **UI** focuses only on state rendering.  
- **Domain** concentrates on business rules and entities.  
- **Data** handles the infrastructure and mapping logic.  
- **Core** standardizes results and HTTP management.  

This structure allows:
- Easier backend changes without touching UI code.  
- Centralized error and token handling in `ApiClient`.  
- Reuse of use cases across multiple screens.  
- Unit testing with mock repositories, without real network calls.  

---

#### 5) Strategy Pattern
<img width="560" height="321" alt="imagen" src="https://github.com/user-attachments/assets/521cb993-9b0e-49b3-adcb-fb2552355584" />

Extract from [Tutorials Point](https://www.tutorialspoint.com/design_pattern/strategy_pattern.htm)

**Use Cases**

- **Payments** → Strategy classes for credit card, PayPal, or cash payments.  
- **Validation** → Strategies for email, password, and phone number validation.  
- **Caching** → Different strategies for memory, file, or hybrid storage.  
- **UI Theming** → Allows runtime theme switching (Material / Cupertino / Custom).  

**Rationale**

The Strategy Pattern allows dynamic behavior selection at runtime.  
Each algorithm (payment, validation, caching, theming) is encapsulated in its own class, improving modularity and extensibility.  
Adding new behavior (e.g., a new payment provider) doesn’t require modifying existing code — just adding a new strategy and registering it.  

Combined with dependency injection, strategies can easily be swapped or mocked during testing, ensuring flexible and maintainable code.

---

#### 6) Dependency Injection (Structural) → Using get_it
<img width="800" height="400" alt="imagen" src="https://github.com/user-attachments/assets/d8d6b432-8246-48ee-a4f7-f54c4611e466" />

Extract from [geeksforgeeks](https://www.geeksforgeeks.org/system-design/dependency-injectiondi-design-pattern/)

**Rationale**

- Simplifies dependency management across layers.

- Increases testability by allowing easy replacement of dependencies with mocks.

- Reduces tight coupling between components, following the Inversion of Control principle.

## 4. Implemented Features (IF)

This section presents all the functionalities implemented during **Sprint 2**, divided by subgroup.  
Each functionality corresponds to one of the categories required for the Viva Voce evaluation.

---

### 🧩 Kotlin Subgroup

#### a) Functionality that uses at least one sensor in the phone  
**Feature:** Vibration alert on order status changes  
The app uses the Android `Vibrator` service to provide haptic feedback every time an order changes its status (PAID→ PREPARATION→ READY → DELIVERED). This is implemented in `OrderPickupActivity` and `OrderHistoryActivity` where users can track their order progress. The vibration provides immediate tactile feedback in noisy environments where audio notifications might be missed, enhancing accessibility and user experience.

<img width="582" height="657" alt="{7ED153B7-9C7D-4CC9-AC8E-73F0F61AD06A}" src="https://github.com/user-attachments/assets/81382094-fa34-4ea9-a518-5c34c55a7282" />

---

#### b) Functionality that answers a Type 2 question  
**Feature:** Waiting time measurement (Order Ready → Order Pickup)  
The app records the exact timestamps when an order becomes ready and when it is picked up.  
These values are stored and used to calculate the **median waiting time**, segmented by **peak vs. off-peak hours**, answering the BQ defined in Sprint 

<img width="572" height="657" alt="{8AA645A3-EB29-4D2D-B7C3-AA494DCCE0EE}" src="https://github.com/user-attachments/assets/26f5bafb-2575-4d45-a5a9-0f7a4ee44e9e" />

---

#### c) Functionality that is context-aware  
**Feature:** Adaptive brightness for QR pickup screen  
When the user opens the pickup QR screen, the app automatically increases the device brightness using the `ScreenBrightness` API.  
This ensures that the QR code remains clearly visible for scanning in bright environments.

<img width="1248" height="576" alt="{2C7E6C6A-184F-4890-B377-9E9D5F0AF16D}" src="https://github.com/user-attachments/assets/65732606-1dcf-4538-a2c5-49386a7440fe" />

---

#### d) Functionality considered a smart feature  
**Feature:** Personalized product recommendations  
The app analyzes the user’s previous orders and suggests frequently re-ordered products.  
This feature enhances the user experience and supports data-driven upselling during events.

<img width="584" height="669" alt="{F425AE08-0337-459C-BA58-51000EDD2BB7}" src="https://github.com/user-attachments/assets/42264d5b-2c2d-44aa-914d-c15167bc78f8" />

---

#### e) Functionality that allows user authentication  
**Feature:** Account creation and login  
Implemented with tokens created with HS256 algorithm using email and password.  
Includes secure login, logout, and automatic session persistence.

<img width="684" height="660" alt="{2AEC4110-1BBB-4EDB-9E4E-8E0195E97236}" src="https://github.com/user-attachments/assets/65fb147b-07b8-44d8-b778-1c85d3db5d86" />

---

#### f) Functionality that uses an external service  
**Feature:** Currency conversion API integration  

The app integrates the [ExchangeRate-API](https://www.exchangerate-api.com/) to display product prices in multiple currencies (USD, EUR, COP). This external service enhances the user experience by providing real-time currency conversion when browsing the product catalog, making the TapAndToast platform accessible to an international audience. Users can seamlessly view prices in their preferred currency, with conversion rates updated dynamically to ensure accuracy.


<img width="728" height="651" alt="{9AA4E94F-E0CC-4413-98B0-ACE1EA460C7B}" src="https://github.com/user-attachments/assets/94950d4c-31ef-4c8c-9af8-8941f746fca7" />

---
### 💡 Flutter Subgroup

#### a) Functionality that uses at least one sensor in the phone  
**Feature:** Vibration feedback when the order is ready  
When the backend notifies that an order is ready for pickup, the app triggers vibration using the `vibration` package.  
This ensures tactile feedback even if the screen is off or the user is multitasking.

<img width="400" height="820" alt="imagen" src="https://github.com/user-attachments/assets/debac5e6-45df-4ff3-88a2-ff89fee1de2d" />


---

#### b) Functionality that answers a Type 2 question  
**Feature:** Analytics for waiting time (Ready → Pickup)  
Implemented a timestamp-based tracking system that records user pickup times.  
Data is then processed in the backend to calculate the **median waiting time** and displayed in the admin dashboard.

<p align="center">
  <img src="https://github.com/user-attachments/assets/33c808bf-0d15-4de2-bf1b-d622c667a403" alt="Screenshot 1" width="400" height="820">
  <img src="https://github.com/user-attachments/assets/c95ac5f7-6e00-47ad-80e2-3b5b73973ae4" alt="Screenshot 2" width="400" height="820">
  <img src="https://github.com/user-attachments/assets/cf44a1da-9035-4a82-b6c8-1683f9c5677b" alt="Screenshot 3" width="400" height="820">
</p>


---

#### c) Functionality that is context-aware  
**Feature:** Adaptive screen brightness for QR pickup screen  
The app automatically adjusts the screen brightness to 100% when showing the pickup QR code, ensuring optimal readability under any light condition.

<img width="400" height="820" alt="imagen" src="https://github.com/user-attachments/assets/debac5e6-45df-4ff3-88a2-ff89fee1de2d" />

---

#### d) Functionality considered a smart feature  
**Feature:** Recommended products for each user  
Based on order history, the app recommends the most frequently purchased products by the same user.  
This helps personalize the experience and increase order frequency.

<img width="400" height="820" alt="image" src="https://github.com/user-attachments/assets/92facc7b-d0ef-4752-b70f-55fdaffe1ba6" /> 

---

#### e) Functionality that allows user authentication  
**Feature:** Account creation, login, and logout  
The Flutter app integrates with the backend authentication API.

 
<p align="center">
  <img src="https://github.com/user-attachments/assets/36ddc4ea-d6d4-4c53-b66e-192f18e87609" alt="Screenshot 1" width="400" height="820">
  <img src="https://github.com/user-attachments/assets/84e53ac2-ed2f-4eb8-954b-391b18f8620e" alt="Screenshot 2" width="400" height="820">
  <img src="https://github.com/user-attachments/assets/e1aab22a-5f37-49f9-ae15-80c5a3b0315e" alt="Screenshot 3" width="400" height="820">
</p>


---

#### f) Functionality that uses an external service  
**Feature:** Dynamic currency conversion  
Integrated [ExchangeRate API](https://www.exchangerate-api.com/) to show updated prices in different currencies (USD, EUR, COP).  
Rates are fetched and displayed dynamically on app load.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/1e1b2b2a-a313-4310-bb04-cb0dd6f9596a" /> 

---


# ETICAL VIDEO

https://www.canva.com/design/DAGyHug-65I/Tr6jAFlkRf0RJJ8XcmmB4A/edit?utm_content=DAGyHug-65I&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

https://youtu.be/EaQiNjA1Jc4
