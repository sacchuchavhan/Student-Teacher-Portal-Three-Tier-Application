# Student-Teacher Portal – Three-Tier Application

A full-stack Student-Teacher Portal deployed using Docker, Docker Compose, AWS EC2 and Jenkins CI/CD.

## Project Overview

This project is a three-tier web application that allows users to access Student and Teacher management features through a web interface.

## Architecture

![Infrastructure Architecture](assets/Infra.gif)

### Three-Tier Architecture

1. **Frontend:** React application served using Nginx.
2. **Backend:** Node.js and Express.js REST API.
3. **Database:** MySQL database for storing application data.

## Technologies Used

- AWS EC2
- Linux (Ubuntu)
- Git and GitHub
- Jenkins
- Docker
- Docker Compose
- Docker Hub
- React.js
- Node.js
- Express.js
- MySQL
- Nginx

## Project Structure

```text
Student-Teacher-Portal/
├── backend/
├── frontend/
├── database/
├── assets/
├── docker-compose.yaml
├── Jenkinsfile
├── .gitignore
└── README.md
```

## Application Screenshots

### Homepage
![Homepage](assets/Screenshot%202026-12-05%20190612.png)

### Student Dashboard
![Student Dashboard](assets/Screenshot%202026-12-05%20192806.png)

### Teacher Dashboard
![Teacher Dashboard](assets/Screenshot%202026-12-05%20193848.png)

## Deployment Steps

### 1. Launch AWS EC2 Instance

- Launch an Ubuntu EC2 instance.
- Configure the required security group rules.
- Connect to the instance using SSH.

### 2. Install Required Tools

Install Docker, Docker Compose and Jenkins on the deployment server.

### 3. Clone the GitHub Repository

```bash
git clone https://github.com/sacchuchavhan/Student-Teacher-Portal-Three-Tier-Application.git

cd Student-Teacher-Portal-Three-Tier-Application
```

### 4. Configure Environment Variables

Create a `.env` file to store database configuration.

```env
MYSQL_ROOT_PASSWORD=your_secure_password
MYSQL_DATABASE=school
```

Never commit your actual `.env` file or passwords to GitHub.

### 5. Build and Deploy Using Docker Compose

```bash
docker compose config -q
docker compose up -d --build
```

### 6. Verify Running Containers

```bash
docker ps
```

### 7. Access the Application

Open your EC2 public IP address in a browser:

```text
http://YOUR_EC2_PUBLIC_IP
```

## Docker Services

| Service | Port |
|---|---:|
| Frontend (Nginx) | 80 |
| Backend (Node.js) | 3500 |
| MySQL | 3306 |

## Jenkins CI/CD Pipeline

The project uses Jenkins to automate the deployment process.

Pipeline stages:

1. Git Checkout
2. Build Backend Docker Image
3. Build Frontend Docker Image
4. Push Images to Docker Hub
5. Deploy Application using Docker Compose

## Docker Hub Images

- Backend: `sacchuchavhan2004/student-teacher-backend`
- Frontend: `sacchuchavhan2004/student-teacher-frontend`

## Author

**Sachin Chavhan
