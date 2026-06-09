# TaskFlow AI

TaskFlow AI is an AI-driven productivity Software as a Service (SaaS) application that helps users manage their tasks efficiently while interacting with an AI-powered chatbot. The platform incorporates authentication, a task dashboard, Stripe payment integration for subscription billing, and a chatbot leveraging OpenAI's API.

## Features

- **Authentication**: User signup, login, password reset utilizing JWT for secure session management.
- **Dashboard**: Task management interface with CRUD operations for organizing tasks.
- **Stripe Payments**: Subscription plans and payment processing with Stripe including webhook handling.
- **OpenAI Chatbot**: Interactive AI assistant to boost productivity and respond to user queries.

## Tech Stack

- Frontend: React, Redux, React Router, Axios, Stripe React SDK
- Backend: Node.js, Express, MongoDB with Mongoose ODM
- Authentication: JWT (JSON Web Tokens)
- Payments: Stripe API
- AI: OpenAI API

## Setup

1. Clone the repository.
2. Install dependencies for both frontend and backend.
3. Setup environment variables for:
   - MongoDB connection string
   - JWT secret
   - Stripe secret key and webhook secret
   - OpenAI API key
4. Run database migrations or ensure MongoDB is running.
5. Start backend server (e.g., `npm run start`).
6. Start frontend client (e.g., `npm start`).

## Usage

- Register an account or login.
- Subscribe to a plan through Stripe.
- Manage tasks on your dashboard.
- Use the AI chatbot to assist with your productivity-related queries.

## License

MIT License

## Contact

For support or inquiries, contact the development team at support@taskflowai.com