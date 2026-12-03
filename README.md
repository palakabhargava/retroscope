# RetroScope 🎞️

A full-stack OTT-style movie discovery application built with **React, TypeScript, Node.js, and Supabase**.

RetroScope was built as a hands-on project to explore application design, authentication, role-based access, database integration, API development, responsive UI design, and deployment.

## 🚀 Live Demo

**[Open RetroScope](https://retroscope.vercel.app)**

## ✨ Features

- 🎬 Movie and series discovery interface
- 🔐 User authentication
- 🛡️ Role-based access control for admin functionality
- ⭐ Ratings and reviews
- ❤️ Watchlist functionality
- 📊 Admin analytics and management features
- 📡 Backend API endpoints
- 🔔 Global notification/broadcast functionality
- 🎞️ Interactive movie player interface
- 📱 Responsive cinematic UI
- 🔎 Dynamic SEO metadata
- ⚡ Optimistic UI updates and client-side caching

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
- Row Level Security (RLS)

### Deployment

- Vercel

## 🏗️ Architecture

```text
                    ┌─────────────────────┐
                    │       User          │
                    │   React Frontend    │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │ TanStack Router &   │
                    │     Query           │
                    └───────┬───────┬─────┘
                            │       │
                 ┌──────────▼──┐ ┌──▼──────────────┐
                 │  Supabase   │ │ Node.js / Vercel│
                 │ Auth + DB   │ │ Serverless APIs │
                 └──────┬──────┘ └────────┬────────┘
                        │                  │
                        └────────┬─────────┘
                                 ▼
                         ┌───────────────┐
                         │  PostgreSQL   │
                         └───────────────┘
```

## 🔐 Authentication & Authorization

The application uses Supabase authentication and role-based access control.

Administrative functionality is protected separately from normal user functionality, with database-level security supported through PostgreSQL Row Level Security policies.

## 🔌 API Layer

The project contains serverless API handlers for administrative operations such as:

```text
POST /api/admin/broadcast
GET  /api/admin/analytics
POST /api/admin/content
POST /api/admin/reviews
```

These APIs connect the frontend with backend operations and database functionality.

## 🗄️ Database

RetroScope uses PostgreSQL through Supabase.

The project includes data structures for areas such as:

- User profiles
- User roles
- Content
- Watch history
- Watchlists
- Ratings
- Reviews
- Reactions
- Analytics

## ⚡ Frontend & Application Design

The application uses TanStack Query for server-state management and caching, along with optimistic updates for selected user interactions.

The UI focuses on a cinematic OTT-style experience with responsive layouts, interactive components, animations, and custom player interfaces.

## 🚀 Running Locally

### Prerequisites

- Node.js
- npm
- Supabase project

### Installation

```bash
git clone https://github.com/palakabhargava/retroscope.git
cd retroscope
npm install
```

### Environment Variables

Create a `.env` file using the provided `.env.example` file and configure the required Supabase values.

### Start Development Server

```bash
npm run dev
```

The application can then be accessed through the local development URL provided by Vite.

## 📂 Project Structure

```text
retroscope/
├── api/          # Serverless API handlers
├── src/          # React application
├── public/       # Public assets
├── supabase/     # Supabase/database related files
├── docs/         # Project documentation
└── README.md
```

## 🎯 What I Learned

This project helped me gain practical experience with:

- Full-stack application development
- React and TypeScript
- REST API integration
- Authentication and authorization
- PostgreSQL database integration
- Row Level Security
- Serverless backend development
- State management and caching
- Responsive UI development
- Application deployment with Vercel

## 📌 Project Status

Completed and deployed as a personal full-stack development project.

## 🔗 Links

- **Live Application:** https://retroscope.vercel.app
- **Source Code:** https://github.com/palakabhargava/retroscope
