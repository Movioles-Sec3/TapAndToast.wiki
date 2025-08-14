# 1. Selected Problems

1.  **QR-Based Order and Entry Management for Venues:** The administrative process for sales and entry at busy bars and events is inefficient, leading to long queues, operational bottlenecks, and a poor customer experience.

2.  **Friction and Insecurity in High-Volume Transactions:** In high-traffic environments like festivals and nightclubs, the payment and order confirmation process is fragmented and insecure. Staff must handle cash in chaotic conditions or rely on slow point-of-sale terminals, leading to payment errors, long transaction times, and a lack of a clear, verifiable record for both the customer and the business.

3.  **Degraded Attendee Experience and Engagement:** During live performances and events, attendees face a critical trade-off: either miss key moments of the event by waiting in line for refreshments or forgo purchasing altogether. The current system forces a disconnect from the primary experience, reducing overall event satisfaction and causing patrons to feel their time is not valued.

4.  **Lack of Real-Time Operational Data for Venue Management:** Venue operators lack real-time visibility into their sales operations during peak hours. They cannot effectively track inventory, identify sales trends as they happen, or dynamically manage staff allocation between different service points. This results in stockouts of popular items, inefficient service, and lost opportunities for revenue optimization.

---
# 2. Interview Structure

## 2.1 Interview Structure (Andrés Caballero)

This document outlines the interview structure for the primary problem: **QR-Based Order and Entry Management for Venues**. 

**Interview Title:** Exploring the Purchase and Operational Experience at Bars and Events.
**Interviewer:** Andrés Caballero
**General Objective:** To deeply understand the processes, frustrations, and needs of customers and staff during the purchase of drinks, food, or tickets in a high-traffic environment to validate the need for a digital solution.

### A. Introduction & Warm-up (5 minutes)
* **Purpose:** To build rapport, establish a comfortable atmosphere, and understand the interviewee's general context.

| Question | Purpose of the Question |
| :--- | :--- |
| 1. To start, could you tell me a bit about yourself? (If a customer: How often do you come here or to similar places? If staff: What is your role, and how long have you been working here?) | To understand the interviewee's profile and their level of experience with the problem's environment. |
| 2. Can you describe a typical weekend night at this venue from your perspective? What words would you use to describe the atmosphere? | To set the scene and evoke the emotions and sensations associated with the experience. |

### B. Problem Exploration & Current Process (15 minutes)
* **Purpose:** To map the current user journey and identify specific friction points, delays, and frustrations.

| Question | Purpose of the Question |
| :--- | :--- |
| 3. Can you walk me through the step-by-step process, from the moment you decide you want to buy something (a drink, a ticket) until you have it? | To map the "happy path" and the steps of the current process to visualize the user/operator journey. |
| 4. What would you say is the slowest or most frustrating part of that entire process? Why? | To identify the main "pain points" or bottlenecks from the interviewee's perspective. |
| 5. Have you ever had an issue with an order (it was wrong, took too long, payment problems)? Could you tell me about it? | To collect specific anecdotes that reveal hidden problems or the consequences of current inefficiencies. |
| 6. **(For Staff/Admin)** How do you manage peak demand? What tools, if any, do you currently use to manage orders and payments? | To understand the operational challenges and the limitations of current tools (or the lack thereof). |

### C. Proposed Solution Validation (10 minutes)
* **Purpose:** To neutrally introduce the core concept of the solution and gather initial reactions, ideas, and potential barriers to adoption.

| Question | Purpose of the Question |
| :--- | :--- |
| 7. Imagine a system where you could use your phone to see the menu, order, pay, and receive a QR code. Then, you'd just go to a pickup point, show the code, and get your order without the traditional queue. What’s the first thing that comes to your mind when you hear that? | To get an initial, unbiased reaction to the core value proposition. |
| 8. What benefits do you think a system like this could have? And what drawbacks or problems would you be concerned about (e.g., payment security, people cutting the line, tech failures)? | To identify perceived benefits (for marketing) and barriers/concerns (to be solved in the design phase). |
| 9. How comfortable would you be using a system like this to pay? Is there any feature you would consider essential? | To gauge the willingness for tech adoption and capture key functional requirements from the user's perspective. |

### D. Closing (5 minutes)
* **Purpose:** To thank the interviewee and leave the door open for future collaboration.

| Question | Purpose of the Question |
| :--- | :--- |
| 10. To wrap up, is there anything else you think is important for me to know about this topic, or anything I haven't asked? | To capture any valuable information that might have been missed during the structured part of the interview. |
| 11. Thank you so much for your time. We are developing a solution for this—would you be open to being contacted in the future to test a prototype? | To show gratitude and validate the interviewee's interest in becoming an early adopter for future usability testing. |


