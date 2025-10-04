# Sprint 2

*   [MS6: Aspects of the UI/UX desig](MS6)
*   [MS7: Aspects of the UI/UX implementation](MS7)

# Sprint 2 (Delivery)

## Architectural Design — 6 Patterns/Architectures

### 1) MVVM (Architecture)

**Views → ViewModels**

* `LoginActivity` → `LoginViewModel`
* `HomeActivity` → `HomeViewModel` (lightweight; navigation/global state)
* `CategoryActivity` → `CategoryViewModel`
* `ProductActivity` → `ProductViewModel`
* `OrderSummaryActivity` → `OrderSummaryViewModel`
* `OrderPickupActivity` → `OrderPickupViewModel`

**Repositories**

* `AuthRepository`, `CatalogRepository` (categories/products), `OrdersRepository`

**Rationale**

* Separates UI from logic and data; scales cleanly per screen.

---

### 2) Repository (Architectural)

**Where it’s used**

* `AuthRepository` (email/social auth)
* `CatalogRepository` (categories, products)
* `OrdersRepository` (create order, status, pickup code)

**Rationale**

* Isolates data sources (REST/Firebase/mock). Views don’t need networking details.

---

### 3) Observer (Reactive with LiveData/Flow)

**What observes**

* `vm.uiState.observe(this)` in all Activities.
* Lists: `ProductActivity` and `OrderSummaryActivity` observe lists for the `RecyclerView` (e.g., `item_order_summary.xml`).

**Rationale**

* UI updates itself, lifecycle-aware, no polling.

---

### 4) State (Behavioral)

**Per-screen sealed states**

* `LoginUiState` = `Idle` / `Loading` / `Error` / `Success`
* `CatalogUiState` = `Loading` / `Content` / `Error` (categories & products)
* `OrderUiState` = `Loading` / `Content` / `Empty` / `Error` (summary, pickup)

**Rationale**

* Explicit states → predictable rendering (spinners/errors/empty states).

---

### 5) Factory (Creational)

**Where**

* `ViewModelProvider.Factory` to inject repositories into each VM, e.g.
  `LoginViewModel.factory(AuthRepository())`

**Rationale**

* Creates VMs with dependencies; enables tests/mocks without touching the UI.

---

### 6) Strategy (Behavioral)

**Application**

* Auth: `AuthProvider` (Strategy) with `EmailAuthProvider`, `GoogleAuthProvider`, …
* Orders/Catalog (optional parallel): `DataSource` with `RemoteSource` and `MockSource`.

**Rationale**

* Swap provider/policy without changing VMs or Views.

<html>
<body>
<!--StartFragment--><html><head></head><body><h3>Diagrams (compact table)</h3>

  |   |  
-- | -- | --
  |   |  
  |   |  

</body></html><!--EndFragment-->
</body>
</html>

