# Revora --- Integrated Automotive Ecosystem

> **Beyond the Purchase.**
>
> A unified digital platform connecting car dealerships, vehicle owners,
> service centers, and spare-parts commerce throughout the vehicle
> ownership lifecycle.

------------------------------------------------------------------------

## 1. Project Overview

**Revora** is an integrated automotive ecosystem designed to manage the
complete vehicle ownership lifecycle through one digital platform.

Traditional car-buying experiences often end when the vehicle is
delivered. After that, customers may need to deal with separate
providers and disconnected processes for maintenance, repairs, spare
parts, and vehicle-history records.

Revora aims to connect these activities. It brings vehicle sales,
ownership management, maintenance operations, and spare-parts commerce
into a single system, creating a continuous relationship between
customers and automotive businesses.

The project is intended to serve both sides of the process:

-   **Customers** can discover and reserve vehicles, manage their owned
    vehicles, book maintenance, review service history, and purchase
    compatible spare parts.
-   **Dealerships and staff** can manage vehicle inventory,
    reservations, sales, delivery, maintenance records, spare-parts
    inventory, and customer activity.

## 2. Problem Statement

Car dealerships, service centers, and spare-parts shops may operate
through separate tools or manual processes. This can lead to fragmented
customer information, difficulty tracking a vehicle's service history,
inefficient appointment handling, and missed opportunities to maintain
customer relationships after a sale.

Customers may also struggle to identify spare parts that are compatible
with their exact vehicle.

Revora addresses these challenges by providing a connected platform
where vehicle, ownership, sales, maintenance, and parts information can
be managed together.

## 3. Project Vision

The vision is to transform a one-time vehicle purchase into a long-term
digital ownership experience.

A vehicle's journey within Revora can include:

1.  Discovering a vehicle in the digital showroom.
2.  Reviewing its specifications, features, and catalog.
3.  Reserving the vehicle and arranging delivery.
4.  Recording the completed sale and vehicle ownership.
5.  Adding the delivered vehicle to the customer's **My Garage**.
6.  Booking and recording maintenance or repair activities.
7.  Finding and purchasing compatible spare parts.
8.  Reviewing the vehicle's recorded history through a unified report.

## 4. Main Modules and Core Features

### 4.1 Authentication and User Management

-   User registration and login.
-   Secure password hashing.
-   User profile management.
-   Role-based access control (RBAC).
-   Separate permissions for customers, administrators, sales staff,
    service engineers, and inventory staff.

### 4.2 Digital Showroom and Car Catalog

-   Browse available car models.
-   View detailed specifications and features.
-   View vehicle images and catalog documents.
-   Search, filter, and paginate vehicle listings.
-   Manage car-model information through authorized staff.

### 4.3 Vehicle Inventory Management

-   Manage individual vehicle units separately from their general car
    models.
-   Track each physical vehicle using its Vehicle Identification Number
    (VIN).
-   Track vehicle availability and reservation status.
-   Prevent the same vehicle from being allocated to conflicting active
    reservations or sales.

### 4.4 Sales and Reservations

-   Submit vehicle reservation requests.
-   Review and manage reservations.
-   Confirm or cancel reservations according to business rules.
-   Record payment status.
-   Schedule vehicle delivery appointments.
-   Record vehicle delivery and activate the ownership record.

### 4.5 My Garage --- Vehicle Ownership Management

-   Display vehicles registered to the authenticated customer.
-   Show vehicle details and ownership information.
-   Track mileage readings.
-   Display maintenance schedules and upcoming service requirements.
-   Provide access to the vehicle's recorded maintenance and repair
    history.

### 4.6 Service Center and Maintenance Management

-   Allow customers to request service appointments.
-   Allow authorized staff to manage appointments.
-   Record inspections, maintenance, and repair work.
-   Record mileage readings, service costs, and replaced parts.
-   Maintain service records associated with the relevant vehicle.
-   Calculate or schedule upcoming maintenance based on configured
    maintenance plans.

### 4.7 Spare Parts Marketplace

-   Browse spare-parts products and categories.
-   View product details, prices, and available quantities.
-   Associate spare parts with compatible car models or vehicle
    configurations.
-   Show customers parts compatible with their vehicles.
-   Manage spare-parts catalog and inventory.

### 4.8 Cart and Orders

-   Add and remove products from a shopping cart.
-   Update item quantities.
-   Validate stock before order creation.
-   Calculate totals on the backend.
-   Create and track customer orders.
-   Preserve the product price at the time of purchase in order records.

### 4.9 Digital Vehicle History --- Vehicle Recap

Provide a consolidated view of the information recorded for a vehicle,
including:

-   Purchase and delivery details.
-   Ownership records.
-   Maintenance appointments and completed service records.
-   Repairs and replaced parts.
-   Recorded service costs.
-   Upcoming maintenance requirements.

