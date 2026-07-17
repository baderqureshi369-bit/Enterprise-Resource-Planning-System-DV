# Apex Desktop ERP 🚀
### Production Release (v1.1.1) — Offline-First Clean Architecture Desktop ERP for Engineering Contracting

Apex Desktop ERP is a production-grade, offline-first enterprise resource planning system tailored for contracting and engineering firms (CCTV, Solar, Lifts, Electrical, etc.). Utilizing a modern clean architecture, it runs standard operations against a local SQLite database for speed and reliability, and automatically synchronizes with a cloud Supabase cluster once internet is available.

---

## 🏗️ Architecture Overview

The application features a secure sandboxed React renderer communicating with a host-level Electron main process.

```mermaid
graph TD
    A[Vite React Frontend] <-->|IPC Channels| B[Electron Main Process]
    B <-->|Drizzle ORM| C[(Local SQLite Database)]
    A <-->|Supabase Client| D((Supabase Cloud PostgreSQL))
    C <-->|Sync Service Bidirectional| D
```

### Key Technical Pillars:
* **Offline-First Resilience**: Transactions are logged locally instantly via `better-sqlite3`. No network delays block user workflows.
* **Transactional Bidirectional Sync**: Multi-row synchronizations are protected by atomic SQLite transaction blocks (`BEGIN TRANSACTION`/`COMMIT` / `ROLLBACK`).
* **Auto-Schema Audit**: Automatic startup checking verifies local database file integrity against code definitions to avoid run-time crashes.
* **B2B SaaS Theme Engine**: Persistent vanilla CSS customization engine supporting Light and Dark modes.

---

## 📂 Features Matrix

Apex Desktop ERP includes the following modules:

### 1. Unified Dashboard
- Visual summary charts (profit/loss, revenues, active counts) computed live from local ledgers.
- System connection indicator showing active online/offline status with manual sync overrides.

### 2. Company Settings & Owner Credentials
- Configure company profile (Name, Address, phone, Email, Tax NTN) and receipt footer notes.
- Toggle tax calculations (GST percentage, default purchase/sales tax rates).
- Secure owner credentials dashboard supporting master credential changes with admin secret verification.

### 3. Employee Directory
- Log technicians, project managers, and field labor staff.
- Set pay structure definitions (Fixed Salary vs. Piece-Rate) and track rates.

### 4. Vendor Master Directory
- Store vendor details (Company Name, Contact Person, Phone, Email, City, Tax NTN, notes).
- Monitor active/inactive supplier relationships.

### 5. Registered Products & Warehouse Inventory
- Maintain material items catalog with SKU codes, description units, and alert thresholds.
- Live automatic inventory calculation derived from purchases and sales.
- Low-stock warning flags to indicate replenishment requirements.

### 6. Excel Product Import & Export
- Download pre-formatted Excel template files directly from the UI.
- Batch import hundreds of catalog products instantly using Excel sheet parsers.

### 7. Purchase Ledger
- Record incoming supplier invoices linked to vendor cards.
- Support for project allocation of bought items to track inventory absorption.
- Auto-increment inventory stock counts upon purchase ledger additions.

### 8. Project Room & Profitability
- Manage multi-month contracting projects with target budgets, start/end timelines, and assigned technicians.
- Configure milestones with custom installment amounts.
- Live profitability analyzer: calculates net margins dynamically (`Cash Collected` vs. `Materials Cost` + `Labor Cost` + `Travel Expenses`).
- Warns users if costs exceed the target project budget.

### 9. Sales & Customer Invoices (Multi-Product Invoicing)
- Create retail checkouts (Single-Unit) or associate billings to contracting milestones.
- Dynamic multi-product invoice builder supporting variable quantities, unit discounts, and automatic tax rates.
- Generate and print receipts or PDF-ready sales bills.

### 10. Expenses Logger
- Log travel, fuel, hotel, wages, and misc expenses mapped to employees and projects.

### 11. Contract Reports & Search
- Global text search across invoices, suppliers, projects, and products.
- Print-optimized reports for balance statements, income margins, and material ledgers.

---

## 🛠️ Technology Stack

| Component | Technology | Version / Details |
| :--- | :--- | :--- |
| **Frontend Framework** | React | `^18.3.1` |
| **Build Tooling / Bundler** | Vite | `^4.3.1` (Hot Module Reloading) |
| **Desktop Wrapper** | Electron | `^31.1.0` |
| **State Manager** | Zustand | `^5.0.14` |
| **Local Database Engine** | Better-SQLite3 | `^11.10.0` (with WAL enabled) |
| **Local ORM** | Drizzle ORM | `^0.32.0` |
| **Cloud Synchronizer** | Supabase JS Client | `^2.110.1` (Postgres backend) |
| **Spreadsheet Processor** | SheetJS (XLSX) | `^0.18.5` |
| **Styling Library** | Tailwind CSS / PostCSS | `^3.4.4` (Vanilla CSS themes) |
| **Package Manager** | npm | `^10.x` |

---

## 📂 Folder Structure

