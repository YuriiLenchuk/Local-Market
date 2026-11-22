
# Local Market Architecture

## Overview

Local Market uses a client-server architecture with a Next.js frontend, an Express.js backend, and MongoDB as the primary database.

The frontend communicates with the backend through REST API requests using JSON and multipart form data. Socket.IO provides real-time communication between users.

## Architecture Diagram

```mermaid
flowchart TB
    subgraph FRONTEND["Frontend — Next.js / React"]
        UI["App Router Pages"]
        COMPONENTS["React Components"]
        SERVICES["API Services — Axios"]
        UTILS["Utilities and Authentication"]

        UI --> COMPONENTS
        COMPONENTS --> SERVICES
        COMPONENTS --> UTILS
    end

    subgraph BACKEND["Backend — Node.js / Express"]
        API["REST API Routes"]
        MIDDLEWARE["Middleware<br/>Authentication / Validation / Security"]
        CONTROLLERS["Controllers"]
        BUSINESS["Business Services"]
        MODELS["Mongoose Models"]

        API --> MIDDLEWARE
        MIDDLEWARE --> CONTROLLERS
        CONTROLLERS --> BUSINESS
        BUSINESS --> MODELS
    end

    subgraph DATABASE["MongoDB"]
        USERS[("Users")]
        ITEMS[("Items and Categories")]
        CHECKOUTS[("Checkouts and Payments")]
        REVIEWS[("Reviews and Reports")]
        FAVORITES[("Favorites")]
        CHATS[("Chats and Messages")]
        FILES[("GridFS File Storage")]
    end

    SOCKET["Socket.IO<br/>Real-time Communication"]
    GEMINI["Google Gemini API"]

    SERVICES -->|"REST / JSON / Multipart"| API
    MODELS --> USERS
    MODELS --> ITEMS
    MODELS --> CHECKOUTS
    MODELS --> REVIEWS
    MODELS --> FAVORITES
    MODELS --> CHATS
    BUSINESS -->|"Image and file operations"| FILES

    COMPONENTS <-->|"Real-time messages"| SOCKET
    SOCKET <--> BUSINESS

    BUSINESS <-->|"AI requests and responses"| GEMINI

    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef database fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class UI,COMPONENTS,SERVICES,UTILS frontend
    class API,MIDDLEWARE,CONTROLLERS,BUSINESS,MODELS backend
    class USERS,ITEMS,CHECKOUTS,REVIEWS,FAVORITES,CHATS,FILES database
    class SOCKET,GEMINI external
```

## Main Components

### Frontend

The frontend is implemented using Next.js, React, and TypeScript.

Its main responsibilities include:
- Rendering application pages and components
- Managing user interaction
- Sending HTTP requests through Axios services
- Managing authentication state
- Displaying listings, chats, transactions, and reviews

### Backend

The backend is implemented using Node.js and Express.js.

It is divided into several logical layers:

- **Routes:** define API endpoints.
- **Middleware:** handle authentication, authorization, validation, and security.
- **Controllers:** process incoming requests and coordinate business operations.
- **Services:** encapsulate reusable application logic.
- **Models:** define MongoDB data structures using Mongoose.

### Database

MongoDB stores the application's main data:

- Users and roles
- Product listings and categories
- Checkouts and payments
- Reviews and reports
- Favorites
- Chats and messages

GridFS is used for file storage.

### Real-time Communication

Socket.IO provides real-time communication for chat functionality, allowing users to exchange messages without manually refreshing the page.

### AI Integration

The AI consultant integrates with the Google Gemini API. It supports product search, recommendations, and comparison of selected listings.

### Payment Processing

The application implements simulated payment scenarios, including card payment, Google Pay, 3DS confirmation, and cancellation. These operations are intended for testing application workflows and do not represent real financial transactions.
