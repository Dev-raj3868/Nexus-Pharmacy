# Nexus Pharmacy

A pharmacy-management interface for organizing inventory and related pharmacy operations. The project includes inventory search, invoice printing, a dashboard layout and a Supabase client.

## Project scope

Inventory search and management screens; pharmacy dashboard interface; invoice/print template; spreadsheet-oriented data support. Configure the data backend and permissions before using real inventory or customer information.

## Technology

React, TypeScript, Vite, Supabase, React Query, XLSX, Tailwind CSS, Radix UI.

## Getting started

### Prerequisites

- Node.js 20 or later and npm for the JavaScript/TypeScript application.
- Git.
- Any external services required by the source code (for example, Supabase) with credentials configured locally.

### Installation

```bash
git clone https://github.com/Dev-raj3868/Nexus-Pharmacy.git
cd Nexus-Pharmacy
npm install
```

Create a local `.env` file only when required by the application. Use variable names from the project's configuration/code or a safe example file; never commit real API keys, passwords, tokens or production credentials.

### Run locally

```bash
npm run dev
```

For a production build, run `npm run build`. Use `npm run preview` or `npm run start` only when the corresponding script exists in `package.json`.

## Configuration and security

- Keep secrets in local environment variables or your hosting provider's secret manager.
- Do not use real patient, customer or financial data in an unapproved development environment.
- Apply authentication, authorization, validation and backend row-level access policies before deployment.

## Project status

This repository documents the implementation currently present in the source tree. Feature availability, external integrations and production readiness depend on the active configuration and deployment.

## License

All rights are reserved. See [LICENSE](./LICENSE) for the project-specific usage restrictions.

## Author

**Dev Raj** — [GitHub](https://github.com/Dev-raj3868)
