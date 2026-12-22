# Job Applicants - https://esparkbiz.onrender.com/docs

> **Source:** [esparkbiz.onrender.com](https://esparkbiz.onrender.com/docs)
> **Captured:** 2026-12-22
> **Mode:** full

---

[![Job Applicants](https://esparkbiz.onrender.com/logo.png)](https://esparkbiz.onrender.com/)

Project documentation

## Aqueous

A data storage for people applying to job portals.

[Live App](https://esparkbiz.onrender.com/applicants)[GitHub](https://esparkbiz.onrender.com/docs#repository-structure)[API Documentation](https://aqs-api.onrender.com/api/docs)

First load may take about a minute.

## Aqueous (2)

Create account in Aqueous.

Then sign in to company-specific job portals using Aqueous. You'll save time not having to register again.

## The App

### Deployment

This deployment is configured for direct access to the main application.

Authentication and authorization are not enforced in the demo deployment, allowing the applicant management interface to be explored directly.

### User Interface

- Responsive layout
- Light and dark themes
- Accessible form controls and navigation
- Applicant list with pagination, sorting, and filtering
- Applicant detail and editing views
- Reusable UI components

## The Code

### Code Policy

#### Separation of Concerns

- Especially separating data and code: contract-first.
- Feature-oriented architecture through the directory structure.

#### Single Source of Truth

- Reduce management: updating once updates everywhere.
- Make code more refactorable.

#### Automation

- Prefer automation over manually updating, generating, and synchronizing things.
- Reduce human intervention.

#### Modularity & Abstraction

- If something is used in many places, create a package for it.

#### Extraction

- Extract mechanisms rather than duplicating them.
- This forms an opinionated layer.

#### Readability

- Use domain/business jargon rather than technology or implementation jargon. Know the customer/stakeholder.
- Use self-explanatory function and variable names.
- Use comments for “why”, not “what”.

### Repository Structure

[View on GitHub](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants)

- [job-applicants/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants)

    - [apps/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps)

        - [api/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/api)
        - [web/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web)

            - [src/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src)

                - [modules/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules)

                    - [applicants/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants)

                        - [sections/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants/sections)

                            - [basic-info/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants/sections/basic-info)
                            - [education/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants/sections/education)
                            - [experience/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants/sections/experience)
                            - [technologies/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/applicants/sections/technologies)
                    - authentication/
                    - [users/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/apps/web/src/modules/users)
    - [packages/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages)

        - [api-client/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/api-client)
        - [api-contract/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/api-contract)
        - [schemas/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/schemas)
        - [server-core/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/server-core)
        - [shared/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/shared)
        - [test-data/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/test-data)
        - [ui/](https://github.com/aqs-devs/eSparkBiz/tree/main/react/job-applicants/packages/ui)

### Known Limitations

- Only Basic Info is currently implemented; infrastructure exists for other applicant sections.
- Authentication and authorization are not implemented.
- Applicant profile sections beyond Basic Info are incomplete.
- The application is intended as a demonstration/project rather than production hiring platform.
- Currently focused on the recruiter and applicant data-management workflow.
- The demo runs on free-tier hosting. After a period of inactivity, the first request can take up to a minute while the server wakes up. If data still doesn't load, the database may be powered off, so please contact me.
- Deep pages are slower, because the database must skip over earlier rows on each request. Keyset pagination would fix this, but it changes the API.

## Case Study

### Evolution

1. Initial implementation: Vanilla JS + HTML

    - MVC
    - Express backend, EJS frontend, raw SQL queries (`mysql2`)
    - Centralized middleware
        - centralized error handling
        - server-side validation (`express-validator`)
    - REST API
    - Git / GitHub
1. Frontend — EJS → React

    - React SPA
    - React Router
    - Context API
1. Developer Experience (`TypeScript`, `Zod`, `Kysely` ORM)

    - automatic schema generation
    - single source of truth
    - type safety
1. Styling (`CSS` to `Tailwind`)
1. UI components (`shadcn/ui`)

    - responsive
    - dark mode
    - accessibility
1. Data-heavy applicant list

    - data table (`TanStack Table`) — server-side pagination, sorting & filtering
    - URL-based state management (`nuqs`)
1. Architecture — Monolith → Monorepo

    - npm workspaces
    - shared packages
1. API documentation and testing — manual (archived)

    - OpenAPI contracts
    - Postman
1. API architecture — REST → oRPC

    - Contract-First API
    - Automated `OpenAPI` specification and `Swagger` UI
    - `REST` and RPC endpoints
    - Type-safe: TypeScript client types, request input types, response output types
1. Database migrations — Kysely → Drizzle

    - Kysely initially used for manual migrations
    - Drizzle introduced for migration management
1. Globalization

    - Internationalization (i18n)
    - Localization (l10n)
    - Right-to-left (RTL) support
    - `i18next`
1. Testing (`React Testing Library`)

    - Unit testing (`Vitest`, `jsdom`)
    - End-to-end testing (`Playwright`)
    - Accessibility testing (`axe`)
    - Generated test/seed data (`Faker`)

