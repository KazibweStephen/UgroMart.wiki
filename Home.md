**UgroMart Description:**
**UgroMart** is a platform connecting customers to local market vendors. Users can sign up, view market vendors, and purchase local produce like food, fruits, and vegetables. UgroMart is an end-to-end solution that handles payments, deliveries, product, and order management.

**Business requirement:**
The UgroMart solution should enable UgroMart business as a platform to grow its clientele base and sell goods in a scalable, secure, and maintainable manner.
** High-Level Business requirements:**
- The system must include a module to allow new users to signup, view market vendors, and purchase local produce.
- The System must handle payments, deliveries, product and order management

**User Requirements:**
- As a **User** must be able to signup and place orders across multiple vendors
- As a **User**, I should be able to complete my orders by submitting a payment
- As a **Delivery agent**, I should be able to receive delivery notifications, with details about the order
- As a **Store Admin**, I should be able to view orders placed by users
- As a **Market Vendor**, I should be able to view, add, and update products
- As an **Inventory Admin**, I should be able to track, approve, reject, 
- As an **Accounts admin**, I should be able to view approve payments made by our payments service provider


**Functional Design(Requirements)**
* The platform should be composed of a set of microservices, that meet the UgroMart requirements, with an API Gateway that exposes a well-documented REST API to be consumed by a (non-required) Frontend Client.
* The code repository should be well documented for easy setup and installation



**Quality Of Service Requirements**
.........
.........

**Design**

*** Technology Recommendations:**
* * Development Languages: Java
* * Application Fireworks: Spring/Spring Boot
* * Client Technology: Any, but PostMan cal be used for testing
* * Containerisation technology: Docker/Docker-Compose
* * Container technology: Embedded Tomcat
* * Interprocess Communication: RabitMq, Spring Streams
* * Persistance: MySql


