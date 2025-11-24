# Database Setup Instructions

## Current Status

The database schema and seed script are ready, but `better-sqlite3` requires native compilation which needs Visual Studio C++ Build Tools.

## Quick Setup (Once C++ Tools are Installed)

1. **Install Visual Studio C++ Build Tools:**
   - Open Visual Studio Installer
   - Click "Modify" on Visual Studio 2022
   - Check "Desktop development with C++" workload
   - Click "Modify" to install

2. **Rebuild better-sqlite3:**
   ```powershell
   npm rebuild better-sqlite3
   ```

3. **Initialize Database:**
   ```powershell
   npm run init-db
   ```

## What Gets Created

The database will be populated with:

### Users (5)
- **admin@ventra.com** / admin123 (Admin)
- **lb@ventra.com** / demo123 (Admin)
- **yk@ventra.com** / demo123 (Manager)
- **aj@ventra.com** / demo123 (Manager)
- **ab@ventra.com** / demo123 (User)

### KPIs (8) with 12 Months of Data
- Total Revenue (with growth trend)
- Subscriptions (steady growth)
- Sales (seasonal variation)
- Active Now (daily patterns)
- Customer Churn Rate (improving)
- Monthly Recurring Revenue
- Conversion Rate (improving)
- Average Order Value

### Projects (7)
- Project Phoenix (Health-tech platform)
- Finance Pipeline (Acquisition tracking)
- AI Operations Dashboard
- Data Integration Hub
- Customer Portal Redesign
- Security Audit & Compliance
- Mobile App Development

### Integrations (5)
- Salesforce CRM (REST)
- Customer Database
- Monthly Sales CSV Import
- Stripe Payment Webhook
- Google Analytics API

### Alerts (5)
- Revenue Drop Alert (High, Open)
- Subscription Growth Anomaly (Medium, Open)
- High Churn Rate Warning (Critical, Acknowledged)
- Integration Sync Failure (High, Resolved)
- Conversion Rate Improvement (Low, Open)

## Alternative: Use Prebuilt Binary

Try installing a prebuilt binary (may not work for all Node versions):

```powershell
npm install better-sqlite3 --build-from-source=false
npm run init-db
```

## Database Location

Once created, the database will be at:
```
data/ventra.db
```

## After Setup

Once the database is initialized, you can:
1. Start the dev server: `npm run dev`
2. Login at http://localhost:8080
3. Use credentials: `admin@ventra.com` / `admin123`

All features will work with real data from the database!

