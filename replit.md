# Overview

SmartAttend is an AI-powered attendance management system for educational institutions. The application enables students to mark their attendance using facial recognition technology and provides administrators with comprehensive tools to manage students, track attendance, handle leave requests, and manage timetables. The system uses a role-based architecture with separate interfaces for students and administrators, built as a full-stack web application with React frontend and Express backend.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and better development experience
- **Routing**: Wouter for lightweight client-side routing with protected routes based on user roles
- **State Management**: TanStack Query (React Query) for server state management and caching
- **UI Framework**: shadcn/ui components built on Radix UI primitives with Tailwind CSS for styling
- **Build Tool**: Vite for fast development and optimized production builds
- **Authentication**: Context-based auth provider with session management

## Backend Architecture
- **Framework**: Express.js with TypeScript running on Node.js
- **Authentication**: Passport.js with local strategy using session-based authentication
- **Session Management**: Express sessions with PostgreSQL session store via connect-pg-simple
- **Password Security**: Node.js crypto module with scrypt for password hashing and timing-safe comparison
- **API Design**: RESTful endpoints with role-based access control
- **File Structure**: Monorepo structure with separate client, server, and shared directories

## Database Architecture
- **ORM**: Drizzle ORM for type-safe database operations and schema management
- **Database**: PostgreSQL with Neon serverless database hosting
- **Schema Design**: 
  - Users table with role-based access (student/admin)
  - Students table with face photo storage and academic details
  - Admins table with departmental access levels
  - Subjects, attendance, leave requests, and timetable tables with proper relationships
  - UUID primary keys for all entities

## Key Features Architecture
- **Face Recognition**: Browser-based camera access with canvas manipulation for face detection
- **Attendance System**: Real-time attendance marking with subject and period tracking
- **Leave Management**: Student leave request submission with admin approval workflow
- **Timetable Management**: Admin-controlled schedule creation and management
- **Role-based Dashboards**: Separate interfaces for students and administrators

## Styling and Design
- **Design System**: Custom CSS variables for theming with student/admin color schemes
- **Responsive Design**: Mobile-first approach with Tailwind CSS breakpoints
- **Component Library**: shadcn/ui for consistent, accessible UI components
- **Typography**: Inter font family with multiple font weights

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle Kit**: Database migration and schema management tools

## Authentication & Security
- **Passport.js**: Authentication middleware with local strategy support
- **bcrypt**: Password hashing library for secure credential storage
- **express-session**: Session management with persistent storage

## Frontend Libraries
- **TanStack React Query**: Server state management and data fetching
- **Radix UI**: Headless UI component primitives for accessibility
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Wouter**: Lightweight routing library for single-page applications

## Development Tools
- **Vite**: Build tool with hot module replacement and optimized bundling
- **TypeScript**: Static type checking for enhanced development experience
- **ESBuild**: Fast JavaScript bundler for production builds

## UI Components & Styling
- **Lucide React**: Icon library with consistent iconography
- **class-variance-authority**: Utility for creating component variants
- **clsx & tailwind-merge**: CSS class management utilities

## Browser APIs
- **MediaDevices API**: Camera access for facial recognition features
- **Canvas API**: Image processing for face detection and photo capture