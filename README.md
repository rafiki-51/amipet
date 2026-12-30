# RafaPet

**E-commerce & Local Delivery Platform**

Independent Software Engineering Project | Costa Rica

[Documentación en español](README.es.md)

## Project Overview

RafaPet is a full-stack e-commerce platform designed for pet product
sales and local delivery in Costa Rica.

The project combines customer-facing shopping experiences, business
administration, transactional database operations, and application
security within a modern web architecture.

Developed as an independent business initiative, RafaPet demonstrates
practical software engineering with an emphasis on maintainability,
data integrity, security, and automated quality assurance.

## Key Features

### E-commerce

- Product catalog and product detail pages.
- Persistent shopping cart.
- Guest and authenticated customer checkout.
- Transactional order creation and inventory management.
- Order idempotency and status history.
- Local delivery business model.

### Customer Management

- Customer registration and authentication.
- Personal account management.
- Order history and order details.
- Customer-specific data access controls.

### Administration

- Order management dashboard.
- Server-side pagination and filtering.
- Order status management.
- Manual payment confirmation.
- Assisted linking of guest orders to existing customer accounts.

### Digital Pet Health Records

- Pet profiles.
- Weight history.
- Vaccination records.
- Medication management.
- Reminders and medical history.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Next.js API Routes, Server Actions |
| Database | PostgreSQL, Supabase |
| Authentication | Supabase Auth |
| Rate Limiting | Upstash Redis |
| Testing | Node.js Test Runner |
| Version Control | Git, GitHub |
| Hosting Environment | Vercel |

## System Architecture

The application uses the Next.js App Router architecture, combining
public storefront pages, authenticated customer areas, administrative
interfaces, API routes, and server-side business logic.

Supabase provides authentication and PostgreSQL database services,
while transactional database functions support critical business
operations.

Upstash Redis provides checkout rate limiting.

## Security & Data Protection

Security considerations are integrated into the application architecture.

- Role-based access control.
- Server-side authentication and authorization.
- PostgreSQL Row Level Security (RLS).
- Customer data ownership validation.
- Transactional database functions with restricted execution privileges.
- Server-side input validation.
- Checkout rate limiting.
- Defensive HTTP headers.
- Environment-based configuration.
- Server-side handling of privileged credentials.

The checkout rate limiter uses a documented fail-open strategy when
Redis is unavailable. This represents an explicit availability and
security trade-off.

## Engineering Highlights

### Transactional Data Integrity

Critical order operations use PostgreSQL functions to coordinate order
creation, inventory updates, idempotency, and payment state transitions.

### Application Resilience

The checkout architecture includes timeout handling, atomic
rate-limiting operations, controlled error responses, and protection
against duplicate order processing.

### Automated Quality Assurance

The repository includes:

- 7 automated test files.
- 848 lines of test code.
- 65 test declarations, including parameterized scenarios.
- 2 reusable testing helper modules.
- 3 dedicated QA documents.

Test scenarios address authentication, authorization, input validation,
customer data isolation, administrative APIs, business rules,
concurrency, and external service failures.

These figures describe the test source inventory, not measured code
coverage or current test execution results.

## Local Development

Install dependencies:

```bash
npm install
```

Configure the required environment variables in `.env.local` according
to the setup documentation.

Start the development server:

```bash
npm run dev
```

Open `http://localhost:3000`.

Available validation commands:

```bash
npm run lint
npm test
npx tsc --noEmit --incremental false
npm run build
```

For detailed configuration instructions, see the
[initial setup guide](docs/setup-inicial.md).

## Technical Documentation

The repository includes dedicated documentation for:

- [System architecture](docs/arquitectura/vision-general.md)
- [Authentication and security](docs/arquitectura/autenticacion-y-seguridad.md)
- [Database migrations](docs/base-de-datos/migraciones.md)
- [Row Level Security](docs/base-de-datos/rls.md)
- [Database functions](docs/base-de-datos/rpcs.md)
- [Checkout and order management](docs/dominios/checkout-y-pedidos.md)
- [Payment workflows](docs/dominios/pagos.md)
- [Project evolution](docs/historial/evolucion-del-proyecto.md)

Additional technical documentation is available in the
[documentation directory](docs/README.md).

## Project Status

**In development - development temporarily paused.**

RafaPet is an independent MVP initiative. Production readiness,
commercial launch, and operational scalability remain subject to
further development and validation.

## Author

**Rafael Estrada**

Software Engineer | IAM, Cloud Security, Web Development & Automation

[GitHub Profile](https://github.com/rafiki-51)
