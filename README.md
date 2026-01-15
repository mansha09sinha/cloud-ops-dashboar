# Cloud Operations Support Dashboard

A simulated dashboard for training fresher Cloud Support Engineers. This project mimics the daily tools and workflows used in enterprise cloud environments.

## Purpose
To provide a safe, realistic environment for beginners to learn:
- **SOP Discipline**: Following daily checklists.
- **Incident Logging**: Documenting issues vs. just fixing them.
- **Access Management**: Understanding roles and audit trails.
- **Monitoring**: simple visual health checks.

## Features
- **VM Health Dashboard**: Visual status of critical infrastructure (Mock Data).
- **Daily SOP Checklist**: Interactive form to submit and track morning checks.
- **Incident Log**: Structured form to record symptoms, steps, and resolution.
- **User Access Management (UAM)**: Simulate changing user roles and viewing audit logs.

## Tech Stack
- **Frontend**: React (Vite), Glassmorphism CSS design.
- **Backend**: Node.js, Express.
- **Database**: MongoDB.

## How to Run Locally

### Prerequisites
- Node.js installed.
- MongoDB installed and running locally.

### Steps
1. **Clone the repository** (if applicable).
2. **Setup Backend**:
   ```bash
   cd backend
   npm install
   # Ensure MongoDB is running
   npm run dev
   ```
   Server runs on `http://localhost:5000`.

3. **Setup Frontend**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
   Frontend runs on `http://localhost:5173`.

4. **Open Browser**:
   Navigate to `http://localhost:5173` to use the dashboard.

## Why this fits a Fresher Role
This dashboard strips away complex DevOps tooling (Kubernetes, Terraform) to focus on the **process**—which is what 90% of a fresher's job is about: Monitoring, Logging, and Escalating.