## 2.1 Interview Structure (Andres Chaparro)

This interview structure is designed to explore the problem: **Friction and Insecurity in High-Volume Transactions**. The goal is to understand the user's experience and perceptions surrounding the act of payment and order confirmation in crowded, high-pressure environments.


**Interview Title:** Deconstructing the Moment of Payment at High-Traffic Venues
**Interviewer:** Tomas Pardo
**General Objective:** To uncover the specific frictions, anxieties, and security concerns that users (both customers and staff) experience during the payment and order confirmation process at busy events, in order to validate the need for a more secure and streamlined digital transaction system.

#### A. Introduction & Warm-up (5 minutes)
*   **Purpose:** To build rapport, establish a comfortable atmosphere, and understand the interviewee's general context regarding payments in social settings.

| Question                                                                                                                              | Purpose of the Question                                                                                               |
| :------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------- |
| 1. To get started, could you tell me a bit about the last live event or crowded bar you went to? What was the general vibe?             | To warm up the interviewee and transport them mentally into the relevant environment.                                 |
| 2. When you're at a place like that, how do you typically prefer to pay for things—cash, card, or something else? Why do you prefer that method? | To understand the user's current payment habits and the reasoning (convenience, security, speed) behind them. |

#### B. Problem Exploration: The Transaction Journey (15 minutes)
*   **Purpose:** To dive deep into the specific moment of the transaction, mapping out the steps, emotions, and potential points of failure.

| Question                                                                                                                                | Purpose of the Question                                                                                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3. Can you walk me through the step-by-step process of paying for an order during a peak hour? Start from the moment you have your wallet or phone out. | To map the micro-journey of the payment itself, identifying each action and potential delay.                                                               |
| 4. What is the most stressful or anxious part of that process for you? Is it waiting for the card machine, handing over your card, checking the change, or something else? | To pinpoint the exact emotional low points and identify the primary source of "friction" and "insecurity."                                                  |
| 5. Tell me about a time when a payment went wrong in a crowded place. For example, you were charged the wrong amount, the terminal failed, or there was a mix-up with your order after paying. | To gather specific, powerful anecdotes that highlight the real-world consequences of a fragmented and insecure payment system.                               |
| 6. **(For Staff/Admin)** How do you ensure accuracy when handling dozens of cash and card payments in a short amount of time? What’s the procedure if a customer claims they paid but you have no record of it? | To understand the operational nightmare from the business side, focusing on reconciliation, accuracy, and dispute resolution.                              |
| 7. After you've paid, what kind of confirmation or proof of purchase do you typically receive? How confident do you feel that it will guarantee you get the correct order? | To investigate the "verifiable record" aspect of the problem and gauge the user's level of trust in the current confirmation process (e.g., a flimsy receipt or just verbal confirmation). |

#### C. Solution Ideation & Validation (10 minutes)
*   **Purpose:** To gauge reactions to a system that digitizes and secures the transaction, and to identify key features needed to build trust.

| Question                                                                                                                                                                | Purpose of the Question                                                                                                                                                           |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 8. Imagine a system where you could handle the entire payment securely on your phone before you even get to the counter. Your payment is confirmed with a unique digital code. What is your gut reaction to that idea? | To get an unfiltered, initial response to the core concept of pre-payment and digital verification, separating it from the queuing problem.                                        |
| 9. From a security and trust perspective, what would your biggest concerns be with using an app to pay at a venue like this? (e.g., data privacy, fake apps, connection issues) | To proactively uncover potential barriers to adoption and identify the fears that the design must address.                                                                          |
| 10. What specific feature or guarantee would make you feel 100% confident and secure using such a system to handle your payment? (e.g., seeing the charge in your bank app instantly, a clear order history) | To move from problems to solutions by asking the user to define what "secure" and "trustworthy" means to them, generating key feature requirements for the app. |

#### D. Closing (5 minutes)
*   **Purpose:** To thank the interviewee and open the door for future feedback and testing.

| Question                                                                                                                              | Purpose of the Question                                                                                                |
| :------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| 11. Is there anything else you’d like to share about your experiences with payments at busy venues that we haven’t talked about?        | To catch any final insights or important details that might not have fit into the structured questions.                |
| 12. Thank you for your time; this has been incredibly helpful. We are in the early stages of designing a solution. Would you be willing to look at a prototype in the near future? | To show appreciation, reinforce that their input is valued, and build a list of potential users for future usability testing. |
