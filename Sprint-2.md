# Sprint 2

*   [MS6: Aspects of the UI/UX desig](MS6)
*   [MS7: Aspects of the UI/UX implementation](MS7)

# Sprint 2 (Delivery)

## BQ Implements

Q13: What is the p95 app loading time (from open to usable menu) across device classes and network conditions, and how does it shift after performance optimizations?
Q14: What is the p95 time from “Pay” tap to confirmed payment, segmented by network type (Wi-Fi/4G/5G) and device class?

Type 2 used:
Q4: What is the median waiting time from “order ready” notification to “order picked up,” segmented by peak vs. off-peak hours?

## Architectural Design — 6 Patterns/Architectures

### 1) MVVM (Architecture) -> Asigned to: Andrés Camilo Caballero Ayala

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

### 2) Repository (Architectural) -> Andrés Chaparro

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

### Diagrams (compact grid)

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/4af3ff2b-4dae-4271-bf0f-702cd4ee97e0">
        <img src="https://github.com/user-attachments/assets/4af3ff2b-4dae-4271-bf0f-702cd4ee97e0" width="260" alt="Diagram 1">
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/9aab823d-817b-45ed-afd1-4d1ea68e1108">
        <img src="https://github.com/user-attachments/assets/9aab823d-817b-45ed-afd1-4d1ea68e1108" width="260" alt="Diagram 2">
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/ae11bb4c-cfda-4180-9cf5-de8ec0b47e69">
        <img src="https://github.com/user-attachments/assets/ae11bb4c-cfda-4180-9cf5-de8ec0b47e69" width="260" alt="Diagram 3">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/a9b4b754-fce5-4b52-b49d-46a778850831">
        <img src="https://github.com/user-attachments/assets/a9b4b754-fce5-4b52-b49d-46a778850831" width="260" alt="Diagram 4">
      </a>
    </td>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/83a66ed6-a68a-4b59-a890-1464d5923011">
        <img src="https://github.com/user-attachments/assets/83a66ed6-a68a-4b59-a890-1464d5923011" width="260" alt="Diagram 5">
      </a>
    </td>
    <td></td>
  </tr>
</table>


