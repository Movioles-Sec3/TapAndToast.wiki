# Sprint 1

*   [MS2: Problem Analysis & Interview Structure](MS2)
*   [MS3: Defining a solution](MS3)
*   [MS4 – Deliverable Report](MS4)

## Sprint 1– Solution context and design

### **1. Problem, Solution, Revenue Model, and Value Proposition**

#### **1.1 Selected Problem**

At high-traffic venues such as bars, concerts, and festivals, the process of purchasing food and drinks is inefficient and frustrating for both customers and staff. Attendees face long queues, forcing them to miss key moments of the event and leading to a poor customer experience. The noisy environment makes communication difficult, resulting in order errors. From a business standpoint, these inefficiencies create operational bottlenecks, lost sales opportunities, transaction errors, and a lack of real-time data to optimize inventory and staff management.

#### **1.2 Proposed Solution: TapAndToast**

**TapAndToast** is a mobile application designed to transform the purchasing experience at crowded events. The solution centralizes the ordering and payment process, allowing users to:

1.  **Browse a digital menu and order remotely** from anywhere in the venue using their phones.
2.  **Pay securely within the app**, eliminating the need to handle cash or cards at a congested bar.
3.  **Receive a unique QR code** upon payment confirmation.
4.  **Collect their order at an express pickup lane** by simply showing the QR code, thus avoiding traditional lines and the need to shout to be heard.

For venue managers, TapAndToast offers a dashboard with real-time analytics on sales, stock levels, and wait times, enabling data-driven operational decisions.

#### **1.3 Revenue Model**

The revenue model for TapAndToast is primarily **B2B (Business-to-Business)**, targeting venues and event organizers. It is structured as follows:

*   **Subscription Model (SaaS):** Venues pay a recurring monthly or annual fee to use the platform. Pricing can be tiered (e.g., Basic, Pro, Enterprise) based on venue size, transaction volume, or access to advanced features like predictive inventory analytics.
*   **Commission per Transaction:** As a complementary or alternative model, TapAndToast can charge a small percentage (e.g., 1-3%) on the total of each sale processed through the application. This model aligns the success of TapAndToast with that of its clients.
*   **Implementation & Support Fee (Optional):** A one-time setup fee could be charged for system configuration, menu digitization, and on-site staff training.

#### **1.4 Value Proposition**

The value proposition of TapAndToast is clearly differentiated for its two main user groups:

**For Event Attendees:**

*   **Time-Saving:** "Skip the line, not the show." The primary benefit is the elimination of waiting time.
*   **Convenience & Comfort:** Allows users to order from anywhere without leaving their spot or leaving belongings unattended.
*   **Frictionless Experience:** Removes the frustration of shouting orders in a loud environment and ensures order accuracy.
*   **Payment Security:** Provides secure, contactless transactions directly from their mobile device.

**For Venue Owners & Managers:**

*   **Increased Revenue:** Reduces lost sales from customers deterred by long queues and optimizes order throughput.
*   **Operational Efficiency:** Minimizes bottlenecks at the bar, reduces order errors, and streamlines the pickup process.
*   **Data-Driven Decision-Making:** Provides real-time visibility into inventory and sales trends for proactive management.
*   **Enhanced Customer Satisfaction:** Offers a modern, superior experience that encourages loyalty and repeat business.

### **3. Context Canvas**
<img width="1200" height="800" alt="MovilesSemana4 drawio" src="https://github.com/user-attachments/assets/2a93cf28-5f87-4920-a03f-6839ff0b25e9" />

### **4. Personas**

#### 4.1 Prospective Persona - Live event attendee

This persona represents Sebastian, a student finishing his studies that likes to go to live events, like concerts, festivals and others. He just wants to enjoy the most out of the event and not miss a lot if he wants to buy something.

<img width="750" height="800" alt="p1 drawio (1)" src="https://github.com/user-attachments/assets/cffc868c-c462-41ad-bb80-926f46bacb7f" />



#### 4.2 Prospective Persona - Venue Operations Manager

This persona represents Santiago, a venue manager who oversees operations during concerts, festivals, and private events. His main goals are to avoid stockouts, keep lines short, and improve the customer experience while increasing sales. 

<img width="750" height="800" alt="p2 drawio (3)" src="https://github.com/user-attachments/assets/5d1342df-bfe4-41cd-a2b2-054231ec7d56" />



#### 4.3 Prospective Persona - Bar Operations Manager 


