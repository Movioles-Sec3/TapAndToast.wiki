# MS6: Aspects of the UI/UX desig

## 1. Value Proposition

The core value proposition of **TapAndToast** is to **reclaim the attendee's time and enhance their event experience by eliminating the friction of ordering and paying at crowded venues.**

While the status quo forces a trade-off between enjoying an event and getting refreshments, our solution provides a seamless, digital-first experience that benefits both the customer and the venue. Our solution is fundamentally different from the existing, traditional method in several key ways:

| Aspect / Feature | TapAndToast Solution | The Existing Solution (Traditional Method) |
| :--- | :--- | :--- |
| **Ordering Process** | Remote ordering from anywhere in the venue via a digital menu on the user's phone. | Physically going to the bar, waiting in a long queue, and shouting an order over loud noise. |
| **Waiting Time** | **Minimal.** Users are notified when their order is ready for pickup, allowing them to enjoy the event while they wait. | **Significant.** Long waits in crowded, uncomfortable lines, leading to missed moments of the event. |
| **Payment** | Secure, in-app payment with one or two taps. No physical exchange is needed. | Fumbling for cash or cards in a crowded space, waiting for slow POS terminals, and the potential for payment errors. |
| **Order Accuracy** | **High.** The order is digitally transmitted exactly as the user selected it, removing communication barriers. | **Prone to human error.** Orders are frequently misheard in noisy environments, leading to incorrect drinks and frustration. |
| **Customer Experience** | **Empowering & Seamless.** The user is in control, saves valuable time, and avoids the most frustrating parts of the venue experience. | **Frustrating & Inefficient.** The process is a major pain point that detracts from the overall enjoyment of the event. |
| **Value for Venues** | Increased order volume, reduced staff stress, fewer errors, and access to real-time sales data for operational optimization. | Lost revenue from customers who abandon long queues, operational bottlenecks, and a reliance on manual post-event sales reconciliation. |

## 2. UI/UX Design Aspects

### 2.1 Color Palette and Rationale

Our color palette is designed to create an experience that is trustworthy, modern, and easy to navigate in the dynamic environments of live events. We have developed both Light and Dark mode variants to ensure user comfort and accessibility in any lighting condition, from a sunlit festival to a dimly lit bar.

The rationale behind our key color choices is as follows:

