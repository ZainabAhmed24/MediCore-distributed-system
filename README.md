# 🏥 MediCore Management  
### Distributed Hospital Management System

MediCore Management is a **distributed, event-driven hospital management system** designed to model real-world healthcare workflows using modern distributed systems principles.  
The system simulates coordination between hospital departments while ensuring scalability, fault isolation, and secure role-based access.

This project was developed as part of a **Distributed Systems** course and demonstrates how microservices, message brokers, and distributed databases work together in a realistic application.

---

## 🚀 Key Features

- **Microservice-Based Architecture**
  - Independent services for Doctor, Lab, Pharmacy, Admin, and Authentication
  - Services communicate asynchronously without tight coupling

- **Event-Driven Communication**
  - RabbitMQ topic exchanges used for inter-service messaging
  - Enables loose coupling, scalability, and fault tolerance

- **Distributed Data Storage**
  - CockroachDB used as a distributed SQL database
  - Ensures persistence and consistency across services

- **Role-Based Access Control (RBAC)**
  - Secure JWT authentication
  - Role-restricted dashboards and API access

- **Live System Observability**
  - Real-time event feed displaying inter-service messages
  - System status monitoring for all services

- **Fault Isolation**
  - Individual service failures do not crash the entire system

---

## 🧠 System Architecture

MediCore follows a **microservice architecture** with a unified API Gateway.  
Each service runs independently and communicates through **RabbitMQ**, while **CockroachDB** provides shared persistent storage.

### Core Components
- Web Client (React + Vite)
- API Gateway (Nginx)
- Authentication Service (JWT-based)
- Doctor Service
- Lab Service
- Pharmacy Service
- Admin Service
- RabbitMQ (Message Broker)
- CockroachDB (Distributed SQL Database)

All services are containerized and orchestrated using **Docker Compose**.

---

## 🔄 Example Workflow

1. A **Doctor** orders a lab test
2. Doctor Service publishes a `lab.test.requested` event
3. Lab Service consumes the event and processes the test
4. Lab Service publishes `lab.test.completed`
5. Admin Service logs the event
6. The dashboard updates the **live event feed** in real time

This design avoids synchronous dependencies and supports **eventual consistency**.

---

## 🖥️ User Dashboards

Each role interacts with the system through a dedicated dashboard:

- **Doctor Portal**
  - Order lab tests
  - Prescribe medication
  - Manage room assignments

- **Lab Portal**
  - Process incoming lab test requests
  - Publish lab results

- **Pharmacy Portal**
  - Fulfill prescriptions asynchronously

- **Admin Portal**
  - Manage doctors and rooms
  - Monitor system activity
  - View live event logs

Screenshots and full workflow explanations are included in the **project report PDF**.

---

## 🔐 Authentication & Security

- JWT-based authentication
- Role-based authorization at both UI and API levels
- Protected routes prevent unauthorized access
- Token verification handled centrally via the Auth Service

---

## 🛠️ Technologies Used

### Backend
- Node.js
- Express
- TypeScript
- RabbitMQ
- CockroachDB
- JWT

### Frontend
- React
- Vite
- Tailwind CSS

### Infrastructure
- Docker
- Docker Compose
- Nginx

---

## ▶️ Running the Project Locally

### Prerequisites
- Docker
- Docker Compose

### Start the system
```bash
docker-compose up --build
