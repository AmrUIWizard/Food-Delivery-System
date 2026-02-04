This project documents a food delivery system that enables customers to browse restaurants, view menus, manage a cart, and place orders with integrated payment and delivery services.

---

## Table of Contents
- [1 Project Overview](#1-project-overview)
- [2 Actors \& External Systems](#2-actors--external-systems)
- [3 Features List](#3-features-list)
  - [3.1 Authentication \& Authorization](#31-authentication--authorization)
    - [3.1.1 User Registration](#311-user-registration)
    - [3.1.2 User Login](#312-user-login)
    - [3.1.3 Logout](#313-logout)
    - [3.1.4 Role-Based Access Control (RBAC)](#314-role-based-access-control-rbac)
    - [3.1.5 Authentication Security](#315-authentication-security)
    - [3.1.6 Session / Token Management](#316-session--token-management)
  - [3.2 Cart Management](#32-cart-management)
    - [3.2.1 Add Items to Cart](#321-add-items-to-cart)
    - [3.2.2 Update Cart Items](#322-update-cart-items)
    - [3.2.3 View Cart](#323-view-cart)
    - [3.2.4 Clear Cart](#324-clear-cart)
  - [3.3 Restaurant Management](#33-restaurant-management)
    - [3.3.1 Restaurant Creation](#331-restaurant-creation)
    - [3.3.2 Restaurant Updates](#332-restaurant-updates)
    - [3.3.3 Restaurant Listing](#333-restaurant-listing)
  - [3.4 Menu Management](#34-menu-management)
    - [3.4.1 Menu Item Creation](#341-menu-item-creation)
    - [3.4.2 Menu Item Updates](#342-menu-item-updates)
    - [3.4.3 Menu Browsing](#343-menu-browsing)
  - [3.5 Order Management](#35-order-management)
    - [3.5.1 Place Order](#351-place-order)
    - [3.5.2 Order Status Management](#352-order-status-management)
    - [3.5.3 Order History](#353-order-history)
  - [3.6 Customer Management](#36-customer-management)
    - [3.6.1 Customer Profile](#361-customer-profile)
    - [3.6.2 Account Status Management](#362-account-status-management)
  - [3.7 Payment Integration](#37-payment-integration)
    - [3.7.1 Payment Processing](#371-payment-processing)
    - [3.7.2 Payment Confirmation](#372-payment-confirmation)
    - [3.7.3 Payment Security](#373-payment-security)
  - [3.8 Dashboard](#38-dashboard)
    - [3.8.1 Restaurant Dashboard](#381-restaurant-dashboard)
    - [3.8.2 System Dashboard](#382-system-dashboard)
  - [3.9 Offers \& Promotions](#39-offers--promotions)
    - [3.9.1 Offer Creation](#391-offer-creation)
    - [3.9.2 Offer Application](#392-offer-application)
    - [3.9.3 Offer Management](#393-offer-management)
- [4. Place Order Module (Detailed Design)](#4-place-order-module-detailed-design)
	* [4.1 Place Order – Flow Chart](#41-place-order--flow-chart)
	* [4.2 Place Order – Sequence Diagram](#42-place-order--sequence-diagram)+
	* [4.3 Place Order – Pseudocode](#43-place-order--pseudocode)
	* [4.4 Place Order – Entity Relationships](#44-place-order--entity-relationships)
- [5. User Registration Module (Detailed Design)](#5-user-registration-module-detailed-design)
	- [5.1 User Registration – Flow Chart](#51-user-registration--flow-chart)
	- [5.2 User Registration – Sequence Diagram](#52-user-registration--sequence-diagram)
	- [5.3 User Registration – Pseudocode](#53-user-registration--pseudocode)
	- [5.4 User Registration – Entity Relationship Diagram](#54-user-registration--entity-relationship-diagram)

---

## 1 Project Overview

This project is a food delivery system designed to model the core customer ordering flow found in real-world delivery platforms. It focuses on clean architecture, clear separation of concerns, and scalability. The system allows users to browse restaurants, explore menus, manage a shopping cart, and place orders while integrating with external payment and delivery services.

---

## 2 Actors & External Systems

| Actor / System                     | Description                                                                                                                            |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Customer                           | The end user of the system who browses restaurants, views menus, manages the cart, and places food orders.                             |
| Admin                              | Responsible for managing and monitoring the system, including overseeing users, restaurants, orders, and overall system configuration. |
| Payment Gateway (External System)  | Handles payment processing and transaction authorization during the order checkout process.                                            |
| Delivery Service (External System) | Manages order delivery operations and communicates delivery status updates back to the system.                                         |

---

## 3 Features List

### 3.1 Authentication & Authorization

Authentication ensures that users can securely access the system, while authorization controls what actions each user is allowed to perform based on their role.

#### 3.1.1 User Registration

* Customers can create an account using basic information such as name, email, and password.
* The system validates input data and ensures email uniqueness.
* Passwords are securely hashed before storage.
* Upon successful registration, the user account is created with a default role (Customer).

#### 3.1.2 User Login

* Registered users can log in using their email and password.
* Credentials are validated against stored records.
* On successful login, the system issues an authentication token (e.g., JWT or session-based token).
* Invalid credentials result in an appropriate error message.

#### 3.1.3 Logout

* Authenticated users can log out of the system.
* The authentication token or session is invalidated to prevent further access.

#### 3.1.4 Role-Based Access Control (RBAC)

* The system supports multiple roles, such as Customer and Admin.
* Customers can browse restaurants, manage carts, and place orders.
* Admins can manage restaurants, menus, users, and monitor orders.
* Access to endpoints and features is restricted based on user roles.

#### 3.1.5 Authentication Security

* Passwords are never stored in plain text.
* Secure protocols (e.g., HTTPS) are used for data transmission.
* The system may include protections such as account lockout or rate limiting to prevent brute-force attacks.

#### 3.1.6 Session / Token Management

* Authentication tokens have an expiration time.
* Refresh mechanisms can be used to renew tokens without forcing frequent logins.
* Expired or invalid tokens result in access denial and require re-authentication.

### 3.2 Cart Management

#### 3.2.1 Add Items to Cart

* Customers can add menu items from a restaurant to their cart.
* Each cart is associated with a single restaurant to avoid cross-restaurant orders.
* Quantity selection is supported for each item.

#### 3.2.2 Update Cart Items

* Customers can increase or decrease item quantities.
* Items can be removed entirely from the cart.
* Cart totals are recalculated automatically after each update.

#### 3.2.3 View Cart

* Customers can view all selected items, quantities, prices, taxes, and total cost.
* The cart reflects real-time pricing and availability.

#### 3.2.4 Clear Cart

* Customers can clear the cart manually.
* The cart is automatically cleared after a successful order placement.

### 3.3 Restaurant Management

#### 3.3.1 Restaurant Creation

* Admins can add new restaurants with details such as name, description, location, and operating hours.

#### 3.3.2 Restaurant Updates

* Admins can update restaurant information.
* Restaurants can be activated or deactivated.

#### 3.3.3 Restaurant Listing

* Customers can browse active restaurants.
* Restaurants may be filtered or searched based on criteria such as name or location.

### 3.4 Menu Management

#### 3.4.1 Menu Item Creation

* Admins can create menu items associated with a restaurant.
* Menu items include name, description, price, category, and availability status.

#### 3.4.2 Menu Item Updates

* Admins can update menu item details and pricing.
* Menu items can be marked as unavailable.

#### 3.4.3 Menu Browsing

* Customers can view menus grouped by categories.
* Only available items are displayed to customers.

### 3.5 Order Management

#### 3.5.1 Place Order

* Customers can place an order from their cart.
* The system validates cart contents and pricing before order creation.

#### 3.5.2 Order Status Management

* Orders move through statuses such as Pending, Paid, Preparing, Out for Delivery, and Completed.
* Status updates are synchronized with the delivery service.

#### 3.5.3 Order History

* Customers can view their past orders.
* Admins can view and monitor all system orders.

### 3.6 Customer Management

#### 3.6.1 Customer Profile

* Customers can view and update personal information.
* Address management is supported for delivery purposes.

#### 3.6.2 Account Status Management

* Admins can activate, suspend, or deactivate customer accounts.

### 3.7 Payment Integration

#### 3.7.1 Payment Processing

* The system integrates with an external payment gateway.
* Payments are initiated during checkout.

#### 3.7.2 Payment Confirmation

* Successful payments confirm the order.
* Failed payments result in order cancellation or retry options.

#### 3.7.3 Payment Security

* Sensitive payment data is handled only by the payment gateway.
* The system stores transaction references for auditing.

### 3.8 Dashboard

#### 3.8.1 Restaurant Dashboard

* Displays restaurant-specific metrics such as orders, revenue, and popular items.
* Helps restaurant admins monitor performance.

#### 3.8.2 System Dashboard

* Provides system-wide analytics for admins.
* Includes metrics like total users, active restaurants, order volume, and revenue.

### 3.9 Offers & Promotions

#### 3.9.1 Offer Creation

* Admins can create promotional offers such as discounts or free delivery.

#### 3.9.2 Offer Application

* Eligible offers are automatically applied during checkout.
* The system validates offer conditions and expiration.

#### 3.9.3 Offer Management

* Admins can activate, deactivate, or expire offers.

---

## 4. Place Order Module (Detailed Design)

### 4.1 Place Order – Flow Chart

```mermaid
flowchart TD
A[Start] --> B[User clicks Checkout]
B --> C[Validate Cart]

C -->|Invalid| D[Show Error]
D --> Z[End]

C -->|Valid| E[Calculate Total Price]
E --> F[Initiate Payment]

F -->|Failed| G[Payment Failed]
G --> Z

F -->|Success| H[Create Order]
H --> I[Send Order to Delivery Service]
I --> J[Confirm Order]
J --> K[Clear Cart]
K --> Z[End]
```

### 4.2 Place Order – Sequence Diagram

```mermaid
sequenceDiagram
    participant Customer
    participant CartService as Cart Service
    participant OrderService as Order Service
    participant PaymentGateway as Payment Gateway
    participant DeliveryService as Delivery Service

    Customer ->> CartService: Checkout
    CartService ->> CartService: Validate cart items
    CartService ->> OrderService: Create order request
    OrderService ->> PaymentGateway: Process payment
    PaymentGateway -->> OrderService: Payment confirmation
    OrderService ->> DeliveryService: Create delivery request
    DeliveryService -->> OrderService: Delivery accepted
    OrderService -->> Customer: Order confirmation

```

### 4.3 Place Order – Pseudocode

```
function placeOrder(customerId):
    cart = CartService.getCart(customerId)

    if cart.isEmpty():
        throw Error("Cart is empty")

    if not cart.isValid():
        throw Error("Invalid cart items")

    totalAmount = PricingService.calculate(cart)

    paymentResult = PaymentService.pay(customerId, totalAmount)

    if paymentResult.status != SUCCESS:
        throw Error("Payment failed")

    order = OrderService.createOrder(customerId, cart, totalAmount)

    DeliveryService.createDelivery(order)

    CartService.clearCart(customerId)

    return order
```

### 4.4 Place Order – Entity Relationships

```mermaid
erDiagram
    CUSTOMER ||--|| CART : has
    CUSTOMER ||--o{ ORDER : places

    CART ||--o{ CART_ITEM : contains
    MENU_ITEM ||--o{ CART_ITEM : added_to

    ORDER ||--o{ ORDER_ITEM : includes
    MENU_ITEM ||--o{ ORDER_ITEM : ordered_as

    ORDER ||--|| PAYMENT : paid_by
    ORDER ||--|| DELIVERY : shipped_via

    RESTAURANT ||--o{ ORDER : receives

```

**Entity Relationship Notes:**

* A customer can have multiple orders but only one active cart.
* An order is created from a snapshot of the cart.
* Payment and delivery are tightly coupled to a single order.
* Cart items and order items are separate entities to preserve order history.

---
## 5. User Registration Module (Detailed Design)

This section describes the **User Registration** process, including control flow, interactions, logic, and data relationships.

### 5.1 User Registration – Flow Chart

```mermaid
flowchart TD
    A[Start] --> B[User submits registration form]
    B --> C[Validate input data]

    C -->|Invalid| D[Show validation error]
    D --> Z[End]

    C -->|Valid| E[Check email uniqueness]

    E -->|Exists| F[Email already registered]
    F --> Z

    E -->|Unique| G[Hash password]
    G --> H[Create user account]
    H --> I[Persist user data]
    I --> J[Registration successful]
    J --> Z[End]

```

### 5.2 User Registration – Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant RegistrationController as Registration Controller
    participant ValidationService as Validation Service
    participant UserService as User Service
    participant UserRepository as User Repository
    participant PasswordEncoder as Password Encoder

    User ->> RegistrationController: Submit registration data
    RegistrationController ->> ValidationService: Validate input
    ValidationService -->> RegistrationController: Validation result

    RegistrationController ->> UserService: Create user
    UserService ->> UserRepository: Check email exists
    UserRepository -->> UserService: Email availability

    UserService ->> PasswordEncoder: Hash password
    UserService ->> UserRepository: Save user
    UserRepository -->> UserService: User persisted

    UserService -->> RegistrationController: User created
    RegistrationController -->> User: Registration success response

```

### 5.3 User Registration – Pseudocode

```
function registerUser(request):
    validate(request.name, request.email, request.password)

    if UserRepository.existsByEmail(request.email):
        throw Error("Email already registered")

    hashedPassword = PasswordEncoder.hash(request.password)

    user = new User(
        name = request.name,
        email = request.email,
        passwordHash = hashedPassword,
        role = CUSTOMER,
        status = ACTIVE
    )

    UserRepository.save(user)

    return user
```

### 5.4 User Registration – Entity Relationship Diagram

```mermaid
erDiagram
    USER {
        UUID id
        string name
        string email
        string passwordHash
        string role
        string status
        datetime createdAt
        datetime updatedAt
    }

    ORDER {
        UUID id
        datetime createdAt
        string status
        decimal totalAmount
    }

    CART {
        UUID id
        datetime createdAt
        datetime updatedAt
    }

    ADDRESS {
        UUID id
        string street
        string city
        string country
        string postalCode
    }

    USER ||--o{ ORDER : places
    USER ||--|| CART : owns
    USER ||--o{ ADDRESS : has

```

**Entity Relationship Notes:**
- A user can place multiple orders.
- A user maintains one active cart.
- A user can store multiple delivery addresses.

