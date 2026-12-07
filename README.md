# SpendWise — Smart Expense Tracker

## Run locally (Windows)
1. Install Node.js LTS if it is not installed.
2. Extract this ZIP.
3. Open the extracted `smart-expense-tracker` folder in VS Code.
4. Open Terminal in VS Code and run:
   `npm install`
5. When installation finishes, run:
   `npm run dev`
6. Open the Local URL printed in the terminal (usually http://localhost:5173).

## Features included
- Responsive dashboard with income, expenses, balance and budget summary
- Add and delete transactions with automatic keyword-based categories
- Search transactions and import/export CSV
- Monthly budget editor and category spending bars
- Reports and savings-rate summary
- Local browser storage (data remains after refresh)

## Demo limitations
This fast-start version is a frontend portfolio demo. It stores data in the browser's localStorage. Authentication is simulated by a single demo profile; it does not connect to a live bank, PostgreSQL database, or real OCR/FX provider. CSV import expects columns: Date, Description, Amount (negative amounts are expenses).