| Color Role | Color HEX | Preview | Rationale |
| :--- | :--- | :--- | :--- |
| **Primary** | `#4A90E2` | <img width="98" height="93" alt="{D6FE02DE-9C5C-47F4-A58C-E66ADFF46DE9}" src="https://github.com/user-attachments/assets/0ccdef40-8a0c-4647-9b39-9addf8574eb7" /> | **Trust and Reliability.** This calm, professional blue is our primary action color. For an app that handles payments, it is crucial to instill a sense of security and trust. This color will be used for key actions like "Pay Now" and "Confirm Order" to make users feel confident in their transactions. |
| **Secondary** | `#7B61FF` | <img width="139" height="131" alt="{452B5CD6-78FC-4FA4-A361-550E8D91D893}" src="https://github.com/user-attachments/assets/4ba18ad0-6609-4472-b745-d7fa314dc9a1" /> | **Energy and Modernity.** This vibrant purple adds a dynamic and modern feel that reflects the energetic atmosphere of events. It will be used for secondary actions, highlighting special offers, or adding a touch of brand personality without competing with the primary call-to-action. |
| **Accent** | `#FF6B6B` | <img width="141" height="143" alt="{5A7BAEED-77C2-4FD0-9F2B-813E7E0B655D}" src="https://github.com/user-attachments/assets/40248368-6afd-43cf-a032-cdac8c5911db" /> | **Attention and Urgency.** This bright, energetic coral-red is used sparingly to draw immediate attention. It is perfect for notifications, error states, or highlighting urgent information (like a "Limited Time Offer" badge), ensuring users see critical information at a glance. |
| **Backgrounds & Surfaces** | `#FFFFFF` / `#F5F7FA` (Light)<br>`#121212` / `#1E1E1E` (Dark) | N/A | **Clarity and Focus.** Our neutral backgrounds (white/gray for Light Mode, black/dark gray for Dark Mode) provide a clean, uncluttered canvas. This ensures that content, especially product images and text, is highly legible and that the interactive colors stand out, guiding the user's focus. |
| **Text** | `#1A1A1A` / `#5F6A7D` (Light)<br>`#FFFFFF` / `#B0B3B8` (Dark) | N/A | **Readability and Hierarchy.** The high-contrast text colors are chosen for maximum legibility on mobile screens. The use of a primary and a secondary text color helps to establish a clear visual hierarchy, making information easy to scan and understand quickly. |```

The consistent use of these colors across both Light and Dark modes ensures a cohesive brand experience while prioritizing user comfort and accessibility.


### 2.2 Font Usage and Rationale

Body / UI Font (Inter)

Inter is optimized for screens, offering excellent readability at small sizes, which is critical for menus, receipts, and payment forms in a busy event setting. Its neutral style feels modern and digital-first, ensuring the app communicates trust and efficiency without distraction.

Headers / Branding Font (Montserrat)

Montserrat adds character and presence, making headers, section titles, and taglines stand out. Its geometric style feels bold and energetic, which matches the lively atmosphere of concerts and festivals while reinforcing TapAndToast’s modern brand identity.

Fallback Fonts (SF Pro / Roboto)

Using SF Pro on iOS and Roboto on Android ensures the app always feels native to the platform. These system defaults guarantee smooth performance, wide language support, and user familiarity, reinforcing trust in a payment-handling app.

### 2.3 Icon and images

Venue / Bar Selection

Using real images of bars makes the experience feel personal and event-specific, helping users quickly identify where they want to order from. Adding overlays ensures the text is always readable, while icons like location pins or wait-time clocks give quick, actionable context without clutter.

Menu Items

Small product photos give authenticity and help users feel confident in their choices. When photos aren’t available, vector icons maintain consistency and clarity. Category icons (beer, cocktails, food) make browsing fast and intuitive, reducing friction in a busy event setting.

Order & Pickup Flow

Icons like QR codes, checkmarks, and notifications communicate progress instantly, which is critical in crowded venues where attention is divided. Simple illustrations for pickup instructions keep the experience approachable while avoiding information overload.

Style Guidelines

Outline icons with rounded edges create a modern and friendly look, aligning with the event vibe. Real photos paired with fallback illustrations ensure flexibility, while rounded corners and soft shadows keep the UI visually consistent and trustworthy.


### 2.4 UI Prototype (Figma)


### 2.5 Navigation Pattern

Login / Onboarding

Starting with a simple login ensures security and personalization, letting users save payment methods and order history. A quick onboarding screen can explain the core benefit — “Skip the line, not the show” — before entering the main flow.

Bar Selection

Choosing the bar first reflects the real-world event setup, where multiple bars may exist. Showing each bar with an image makes it easy to identify, while small icons for location or wait time help users decide quickly without confusion.

Main Page / Promotions

Highlighting featured products or specials at the top gives venues a way to drive sales while offering users a shortcut if they see something appealing immediately. This reduces steps for those who just want the most popular options fast.

Category Browsing

For users with specific preferences, categories like cocktails, bottles, or food make exploration structured and intuitive. Icons paired with categories reduce cognitive load, making navigation smooth even in noisy, distracting environments.

Item Selection & Cart

Selecting an item with quantity controls and an “Add to Cart” button mirrors e-commerce best practices, giving familiarity. The cart in the top-right corner provides quick access and transparency, so users can see costs and adjust orders without backtracking.

Checkout & Payment

The checkout screen offers a full order summary, reinforcing confidence before paying. Tapping the pay button hands off to a secure banking API, which builds trust for users handling money in a crowded setting.

Order Confirmation & QR Code

After payment, the QR code becomes the digital “ticket” for pickup. A status message (“Not ready yet” → “Your order is ready”) reduces uncertainty and lets users enjoy the event while they wait. The bartender scanning the QR finalizes the flow, closing the loop seamlessly.