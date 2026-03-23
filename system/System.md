This section will describe the system, and will display relevant diagrams.

# System Architecture
The system is structured like a monolith. This means that everything from frontend to backend i contained within the same application. The main process of this application is a spring-boot web server that handels both the api endpoints and serving of the frontend build.

![System Architecture](https://github.com/NTNU-IDATA2901-Group-2/NTNU-IDATA2901-Admin/blob/main/System%20Diagram/System%20Diagram.png) 

# Project structure

# Persistence
The spring application itself is database agnostic and can switch between databases by editing the environment variables provided when running the application. PostgreSQL was used as the DMBS for development of the application.

# Source code
The source code consists of two primary parts, the frontend and the backend. The backend elements are located on the root of the projects repository. The frontend elements are located under ./frontend. 

The backend is a maven packaged spring boot application along with a docker compose for spinning up the database and the authenticaiton server (Keycloak).

The frontend is a Vite Vue application with pnpm as the package manager. 

# Installation manual
The project will be available as a downloadable docker image that can be ran on any docker environment.

# User manual



# Testing
Bruno was used for testing of the api endpoints exposed by the spring-boot backend. 

## Functional testing

## User testing

# Javadoc