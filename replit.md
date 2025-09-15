# NutriAnalyzer - Nutritional Assessment Landing Page

## Overview

NutriAnalyzer is a lead generation web application for a nutritionist's practice. The application provides an interactive nutritional analysis tool where users can select foods from predefined categories, receive instant feedback on their meal's nutritional balance, and submit their contact information to receive professional consultation. The system is designed as a marketing funnel to convert visitors into potential clients through an engaging, educational experience.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Stack**: React with TypeScript, utilizing Vite as the build tool and development server. The application follows a component-based architecture with functional components and React hooks for state management.

**UI Framework**: Built on shadcn/ui components with Radix UI primitives, providing accessible and customizable UI elements. Styling is handled through Tailwind CSS with a comprehensive design system including custom CSS variables for theming.

**State Management**: Local component state using React hooks (`useState`, `useEffect`) for simple state needs, with TanStack Query for server state management and API interactions.

**Routing**: Uses Wouter for lightweight client-side routing, currently supporting a single-page application structure with a home page and 404 fallback.

**Component Structure**: 
- Main layout components (Header, Hero, Footer)
- Interactive components (FoodSelector, NutritionalAnalyzer, LeadCaptureForm)
- UI components from shadcn/ui library
- Custom hooks for mobile detection and toast notifications

### Backend Architecture

**Server Framework**: Express.js with TypeScript, configured as an ES module application. The server handles both API routes and static file serving in development.

**API Design**: RESTful API with endpoints for lead management:
- `POST /api/leads` - Create new lead
- `GET /api/leads` - Retrieve all leads (admin)
- `GET /api/leads/:id` - Retrieve specific lead

**Data Storage**: Currently implements in-memory storage with `MemStorage` class. The architecture is designed with an `IStorage` interface to easily swap storage implementations.

**Validation**: Uses Zod schemas for request validation and type safety, ensuring data integrity across the application.

**Development Integration**: Vite middleware integration for hot module replacement and development server capabilities.

### Data Storage Solutions

**Current Implementation**: In-memory storage using Map data structures for users and leads. This is suitable for development and demonstration but requires migration to persistent storage for production.

**Database Schema**: Designed with Drizzle ORM schemas for PostgreSQL:
- Users table with username/password authentication
- Leads table storing contact information, food selections, and analysis results
- UUID primary keys with automatic generation

**Planned Migration**: Configured for PostgreSQL with Neon Database through Drizzle ORM, with migration files managed in the `/migrations` directory.

### Authentication and Authorization

**Current State**: Basic user schema defined but authentication not implemented in the current flow.

**Session Management**: Configured for PostgreSQL session storage using `connect-pg-simple`, though not actively used in the current lead capture flow.

**Security Considerations**: The application is designed to collect lead information without requiring user authentication, prioritizing conversion optimization over user accounts.

### Lead Generation Flow

**Food Selection Interface**: Interactive food selector with search and category filtering capabilities. Users can select from predefined foods across five nutritional categories (Protein, Carbohydrates, Fiber, Fruits, Healthy Fats).

**Nutritional Analysis Engine**: Client-side analysis that evaluates selected foods against nutritional categories and provides professional-style feedback and recommendations.

**Lead Capture Process**: Multi-step form collecting contact information, nutritional objectives, and analysis results. Form validation ensures data quality before submission.

**Conversion Optimization**: Progressive disclosure design that engages users with the analysis tool before requesting contact information, improving conversion rates.

## External Dependencies

### Core Framework Dependencies
- **React 18** with TypeScript for frontend development
- **Express.js** for backend server and API
- **Vite** for build tooling and development server
- **Wouter** for lightweight client-side routing

### UI and Styling
- **Radix UI** components for accessible, unstyled UI primitives
- **shadcn/ui** for pre-built, customizable components
- **Tailwind CSS** for utility-first styling
- **Lucide React** for icon components

### Data Management
- **TanStack Query** for server state management and caching
- **React Hook Form** with Zod resolver for form handling and validation
- **Drizzle ORM** for database operations and schema management
- **Zod** for runtime type validation and schema definition

### Database and Storage
- **Neon Database** (PostgreSQL) for production data storage
- **connect-pg-simple** for PostgreSQL session storage
- **Drizzle Kit** for database migrations and schema management

### Development Tools
- **TypeScript** for type safety across the application
- **ESBuild** for production bundling
- **PostCSS** with Autoprefixer for CSS processing
- **Replit** specific plugins for development environment integration

### Utility Libraries
- **clsx** and **tailwind-merge** for conditional CSS class handling
- **date-fns** for date manipulation and formatting
- **class-variance-authority** for component variant management
- **nanoid** for generating unique identifiers