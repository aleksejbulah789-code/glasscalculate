# Bitrix24 Glass Calculator

## Overview

This B2B glass cutting calculator integrates with Bitrix24 to optimize glass orders using two primary methods: "Cutting Optimization" (bin-packing for material efficiency) and "Per Square Meter" (area-based pricing for partner products like Stemalit and insulating glass). The application calculates costs, optimizes material usage, and generates detailed commercial proposals with PDF/Word exports, all within a unified, localized interface.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend

Built with React 18, TypeScript, and Vite, the frontend uses shadcn/ui (Radix UI) and Tailwind CSS for a Material Design 3-inspired B2B interface. It features Inter font for UI and JetBrains Mono for data, manages state with React Query, handles routing with wouter, and forms with React Hook Form and Zod. Key features include tab-based workflows, Excel import/export, real-time cost calculation, responsive design, and dark/light theme support.

### Backend

The backend is an Express.js application in Node.js with TypeScript, providing a RESTful API. It uses an abstracted in-memory storage interface, designed for future database migration. Vite builds the client, and esbuild compiles the server, with production deployments serving static assets from Node.js.

### Business Logic

The application incorporates two main calculation engines:

#### Glass Calculation Engine (Cutting Optimization)
This engine handles dynamic glass sheet sizing, employs the MaxRects bin-packing algorithm for optimal material utilization (running multiple strategies for best fit), and calculates material, work, tempering, and triplex costs based on glass type, thickness, and operation coefficients. It also calculates glass weight, correctly handles triplex items, and validates tempering constraints (e.g., minimum 4mm thickness). 

**Comprehensive Validation System**: A multi-level validation pipeline ensures data integrity through `validateGlassItem()` function performing three critical checks: (1) sheet fit validation with rotation support, (2) tempering thickness requirement (≥4mm), and (3) prohibition of tempering for sheet triplex (glassType === "триплекс"). Validation runs both client-side (OrderItemForm) and server-side (glass-calculator.ts). Invalid items display red AlertCircle icons with descriptive Tooltips in OrderList, remain in the order with zero costs for user review, and sync immediately with real-time state updates. Excel imports validate each item without breaking the process. It supports custom line items for proposals (e.g., delivery), applies markup only to glass items, and generates detailed commercial proposals as PDFs (using pdfmake) and Word documents (using docx) with Cyrillic support, company branding, and editable proposal numbers and item names. Nesting visualizations are provided via SVG maps. A password-protected Price Settings Panel allows configuration of all pricing constants, including specialized settings for insulating glass, tempering, and various glass types. It also includes a manual delivery cost calculator and supports 1C Excel export in a specific template format, including user-edited names and calculated prices with VAT.

#### M² Products Calculation Engine (Per Square Meter)
This engine manages two product types:
- **Stemalit**: Offers 6 thickness options with RAL color specification and direct area-based pricing, supporting Excel bulk import.
- **Insulating Glass**: A configurator for СПО/СПД units from two manufacturers (Larta Glass, AIG), allowing selection of 87 glass types, frame thickness, argon, and plastic options. It generates formulas, validates selections, and applies area-based surcharges (e.g., for large/small areas) and a +20% surcharge for "shaped glass" per dimension. This engine is fully integrated with the pricing configuration system and supports Excel bulk import.

### Data Schema

Drizzle ORM is used with TypeScript for schema definition and migrations, configured for PostgreSQL. Drizzle-Zod provides type-safe validation.

### Configuration & Tooling

The project uses a strict TypeScript configuration with path aliases. Vite handles frontend building, and esbuild handles backend. Development uses `npm run dev` with HMR, and `npm run build` for production.

## External Dependencies

### UI Component Libraries
- **Radix UI**: Accessible UI primitives.
- **shadcn/ui**: Radix-based styled components.
- **Lucide React**: Icon library.

### Data & State Management
- **@tanstack/react-query**: Server state management.
- **React Hook Form**: Form handling.
- **Zod**: Schema validation.
- **drizzle-zod**: Drizzle ORM and Zod integration.

### Database & Backend
- **Drizzle ORM**: TypeScript ORM.
- **@neondatabase/serverless**: Serverless PostgreSQL driver.

### File Processing
- **xlsx**: Excel parsing and generation.
- **pdfmake**: PDF generation.
- **docx**: Word document generation.

### Utilities
- **date-fns**: Date manipulation.
- **nanoid**: Unique ID generation.
- **wouter**: Lightweight routing.

### Integrations
- Bitrix24 API (planned).