
# Local Market

Local Market is a web application for buying and selling goods. The platform allows users to create and manage listings, search for products, communicate with other users, complete simulated purchases, and manage their marketplace activities.

## Features

### User management
- User registration and authentication
- JWT-based authorization
- Profile management
- Role-based access control

### Marketplace
- Create, edit, and delete product listings
- Upload listing images
- Browse product categories
- Search and sort listings
- Add listings to favorites
- Archive sold listings

### Communication
- Real-time chats between users
- Messaging and read-state management

### Purchases and payments
- Create checkout transactions
- Manage buyer and seller transactions
- Simulated card payments
- Simulated Google Pay payments
- Simulated 3-D Secure (3DS) confirmation
- Payment cancellation

> **Note:** Payment functionality is implemented as a simulation. The application does not perform real bank transactions or process actual payments.

### Reviews and moderation
- Public user reviews
- Editing and deleting own reviews
- Submit complaints about listings
- Administrative moderation
- User blocking and listing management

### AI Assistant
- AI-powered product search and recommendations
- Compare selected listings
- Provide additional information about products
- Use Google Gemini API

## Technology Stack

### Frontend
- Next.js
- React
- TypeScript
- Axios
- Styled Components
- React Hook Form
- Socket.IO Client

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- Socket.IO
- Multer
- Google Gemini API

### Development tools
- npm
- ESLint
- Prettier
- Git

## Project Structure

```text
Local-Market/
├── api/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── sockets/
│   ├── views/
│   ├── .env.example
│   └── package.json
│
├── ui/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── services/
│   │   ├── utils/
│   │   └── ...
│   └── package.json
│
├── docs/
│   ├── images/
│   └── architecture.md
│
├── .gitignore
└── README.md
```

## Architecture

The application follows a client-server architecture.

- **Frontend:** Next.js and React application responsible for the user interface.
- **Backend:** Express.js REST API responsible for business logic, authentication, and data processing.
- **Database:** MongoDB with Mongoose for data modeling.
- **Real-time communication:** Socket.IO for chat functionality.
- **AI integration:** Google Gemini API for the AI consultant.

See [Architecture Documentation](docs/architecture.md) for more details.

## Requirements

Before running the project, make sure you have installed:

- Node.js 18.17 or newer
- npm
- MongoDB

A Google Gemini API key is required for AI assistant functionality.

## Environment Configuration

Create an `.env` file inside the `api/` directory using `.env.example` as a template.

```env
MONGODB_URI=
JWT_SECRET=
CLIENT_URL=http://localhost:3000
GEMINI_API_KEY=
GEMINI_MODEL=
GEMINI_ENABLE_GOOGLE_SEARCH=true
BCRYPT_SALT_ROUNDS=12
```

Fill in the required values for your local environment.

**Never commit your actual `.env` file or private API keys to the repository.**

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YuriiLenchuk/Local-Market.git
cd Local-Market
```

### 2. Install backend dependencies

```bash
cd api
npm install
```

### 3. Configure backend environment

Create `api/.env` and configure the required environment variables.

### 4. Start the backend

```bash
npm start
```

The backend runs on:

```text
http://localhost:3005
```

### 5. Install frontend dependencies

Open another terminal:

```bash
cd ui
npm install
```

### 6. Start the frontend

```bash
npm run dev
```

The frontend runs on:

```text
http://localhost:3000
```

## License

This project was developed as an educational diploma project.
