# football-club-manager

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](./package.json)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)](./vite.config.js)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](./tailwind.config.js)

Web app for managing amateur and semi-pro football clubs — members, dues payments, league standings, and tournament fixtures — backed directly by Google Sheets with zero standalone database server.

## Architecture

```mermaid
flowchart LR
  Pages["React Pages (Dashboard, MemberList, PaymentDashboard, TournamentManagement, MatchFixtures, LeagueTable)"] --> Context["AppContext (React Context State)"]
  Context --> Sheets["googleSheetsService.js (Google Sheets API + OAuth 2.0)"]
  Sheets --> Store["Google Sheets Club Workbook"]
```

## Features

- Member registration and squad profile management (`MemberForm.jsx`, `MemberList.jsx`)
- Payment tracking and dues summaries (`PaymentDashboard.jsx`)
- League table standings, match fixtures, and knockout tournament brackets (`LeagueTable.jsx`, `MatchFixtures.jsx`, `TournamentManagement.jsx`)
- Google Sheets API storage without provisioning a separate database (`googleSheetsService.js`)

## Tech Stack

- **Frontend**: React, Vite, Tailwind CSS
- **State**: React Context (`src/context/AppContext.jsx`)
- **Backend**: Google Sheets API (`src/services/googleSheetsService.js`)
- **Auth**: Google OAuth 2.0

## Repository Structure

```text
football-club-manager/
├── src/
│   ├── components/   # Layout shell and MemberForm UI
│   ├── context/      # AppContext club state provider
│   ├── pages/        # Dashboard, LeagueTable, MatchFixtures, MemberList, PaymentDashboard, TournamentManagement
│   └── services/     # googleSheetsService.js integration
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

```bash
git clone https://github.com/tranhoangtu-it/football-club-manager.git
cd football-club-manager
npm install
npm run dev
```

Production build & lint:

```bash
npm run build
npm run lint
```

### Google Sheets Setup

1. Create a Google Cloud project and enable the Google Sheets API.
2. Configure OAuth 2.0 credentials for the local/production origin.
3. Fill in the required Google API configuration in your `.env` file.

## License

Licensed under the [MIT License](./LICENSE).
