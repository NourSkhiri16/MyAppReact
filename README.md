\# MyAppReact - Docker Compose



\## 1. Description

This project is a React application connected to a Node.js / Express backend API and MongoDB.



The application is deployed using Docker and Docker Compose.



\## 2. Technologies Used

\- React

\- Vite

\- Node.js

\- Express.js

\- MongoDB

\- Docker

\- Docker Compose



\## 3. Project Architecture

The application contains three services:



\- \*\*Client:\*\* React frontend running on port 3000.

\- \*\*Server:\*\* Express backend running on port 9000.

\- \*\*MongoDB:\*\* Database running on port 27017.



\## 4. Installation and Execution



Make sure Docker Desktop is running.



Open a terminal in the project directory and execute:



```bash

docker compose up --build

```



\## 5. Access the Application



\- Frontend: http://localhost:3000

\- Backend API: http://localhost:9000/api/health

\- MongoDB: mongodb://localhost:27017



\## 6. Stop the Application



Execute:



```bash

docker compose down

```



\## 7. Verification



Check running containers:



```bash

docker compose ps

```



The three services should be running:

\- client

\- server

\- mongodb



Backend API response:



```json

{

&#x20; "message": "API is running"

}

```

