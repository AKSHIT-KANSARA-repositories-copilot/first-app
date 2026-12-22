# Homes Listing App (first-app)

A housing listing web application built with **Angular** and **TypeScript** that displays housing locations, supports browsing details, and manages property data through a service layer and local JSON Server mock API.

## Tech Stack
- Angular
- TypeScript
- HTML5 / CSS3
- JSON Server (mock REST API using `db.json`)

## Features
- Home view displaying housing locations (`home`, `housing-location`)
- Dedicated property details page with routing (`details`, `routes.ts`)
- Service-based data handling (`housing-service.ts`, `housinglocation.ts`)
- Structured mock dataset included in `db.json`

## How to Run Locally

### 1. Clone and install dependencies
```bash
git clone [https://github.com/AKSHIT-KANSARA-repositories-copilot/first-app.git](https://github.com/AKSHIT-KANSARA-repositories-copilot/first-app.git)
cd first-app
npm install
```

### 2. Run both servers at the same time (2 separate terminals)

Open **Terminal 1** (Mock API – JSON Server):
```bash
json-server --watch db.json
```

Open **Terminal 2** (Frontend – Angular app):
```bash
ng serve
```

Open `http://localhost:4200/` in your browser to use the app.
