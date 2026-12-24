# Carpet Cleaning & Car Wash Management System

A mobile-first, Progressive Web Application (PWA) designed to digitise and streamline the operations of carpet cleaning and car wash businesses.

The platform centralises customer management, service registration, automated pricing, order processing, payment management, staff activities, customer notifications, and pickup and delivery coordination.

The system is designed to work across smartphones, tablets, and desktop computers, providing an accessible and efficient business management solution.

---

## 1. Project Overview

The Carpet Cleaning and Car Wash Management System aims to replace manual business processes with an integrated digital platform.

The application will enable business owners and authorised staff to manage daily operations, monitor service orders, track payments, coordinate deliveries, and maintain customer records from a single system.

### Project Objectives

- Automate customer registration and service requests.
- Simplify carpet measurements and pricing calculations.
- Manage car wash services and vehicle records.
- Track service orders throughout their lifecycle.
- Improve payment management and financial accountability.
- Automate customer notifications.
- Coordinate pickup and delivery services.
- Monitor staff activities and operational performance.
- Provide business reports and analytics.

## 2. Core Features

### 2.1 Customer Management

- Register customers with unique customer IDs.
- Capture customer names, phone numbers, email addresses, and physical locations.
- Register service requests from incoming phone calls or direct system entry.
- Maintain customer service history.
- Manage customer profiles and contact information.
- Record pickup and delivery preferences.

### 2.2 Carpet Cleaning Management

- Register individual carpets against customer orders.
- Capture carpet length and width.
- Automatically calculate carpet area in square metres.

  **Area calculation:**

  `Area = Length × Width`

- Record carpet type, condition, and cleaning instructions.
- Attach carpet photographs to service orders.
- Generate unique order references.
- Track individual carpets throughout the cleaning process.

### 2.3 Car Wash Management

- Register customer vehicles.
- Capture vehicle registration numbers and vehicle types.
- Configure different car wash packages.
- Define service prices.
- Manage vehicle service queues.
- Track wash progress.
- Record completed services and payments.
- Maintain vehicle service history.

### 2.4 Automated Pricing and Invoicing

- Configure carpet cleaning prices per square metre.
- Configure car wash package prices.
- Automatically calculate service charges.
- Include transportation fees and additional services.
- Apply authorised discounts.
- Generate itemised invoices.
- Track outstanding balances.
- Generate payment receipts.

**Example carpet pricing:**

| Description | Amount |
|---|---:|
| Carpet area | 12 m² |
| Price per m² | KSh 150 |
| Cleaning charge | KSh 1,800 |
| Transport charge | KSh 200 |
| Discount | KSh 0 |
| **Total** | **KSh 2,000** |

### 2.5 Order Management and Tracking

Support the following carpet cleaning order statuses:

| Status | Description |
|---|---|
| ORDER_RECEIVED | Customer request registered |
| PICKUP_SCHEDULED | Carpet collection arranged |
| RECEIVED_AT_FACILITY | Carpet received |
| CLEANING_IN_PROGRESS | Cleaning underway |
| CLEANING_COMPLETED | Cleaning finished |
| AWAITING_PAYMENT | Payment pending |
| READY_FOR_DELIVERY | Ready for dispatch |
| OUT_FOR_DELIVERY | Dispatched to customer |
| DELIVERED | Successfully delivered |

Authorised staff can update order statuses according to their assigned permissions.

The system should maintain a history of status changes for accountability and traceability.

### 2.6 Payment Management

- Support M-Pesa STK Push payments through Safaricom Daraja API.
- Support cash payments.
- Generate payment requests.
- Record payment transactions.
- Track outstanding balances.
- Automatically update payment statuses after verified payment confirmation.
- Generate payment receipts.
- Maintain transaction history.

Payment confirmation must be verified on the backend using trusted payment provider callbacks.

### 2.7 Customer Notifications

Integrate customer communication services to send automated notifications through:

- WhatsApp.
- SMS.
- Email.

Notification events include:

- Successful order registration.
- Carpet receipt confirmation.
- Cleaning commencement.
- Cleaning completion.
- Payment requests.
- Payment confirmation.
- Delivery scheduling.
- Successful delivery.

Notifications should include relevant order references and service information.

### 2.8 Pickup and Delivery Management

- Record customer pickup and delivery locations.
- Provide free pickup and delivery within a configurable service radius.
- Calculate additional transportation charges outside the free service zone.
- Manage pickup schedules.
- Assign delivery responsibilities to staff.
- Track delivery status.
- Maintain delivery history.

### 2.9 Staff and Activity Management

- Create and manage staff accounts.
- Assign roles and permissions.
- Restrict access to authorised operations.
- Track staff activities.
- Record important business operations.
- Maintain audit logs containing the user, action, affected record, and timestamp.

Example activities:

- Customer registration.
- Order creation.
- Order status updates.
- Payment recording.
- Invoice generation.
- Delivery updates.
- System configuration changes.

