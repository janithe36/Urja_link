# Urja-Link India (Frontend v2)

Web frontend for **Urja-Link India**, a rooftop solar potential exploration and planning platform built with Next.js, React, TypeScript, and Tailwind CSS.

> **Related Repository:** The earlier Python/PyTorch SolarNet+ and Django REST prototype lives in [`janithe36/Urja-Link`](https://github.com/janithe36/Urja-Link).

## Overview

This application provides an interactive multi-page interface for exploring rooftop solar potential, state-level energy deficits, PM Surya Ghar subsidy estimation, hardware browsing, marketplace views, technician registration, and multilingual (English / Hindi) navigation.

> **Prototype Note:** Several assistant and telemetry views (including `CopilotBot.tsx`) currently use client-side simulated responses and placeholder datasets while awaiting full backend API integration. Verify API connectivity before treating figures as live grid or subsidy data.

## Key Features

- **Interactive Solar Map Views:** Map integrations using both Leaflet (`react-leaflet`) and Google Maps (`@react-google-maps/api`) with polygon/area selection and address search components.
- **Role & Portal Pages:** Dedicated routes for users, government, agencies, admin, technicians, marketplace, hardware store, checkout, orders, and maintenance.
- **Data Visualization & Export:** Charts with Recharts (`ROIChart`, `AnalyticsDashboard`) plus PDF and spreadsheet export dependencies (`jspdf`, `jspdf-autotable`, `xlsx`).
- **Bilingual Interface:** English (`en`) and Hindi (`hi`) translation files via `LanguageContext` (`src/i18n/en.json`, `src/i18n/hi.json`).
- **Theme Support:** Configurable theme provider and responsive sidebar navigation.

## Technology Stack

- **Framework:** Next.js 16 (App Router, `output: "standalone"`)
- **UI:** React 19, TypeScript 5, Tailwind CSS 4, Lucide React, Framer Motion
- **Mapping:** Leaflet, React Leaflet, `@react-google-maps/api`
- **Charts & Exports:** Recharts, jsPDF, jsPDF-AutoTable, SheetJS (`xlsx`)
- **Linting:** ESLint 9 with `eslint-config-next`
- **Containerization:** Dockerfile included

## Project Structure

```text
Urja_link/
├── Dockerfile
├── next.config.ts
├── package.json
├── public/
└── src/
    ├── app/
    │   ├── about/  admin/  agency/  contact/  dashboard/
    │   ├── energy-deficit/  faq/  government/  legal/  login/
    │   ├── maintenance/  marketplace/  register/
    │   ├── store/ (checkout, orders)
    │   └── technician/ (dashboard, register)
    ├── components/
    │   ├── AnalyticsDashboard.tsx  CopilotBot.tsx  LiveOperationsPanel.tsx
    │   ├── MapGoogle.tsx  MapInteractive.tsx  MapLeaflet.tsx
    │   ├── ROIChart.tsx  RoleGuard.tsx  SearchBar*.tsx
    │   └── Sidebar.tsx  SolarReportPanel.tsx  TelemetryMonitor.tsx
    ├── context/
    │   └── LanguageContext.tsx
    └── i18n/
        ├── en.json
        └── hi.json
```

## Getting Started

### Prerequisites

- Node.js 20+
- npm

### Installation

```bash
git clone https://github.com/janithe36/Urja_link.git
cd Urja_link
npm install
```

### Environment Variables

Copy `.env.example` to `.env.local` and adjust the backend API URL:

```bash
cp .env.example .env.local
```

| Variable | Description | Example |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | Base URL for the backend API service | `http://localhost:8000` |

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint checks |

## Limitations & Security Notes

- `.env.local` was previously tracked in Git history and has been untracked going forward in favor of `.env.example`. Never commit local environment files or API keys.
- Backend endpoints for live satellite segmentation, real-time grid telemetry, and RAG-based assistant responses are not bundled in this repository.

## Author

- **Mahinder (Jani)** — [@janithe36](https://github.com/janithe36)

## License

No license file has been added yet. Confirm the intended license before redistributing or reusing this code.
