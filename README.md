# VENTRA - Real-Time Enterprise Cockpit

VENTRA is an AI-powered command center that consolidates operations, processes, project workflows, data pipelines, and analytics into a single decision-making interface.

## Features

- **Executive Cockpit**: Real-time visibility into KPIs across all ventures
- **Project & Process Mapping**: Visual tools to map project workflows and business processes
- **Real-Time KPIs & Dashboards**: Customizable dashboards displaying real-time data
- **AI Layer**: AI-powered forecasting, anomaly detection, and insights
- **Integration Layer**: Connectors for REST APIs, CSV, databases, and more
- **Alerts & Incident Management**: Real-time alerts and incident management system
- **Admin Console & Permissions**: Role-based access control (RBAC) and user management

## Tech Stack

- **Frontend**: Next.js 15, React 18, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes, SQLite (prototype)
- **AI**: Google Genkit with Gemini 2.5 Flash
- **UI Components**: Radix UI, shadcn/ui
- **Charts**: Recharts

## Getting Started

### Prerequisites

- Node.js 20+
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Ventra
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
```

Edit `.env` and add your Google AI API key:
```
GOOGLE_GENAI_API_KEY=your-api-key-here
JWT_SECRET=your-secret-key-here
```

4. Initialize the database:
```bash
npm run init-db
```

This will create the SQLite database and seed it with demo data.

5. Start the development server:
```bash
npm run dev
```

6. Open [http://localhost:9002](http://localhost:9002) in your browser.

### Demo Credentials

- **Admin**: `admin@ventra.com` / `admin123`
- **LB**: `lb@ventra.com` / `demo123`
- **YK**: `yk@ventra.com` / `demo123`
- **AJ**: `aj@ventra.com` / `demo123`
- **AB**: `ab@ventra.com` / `demo123`

## Project Structure

```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   ├── dashboard/         # Dashboard pages
│   └── page.tsx           # Login page
├── components/            # React components
│   ├── dashboard/        # Dashboard components
│   ├── ui/               # UI components (shadcn/ui)
│   └── ...
├── lib/                   # Utilities
│   ├── db/               # Database layer
│   ├── auth.ts           # Authentication
│   └── api.ts            # API client
├── ai/                    # AI flows (Genkit)
│   └── flows/            # AI flow definitions
└── hooks/                # React hooks
```

## Database Schema

VENTRA uses SQLite as a prototype database with the following main tables:

- `tenants` - Multi-tenant organization data
- `users` - User accounts and authentication
- `projects` - Project management
- `kpi_definitions` - KPI definitions
- `kpi_data_points` - Time-series KPI data
- `integrations` - External system integrations
- `alerts` - Alert and incident management
- `dashboards` - Dashboard configurations
- `audit_logs` - Audit trail

## Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run typecheck` - Run TypeScript type checking
- `npm run init-db` - Initialize and seed database

### AI Development

To run Genkit in development mode:

```bash
npm run genkit:dev
```

## Architecture

### Multi-Tenant Architecture

VENTRA is designed with multi-tenancy in mind. Each tenant (organization) has:
- Isolated data (row-level security)
- Custom configurations
- User management
- Independent billing (for SaaS)

### Authentication

- JWT-based authentication
- Session management via cookies
- Role-based access control (RBAC)
- Middleware for route protection

### API Routes

All API routes are in `src/app/api/`:
- `/api/auth/*` - Authentication endpoints
- `/api/kpis/*` - KPI management
- `/api/projects/*` - Project management
- `/api/integrations/*` - Integration management
- `/api/alerts/*` - Alert management

## AI Integration

VENTRA uses Google Genkit with Gemini 2.5 Flash for:
- **Executive Summaries**: Generate business operation summaries
- **Insights**: Analyze data trends and provide actionable insights
- **Anomaly Detection**: Detect anomalies in KPI data

AI flows are defined in `src/ai/flows/` and use server actions for Next.js integration.

## Roadmap

- [ ] Real-time data updates via WebSockets
- [ ] Advanced process mapping visualization
- [ ] More integration connectors
- [ ] Custom dashboard builder
- [ ] Advanced analytics and reporting
- [ ] Mobile app
- [ ] Multi-language support

## License

Proprietary - AppTech Confidential

## Support

For issues and questions, please contact the development team.
