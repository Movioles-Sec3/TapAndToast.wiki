# MS7: Aspects of the UI/UX implementation

## 1. Value Proposition with Smart & Context-Aware Features

At this point, we have already defined the basic value proposition of TapAndToast. To complement it, we now highlight how the smart features and the context-aware (CAS) features add value to our solution.

First, the smart features directly improve both the user experience and the venue’s operations. For example, the re-order and favorites option reduces friction by allowing users to complete an order in just a few taps, which increases conversion rates and overall sales. Predictive analytics for stockouts notify managers before products run out, avoiding lost revenue and customer frustration. The system also provides real-time wait time estimations and guides users to the express pickup lane, reducing queue abandonment and maximizing throughput. In addition, dynamic promotions and cross-selling strategies boost the average order value while giving sponsors measurable ROI. Finally, fraud and anomaly detection in payments and QR validation ensures secure transactions, which builds trust and protects revenue.

Second, the context-aware features allow the app to adapt to the real conditions of crowded events. The system automatically reacts to the environment: in low-light or noisy venues, it increases screen brightness, enables flashlight for QR scanning, and sends notifications with vibration or high-contrast visuals, ensuring fast and accurate order pickup. In case of poor connectivity, the app saves the cart locally and retries synchronization when the network returns, reducing failed orders. With geofencing, the menu and QR codes adapt to the user’s specific venue and time, preventing errors and fraud. The app also adjusts performance based on device and network conditions, using lighter assets for slower connections to keep loading times low. Lastly, accessibility features such as screen reader support, font scaling, and larger touch areas guarantee that all attendees, including visually impaired users, can successfully use the system.

Together, these smart and CAS features transform TapAndToast into more than just a digital ordering platform. They create reliable, efficient, and inclusive experiences for attendees while giving venue managers powerful tools to increase sales, streamline operations, and make data-driven decisions in real time.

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
https://www.figma.com/proto/AZb38veyLQVjvdfvM4wiEd/TapAndToast?node-id=1-488&t=hwztAMRkGtm4xUtY-1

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

## 3. Views  
For this point, we created the following six views:  

1. **Login (Username and Password)**  
2. **Home**  
3. **Categories**  
4. **Products**  
5. **Order Summary**  
6. **Order Pickup**  

---

## Frontend-Kotlin  

📌 **Repository:** [Frontend-Kotlin](https://github.com/Movioles-Sec3/Frontend-Kotlin.git)  

### 1. Login (Username and Password)  
<img width="269" height="585" alt="Login View" src="https://github.com/user-attachments/assets/10501f50-112e-43ce-96f5-8a9c589da542" />  

### 2. Home  
<img width="272" height="588" alt="Home View" src="https://github.com/user-attachments/assets/6aa48f21-eecf-4590-a115-4b227a49eef2" />  

### 3. Categories  
<img width="187" height="417" alt="Categories View" src="https://github.com/user-attachments/assets/b30a2731-5108-4534-a531-b0afdf165bb3" />  

### 4. Products  
<img width="186" height="409" alt="Products View" src="https://github.com/user-attachments/assets/edbec340-09dc-4f4e-8882-a57721048023" />  

### 5. Order Summary  
<img width="212" height="421" alt="Order Summary View" src="https://github.com/user-attachments/assets/a758a160-113b-437e-b152-ce15b8b6ba6e" />  

### 6. Order Pickup  
<img width="189" height="419" alt="Order Pickup View" src="https://github.com/user-attachments/assets/31618d0d-af4d-4904-a454-c4489d876c0a" />  



---

## Frontend-Flutter  

📌 **Repository:** [Frontend-Flutter](https://github.com/Movioles-Sec3/Frontend-Flutter.git) 

### 1. Login 
<img width="269" height="585"![loginflutter](https://github.com/user-attachments/assets/2a186a2a-5024-4005-92bf-44a3e78958e5)/> 


### 2. Home  
<img width="269" height="585"![homeflutter](https://github.com/user-attachments/assets/82db7c4b-11ba-4b45-a1c1-25fd35882870) /> 

### 3. Categories  
<img width="269" height="585"![categoriesflutter](https://github.com/user-attachments/assets/a76d4a42-c38e-4e41-a6be-3c7f6e6eb789)/> 

### 4. Products  
<img width="269" height="585"![productflutter](https://github.com/user-attachments/assets/afed72c3-9ad4-444f-87c6-645bd9d12c19)/> 

### 5. Order Summary  
<img width="269" height="585"![orderflutter](https://github.com/user-attachments/assets/37e6e3cc-9239-4982-9e4f-2fbd275db1ff)/> 

### 6. Order Pickup  
<img width="269" height="585"![qrflutter](https://github.com/user-attachments/assets/950f62d1-8165-4a04-9235-ce0423ac21a3)/> 
