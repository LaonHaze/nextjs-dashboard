# Copilot Instructions for Next.js Dashboard

## Project Overview
This is a Next.js 15 dashboard application using App Router, built as part of the Next.js Learn course. It's a full-stack invoice management system with PostgreSQL database integration.

## Architecture & Data Flow

### App Router Structure
- **`app/`**: Uses Next.js App Router with file-based routing
- **Server Components by default**: Most components are RSCs that fetch data directly
- **Database-first approach**: Components call data functions directly (no REST API layer for main features)

### Key Directories
- **`app/lib/`**: Core business logic and data access
  - `definitions.ts`: TypeScript types (User, Invoice, Customer, Revenue)
  - `data.ts`: Database queries using `postgres` package with tagged templates
  - `utils.ts`: Formatting utilities (currency, dates, pagination)
- **`app/ui/`**: Organized by feature (`dashboard/`, `invoices/`, `customers/`)
- **`app/seed/`**: Database seeding route handler
- **`app/query/`**: Example API route (currently commented out)

## Database & Data Patterns

### Database Access
```typescript
// Direct SQL queries using postgres package
const sql = postgres(process.env.POSTGRES_URL!, { ssl: 'require' });
const data = await sql<Revenue[]>`SELECT * FROM revenue`;
```

### Type Safety
- Manual TypeScript types in `definitions.ts` (no ORM)
- Raw database types (e.g., `LatestInvoiceRaw`) vs. formatted display types
- Currency stored as cents, formatted with `formatCurrency(amount)`

### Data Fetching Patterns
```typescript
// Parallel queries for dashboard cards
const data = await Promise.all([
  invoiceCountPromise,
  customerCountPromise,
  invoiceStatusPromise,
]);
```

## UI Component Patterns

### Styling System
- **Tailwind CSS** with custom config extending blue colors and grid columns
- **`clsx`** for conditional class names: `clsx('base-classes', { 'conditional': condition })`
- **CSS Modules** for complex animations (see `home.module.css`)

### Component Structure
```typescript
// Async Server Components fetch data directly
export default async function InvoicesTable({ query, currentPage }: Props) {
  const invoices = await fetchFilteredInvoices(query, currentPage);
  return (/* JSX */);
}

// Client Components use 'use client' directive
'use client';
export default function SearchComponent() { /* interactive logic */ }
```

### Icon Usage
- **Heroicons React**: `@heroicons/react/24/outline` for consistent iconography
- Import specific icons: `import { PowerIcon } from '@heroicons/react/24/outline'`

## Development Workflow

### Package Management
- **pnpm** with lock file (`pnpm-lock.yaml`)
- Special handling for native dependencies in `package.json`: `"onlyBuiltDependencies": ["bcrypt", "sharp"]`

### Development Scripts
```bash
pnpm dev --turbopack  # Development with Turbopack
pnpm build           # Production build
pnpm start           # Production server
```

### Environment Setup
- Requires `POSTGRES_URL` environment variable
- Database seeding via `/seed` route (run once)

## Key Dependencies & Integration Points

### Core Stack
- **Next.js**: Latest version with App Router
- **PostgreSQL**: Direct connection via `postgres` package
- **NextAuth**: v5 beta for authentication
- **Tailwind CSS**: Styling with forms plugin
- **TypeScript**: Strict mode enabled

### Utility Libraries
- **bcrypt**: Password hashing in seed route
- **zod**: Schema validation (imported but usage TBD)
- **use-debounce**: Search input debouncing
- **clsx**: Class name utilities

## Project-Specific Conventions

### File Naming
- Server Components: Default exports, descriptive names
- Route handlers: `route.ts` files for API endpoints
- Component co-location: Feature-specific components in `ui/{feature}/`

### Import Patterns
```typescript
// Absolute imports with @ alias
import { formatCurrency } from '@/app/lib/utils';
import InvoiceStatus from '@/app/ui/invoices/status';
```

### Error Handling
- Database errors thrown with descriptive messages
- Console.error for debugging with context

### Responsive Design
- Mobile-first with `md:` breakpoints
- Hidden elements: `hidden md:block` pattern
- Responsive layout switching: `md:flex-col` vs `flex-row`

## When Making Changes

1. **Adding components**: Follow feature-based organization in `app/ui/{feature}/`
2. **Database changes**: Update types in `definitions.ts` and queries in `data.ts`
3. **New pages**: Use App Router file conventions with `page.tsx`
4. **Styling**: Extend Tailwind config for custom design tokens
5. **API routes**: Create `route.ts` files following Next.js 15 patterns

## Common Gotchas

- Amount values stored as cents in database, display as dollars
- Server Components can't use browser APIs or event handlers
- Database connection requires SSL in production environment
- Turbopack is used for faster development builds