# BiltyFlow transport workspace

BiltyFlow helps transport businesses manage consignment notes (bilties), customer details, and account-specific PDF layouts.

## Run locally

Requirements: Node.js 22.12 or newer and a PostgreSQL development database whose schema is ready for this version of the app. Keep development data separate from production data.

Install dependencies in both applications:

```sh
cd TM_Backend
npm ci
```

```sh
cd TM_Frontend
npm ci
```

Create local environment files from each application's `.env.example`. Configure the backend to use your development database and a fresh `JWT_SECRET` with at least 32 random bytes. Keep `.env` files private.

Start the backend:

```sh
cd TM_Backend
npm run dev
```

In another terminal, start the frontend:

```sh
cd TM_Frontend
npm run dev
```

Open the local URL printed by Vite. In the workspace sidebar, **PDF design** lets you set carrier details, logo, field labels, terms, visibility, numbering, paper size, and orientation. **Download PDF** opens the browser print dialog; choose **Save as PDF** to save a copy.

## Frontend source layout

```text
TM_Frontend/src/
├── app/                 # Routing and protected-route composition
├── features/             # Pages, components, and domain logic by feature
│   ├── auth/
│   ├── bilties/          # Bilty pages and PDF generation
│   ├── customers/
│   ├── dashboard/
│   ├── documents/        # Account-specific PDF settings
│   ├── home/
│   ├── settings/
│   └── vehicles/
├── shared/               # Reusable components, API, types, and global styles
└── main.tsx              # Vite entry point
```
