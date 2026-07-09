# Apex Desktop ERP 🚀
### Offline-First Clean Architecture Desktop ERP for Engineering & Contracting

Apex Desktop ERP is a robust, offline-first Desktop ERP system designed specifically for contracting and engineering firms (CCTV, Solar, Lifts, Electrical, etc.). Built on a modern clean architecture using Electron, React, Vite, and Drizzle ORM, it utilizes local SQLite for lightning-fast offline operations and automatically synchronizes data with Supabase (PostgreSQL) when an internet connection is available.

---

## 🏗️ Architecture Overview

The application is structured into a backend desktop process (Electron) and a modern frontend UI (React). Data sync uses a custom bidirectional conflict-resolution engine.

```mermaid
graph TD
    A[Vite React Frontend] <-->|IPC Channels| B[Electron Main Process]
    B <-->|Drizzle ORM| C[(Local SQLite Database)]
    A <-->|Supabase Client| D((Supabase Cloud PostgreSQL))
    C <-->|Sync Service Bidirectional| D
```

### Key Technical Pillars:
* **Offline-First:** All read and write operations are executed instantly against a local, high-performance SQLite database (`better-sqlite3`).
* **Bidirectional Sync:** A custom sync service resolves conflicts using the **Last Updated Wins (LUW)** mechanism and updates both databases transactionally.
* **Dual Theme Engine:** Features an elegant B2B SaaS interface with persistent Dark Mode and Light Mode support.
* **Clean Architecture:** Solid separation of database definitions, UI components, states (Zustand), and system communication protocols (IPC).

---

## ✨ Features

### 1. Project Management
* Track and manage contracting projects (types: `Solar`, `CCTV`, `Lift`, `Electrical`).
* Set custom target budgets and contract values.
* Assign lead technicians/employees to projects.
* Store client details (name, phone, email, address).

### 2. Milestone Installments & Payments Log
* Configure installment-based projects with milestone schedules.
* Record payments against installments or track full/lump-sum contracts.
* Auto-sync payment entries directly with outstanding sales invoices.

### 3. Inventory & Purchase Catalog
* Catalog products and materials with SKU codes, units, and stock quantities.
* Set custom low-stock thresholds to prevent supply chain bottlenecks.
* Log wholesale purchase invoices and automatically update inventory stock.

### 4. Expense & Budget Controls
* Log project expenses categorized by `Labor Wages`, `Fuel`, `Hotel`, `Transport`, or `Misc`.
* Automatically check and warn the operator if a new expense exceeds the allocated project budget.
* Map operational expenses to specific employees.

### 5. Sales Invoices
* Generate project-based or single-unit product checkout invoices.
* Live balance tracking with status indicators (`Paid` vs `Pending`).
* View and print clean invoices.

### 6. Bidirectional Cloud Sync
* Real-time network health check.
* Automatic and manual synchronization options.
* Uploads local updates and downloads remote changes transactionally.

---

## 🛠️ Tech Stack

* **Frontend:** [React](https://react.dev/) (v18), [Vite](https://vitejs.dev/), [TypeScript](https://www.typescriptlang.org/), [Tailwind CSS](https://tailwindcss.com/)
* **State Management:** [Zustand](https://github.com/pmndrs/zustand)
* **Desktop Platform:** [Electron](https://www.electronjs.org/) (v31)
* **Local Database & ORM:** [Better-SQLite3](https://github.com/WiseLibs/better-sqlite3), [Drizzle ORM](https://orm.drizzle.team/)
* **Cloud Database & Auth:** [Supabase](https://supabase.com/) (PostgreSQL Cloud Instance)
* **Bundler & Builder:** [Electron Builder](https://www.electron.build/) (packaged as `.exe` installer)

---

## 📂 Project Structure

```text
├── .env                       # Local environment configurations
├── package.json               # Scripts, builds, and dependencies config
├── vite.config.ts             # Vite configuration
├── tailwind.config.js         # Tailwind stylesheet customization
├── drizzle.config.ts          # Drizzle ORM generation settings
│
├── electron/                  # Electron main & preload scripts
│   ├── main.ts                # Main process database operations & IPC handlers
│   └── preload.ts             # IPC context bridge definitions
│
├── src/                       # Frontend application code
│   ├── main.tsx               # Renderer entry point
│   ├── App.tsx                # Main view layout, modals, and tab routing
│   ├── index.css              # Styling system & variables
│   │
│   ├── components/            # Reusable React components (ThemeToggle, etc.)
│   ├── database/              # Schema mappings (schema.ts)
│   ├── store/                 # Global UI & DB Action State (useStore.ts)
│   └── services/              # API interfaces
│       ├── dataService.ts     # Main database IPC connector
│       ├── supabaseClient.ts  # Supabase client instantiation
│       └── syncService.ts     # Bidirectional SQLite <-> Cloud Sync engine
│
└── supabase_schema.sql        # Remote Postgres database creation script
```

---

## 🚀 Installation & Setup

### 1. Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (v18+ recommended) and `npm` installed.

### 2. Install Project Dependencies
Clone the repository and install packages:
```bash
npm install
```

### 3. Environment Configurations
Create a `.env` file in the root directory and copy the contents from your environment template. Fill in your credentials:

```ini
# 1. Supabase Cloud Connection & API Keys (Frontend Client)
VITE_SUPABASE_URL=https://your-supabase-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

# 2. Database dialect setting for drizzle.config.ts dual-target mapping
# Set to 'sqlite' or 'postgresql' to trigger dialect-specific Drizzle commands
DB_DIALECT=sqlite

# 3. Direct Connection String (For Drizzle PostgreSQL migrations)
DATABASE_URL=postgresql://postgres.your-project:your-password@aws-0-ap-northeast-1.pooler.supabase.com:6543/postgres
```

### 4. Database Setup

#### A. Setup Cloud Database (Supabase)
1. Go to your Supabase Project dashboard.
2. Open the **SQL Editor**.
3. Copy the entire contents of [supabase_schema.sql](file:///c:/Users/bader/OneDrive/Desktop/ERP%20System/supabase_schema.sql) and execute it. This will initialize all remote tables and constraints in your cloud PostgreSQL instance.

#### B. Setup Local SQLite Database
Run the schema generation tool locally to prepare the SQLite structure:
```bash
# Generate the Drizzle migrations
npm run db:generate

# Push schema changes to database.db
npm run db:push
```

---

## 🏃 Running the Application

### Start Development Server
Run the local dev command. This will concurrently run Vite, compile TS files, and launch the Electron application window:
```bash
npm run dev:electron
```

### Build & Package (Production installer)
To bundle the frontend resources and create a standalone Windows installation file (`.exe` executable package):
```bash
npm run package
```
The packaged installers will be generated inside the `dist-package/` directory.

---

## 📝 Available Scripts

* `npm run dev:electron` - Run the Electron desktop shell with Vite hot-reloading active.
* `npm run dev:renderer` - Open the frontend only in your default web browser.
* `npm run build` - Build the project files for production distribution.
* `npm run package` - Package the application into a Windows `.exe` installer.
* `npm run db:generate` - Generate Drizzle migration files based on `schema.ts`.
* `npm run db:push` - Push schema updates directly to the active database.

---

## 🔒 Security & Data Safety
* **IPC Isolation:** Web pages are loaded with `contextIsolation: true` and `nodeIntegration: false`. The frontend is sandboxed and communicates only via the context bridge defined in `preload.ts`.
* **Sync Resiliency:** The sync cycle uses standard database transactions (`BEGIN TRANSACTION` and `COMMIT` / `ROLLBACK`). If any record update fails, the entire batch transaction is reverted to keep local data integrity.