This persona represents Elena, an Operations Director of a renowned bar in Bogotá, showcasing her main pain points and the key operational bottlenecks she faces.
<img width="750" height="800" alt="p3 drawio" src="https://github.com/user-attachments/assets/1373464f-7d0d-43bd-a3ff-bbd6279050c7" />

#### 4.4 Analytics Persona - Bar Owner

This persona represents Andrea Gonzalez, a bar owner in Bogota. Her main goals are to analyze sales performance and customer behavior during live events, identify peak hours, and understand which items are most popular. She expects accurate, real-time dashboards for sales, stock, and wait times to make quick operational decisions.

<img width="750" height="800" alt="analyticsper drawio" src="https://github.com/user-attachments/assets/c01930ba-ad0e-44d8-a7c3-8af84c6ead9f" />

### **5. Empathy Maps**

#### 5.1 Empathy Map: The Venue Attendee 
<img width="650" height="800" alt="Empathy map Template_2025-09-05_02-48-32" src="https://github.com/user-attachments/assets/3be320ad-15b2-47f5-8eb0-b5224973d393" />

#### 5.2 Empathy Map: Venue Operations Manager
<img width="650" height="800" alt="Agregar un título(3)" src="https://github.com/user-attachments/assets/17c338b6-0b7c-4490-906f-17866ae90c9f" />


#### 5.3 Empathy Map: Live Event Attendee
<img width="650" height="800" alt="Empathy map Template_2025-09-05_03-00-36" src="https://github.com/user-attachments/assets/1bbc7203-719a-4623-9337-72dacb1d70f2" />

#### 5.4 Empathy Map: Bartender / Bar Staff

<img width="650" height="800" alt="Agregar un título(4)" src="https://github.com/user-attachments/assets/ccc59390-5e80-4b58-a5f5-ae3124a845c1" />


#### 5.5 Empathy Map: Event Technology Coordinator

<img width="650" height="800" alt="Agregar un título(5)" src="https://github.com/user-attachments/assets/3b207a77-95f2-4dee-8617-6107167a01fe" />


### **6. Business Questions**

---

#### **Type 1 – App’s Telemetry (2 questions)**  
- **Q1:** What proportion of QR code scans fail on the first attempt, segmented by device/OS, scanner API version, and ambient-light range, , over the last 30 days?  
- **Q2:** In which step of the flow (menu, cart, payment, QR pickup) does the app register the highest error/failure rate, and with which device/OS combinations?

---

#### **Type 2 – Direct User Experience Improvement (4 questions)**  
- **Q3:** At which step of the checkout process do most users abandon their orders, and what patterns (payment method, item type, waiting time) are associated with it, by hour of day?  
- **Q4:** What is the median waiting time from “order ready” notification to “order picked up,” segmented by peak vs. off-peak hours?  
- **Q5:** Which product categories are most frequently re-ordered during events, and at what times, by venue/location?  
- **Q6:** What is the median time-to-success for scanning and validating a QR code, by camera permission status and in-app guidance (with vs. without overlay), and how does it change after UI tweaks?

---

#### **Type 3 – New or Deprecated/Updated Features (4 questions)**  
- **Q7:** What percentage of users adopt the favorite/re-order feature, and by how much does it reduce order completion time versus the standard flow (median and p95), by cohort?  
- **Q8:** How does the fast pickup lane perform versus the standard bar queue in measurable outcomes: average wait time, queue abandonment rate, orders per hour (throughput), and % on-time pickups, segmented by peak vs. off-peak?
- **Q9:** How much interest is there in a potential seat-delivery feature, measured by in-app searches/taps for it and feedback requests, and what is the modeled impact on prep/serving times?  
- **Q10:** What percentage of users adopt Guest Checkout, and how does it change checkout completion rate and time vs. Login-required, segmented by new vs. returning users and peak vs. off-peak?

---

#### **Type 4 – Benefits from Data (2 questions)**  
- **Q11:** Which products are most likely to run out of stock during peak times, based on real-time sales velocity and replenishment history, and what is the predicted time-to-stockout (ETA) per item?  
- **Q12:** Which product pairings drive the highest incremental cross sell probability (add-on within the same order), controlling for time of day and event type?

---

#### **Type 5 – Performance Sensitivity (2 questions)**  
- **Q13:** What is the p95 app loading time (from open to usable menu) across device classes and network conditions, and how does it shift after performance optimizations?  
- **Q14:** What is the p95 time from “Pay” tap to confirmed payment, segmented by network type (Wi-Fi/4G/5G) and device class?
