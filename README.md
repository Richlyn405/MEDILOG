# MEDILOG

MEDILOG is a school clinic management system built as a capstone-style software engineering project. It helps digitize health records, student checkups, pharmacy inventory, and staff workflows in one place.

The goal of this project is simple: make school health operations faster, clearer, and easier to track compared to paper-based processes.

## What This System Does

- Student and staff account management with approval flow
- Medical record handling (physical exam, monitoring, certificate, medicine issuance, laboratory request)
- Pharmacy inventory tracking with stock status indicators
- Notification flow for admins and students
- Analytics dashboard for records and account activity
- AI assistant tools for transcription and summarization
- Visit forecast module for weekly and monthly planning

## Tech Stack

### Frontend

- React + TypeScript + Vite
- Bootstrap + Bootstrap Icons
- Recharts / Chart.js for visualizations

### Backend

- Node.js + Express
- MongoDB + Mongoose
- JWT authentication

### AI/ML (Current Project Setup)

- Groq API integrations (assistant features)
- Python-based visit forecasting utilities under backend/ml

## Repository Structure

```text
Soft Eng 2 System/
|- backend/          # Express API, models, controllers, routes, scripts
|- MEDILOG/          # React frontend app
|- .gitignore
|- README.md
```

## Local Setup

### 1) Install dependencies

Backend:

```bash
cd backend
npm install
```

Frontend:

```bash
cd MEDILOG
npm install
```

### 2) Configure environment variables

Create these files:

- backend/.env
- MEDILOG/.env

Add your own values for database/API keys and project configuration.

### 3) Run the app

Terminal 1 (backend):

```bash
cd backend
npm run dev
```

Terminal 2 (frontend):

```bash
cd MEDILOG
npm run dev
```

Default local ports:

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

## Key Scripts

### Backend

- npm run dev
- npm run start
- npm run create-admin
- npm run ml:train-visit-forecast
- npm run ml:predict-visit-forecast
- npm run ml:report-visit-forecast

### Frontend

- npm run dev
- npm run build
- npm run preview

## Current Status

This repository is under active development and iterative cleanup. The project includes historical scripts and backups used during feature testing and model validation.

## Notes For Reviewers

- This project was developed for academic/system implementation purposes.
- Some modules are intentionally practical over perfect while we continue improving structure and consistency.
- Feedback and cleanup suggestions are welcome.

## Contributions

- **GUI Design**: Designed the graphical user interface of MediLog, including the pages and layout of the system.
- **Research**: Helped research the background and related studies used in the project.
- **Paper**: Helped write the project paper.
- **Documentation**: Helped write the project documentation.

Co-developed with Z-fikazo369 and LadyChristaine.
