# Aqueous

**A reusable applicant profile and data management application.**

Aqueous stores applicant information in one place, with the goal of making job applications easier across different company portals.

[**Live Application**](https://esparkbiz.onrender.com/applicants) · [**API Documentation**](https://aqs-api.onrender.com/api/docs) · [**GitHub Repository**](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants)

> **Note:** The demo runs on free-tier hosting. Its first request may take up to a minute while the server starts.

---

## Overview

### The Idea

Create a reusable applicant profile so that applicants do not have to repeatedly enter the same information when applying through different company-specific job portals.

### The Application

The current implementation focuses on managing applicant data through a responsive interface.

**Available features**

- Applicant list with pagination, sorting, and filtering
- Applicant detail and editing views
- Responsive interface
- Light and dark themes
- Accessible form controls and navigation
- Reusable UI components

**Current scope**

Only the Basic Info section is implemented. The application also contains infrastructure for additional applicant profile sections.

### Deployment

The demo deployment provides direct access to the applicant management interface.

Authentication and authorization are not enforced in this deployment, allowing visitors to explore the application without signing in.

---

## Engineering

### Repository Structure

The project uses an npm workspaces monorepo, separating applications from shared packages.

```text
job-applicants/
├── apps/
│   ├── api/
│   └── web/
│       └── src/
│           └── modules/
│               ├── applicants/
│               │   └── sections/
│               │       ├── basic-info/
│               │       ├── education/
│               │       ├── experience/
│               │       └── technologies/
│               ├── authentication/
│               └── users/
│
└── packages/
    ├── api-client/
    ├── api-contract/
    ├── schemas/
    ├── server-core/
    ├── shared/
    ├── test-data/
    └── ui/
```

[Explore the repository on GitHub](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants)

### Engineering Principles

The codebase follows a set of principles intended to reduce duplication, simplify maintenance, and make changes easier.

| Principle | Approach |
|---|---|
| **Separation of Concerns** | Separate data from application logic. Define API contracts before implementing their consumers. |
| **Single Source of Truth** | Define information once and reuse it across the application. |
| **Automation** | Automate generation, synchronization, and repetitive maintenance instead of updating things manually. |
| **Modularity** | Extract functionality shared across multiple applications into reusable packages. |
| **Abstraction** | Extract common mechanisms rather than duplicating their implementations. |
| **Readability** | Prefer domain terminology, self-explanatory names, and comments that explain why something exists. |

---

## Case Study

### Project Evolution

Aqueous evolved through multiple iterations. Each stage addressed a different aspect of application development, architecture, or developer experience.

**1. Initial Implementation — Vanilla JavaScript and HTML**

- MVC architecture
- Express backend with EJS templates
- Raw SQL queries using `mysql2`
- Centralized middleware
  - Error handling
  - Server-side validation using `express-validator`
- REST API
- Git and GitHub

**2. Frontend — EJS to React**

- React single-page application (SPA)
- React Router
- Context API

**3. Developer Experience — TypeScript, Zod, and Kysely**

- Type safety across application layers
- Schema-driven validation
- Reduced duplication through shared definitions

**4. Styling — CSS to Tailwind CSS**

- Utility-first styling
- Consistent styling across components

**5. UI Components — shadcn/ui**

- Reusable UI components
- Responsive layouts
- Dark mode
- Accessibility

**6. Data-heavy Applicant List**

- TanStack Table for data-table functionality
- Server-side pagination, sorting, and filtering
- URL-based state management using `nuqs`

**7. Architecture — Monolith to Monorepo**

- npm workspaces
- Separate frontend and backend applications
- Shared packages for reusable functionality

**8. API Documentation and Testing — Manual Approach (Archived)**

- OpenAPI contracts
- Postman-based API documentation and testing

**9. API Architecture — REST to oRPC**

- Contract-first API development
- Automated OpenAPI specification generation
- Swagger UI
- REST and RPC endpoints
- Type-safe client, request input, and response output types

**10. Database Migrations — Kysely to Drizzle**

- Initially used Kysely with manually written migrations.
- Introduced Drizzle to manage database migrations through schema-driven migration generation.

**11. Globalization**

- Internationalization (i18n)
- Localization (l10n)
- Right-to-left (RTL) layout support
- `i18next`

**12. Testing**

- Unit testing with Vitest and jsdom
- Component testing with React Testing Library
- End-to-end testing with Playwright
- Accessibility testing with axe
- Generated test and seed data using Faker

---

## Known Limitations

| Area | Current Status |
|---|---|
| Applicant sections | Only Basic Info is implemented. |
| Authentication | Not implemented. |
| Authorization | Not implemented. |
| Applicant profiles | Education, Experience, and Technologies are incomplete. |
| Application scope | Focused on applicant and recruiter data management, not a complete hiring platform. |
| Hosting | Free-tier hosting may introduce cold starts. |

### Performance Considerations

**Cold starts**

The demo uses free-tier hosting. After a period of inactivity, the first request may take up to a minute while the server wakes up.

If the application still fails to load afterward, the database may be powered off.

**Deep pagination**

Requests for later pages are slower because the database must skip previously retrieved rows.

Keyset pagination could improve this, but would require changes to the existing API.

---

## Project Links

- [Live Application](https://esparkbiz.onrender.com/applicants)
- [API Documentation](https://aqs-api.onrender.com/api/docs)
- [GitHub Repository](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants)