The recap is based on information recorded in Revora. It does not
automatically verify work performed outside the platform.

## 5. User Roles

The system is designed around role-based permissions. The initial roles
may include:

  -----------------------------------------------------------------------
  Role                                Main Responsibilities
  ----------------------------------- -----------------------------------
  Guest                               Browse public vehicle and
                                      spare-parts listings.

  Customer                            Reserve vehicles, manage owned
                                      vehicles, book service, and place
                                      parts orders.

  Sales Employee                      Manage reservations, sales
                                      procedures, and vehicle delivery.

  Service Engineer                    Manage service work and record
                                      maintenance and repairs.

  Inventory Manager                   Manage vehicle and spare-parts
                                      inventory.

  Admin                               Manage users, staff permissions,
                                      system data, and overall
                                      operations.
  -----------------------------------------------------------------------

For an initial release, some staff responsibilities may be handled by
the Admin role to keep the implementation scope manageable.

## 6. Optional and Advanced Features

The following features are planned as optional enhancements and are not
required for the initial core release:

-   **Automated Maintenance Reminders:** Scheduled reminders for
    upcoming maintenance using Cron Jobs.
-   **Reservation Expiration:** Automatically expire reservations that
    remain unconfirmed beyond a configured period.
-   **PDF Vehicle Reports:** Generate downloadable vehicle-history
    reports.
-   **Email Notifications:** Send confirmations and reminders for
    reservations, purchases, orders, and service appointments.
-   **Online Payments:** Integrate a payment gateway where supported.
-   **QR Code Vehicle Access:** Provide a QR code that links to an
    authorized vehicle record or report.
-   **Analytics Dashboard:** Display sales, inventory, service, and
    order statistics.
-   **Audit Logs:** Track important staff and administrative actions.
-   **Redis Caching:** Cache suitable frequently requested data.
-   **Background Jobs:** Process non-immediate tasks asynchronously.
-   **Real-Time Notifications:** Deliver live updates for relevant order
    or appointment events.
-   **Multi-Branch Support:** Support multiple dealerships or
    service-center locations.

Advanced features will be prioritized after the core workflows are
stable.

## 7. Proposed Technology Stack

The initial backend direction is:

  Area                          Proposed Technology
  ----------------------------- ----------------------------------
  Runtime                       Node.js
  Backend Framework             Express.js
  API Style                     RESTful APIs
  Language                      JavaScript with ES Modules
  Primary Database              PostgreSQL
  ORM / Query Layer             Drizzle ORM
  Validation                    Zod
  Authentication                Session-based authentication
  Session Storage               PostgreSQL session store
  Password Hashing              bcrypt
  File Upload Handling          Multer
  Image and Document Storage    Cloudinary or equivalent storage
  API Documentation             OpenAPI / Swagger
  API Testing                   Postman
  Automated Testing             Vitest and Supertest
  Optional Scheduling           node-cron
  Optional PDF Generation       PDFKit
  Optional Background Jobs      BullMQ and Redis
  Optional Real-Time Features   Socket.IO

The stack is a proposed implementation direction and may be adjusted
during technical design.

## 8. Architecture Approach

Revora is intended to use a **Modular Monolith Architecture**.

The backend will initially run as one application, while its internal
code is divided into independent business modules. This keeps deployment
and development manageable while maintaining clear separation of
responsibilities.

A typical request flow is:

``` text
Client
  |
  v
Express Routes
  |
  v
Middlewares
(Authentication, Authorization, Validation)
  |
  v
Controllers
  |
  v
Services
(Business Logic)
  |
  v
Repositories / Data Access
  |
  v
PostgreSQL
```

Each module should own its routes, controllers, services, validation
schemas, and data-access logic where appropriate.

## 9. Initial Backend Structure

A possible starting structure is:

``` text
revora-backend/
├── src/
│   ├── app.js
│   ├── server.js
│   ├── config/
│   ├── db/
│   │   ├── index.js
│   │   ├── schema/
│   │   └── seed.js
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── cars/
│   │   ├── inventory/
│   │   ├── reservations/
│   │   ├── sales/
│   │   ├── garage/
│   │   ├── maintenance/
│   │   ├── services/
│   │   ├── spare-parts/
│   │   ├── cart/
│   │   ├── orders/
│   │   └── reports/
│   ├── middlewares/
│   ├── jobs/
│   ├── utils/
│   └── constants/
├── drizzle/
├── tests/
├── docs/
├── .env.example
├── .gitignore
├── drizzle.config.js
└── package.json
```

This is an initial organizational proposal, not a finalized
implementation contract.

## 10. Important Business Rules

Correct business behavior is essential to the system:

-   A sold or actively reserved vehicle must not be reserved by another
    customer.
-   Vehicle allocation and reservation confirmation must be protected
    against concurrent requests.
