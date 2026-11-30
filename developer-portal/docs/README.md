# Mojaloop Developer Portal


> **Scope:** Currently this portal covers **only** the following Mojaloop APIs:
>
> - **FSPIOP API** — v1.1, v2.0, and v2.0 (ISO 20022), served under `/api-fspiop`
> - **Third-party APIs** — v1.0, v2.0 Admin, and v2.0 Payment Initiation, served under `/api-thirdparty`
>
> Other Mojaloop APIs (e.g., Administration/Central Ledger, Settlement, Oracle, ALS Admin) are not yet included.

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing documentation pages in `pages/` (such as `pages/introduction.mdx` or `pages/technical-overview.mdx`). The portal updates automatically as you save changes.

## Portal Structure

- **Documentation**:
  - `pages/introduction.mdx` — Overview of Mojaloop, the problems it solves, and core platform capabilities.
- **API Reference**: Configured in `zudoku.config.tsx` to serve interactive OpenAPI definitions from `apis/`, limited to the FSPIOP API and the Third-party APIs:
  - FSPIOP: `fspiop-rest-v1.1-openapi3-snippets.yaml`, `fspiop-rest-v2.0-openapi3-snippets.yaml`, `fspiop-rest-v2.0-ISO20022-openapi3-snippets.yaml`
  - Third-party: `thirdparty-v1.0-openapi3-snippets.yaml`, `thirdparty-v2.0-admin-snippets.yaml`, `thirdparty-v2.0-payment-initiation-snippets.yaml`

## Learn More

- To learn more about Zudoku, visit the [Zudoku documentation](https://zudoku.dev/docs).