```text
├── .env                       # Local environment API keys & database configurations
├── package.json               # Package configurations, scripts, and build targets
├── tailwind.config.js         # Styling framework overrides
├── tsconfig.json              # TypeScript compilation specifications
├── drizzle.config.ts          # Drizzle CLI generation definitions
│
├── electron/                  # Electron Application Source Code
│   ├── main.ts                # Main process bootstrapper, SQLite connection, and IPC handles
│   └── preload.ts             # IPC context bridge sandboxing definitions
│
├── src/                       # React Renderer Application
│   ├── main.tsx               # Frontend entry loader
│   ├── App.tsx                # Layout, tab views, modals, and user workflow forms
│   ├── index.css              # Theme stylesheets and variable utility tokens
│   │
│   ├── components/            # Reusable UI modules (Dashboard charts, Theme toggles)
│   ├── database/              # Drizzle SQLite mappings (schema.ts)
│   ├── store/                 # Zustand state database triggers (useStore.ts)
│   └── services/              # API interfaces
│       ├── dataService.ts     # Frontend database IPC channel connector
│       ├── supabaseClient.ts  # Supabase client instantiation
│       └── syncService.ts     # Bidirectional conflict resolver (SQLite <-> Cloud)
│
├── supabase/                  # Supabase migrations configurations
│   ├── migrations/            # SQL migration scripts (PostgreSQL definitions)
│   └── config.toml            # Supabase emulator setups
│
└── supabase_schema.sql        # Remote Postgres database structure setup
```

---

## 🚀 Installation & Setup

### 1. Prerequisites
- **Node.js**: `v18.0.0` or higher
- **npm**: `v9.0.0` or higher
- **Git**

### 2. Clone and Install
```bash
# Clone the repository
git clone https://github.com/baderqureshi369-bit/Enterprise-Resource-Planning-System.git
cd Enterprise-Resource-Planning-System

# Install packages
npm install
```

### 3. Environment Setup
Create a `.env` file in the root directory:
```ini
# Supabase Credentials (Frontend Client Connection)
VITE_SUPABASE_URL=https://your-supabase-id.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key

# Database Dialect for Drizzle Migrations
DB_DIALECT=sqlite

# Drizzle Direct Connection URL (Postgres mapping for migrations validation)
DATABASE_URL=postgresql://postgres.your-id:password@aws-pooler.supabase.com:6543/postgres
```

### 4. Database Setup
#### Setup Cloud Tables (Supabase)
1. Go to your **Supabase Dashboard** -> **SQL Editor**.
2. Copy the contents of `supabase_schema.sql` and run them.
3. Open `supabase/migrations/20260716202909_sync_schema.sql` and execute its statements to apply updates.

#### Setup Local SQLite File
```bash
# Generate the Drizzle TypeScript metadata
npm run db:generate

# Push schema changes into local SQLite file
npm run db:push
```

---

## 🏃 Running and Packaging

### Run in Development Mode
Launches Vite development server and the Electron shell concurrently:
```bash
npm run dev:electron
```

### Build Production Binaries
Compile CSS assets, TS files, and transpile electron main process:
```bash
npm run build
```

### Package Windows Installer
Compiles assets and packages the app as a standalone `.exe` installer (via `electron-builder`):
```bash
npm run package
```
*Note: Standalone installers are saved to the `dist-package/` folder.*

---

## ⚙️ Configuration Guides

### Database Locations
- **Windows**: `%APPDATA%/desktop-erp/database.db`
- **Development**: Stored inside the local operating system AppData folders under the product ID `com.erpsystem.app`.

### Conflict Resolution Strategy
Apex ERP utilizes a **Last Updated Wins (LUW)** synchronization strategy.
1. The system audits record update timestamps (`updated_at`).
2. If local files are updated while offline (`is_synced = 0`), they overwrite cloud records with older stamps.
3. If remote cloud records are newer (due to changes from other clients), the system updates the local SQLite store transactionally.

---

## 📸 Interface Layouts

The system features interactive layouts:
- **Dark Mode**: Dark grey base background (`#030712`) with high-contrast emerald borders and clean cards.
- **Light Mode**: Clean white backgrounds with slate text.
- **Invoice Layout**: High-contrast, clean lines designed for receipt printers.

---

## 🔧 Troubleshooting

### SQLite Database locked
- **Issue**: `database is locked` error shown in logs.
- **Solution**: The database is configured with WAL journal mode. Avoid manual external modifications while the Electron app is active.

### Synchronization Fails
- **Issue**: `Offline: Internet connection is currently unavailable.` message.
- **Solution**: Verify Supabase environment values inside `.env`. Check that ports 443 and 80 are not blocked by local firewalls.

---

## 🗺️ Future Improvements
- **Multi-user Roles**: Add granular access levels (Editor, View-Only, Admin) controlled by Supabase auth policy.
- **Direct PDF Emailing**: Email invoices directly to clients upon checkout.
- **Offline Backup Recovery**: Auto-dump `.db` exports to a configurable directory weekly.

---

## 📄 License
This application is distributed under the proprietary license of the Contracting Firm. All rights reserved.

## 👤 Author
Developed and maintained by **Bader Qureshi** (baderqureshi369-bit).
