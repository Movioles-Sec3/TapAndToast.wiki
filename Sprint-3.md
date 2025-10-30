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

**Version:** 1.0  
**Date:** October 30, 2024  
**Platforms:** iOS & Android
