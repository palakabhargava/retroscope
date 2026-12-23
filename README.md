# RetroScope 🎞️

A full-stack OTT-style movie discovery and management application built using **React, TypeScript, Node.js, Supabase, and PostgreSQL**.

RetroScope is a hands-on full-stack development project created to explore application architecture, frontend-backend integration, authentication, role-based access control, database management, API development, and administrative workflows.

The application provides a cinematic movie discovery experience while demonstrating how different components of a modern web application work together.

## 🚀 Live Demo

**[Explore RetroScope](https://retroscope.vercel.app)**

## ✨ Features

### 🎬 Movie Discovery Experience
- Movie, anime, series, and documentary discovery.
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