### 2.10 Dashboard and Reporting

Provide business owners and administrators with operational insights.

Expected reports include:

- Total registered customers.
- Daily, weekly, and monthly orders.
- Carpet cleaning revenue.
- Car wash revenue.
- Total payments received.
- Outstanding customer balances.
- Completed and pending orders.
- Staff activity reports.
- Delivery performance.
- Business performance trends.

---

## 3. Technology Stack

The application will use a modern TypeScript-based full-stack architecture.

| Layer | Technology |
|---|---|
| Frontend | Next.js (React) |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui |
| Form Management | React Hook Form |
| Validation | Zod |
| Data Fetching | TanStack Query |
| State Management | Zustand |
| Backend | Node.js |
| API Framework | Express.js |
| ORM | Prisma |
| Database | PostgreSQL |
| Authentication | JWT |
| Password Hashing | bcrypt |
| Background Jobs | BullMQ |
| Job Queue / Cache | Redis |
| Image Storage | Cloudinary |
| Payment Integration | Safaricom Daraja API |
| WhatsApp | WhatsApp Business Cloud API |
| SMS | Africa's Talking |
| Email | Resend |
| Maps | Google Maps Platform |
| Testing | Vitest + Playwright |
| Version Control | Git + GitHub |
| CI/CD | GitHub Actions |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Database Hosting | Supabase / Neon |

---

## 4. System Architecture

The application will follow a modular architecture with a clear separation between the frontend, backend, database, and external integrations.

```text
                 CLIENT DEVICES
          Smartphones | Tablets | Desktop
                       |
                       v
              NEXT.JS PWA FRONTEND
                       |
                 REST API (HTTPS)
                       |
                       v
                EXPRESS BACKEND
                       |
       +---------------+----------------+
       |               |                |
       v               v                v
  AUTH MODULE     BUSINESS MODULES   INTEGRATIONS
                       |                |
                +------+-------+        |
                |      |       |        |
                v      v       v        v
             Customers Orders Payments  Daraja
             Carpets   Vehicles Staff  WhatsApp
             Services  Delivery Audit  SMS / Email
                |
                v
             PRISMA ORM
                |
                v
             POSTGRESQL
                |
                v
             REDIS / BULLMQ
                |
                v
           BACKGROUND JOBS
```

### Architectural Principles

- Separation of concerns.
- Modular backend architecture.
- Reusable frontend components.
- Centralised validation.
- Role-based access control (RBAC).
- Secure API endpoints.
- Database transaction management.
- Audit logging.
- Error handling and monitoring.
- Scalable service integrations.

---

## 5. Project Structure

The project will use a monorepo structure.

```text
cleaning-management-system/
│
├── apps/
│   │
│   ├── web/                         # Next.js PWA
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   └── lib/
│   │   └── public/
│   │
│   └── api/                         # Express REST API
│       └── src/
│           ├── modules/
│           │   ├── auth/
│           │   ├── customers/
│           │   ├── carpets/
│           │   ├── vehicles/
│           │   ├── services/
│           │   ├── orders/
│           │   ├── payments/
│           │   ├── deliveries/
│           │   ├── notifications/
│           │   ├── staff/
│           │   ├── audit-logs/
│           │   └── reports/
│           │
│           ├── middleware/
│           ├── integrations/
│           ├── config/
│           └── utils/
│
├── packages/
│   └── shared/
│       ├── types/
│       ├── schemas/
│       └── constants/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── docker-compose.yml
├── .env.example
├── package.json
├── README.md
└── .gitignore
```

---

## 6. Platform Requirements

### Progressive Web Application (PWA)

The application will be developed as a mobile-first PWA.

This provides:

- Installation on supported Android and iOS devices.
- App-like user experience.
- Responsive smartphone and tablet interfaces.
- Centralised application updates.
- Selected offline functionality.
- Reduced initial development and maintenance costs.

### Responsive Design Priorities

| Platform | Development Priority |
|---|---|
| Smartphones | Primary |
| Tablets | Secondary |
| Desktop | Administrative experience |

All interfaces should support touch-friendly controls, simplified forms, responsive navigation, and efficient data entry.

Offline operations must support safe synchronisation when connectivity returns. Payment confirmations must always be verified online by the backend.

---

## 7. Security Requirements

Security will be incorporated throughout the development lifecycle.

Key requirements include:

- JWT-based authentication.
- Secure password hashing using bcrypt.
- Role-based access control.
- Input validation using Zod.
- Protection against SQL injection through Prisma.
- Secure HTTP communication.
- Environment-based secret management.
- API rate limiting.
- Authentication and authorisation middleware.
- Audit logging.
- Payment callback verification.
- Secure file uploads.
- Protection against unauthorised data access.
- Database backups and recovery procedures.

---

## 8. Development Methodology

The project will be developed incrementally using an MVP-first approach.

### Proposed Development Phases