-   A vehicle should be added to a customer's garage only after the
    required delivery process is completed.
-   Only authorized staff should create or modify official service
    records.
-   Customers must only access vehicles and orders they are authorized
    to view.
-   Spare-parts compatibility must be checked against the relevant
    vehicle model or configuration.
-   Stock quantities must not become negative.
-   The backend must calculate order totals and validate prices and
    quantities; it must not trust totals supplied by the client.
-   Order items should preserve the product price at the time of
    purchase.
-   Mileage records should be validated to prevent accidental decreases,
    with an authorized correction process where needed.
-   Multi-step operations, such as vehicle delivery and inventory
    updates, should use database transactions where appropriate.
-   Vehicle-history reports should clearly distinguish records entered
    into Revora from events that have not been verified by the platform.

## 11. Data Model --- Initial Entities

The following entities are expected to form the initial database design.
Their final attributes, constraints, and relationships will be defined
during ERD design.

  -----------------------------------------------------------------------
  Domain                              Candidate Entities
  ----------------------------------- -----------------------------------
  Users and Access                    `users`, `roles`

  Car Catalog                         `brands`, `car_models`,
                                      `car_images`, `car_features`

  Vehicle Inventory                   `vehicle_units`

  Sales                               `reservations`, `sales`,
                                      `delivery_appointments`

  Ownership                           `vehicle_ownerships`

  Maintenance                         `maintenance_plans`,
                                      `maintenance_schedules`

  Service Center                      `service_appointments`,
                                      `service_records`,
                                      `service_record_parts`

  Spare Parts                         `spare_parts`, `part_categories`,
                                      `part_compatibility`

  E-Commerce                          `carts`, `cart_items`, `orders`,
                                      `order_items`

  Optional Features                   `notifications`, `payments`,
                                      `audit_logs`
  -----------------------------------------------------------------------

## 12. Development Priorities

The project should be delivered in stages:

1.  **Requirements and Planning:** Define users, workflows, scope, and
    business rules.
2.  **System Design:** Prepare the architecture, ERD, and API
    requirements.
3.  **Project Foundation:** Configure Express, PostgreSQL, Drizzle ORM,
    environment variables, and error handling.
4.  **Authentication and Authorization:** Implement accounts, sessions,
    and role-based access.
5.  **Showroom and Inventory:** Implement car models, vehicle units, and
    catalog browsing.
6.  **Sales and Delivery:** Implement reservations, sales workflows, and
    vehicle ownership registration.
7.  **My Garage and Service Center:** Implement customer vehicles,
    maintenance plans, appointments, and service records.
8.  **Spare Parts and Orders:** Implement compatibility, inventory,
    cart, checkout, and order management.
9.  **Vehicle Recap:** Consolidate vehicle purchase, ownership, service,
    and parts history.
10. **Quality and Release:** Test core workflows, document the APIs,
    review security, and prepare deployment.

Optional features should be added only after the essential workflows are
reliable.

## 13. Product and Business Potential

Revora may be developed beyond a graduation project into a product for
automotive businesses.

Potential business models include:

-   **One-Time License or Implementation:** Customize and deploy the
    system for an individual dealership.
-   **SaaS Subscription:** Offer the platform to businesses for a
    recurring subscription.
-   **White-Label Platform:** Provide a customized version branded for
    each dealership.
-   **Multi-Business Marketplace:** Expand in the future to connect
    multiple dealerships, service centers, and spare-parts sellers.

These are possible future directions, not confirmed commercial
arrangements or current product capabilities.

## 14. Key Differentiator: Digital Vehicle Passport

A key product concept is the **Digital Vehicle Passport**.

Each vehicle can have a consolidated digital profile linked to its
unique vehicle identity. The profile can present recorded purchase,
delivery, ownership, maintenance, repair, and replaced-parts
information.

In a future version, an owner may be able to share an appropriately
privacy-protected vehicle report with a prospective buyer.

The passport represents information recorded in the system; it should
not be presented as proof of events that were never recorded or
independently verified.

## 15. Project Goals

The main goals of Revora are to:

-   Connect vehicle sales and after-sales services in one platform.
-   Improve the customer experience throughout vehicle ownership.
-   Help automotive businesses organize operational workflows.
-   Maintain consistent and traceable vehicle records.
-   Make compatible spare-parts discovery easier.
-   Build a maintainable backend with clear business modules.
-   Establish a foundation that can support future product expansion.

------------------------------------------------------------------------

## Project Status

**Current stage:** Initial concept and system planning.

The architecture, modules, technology choices, data entities, and
feature lists in this document are proposed starting points. They will
be refined through requirements analysis, stakeholder feedback, database
design, and implementation.

## Repository

**Project:** Revora --- Integrated Automotive Ecosystem\
**Backend:** Node.js / Express.js\
**Database direction:** PostgreSQL\
**Architecture direction:** Modular Monolith
