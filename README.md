# Blumo Project

Blumo is a comprehensive web application designed for managing email campaigns efficiently, featuring both front-end and back-end components. This application leverages modern web technologies like React for the front end and Express for the back end, integrated with Keycloak for authentication and RabbitMQ for messaging.

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
  - [Back End (blumo-server)](#back-end-blumo-server)
  - [Front End (blumo-frontend)](#front-end-blumo-frontend)
- [Setup](#setup)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#environment-variables)

## Features

- **User Authentication**: Secure login/register system with Keycloak.
- **Email Campaign Management**: Create and manage email campaigns.
- **Dashboard**: Centralized overview of all campaigns and statistics.
- **Messaging**: Utilizes RabbitMQ for queue management.

## Architecture

### Back End (blumo-server)

The back end is built with Express.js, and it handles RESTful API requests, connects to a MongoDB database, and manages authentication via Keycloak.

**Key Components**:
- **Controllers**: Manage the business logic (`auth`, `campaign`).
- **Middleware**: Handle authentication, error responses.
- **Services**: Manage Keycloak, MongoDB, and RabbitMQ interactions.
- **Routes**: Define endpoints (`/api/auth`, `/api/campaign`, etc.).

**Important Files**:
- `src/app.ts`: Initializes middleware, API routes.
- `src/index.ts`: Entry point, connects to services and starts server.
- `src/services/keycloak.service.ts`: Manages Keycloak integration.
- `src/services/rabbitmq.service.ts`: Handles RabbitMQ messaging.

### Front End (blumo-frontend)

The front end leverages React and Redux to provide a rich user interface for managing campaigns, with Tailwind CSS for styling.

**Key Components**:
- **Pages**: Organize main page views (`Dashboard`, `Auth`, `Campaign`).
- **Components**: Reusable components like `QuillEditor`, `SidebarLayout`.
- **Services**: Handle API interactions.
- **State Management**: Uses Redux Toolkit for application state.

**Important Files**:
- `src/App.tsx`: Main application component and routing.
- `src/Components/Layout`: UI layout components.
- `tailwind.config.js`: Tailwind CSS configuration.

## Setup

### Backend Setup

1. Clone the repository and navigate to the `blumo-server` directory.

   ```bash
   git clone <repository-url>
   cd Blumo/Back/blumo-server
   ```

2. Install the dependencies.

   ```bash
   npm install
   ```

3. Start the server.

   ```bash
   npm run dev
   ```

### Frontend Setup

1. Navigate to the `blumo-frontend` directory.

   ```bash
   cd Blumo/Front/blumo-frontend
   ```

2. Install the dependencies.

   ```bash
   npm install
   ```

3. Start the development server.

   ```bash
   npm start
   ```

## Environment Variables

Ensure to configure environment variables for both the front end and back end as shown in `.env` files:

### Backend `.env` Sample

```env
PORT=4000
KEYCLOAK_BASE_URL=http://localhost:8080/
KEYCLOAK_REALM=blumo
KEYCLOAK_CLIENT_ID=blumo-backend
KEYCLOAK_CLIENT_SECRET=<Keycloak Client Secret>
FRONTEND_URL=http://localhost:3000
KEYCLOAK_ADMIN_USER=AdminMaster
KEYCLOAK_ADMIN_PASS=<Keycloak Admin Password>
RABBITMQ_URL=amqp://<RabbitMQ_URL>
QUEUE_NAME=email_campaigns
MONGODB_URL=mongodb://localhost:27017
DB_NAME=blumo
COLLECTION_NAME=campaigns
```

### Frontend `.env` Sample

```env
REACT_APP_API_BASE_URL=http://localhost:4000/api
```

## Experiences & Skills

### Work Satisfaction
This project demonstrates proficiency in modern web development practices and offers a comprehensive experience in full-stack development.

### Critical Thinking & Problem Solving
Solving inter-service communication with RabbitMQ and handling authentication with Keycloak are key examples of critical skills realized through this project.

### Team Work & Leadership
The use of structured, reusable components and services indicates adherence to industry standards, promoting collaboration and consistency.

### Exploration
- Incorporating Tailwind CSS for styling.
- Utilizing Redux Toolkit for state management.

---
This README.md provides a well-organized, clear, and detailed guide for setting up and understanding your Blumo project.

