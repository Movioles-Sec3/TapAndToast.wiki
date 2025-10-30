# Sprint 3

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

---

### Scenario 2: Viewing Past Orders and QR Codes Offline
**Situation:** A user wants to check their last order or show a QR code while offline.  
**Behavior:** The app displays stored order details and QR codes from local memory.  
**Requires Internet:** Only to refresh the order status or retrieve new orders.  
**Goal:** Ensure users can still complete pickups and view their past activity even without internet access.

---

### Scenario 3: Attempting a Purchase Without Internet
**Situation:** A user tries to checkout when the network is unavailable.  
**Behavior:** The app notifies the user that payment requires internet but keeps the cart saved locally.  
**Goal:** Prevent data loss while providing clear feedback and allowing quick recovery once the connection returns.

---

### Scenario 4: Staff Order Validation Without Internet
**Situation:** Staff members scan QR codes during network interruptions.  
**Behavior:** The app blocks offline validation and displays a clear message to avoid errors or duplicate deliveries.  
**Goal:** Maintain operational accuracy and prevent inconsistencies in order tracking.

---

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

| Principle | Example Behavior | User Value |
|------------|------------------|-------------|
| Continuity | Browse menu and access orders offline | The app feels reliable and responsive |
| Communication | Clear offline messages | Users understand what’s happening |
| Consistency | Data saved and synced later | No data loss, smooth recovery |

---

# Kotlin App

## All Features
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


## BQ (Andres Chaparro)


