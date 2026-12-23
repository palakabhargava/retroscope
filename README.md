# RetroScope 🎞️

A full-stack OTT-style movie discovery and management application built using **React, TypeScript, Node.js, Supabase, and PostgreSQL**.

RetroScope is a hands-on full-stack development project created to explore application architecture, frontend-backend integration, authentication, role-based access control, database management, API development, and administrative workflows.

The application provides a cinematic movie discovery experience while demonstrating how different components of a modern web application work together.

## 🚀 Live Demo

**[Explore RetroScope](https://retroscope.vercel.app)**

## ✨ Features

### 🎬 Movie Discovery Experience
- Discovery of movies, anime, series, and documentaries.
- Content browsing and categorization.
- Movie details and metadata.
- Cinematic visual presentation and filters.

### 👤 User Functionality
- User authentication.
- Personal watchlists.
- Viewing history foundation.
- Ratings and reviews.
- User profile functionality.

### 🔐 Authentication & Security
- Supabase Authentication.
- Protected application routes.
- Role-based access control (RBAC).
- PostgreSQL Row Level Security (RLS).

### 👨‍💻 Administrative Functionality
- Content management.
- Review moderation.
- Administrative analytics dashboard.
- Administrative operations and platform management.

### 🎞️ OTT-Style Player Interface
- Custom OTT-style player interface.
- Simulated playback controls and interactions.
- Cinematic visual effects and filters.
- Simulated subtitle controls.
- Simulated audio experience.
- Player diagnostics HUD.

**Note:** The player is an interface and interaction demonstration. Actual video playback, audio processing, subtitle processing, and a real streaming pipeline are not implemented.

## 🛠️ Tech Stack

### Frontend
- React 19
- TypeScript
- Vite
- Tailwind CSS
- TanStack Router
- TanStack Query
- Framer Motion
- GSAP
- Recharts

### Backend & Database
- Node.js
- Vercel Serverless Functions
- Supabase
- PostgreSQL
- PostgreSQL Row Level Security (RLS)

### Deployment
- Vercel

## 🏗️ Application Architecture

RetroScope combines a React frontend, Supabase services, PostgreSQL database storage, and Node.js serverless API operations.

```text
                 ┌──────────────────────┐
                 │         User         │
                 └──────────┬───────────┘
                            │
                 ┌──────────▼───────────┐
                 │    React Frontend    │
                 │   TypeScript + Vite  │
                 └──────────┬───────────┘
                            │
                 ┌──────────▼───────────┐
                 │ Application Routing  │
                 │ & Server State       │
                 │ TanStack Router      │
                 │ TanStack Query       │
                 └──────────┬───────────┘
                            │
              ┌─────────────┴──────────────┐
              │                            │
     ┌────────▼─────────┐       ┌──────────▼─────────┐
     │ Supabase Services│       │ Node.js Serverless │
     │ Authentication  │       │ API Functions      │
     │ Database Access │       │                     │
     └────────┬─────────┘       └──────────┬─────────┘
              │                            │
              └─────────────┬──────────────┘
                            │
                 ┌──────────▼───────────┐
                 │     PostgreSQL       │
                 │      Database        │
                 └──────────────────────┘
```

### Application Flow

1. Users interact with the application through the React frontend.
2. TanStack Router manages application navigation.
3. TanStack Query supports server-state management, caching, and selected optimistic updates.
4. Supabase provides authentication and database integration.
5. Node.js serverless functions handle supported backend API operations.
6. PostgreSQL stores relational application data through Supabase, with RLS policies restricting supported database operations.

## 🔐 Authentication & Authorization

RetroScope uses Supabase Authentication for user authentication and role-based access control for administrative functionality.

The application distinguishes between normal user operations and administrative operations.

PostgreSQL Row Level Security policies provide an additional database-level security layer for supported data operations.

## 🔌 Backend API Layer

The application includes Node.js serverless API handlers deployed through Vercel.

The documented administrative API routes include:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/admin/broadcast` | POST | Administrative broadcast operations |
| `/api/admin/analytics` | GET | Retrieve administrative analytics |
| `/api/admin/content` | POST | Administrative content operations |
| `/api/admin/reviews` | POST | Administrative review operations |

These endpoints support administrative functionality and connect frontend operations with backend processing.

## 🗄️ Database Design

RetroScope uses PostgreSQL through Supabase for relational data storage.

The application's data model covers:

- User profiles and roles.
- Movie and series content.
- Watch history and personal watchlists.
- Ratings and reviews.
- Reactions and analytics.

PostgreSQL Row Level Security (RLS) policies provide database-level access restrictions for supported operations.

## ⚡ Frontend & Application Design

The frontend follows a component-driven approach to organize application functionality.

Key implementation areas include:

- React component-based UI development.
- Type-safe application development using TypeScript.
- Application navigation using TanStack Router.
- Server-state management and caching using TanStack Query.
- Optimistic updates for selected user interactions.
- Animations and visual effects using Framer Motion and GSAP.
- Data visualization using Recharts.
- Responsive layouts using Tailwind CSS.

## 🚀 Running Locally

### Prerequisites

- Node.js
- npm
- A Supabase project

### 1. Clone the Repository

```bash
git clone https://github.com/palakabhargava/retroscope.git
```

### 2. Navigate to the Project Directory

```bash
cd retroscope
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the variables required by the application.

Refer to the repository's `.env.example` file for the actual variable names and configuration instructions.

**Security:** Never commit private API keys, Supabase service-role credentials, or other sensitive environment variables to GitHub.

### 5. Start the Development Server

```bash
npm run dev
```

Vite will provide a local development URL to access the application.

## 📂 Project Structure

The following is a simplified overview of the project organization:

```text
retroscope/
├── api/          # Serverless API handlers
├── src/          # React application
├── public/       # Public assets
├── supabase/     # Supabase-related resources
└── README.md
```

## 🎯 Learning Outcomes

Working on RetroScope provided practical exposure to:

- Full-stack application architecture.
- Frontend and backend integration.
- React and TypeScript application development.
- REST API development and integration.
- Authentication and role-based authorization.
- PostgreSQL database integration.
- Row Level Security and database access control.
- Node.js serverless backend development.
- Client-side state management and caching.
- Responsive UI development.
- Application deployment using Vercel.

## 🧑‍💻 Development Approach

RetroScope was developed using AI-assisted development tools.

- **Frontend:** The frontend implementation was generated with Lovable.
- **Backend:** ChatGPT assisted in generating backend code and explaining the purpose, functionality, and behavior of different files.
- **Understanding and Testing:** The implementation was reviewed, explored, and tested to understand application functionality, component interactions, backend integration, and database workflows.

This project provided practical exposure to full-stack application architecture, frontend-backend integration, authentication, database management, and deployment.

## 🔮 Future Improvements

Potential future enhancements include:

- Real movie data integration.
- Improved mobile optimization.
- Actual video playback and streaming integration.
- Subscription management.
- Payment integration.
- Recommendation functionality.

These are planned improvements, not currently implemented features.

## 📌 Project Status

**Completed and deployed** as a full-stack application development and learning project.

## 🔗 Links

- **Live Application:** https://retroscope.vercel.app
- **GitHub Repository:** https://github.com/palakabhargava/retroscope
- **GitHub Profile:** https://github.com/palakabhargava
