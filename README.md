# Suvidha Foundation – Admin Dashboard

An internal MERN dashboard built for the Suvidha Foundation NGO that lets HR admins generate internship offer letters as PDFs, store them, and email them to interns in one click.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Auth0](https://img.shields.io/badge/Auth-Auth0-EB5424?logo=auth0&logoColor=white)

## Features

- **Admin login with Auth0** (organization-scoped), with refresh tokens and logout
- **Offer-letter generator** – form for name, designation, internship start/end dates, email and a *Paid / Unpaid* toggle, with field validation (required fields, Gmail address, start ≤ end date)
- **PDF generation** – the server fills an HTML offer-letter template (two variants: paid and unpaid) and converts it to a PDF through an HTML-to-PDF API, then stores the PDF link in MongoDB
- **Auto-incrementing reference numbers** derived from the current letter count
- **Letter list** – MUI Data Grid with pagination, live search by name, email or reference number, and a link to view each PDF
- **One-click email** – sends the offer letter as a PDF attachment with a standard message via Nodemailer (Gmail) and marks the record as *sent*
- Lottie animations and loading spinners for a polished UI

## Tech stack

| Layer    | Tech |
|----------|------|
| Frontend | React 18.2, Vite 4.4, MUI X Data Grid 6.16, Auth0 React SDK 2.2, Axios 1.5, react-lottie, react-spinners |
| Backend  | Node.js, Express 4.18, Mongoose 7.6, Nodemailer 6.9, Axios, dotenv |
| Database | MongoDB |
| Services | Auth0 (authentication), RapidAPI HTML-to-PDF, Gmail SMTP |
| Hosting  | Vercel (`server/vercel.json`) |

## Project structure

```
Suvidha-NGO-Admin-Dashboard/
├── client/                     # React + Vite admin UI
│   ├── public/
│   └── src/
│       ├── assets/             # Logos, icons, Lottie animations
│       ├── components/
│       │   ├── Login/  Logout/
│       │   └── DashBoard/      # Home, LetterForm, LetterList
│       ├── App.jsx
│       └── main.jsx            # Auth0Provider setup
└── server/                     # Express API
    ├── Routes/letterRoutes.js
    ├── controller/             # letter.js (PDF + DB), email.js (Nodemailer)
    ├── models/letter.js        # Mongoose schema
    ├── index.js
    └── vercel.json
```

## Getting started

### Prerequisites

- Node.js 18+ and npm
- A MongoDB database (e.g. MongoDB Atlas)
- An Auth0 application (SPA) and organization
- A RapidAPI key for an HTML-to-PDF API
- A Gmail account with an App Password for sending mail

### 1. Clone

```bash
git clone https://github.com/Ritikpcl/Suvidha-NGO-Admin-Dashboard.git
cd Suvidha-NGO-Admin-Dashboard
```

### 2. Backend (`server/`)

```bash
cd server
npm install
# create server/.env (see below)
npm start            # node index.js on http://localhost:5000 (npm run dev for nodemon)
```

| Variable             | Description |
|----------------------|-------------|
| `MONGODB_CONNECTION` | MongoDB connection string |
| `PDF_API_URL`        | HTML-to-PDF API endpoint URL |
| `PDF_API`            | RapidAPI key for the HTML-to-PDF API |
| `EMAIL`              | Gmail address used to send offer letters |
| `PASS`               | Gmail App Password for that address |
| `PORT`               | Optional, server port (default `5000`) |

### 3. Frontend (`client/`)

```bash
cd client
npm install
# create client/.env (see below)
npm run dev          # Vite dev server, http://localhost:5173
```

| Variable               | Description |
|------------------------|-------------|
| `VITE_DOMAIN`          | Base URL of the backend, e.g. `http://localhost:5000` |
| `VITE_AUTH_DOMAIN`     | Auth0 tenant domain |
| `VITE_CLIENT_ID`       | Auth0 application client ID |
| `VITE_ORGANISATION_ID` | Auth0 organization ID |

Other scripts: `npm run build`, `npm run preview`, `npm run lint`.

## API endpoints

All routes are mounted under `/api/letter`.

| Method | Path                              | Purpose |
|--------|-----------------------------------|---------|
| GET    | `/`                               | Health check (server root) |
| POST   | `/api/letter/generate`            | Build the offer letter, convert to PDF, save the record |
| GET    | `/api/letter/getAllLetters`       | List all letters, newest first |
| GET    | `/api/letter/count`               | Total number of letters (used for reference numbers) |
| GET    | `/api/letter/getLetterByEmail/:email` | Letters for one intern email |
| POST   | `/api/letter/sendEmail`           | Email the PDF to the intern and mark it as sent |

## What I learned

- Integrating Auth0 organizations into a React SPA for admin-only access
- Generating documents server-side from HTML templates and delivering them as email attachments
- Building a searchable, paginated admin table with MUI Data Grid

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
