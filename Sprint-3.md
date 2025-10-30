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

## Business Question (Andres Chaparro)

## Caching 

## Eventual Connectivity
# Eventual Connectivity Strategy

## Overview

Tap&Toast is designed to work in environments with unreliable internet (crowded cafeterias, basements, elevators). Users can browse products and view orders offline, while critical operations like purchases require connectivity.

---

## Design Principles

1. **Graceful Degradation** - App continues working offline for browsing
2. **Clear Communication** - Users know when internet is needed
3. **Zero Data Loss** - Carts and analytics are preserved

---

## Connectivity Scenarios

### Scenario 1: Browsing Products Offline

**Situation:** Student in crowded cafeteria with overloaded Wi-Fi

**What Works:**
- ✅ View products and categories
- ✅ See images and prices
- ✅ Add items to cart
- ✅ Check price conversions

**What Needs Internet:**
- ❌ Complete purchase
- ❌ Real-time inventory updates

**User Experience:** Completely seamless until checkout

---

### Scenario 2: Viewing Order History Offline

**Situation:** Customer in elevator going to pick up order

**What Works:**
- ✅ See all past orders
- ✅ View order details
- ✅ Display QR codes

**What Needs Internet:**
- ❌ Refresh order status in real-time

**User Experience:** Shows "Offline Mode" indicator, but QR codes work perfectly

---

### Scenario 3: Attempting Purchase Offline

**Situation:** User ready to checkout without internet

**Behavior:**
- Check happens before payment processing
- Clear message: "No internet connection. Your cart has been saved."
- Cart preserved for later

**Why Internet Required:**
- Payment processing
- Inventory verification
- Balance checking
- QR code generation

---

### Scenario 4: Staff Validating Orders Offline

**Situation:** Café internet drops during peak hours

**Behavior:**
- Validation blocked before attempting
- Message: "Cannot validate orders offline"
- Prevents duplicate deliveries

**Why Internet Required:**
- Verify QR not used before
- Update order status
- Track inventory
- Prevent fraud

---

### Scenario 5: User Registration Offline

**Situation:** Student creating account on bus

**Behavior:**
- Registration blocked with clear message
- Form data preserved
- Can retry when connected

**Why Internet Required:**
- Email uniqueness check
- Password hashing
- Account creation
- Token generation

---

## Data Freshness Strategy

| Data Type | Cache Duration | Why |
|-----------|---------------|-----|
| Products | 1 hour | Prices/availability change |
| Categories | 6 hours | Rarely change |
| Conversions | 24 hours | Stable daily |
| Order History | Forever | Historical data |

---

## Behind-the-Scenes: Analytics

**Problem:** Need complete user behavior data even offline

**Solution:** Events queue locally, sync automatically when connected

**Example:**
- User browses offline → 5 events queued
- User connects to Wi-Fi → Events upload automatically
- Analytics dashboard shows complete journey

**User Impact:** Invisible, no performance hit

---

## Protected Views

**Require Internet:**
- Login screen
- Registration screen
- Checkout/payment screen
- Staff QR validation screen

**Work Offline:**
- Product browsing
- Cart management
- Order history
- QR code display

---

## User Communication

**When Silent (Works Offline):**
- Browsing products
- Viewing cart
- Checking conversions

**When Explicit (Needs Internet):**
- "No internet connection. Your cart has been saved."
- "Cannot validate orders offline."
- "Please check your network and try again."

**Tone:** Friendly, clear, actionable (never blame user)

---

## Why This Approach?

**What We DON'T Do:**
- ❌ Block everything offline (bad UX)
- ❌ Hide connectivity status (confusing)
- ❌ Queue purchases for later (inventory risk)

**What We DO:**
- ✅ Allow browsing and planning
- ✅ Protect critical transactions
- ✅ Communicate honestly

---

## Real-World Impact

**Lunch Rush Scenario:**
- 500+ students, limited Wi-Fi
- Users browse smoothly with cached data
- Orders complete when possible
- Better experience, more orders

**Commuter Scenario:**
- Browse on bus (poor signal)
- Cart ready upon arrival
- Quick checkout with Wi-Fi
- Time saved, convenience gained

---

## Success Metrics

- Cache hit rate: 85%+
- Order completion despite connectivity issues
- Zero analytics data loss
- Fast app response (< 1 second to browse)

---

## Cross-Platform

**iOS and Android:**
- Same offline capabilities
- Same user messages
- Same restrictions
- Platform-native UI (alerts, dialogs)

---

## Conclusion

Our strategy balances user experience with business needs:

**For Users:**
- Seamless browsing offline
- Clear feedback when internet needed
- No lost work (cart saved)

**For Business:**
- Complete analytics
- Protected transactions
- Operational integrity

**Key Insight:** Let users browse (high value, low risk), protect transactions (high risk, requires certainty).

---

**Status:** Implemented (Android), Design Ready (iOS)



## Local Storage 

## Multi-Threading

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

