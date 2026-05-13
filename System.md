# Components
- [Frontend](Frontend)
- [Backend](Backend)


# System Architecture
The system is designed as a monolith with the spring-boot backend application serving the frontend.

![System Architecture](https://github.com/NTNU-IDATA2901-Group-2/NTNU-IDATA2901-Admin/blob/main/System%20Diagram/System%20Diagram%20Light.png)


# Authentication flow
The OpenID Connect authorization code flow used to authenticate users against a keycloak server. The flow of getting an access token is shown below.

![Authentication Flow](https://github.com/NTNU-IDATA2901-Group-2/NTNU-IDATA2901-Admin/blob/main/Sequence%20diagram/SequenceDiagramAuthentication.drawio.png)