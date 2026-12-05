# Money Manager

An offline-first personal finance application for tracking money across accounts, wallets, and credit cards. The project is organized around explicit financial domain rules and a feature-based architecture, with local data persistence so financial records remain on the user's device.

## Live Application

[Open Money Manager](https://money-manager.ravikr08-in.workers.dev/)

## Product Goals

Money Manager is designed to give users a clear view of their financial position and a structured way to record everyday money movement.

### Core Areas

- **Dashboard:** Summarize balances, net worth, income, expenses, outstanding card balances, recent activity, and account information.
- **Accounts:** Organize financial accounts and track their balances and transaction history.
- **Credit cards:** Track card limits, outstanding balances, billing cycles, statement dates, and due dates.
- **Transactions:** Record income, expenses, transfers, and credit-card payments.
- **Categories:** Organize transactions with custom categories.
- **Recurring activity:** Define recurring transaction rules and review generated entries.
- **Reports and search:** Review spending patterns and find transactions.
- **Settings:** Manage application preferences.

> The feature list describes the product scope. Availability of individual workflows may vary as development progresses.

## Architecture

The application follows a feature-oriented, layered structure:

```text
React UI
   ↓
Application state
   ↓
Feature services
   ↓
Repositories
   ↓
Dexie / IndexedDB
```

The intent is to keep UI components separate from business operations and persistence, while keeping the application usable without a remote application server.

## Tech Stack

- React 19
- TypeScript
- Vite
- Redux Toolkit and Zustand
- Dexie with IndexedDB
- React Router
- Tailwind CSS
- Base UI and shadcn component tooling
- Lucide icons
- Cloudflare Workers for deployment

## Run Locally

### Prerequisites

- Node.js (use the version specified by `.node-version`)
- npm

Clone the repository and install dependencies:

```bash
git clone https://github.com/ravikr08/money_tracker.git
cd money_tracker
npm install
```

Start the development server:

```bash
npm run dev
```

Vite prints the local URL in the terminal.

## Available Commands

| Command | Description |
|---|---|
| `npm run dev` | Start the local development server |
| `npm run build` | Run TypeScript project builds and create the production bundle |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project Documentation

The `docs/` directory contains the product and engineering documentation, including:

- Project scope and requirements
- Domain model and business rules
- Feature definitions
- User flows
- Technical architecture and project structure

These documents explain the reasoning behind the application's data model and feature boundaries.

## Data and Privacy

The application is designed around local persistence with IndexedDB. Treat browser storage as device-local data: clear site data or browser-profile loss can remove locally stored records. Keep backups where the application provides an export workflow.

## Repository

[View the source code](https://github.com/ravikr08/money_tracker)
