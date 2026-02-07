# Job-Application-Management-System
Full-stack web application for tracking job applications, interview stages, and recruitment analytics using React, Node.js, and PostgreSQL

## Overview
The Job Application Management System is a full-stack web application designed to help users track and manage their job applications throughout the recruitment lifecycle.

The system supports application tracking, status updates, interview notes, and dashboard-level analytics to improve job search organization and decision-making.

## Key Features
- User authentication using JWT
- Create, update, delete job applications
- Application status tracking (Applied, Interview, Offer, Rejected)
- Notes and comments per application
- Search and filtering
- Analytics dashboard with application statistics

## Technology Stack
**Frontend**
- React
- Axios
- Tailwind CSS

**Backend**
- Node.js
- Express.js
- JWT Authentication

**Database**
- PostgreSQL

**Deployment**
- Docker
- Cloud hosting (AWS / Render)

## System Architecture
The application follows a client-server architecture with RESTful APIs.

- Frontend communicates with backend via HTTP APIs
- Backend handles business logic and authentication
- PostgreSQL stores user and application data

## Security Considerations
- Password hashing using bcrypt
- JWT-based authentication
- Input validation and sanitization
- Role-based access control

## How to Run Locally
1. Clone the repository
2. Configure environment variables using `.env.example`
3. Run `docker-compose up`
4. Access the application via `localhost`

## Future Improvements
- Email notifications
- Calendar integration
- Resume attachment support

## Author
Isum Kariyawasam
