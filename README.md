# RetroScope 🎞️

### Cinematic Movie Discovery & Management Platform

RetroScope is a full-stack movie discovery and management application designed around an OTT-style cinematic experience. It brings together a multi-category content catalogue, user accounts, personalized watchlists, ratings, reviews, interactive playback simulations, and administrative management features.

Built using **React 19, TypeScript, Vite, TanStack Router, TanStack Query, Supabase, and PostgreSQL**, RetroScope explores how modern movie-discovery platforms organize content, manage user interactions, structure application data, and connect frontend experiences with backend services.

The project serves as a practical exploration of full-stack application architecture and the design concepts behind movie discovery and OTT-style platforms.

**Live Demo:** https://retroscope.vercel.app/

**GitHub Repository:** https://github.com/palakabhargava/retroscope

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Key Features](#-key-features)
3. [Technology Stack](#-technology-stack)
4. [Application Architecture](#-application-architecture)
5. [Frontend Architecture](#-frontend-architecture)
6. [Backend Architecture](#-backend-architecture)
7. [Database Design](#-database-design)
8. [Authentication and User Management](#-authentication-and-user-management)
9. [Interactive Cinematic Player](#-interactive-cinematic-player)
10. [Admin Management System](#-admin-management-system)
11. [API Architecture and Endpoints](#-api-architecture-and-endpoints)
12. [Routing and Navigation](#-routing-and-navigation)
13. [State Management and Data Fetching](#-state-management-and-data-fetching)
14. [Content Catalogue](#-content-catalogue)
15. [Responsive Design and Performance](#-responsive-design-and-performance)
16. [Project Structure](#-project-structure)
17. [Environment Configuration](#-environment-configuration)
18. [Installation and Local Setup](#-installation-and-local-setup)
19. [Deployment](#-deployment)
20. [Technical Highlights and Learning Outcomes](#-technical-highlights-and-learning-outcomes)
21. [Current Limitations](#-current-limitations)
22. [Future Enhancements](#-future-enhancements)

---

## 🎬 Project Overview

RetroScope explores the architecture and functionality of a modern movie-discovery platform through a cinematic user interface and a full-stack application structure.

The application combines several major concepts:

- Content discovery and categorization.
- User authentication and profile management.
- Personalized watchlists and watch history.
- Movie ratings, reviews, and reactions.
- Content analytics and trending calculations.
- Administrative content and review management.
- Interactive player controls and playback simulations.
- Responsive layouts and reusable frontend components.

Rather than focusing exclusively on the visual interface, the project explores how different application modules interact with one another.

The application uses Supabase for authentication and persistent data storage, PostgreSQL for relational database management, and serverless API endpoints for administrative operations.

---

## ✨ Key Features

### 1. Movie and Content Discovery

- Cinematic homepage and content browsing.
- Multiple content categories.
- Trending and top-rated content sections.
- Genre-based and mood-based discovery.
- Search and content filtering.
- Upcoming content sections.
- Individual content detail pages.

### 2. Multi-Category Content Catalogue

- Movies
- Anime
- Web Series
- Documentaries
- Short Films
- Short Videos
- Kids Content
- Mature Content

### 3. User Features

- User registration and login interface.
- User profiles.
- Personalized watchlists.
- Watch-history tracking.
- Movie ratings.
- User reviews.
- Timestamped emoji reactions.
- Notifications.
- Subscription-plan interface.

### 4. Interactive Player Experience

- YouTube trailer embedding when a trailer is available.
- Simulated playback progress.
- Play and pause controls.
- Fullscreen and theater modes.
- Keyboard shortcuts.
- Visual filters and cinematic effects.
- VHS-style visual overlays.
- Local playback-progress persistence.
- Timestamped user reactions.

### 5. Administrative Features

- Administrative dashboard.
- Content catalogue management.
- Review management and moderation.
- Complaint management.
- Notification broadcasting.
- Content analytics API.
- Administrative navigation and page guards.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite 7 |
| Routing | TanStack Router |
| Data Fetching | TanStack Query |
| Backend Services | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Serverless APIs | TypeScript API functions |
| Styling | Tailwind CSS 4 |
| UI Components | Radix UI and reusable components |
| Animations | Framer Motion, GSAP |
| Charts | Recharts |
| Form Management | React Hook Form |
| Validation | Zod |
| HTTP Client | Axios |
| Deployment | Vercel |

---

## 🏗️ Application Architecture

RetroScope follows a frontend-backend architecture in which the React application communicates with Supabase and serverless API endpoints.

### High-Level Architecture

```text
                  USER
                   |
                   v
          React Application
          (React + TypeScript)
                   |
          +--------+---------+
          |                  |
          v                  v
    TanStack Router     TanStack Query
          |                  |
          +--------+---------+
                   |
          +--------+---------+
          |                  |
          v                  v
    Supabase Client     Serverless APIs
          |                  |
          v                  v
     Supabase Auth       API Validation
          |                  |
          |             Admin Operations
          |                  |
          +--------+---------+
                   |
                   v
              PostgreSQL
```

### Architecture Components

**Frontend Layer**

Responsible for:
- Rendering the user interface.
- Handling navigation.
- Managing user interactions.
- Displaying content and administrative pages.
- Communicating with backend services.

**Data Management Layer**

TanStack Query handles:
- Data fetching.
- Query caching.
- Mutation management.
- Query invalidation.
- Background data synchronization.

**Backend Services Layer**

Supabase provides:
- Authentication.
- Database access.
- Row Level Security.
- Persistent application data.

Serverless API functions handle selected administrative operations using server-side Supabase access.

**Database Layer**

PostgreSQL stores:
- User profiles.
- Roles.
- Content.
- Ratings.
- Reviews.
- Watchlists.
- Watch history.
- Notifications.
- Complaints.
- Reactions.
- Analytics events.

---

## 🖥️ Frontend Architecture

The frontend is organized around reusable components, file-based routing, hooks, data modules, and integrations.

### Main Frontend Components

| Directory | Responsibility |
|---|---|
| `components/admin/` | Administrative dashboard components |
| `components/cinematic/` | Cinematic visual effects and presentation |
| `components/layout/` | Navigation, footer, SEO and layout components |
| `components/movie/` | Movie cards, player interface and content components |
| `components/premium/` | Premium access-related UI |
| `components/ui/` | Reusable UI components |
| `data/` | Demonstration content and user data |
| `hooks/` | Reusable hooks and data operations |
| `integrations/supabase/` | Supabase client configuration and types |
| `lib/` | Authentication and utility functions |
| `routes/` | Application pages and route definitions |

### Component-Based Design

The application uses reusable React components to separate responsibilities.

For example:

- `MovieRow` handles horizontal content presentation.
- `PosterCard` represents individual content cards.
- `FakePlayerModal` provides the interactive player interface.
- `CommandCenter` presents the administrative dashboard.
- `SEOHelper` manages dynamic page metadata.

This structure makes individual features easier to understand and maintain.

---

## ⚙️ Backend Architecture

RetroScope combines Supabase services with serverless API functions.

### Supabase Backend

Supabase provides:

- Authentication services.
- PostgreSQL database access.
- Role and profile management.
- Row Level Security policies.
- Persistent user and content data.

### Serverless API Architecture

The application contains administrative API functions under the `api/` directory.

These endpoints use a server-side Supabase client configured with privileged credentials.

Administrative endpoints validate the Supabase bearer token and administrator role before performing privileged operations.

### Server-Side Client

`src/integrations/supabase/client.server.ts`

Responsibilities:

- Reads server-only Supabase configuration.
- Initializes the privileged Supabase client.
- Provides access for administrative operations.
- Disables browser-style session persistence and automatic token refresh.

The service-role key must remain on the server and must never be exposed through frontend environment variables.

---

## 🗄️ Database Design

RetroScope uses PostgreSQL through Supabase.

The database is organized into relational tables representing users, content, interactions, and administrative operations.

### Database Tables

| Table | Purpose |
|---|---|
| `profiles` | User profile information |
| `user_roles` | User role assignments |
| `content` | Movie and other content records |
| `watchlist` | Saved content for users |
| `watch_history` | User viewing-progress records |
| `ratings` | User ratings for content |
| `reviews` | User-written reviews |
| `reactions` | Timestamped emoji reactions |
| `analytics` | Content interaction events |
| `complaints` | User complaints and administrative replies |
| `notifications` | User notification records |

### Database Relationships

```text
auth.users
    |
    +------ profiles
    |
    +------ user_roles
    |
    +------ watchlist
    |
    +------ watch_history
    |
    +------ ratings
    |
    +------ reviews
    |
    +------ reactions
    |
    +------ analytics
    |
    +------ complaints
    |
    +------ notifications

content
    |
    +------ ratings
    |
    +------ reviews
    |
    +------ reactions
    |
    +------ analytics
```

### Row Level Security (RLS)

RLS policies are enabled on the application tables.

Examples of implemented access rules include:

- Users can access their own profile.
- Users can manage their own watchlists.
- Users can manage their own watch-history records.
- Users can create and manage their own ratings.
- Review visibility depends on approval status, ownership, and administrator access.
- Administrative roles receive additional access to management operations.

### Database Functions and Triggers

The migrations define database functions and triggers for:

- Automatically creating a profile after user registration.
- Assigning a default user role.
- Updating `updated_at` timestamps.
- Supporting role checks through `has_role()`.

### Database Migrations

Database structure is maintained through Supabase migrations located in:

`supabase/migrations/`

The migrations define the application schema, relationships, access policies, indexes, triggers, and initial demonstration content.

---

## 🔐 Authentication and User Management

RetroScope integrates Supabase Authentication with a React authentication context.

### Authentication Architecture

The authentication module is located at:

`src/lib/auth.tsx`

It manages:

- Authentication state.
- User sessions.
- User profiles.
- Administrator role information.
- Login and registration operations.
- Logout.
- Password-reset requests.

### Authentication Flow

```text
           User
            |
            v
       Login / Signup
            |
            v
      Authentication
            |
       +----+----+
       |         |
       v         v
    Supabase   Demo / Local
      Auth       Session
       |         |
       +----+----+
            |
            v
      User Profile
            |
            v
     Application Access
```

The application also includes local demonstration-session behavior for exploring the interface.

The local demonstration flow and actual Supabase authentication are separate mechanisms. A local demonstration session should not be interpreted as proof of server-side authentication.

### Role Management

The application defines two primary roles:

- `user`
- `admin`

Role information is represented in the `user_roles` database table.

The frontend uses role information to control access to administrative pages. Administrative API endpoints independently check Supabase authentication and administrator roles before performing privileged operations.

---

## 🎥 Interactive Cinematic Player

The player interface is implemented in:

`src/components/movie/FakePlayerModal.tsx`

RetroScope explores the design of a cinematic playback experience through an interactive player interface.

### Player Features

**Playback Interface**
- Play and pause controls.
- Simulated playback progress.
- Progress timeline.
- Fullscreen mode.
- Theater mode.
- Keyboard shortcuts.

**Keyboard Shortcuts**

| Key | Action |
|---|---|
| Space | Play / Pause |
| F | Fullscreen |
| M | Mute |
| Arrow Keys | Progress and volume controls |

**Visual Experience**
- VHS overlay.
- Film-style effects.
- Brightness and contrast adjustments.
- Saturation and hue adjustments.
- Sepia, techno, noir, and warm visual styles.
- Animated player controls.

**Additional Interface Features**
- Simulated subtitle settings.
- Audio-control interface.
- Quality-selection interface.
- Simulated buffering indicators.
- Playback-progress persistence.
- Timed reactions.

### Trailer Integration

When a content record has a YouTube trailer ID, the player can embed the corresponding YouTube trailer.

### Playback Simulation

The player is an interactive demonstration interface rather than a production streaming engine.

Playback progress, quality selection, subtitle controls, audio effects, and streaming statistics include simulated behavior. The application does not implement its own production video-streaming infrastructure, adaptive bitrate engine, or actual subtitle and audio-processing pipeline.

---

## 📊 Admin Management System

The administrative interface provides a centralized area for managing application content and user interactions.

### Command Center

Implemented in:

`src/components/admin/CommandCenter.tsx`

The dashboard includes:

- KPI cards.
- Recharts visualizations.
- Activity panels.
- System-health indicators.
- Administrative navigation.

The current Command Center uses demonstration datasets for its dashboard metrics and charts.

A separate backend analytics API retrieves database-backed information for administrative analytics.

### Content Management

Administrators can:

- Retrieve content records.
- Add content.
- Update existing content.
- Delete content.

### Review Management

Administrators can:

- Retrieve reviews.
- Filter reviews by status.
- Approve reviews.
- Mark reviews as pending.
- Reject reviews.
- Delete reviews.

### Complaint Management

The application includes complaint-related pages and database support for complaint status and administrative replies.

### Notification Broadcasting

The administrative broadcast API inserts notification records for users into the database.

This represents database-backed in-app notification management, not a separate push-notification, email, or WebSocket delivery system.

---

## 🔌 API Architecture and Endpoints

RetroScope uses serverless API functions for selected administrative operations.

### Administrative API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/admin/analytics` | GET | Retrieves administrative analytics |
| `/api/admin/broadcast` | POST | Creates notification records for users |
| `/api/admin/content` | GET | Retrieves content records |
| `/api/admin/content` | POST | Creates content |
| `/api/admin/content` | PUT | Updates content |
| `/api/admin/content` | DELETE | Deletes content |
| `/api/admin/reviews` | GET | Retrieves reviews |
| `/api/admin/reviews` | PUT | Updates review status |
| `/api/admin/reviews` | DELETE | Deletes reviews |

### API Authentication

Administrative API endpoints use bearer-token authentication.

The server validates the Supabase user and checks the administrator role before allowing privileged operations.

### API Response Handling

The API functions return HTTP status codes to represent successful operations and common error conditions, including:

- `200` — Successful request.
- `400` — Invalid request.
- `401` — Unauthorized.
- `403` — Forbidden.
- `405` — Method not allowed.
- `500` — Internal server error.

---

## 🧭 Routing and Navigation

RetroScope uses TanStack Router for application navigation.

### Routing Features

- File-based route organization.
- Generated route tree.
- Nested authenticated routes.
- Administrative routes.
- Login and registration pages.
- Content-category pages.
- Profile and watchlist pages.
- Search and discovery pages.

### Route Organization

```text
src/routes/
    |
    +------ index
    +------ movies
    +------ anime
    +------ documentaries
    +------ web-series
    +------ short-films
    +------ kids
    +------ mature
    +------ trending
    +------ top-rated
    +------ upcoming
    +------ search
    +------ login
    +------ signup
    |
    +------ _authenticated/
                |
                +------ admin
                +------ profile
                +------ watchlist
                +------ history
                +------ notifications
                +------ complaints
                +------ dna
                +------ heatmap
```

The authenticated route layout redirects users without an application profile to the login page.

The administrative route includes an additional frontend role check.

---

## 🔄 State Management and Data Fetching

RetroScope uses TanStack Query for server-state management.

The primary query hooks are located in:

`src/hooks/queries.ts`

### TanStack Query Responsibilities

- Fetching content.
- Fetching content details.
- Retrieving ratings and reviews.
- Managing watchlist-related data.
- Saving user ratings.
- Saving reviews.
- Recording reactions.
- Logging analytics events.
- Fetching trending and top-rated content.
- Managing administrative content and review operations.

### Query and Mutation Flow

```text
       React Component
              |
              v
        Custom Hook
              |
              v
        TanStack Query
              |
        +-----+------+
        |            |
        v            v
      Query       Mutation
        |            |
        v            v
    Supabase      Supabase
        |            |
        +-----+------+
              |
              v
       Query Invalidation
              |
              v
       Updated UI Data
```

### Cache Configuration

The application configures TanStack Query with:

| Setting | Configuration |
|---|---|
| `staleTime` | 1 minute |
| `gcTime` | 5 minutes |
| `refetchOnWindowFocus` | false |
| `retry` | 2 |

This configuration controls data freshness, inactive-query garbage collection, focus refetching, and retry behavior.

The application also uses query invalidation after successful mutations to refresh relevant data.

### Demonstration Data Fallback

When database content is unavailable or a query returns no usable content, selected hooks can fall back to local demonstration datasets.

This allows the application interface to remain useful for exploration and development.

---

## 🎞️ Content Catalogue

RetroScope includes a demonstration content catalogue built from curated records and programmatically generated demonstration data.

The content catalogue is maintained primarily in:

- `src/data/demoContent.ts`
- `src/data/movies.ts`
- `src/data/anime.ts`

### Content Categories

| Category | Catalogue Target |
|---|---:|
| Movies | 100 |
| Anime | 50 |
| Web Series | 30 |
| Documentaries | 25 |
| Short Films | 25 |
| Kids | 20 |
| Mature | 30 |
| Short Videos | 15 |

The demonstration-data configuration targets approximately 295 entries across these categories, with additional upcoming-content records.

These figures describe the configured demonstration catalogue targets, not a verified production database count.

### Discovery and Filtering

The application supports content discovery through:

- Content type.
- Genre.
- Mood.
- Runtime.
- Trending information.
- Ratings.
- Search.

The catalogue combines local demonstration data with database-backed content operations.

---

## 📱 Responsive Design and Performance

RetroScope uses reusable responsive components and frontend optimization techniques to support different screen sizes.

### Responsive Features

- Responsive navigation.
- Mobile navigation.
- Adaptive content layouts.
- Touch gesture support.
- Responsive column calculations.
- Orientation detection.
- Safe-area handling.
- Smooth scrolling.

### Mobile Optimization Utilities

Implemented in:

`src/hooks/useMobileOptimization.ts`

The reusable utilities include:

- `useSwipeGesture`
- `useResponsiveColumns`
- `useLazyLoad`
- `useSmoothScroll`
- `useSafeAreaInsets`
- `useVirtualScroll`
- `useWindowSize`
- `useIsTouchDevice`
- `useOrientation`

These hooks provide reusable building blocks for mobile interactions and responsive behavior.

### Build Optimization

The Vite configuration includes:

- Production bundle minification.
- CSS code splitting.
- Manual chunk configuration.
- Dependency optimization.
- Hashed asset output.
- Production source-map disabling.

These are build-time optimization configurations; no specific performance benchmark is claimed.

### SEO Support

Implemented in:

`src/components/layout/SEOHelper.tsx`

The SEO helper supports:

- Dynamic document titles.
- Meta descriptions.
- Open Graph metadata.
- Twitter card metadata.
- Canonical URLs.
- JSON-LD structured data.

The metadata is managed through client-side JavaScript.

---

## 📁 Project Structure

```text
retroscope/
│
├── api/
│   ├── admin/
│   │   ├── analytics.ts
│   │   ├── broadcast.ts
│   │   ├── content.ts
│   │   └── reviews.ts
│   └── seed-admin.ts
│
├── public/
│   ├── images/
│   ├── robots.txt
│   └── sitemap.xml
│
├── src/
│   │
│   ├── components/
│   │   ├── admin/
│   │   ├── cinematic/
│   │   ├── layout/
│   │   ├── movie/
│   │   ├── premium/
│   │   └── ui/
│   │
│   ├── data/
│   │   ├── anime.ts
│   │   ├── demoContent.ts
│   │   ├── movies.ts
│   │   └── user.ts
│   │
│   ├── hooks/
│   │   ├── queries.ts
│   │   ├── use-mobile.tsx
│   │   ├── useAtmosphere.tsx
│   │   └── useMobileOptimization.ts
│   │
│   ├── integrations/
│   │   └── supabase/
│   │       ├── client.ts
│   │       ├── client.server.ts
│   │       └── types.ts
│   │
│   ├── lib/
│   │   ├── ageVerification.tsx
│   │   ├── auth.tsx
│   │   ├── imageOptimization.ts
│   │   ├── performanceUtils.ts
│   │   ├── responsiveUtilities.ts
│   │   ├── supabaseOptimization.ts
│   │   └── utils.ts
│   │
│   ├── routes/
│   │   ├── _authenticated/
│   │   ├── index.tsx
│   │   ├── movies.tsx
│   │   ├── anime.tsx
│   │   ├── documentaries.tsx
│   │   ├── search.tsx
│   │   ├── login.tsx
│   │   └── signup.tsx
│   │
│   ├── main.tsx
│   ├── router.tsx
│   ├── routeTree.gen.ts
│   └── styles.css
│
├── supabase/
│   ├── migrations/
│   └── config.toml
│
├── docs/
├── .env.example
├── vercel.json
├── vite.config.ts
├── package.json
└── README.md
```

---

## 🔑 Environment Configuration

RetroScope uses environment variables to connect to Supabase.

Create a local `.env` file using `.env.example` as a template.

```env
# Frontend Supabase configuration
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_SUPABASE_PROJECT_ID=

# Server-only Supabase configuration
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
```

### Environment Variable Description

| Variable | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Supabase URL used by the frontend |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous key |
| `VITE_SUPABASE_PROJECT_ID` | Supabase project identifier |
| `SUPABASE_URL` | Server-side Supabase URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side privileged key |

**Important:** Variables prefixed with `VITE_` are exposed to the browser bundle. Never place the Supabase service-role key in a frontend environment variable.

---

## 🚀 Installation and Local Setup

### Prerequisites

- Node.js
- npm
- Git
- Supabase project

### 1. Clone the Repository

```bash
git clone https://github.com/palakabhargava/retroscope.git
```

### 2. Navigate to the Project

```bash
cd retroscope
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` and provide the required Supabase configuration values.

### 5. Start the Development Server

```bash
npm run dev
```

The Vite development server is configured to use port `8080`.

Open:

```text
http://localhost:8080
```

### 6. Build for Production

```bash
npm run build
```

### 7. Preview the Production Build

```bash
npm run preview
```

### Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the application |
| `npm run preview` | Previews the production build |
| `npm run lint` | Runs linting |
| `npm run format` | Runs formatting |

---

## ☁️ Deployment

RetroScope is deployed using Vercel.

**Live Application:** https://retroscope.vercel.app/

The repository includes a `vercel.json` configuration with:

- API path rewriting.
- SPA fallback routing.

The application uses Vercel deployment alongside Supabase for backend services and database functionality.

Deployment requires the appropriate frontend and server-side environment variables to be configured in the hosting environment.

---

## 🧠 Technical Highlights and Learning Outcomes

RetroScope brings together several full-stack development concepts in one application.

### 1. Component-Based Architecture

Explores reusable React components and separation of UI responsibilities.

### 2. File-Based Routing

Uses TanStack Router to organize pages and nested authenticated routes.

### 3. Server-State Management

Uses TanStack Query for data fetching, mutations, caching, and query invalidation.

### 4. Relational Database Design

Uses PostgreSQL tables, relationships, indexes, constraints, and migrations to represent application data.

### 5. Authentication and Role Management

Explores Supabase Authentication, profile management, user roles, and frontend administrative route checks.

### 6. Row Level Security

Uses PostgreSQL Row Level Security policies to define access to user and application records.

### 7. Serverless Backend Operations

Explores API-based administrative operations using server-side Supabase access.

### 8. Content Discovery Architecture

Combines content categories, genres, moods, ratings, and trending calculations.

### 9. User Interaction Tracking

Explores the storage of ratings, reviews, reactions, and analytics events.

### 10. Interactive UI Engineering

Uses Framer Motion, GSAP, and reusable components to create cinematic interactions.

### 11. Responsive Application Design

Explores touch interactions, adaptive layouts, responsive utilities, and mobile navigation.

### 12. Production Build Configuration

Uses Vite configuration for code splitting, minification, and optimized asset generation.

---

## ⚠️ Current Limitations

RetroScope is an experimental learning and demonstration project. Some features represent interface-level simulations rather than complete production services.

| Area | Current Implementation |
|---|---|
| Video Playback | YouTube trailer embedding and simulated playback controls |
| Streaming Infrastructure | No independent production streaming engine |
| Adaptive Bitrate | Not implemented |
| Subtitle Processing | Demonstration interface |
| Audio Processing | Demonstration controls and visual settings |
| Streaming Statistics | Simulated player statistics |
| Admin Dashboard Metrics | Demonstration datasets in the Command Center |
| Notifications | Database-backed in-app notification records |
| Authentication | Supabase authentication with additional local demonstration-session behavior |
| Content Catalogue | Curated and programmatically generated demonstration data |

These limitations provide opportunities for future development and deeper exploration of production-grade application architecture.

---

## 🔮 Future Enhancements

Potential areas for further development include:

### Streaming Infrastructure
- HLS-based video streaming.
- Adaptive bitrate streaming.
- Dedicated video hosting and delivery.
- Real subtitle integration.

### Backend Enhancements
- Expanded backend service architecture.
- Improved analytics processing.
- More comprehensive automated testing.
- Improved content-management workflows.

### User Experience
- Real-time notification delivery.
- Enhanced recommendation algorithms.
- Personalized discovery.
- Improved watch-progress synchronization.

### Payments and Subscriptions
- Payment gateway integration.
- Subscription lifecycle management.
- Premium-content access enforcement.

### Performance and Scalability
- Advanced content caching.
- CDN integration.
- Database query optimization.
- Improved image delivery.

---

## 👨‍💻 Project Information

**Project:** RetroScope

**Category:** Full-Stack Web Application

**Domain:** Movie Discovery and OTT-Style Application Design

**Frontend:** React, TypeScript, Vite

**Backend Services:** Supabase and Serverless APIs

**Database:** PostgreSQL

**Deployment:** Vercel

**Live Demo:** https://retroscope.vercel.app/

**GitHub:** https://github.com/palakabhargava/retroscope

---

*RetroScope is a hands-on exploration of how movie-discovery and OTT-style applications can be structured, designed, and connected across frontend, backend, and database layers.*
