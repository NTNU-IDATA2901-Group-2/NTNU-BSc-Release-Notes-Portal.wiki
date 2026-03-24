## How to run with docker
### Requirements
The application requires a running keycloak instance that is correctly configured. Instructions for configuration will be given under the instructions chapter.

For translation capabilities: a token to an llm is required. For development, the team used groq with the lama 7b bersatile model.

A running sql database is required for parsistance of change notes, release notes, scopes, products, customers and features.


| Software | Version |
|-------------|-------------|
| Docker | 24.0.7 or newer |


### Instructions
#### Keycloak
1. Navigate to the keycloak dashboard
2. Goto clients and create a new OpenID Connect client for the application (Make sure to enable standard flow for authentication)
3. On the page of the newly created client, navigate to client scopes
4. Click on "your client name"-dedicated
5. Click on add mapper -> by configuration
6. Add mappers for both realm roles and group memberships (Make sure the roles are mapped as the claim realm_access.roles and groups are mapped as claim groups) Also make sure that the claims are added to both the access token and the lightweight access token  
7. Create a realm role called "Admin"
8. Create a group called "Customers"
9. For every customer of the application, create a sub group of the "Customers" group with the name of the customer (This will be used to allow customers to see their taylored changes)
10. Create a user
11. Add credentials to the user
12. Add realm role "Admin" to the user
13. Add the user to their sub group

#### Running the docker image
ghcr.io/ntnu-idata2901-group-2/ntnu-bsc-release-notes-portal:latest


# System Architecture
The system is structured like a monolith. This means that everything from frontend to backend i contained within the same application. The main process of this application is a spring-boot web server that handels both the api endpoints and serving of the frontend build.

![System Architecture](https://github.com/NTNU-IDATA2901-Group-2/NTNU-IDATA2901-Admin/blob/main/System%20Diagram/System%20Diagram.png) 