| Phase | Development Activities |
|---|---|
| Phase 1 | Project setup, database design, authentication, roles and permissions |
| Phase 2 | Customer registration and customer management |
| Phase 3 | Carpet registration, measurements and automated pricing |
| Phase 4 | Car wash management and service packages |
| Phase 5 | Order management and status tracking |
| Phase 6 | Invoices, M-Pesa integration and cash payments |
| Phase 7 | Staff activity tracking and audit logs |
| Phase 8 | Notifications and communication integrations |
| Phase 9 | Pickup, delivery and location management |
| Phase 10 | Reports, testing and deployment |

### MVP Development Priority

The initial MVP will prioritise:

1. Authentication and staff management.
2. Customer management.
3. Carpet registration and measurements.
4. Car wash service management.
5. Automatic pricing.
6. Order management.
7. Payment tracking.
8. Basic dashboard and reporting.

Advanced integrations such as WhatsApp automation, maps, and sophisticated analytics can be introduced incrementally.

---

## 9. Getting Started

### Prerequisites

Install the following development tools:

- Node.js (LTS).
- npm.
- Git.
- PostgreSQL.
- Redis (when background jobs are introduced).
- A code editor such as Visual Studio Code.

### Clone the Repository

```bash
git clone <repository-url>

cd cleaning-management-system
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Configure the required environment variables.

Example:

```env
NODE_ENV=development

DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/cleaning_db"

JWT_SECRET="your-secret"
JWT_REFRESH_SECRET="your-refresh-secret"

REDIS_URL="redis://localhost:6379"

CLOUDINARY_CLOUD_NAME=""
CLOUDINARY_API_KEY=""
CLOUDINARY_API_SECRET=""

DARAJA_CONSUMER_KEY=""
DARAJA_CONSUMER_SECRET=""
DARAJA_PASSKEY=""
DARAJA_CALLBACK_URL=""

WHATSAPP_ACCESS_TOKEN=""
AFRICASTALKING_API_KEY=""
RESEND_API_KEY=""
```

Do not commit `.env` files or production credentials to GitHub.

### Database Setup

Generate the Prisma client:

```bash
npx prisma generate
```

Run database migrations:

```bash
npx prisma migrate dev
```

### Start Development

Start the frontend and backend using the configured development scripts.

```bash
npm run dev
```

*Note: The exact scripts will depend on the root monorepo configuration.*

---

## 10. Testing Strategy

Testing will be performed at multiple levels.

| Testing Type | Tool | Purpose |
|---|---|---|
| Unit Testing | Vitest | Test individual functions and business logic |
| Integration Testing | Vitest | Test API endpoints and database interactions |
| End-to-End Testing | Playwright | Test complete user workflows |
| API Testing | Postman | Validate API behaviour |
| Security Testing | OWASP practices | Identify common application vulnerabilities |
| Responsive Testing | Browser DevTools | Verify smartphone and tablet compatibility |

Important scenarios to test include:

- Duplicate customer registration.
- Invalid carpet dimensions.
- Incorrect pricing calculations.
- Unauthorised order updates.
- Duplicate payment callbacks.
- Failed M-Pesa transactions.
- Partial payments and outstanding balances.
- Invalid delivery locations.
- Offline data synchronisation.
- Staff permission restrictions.

---

## 11. Expected Business Benefits

The system is expected to deliver the following benefits:

- Reduced manual administration.
- Improved customer experience.
- Faster service registration.
- Accurate automated pricing.
- Better order tracking.
- Improved payment accountability.
- Reduced operational errors.
- Efficient pickup and delivery coordination.
- Improved staff accountability.
- Centralised business records.
- Better management reporting and decision-making.

---

## 12. Future Enhancements

Potential future improvements include:

- Multi-branch business management.
- Multi-tenant SaaS architecture.
- Advanced business analytics.
- Automated customer loyalty programmes.
- Customer self-service portal.
- Automated expense management.
- Inventory management.
- AI-powered business insights.
- Predictive service demand analysis.
- Advanced staff performance analytics.

---

## 13. Contribution Guidelines

Contributions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Write or update relevant tests.
5. Ensure existing tests pass.
6. Submit a pull request describing your changes.

Use meaningful commit messages and follow consistent TypeScript coding standards.

---

## 14. License

This project is currently under development.

The licensing terms will be defined before public distribution.

---

## 15. Project Status

**Status:** MVP Development

**Architecture:** Modular Full-Stack Monorepo

**Application Type:** Progressive Web Application (PWA)

**Target Platforms:** Android, iOS, Tablets and Desktop

**Primary Market:** Kenyan carpet cleaning and car wash businesses

---

## 16. Project Vision

To build a reliable, secure, and scalable business management platform that helps carpet cleaning and car wash businesses digitise their operations, improve service delivery, and make better business decisions.

The long-term vision is to evolve the platform into a configurable SaaS solution that can serve multiple cleaning businesses across Kenya and eventually other markets.

**Built with TypeScript, Next.js, Node.js, Express, PostgreSQL and Prisma.**