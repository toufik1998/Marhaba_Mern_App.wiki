# Project Structure
## Backend Part

## Directories
* **config**: Contains configuration for the email sending,and connection with Database.
* **Controllers**: Contains controllers for different routes and actions.
* **Models**: Contains database models for interacting with the Database.
* **Middlewares**: Custom middleware functions, including authentication and image upload.
* **helpres**: Contains jwtToken file for generating a jwt.
* **env**: store environment variables for the application.
* **node_modules**: Directory where the dependencies installed by npm  are stored.
* **tests**: Contains test files for testing the application.
* **validators**: Contains validation files for input validation or data validation.
* **app**: Directory for the main application files.
* **Dockerfile**: Contains instructions for building a Docker image of the application.
* **swager**:  Contains swagger documentation for the API endpoints.
* **Routes**: Express routes for different parts of the application.
* **docker-compose**: Configuration file for defining multi-container Docker applications.


# Project Structure
## FrontEnd Part
* **Public**: Static assets such as stylesheets, images, and JavaScript files.
* **src**:  The main source directory for frontend code.
* **components**: Contains reusable UI components that can be used across different parts of the application. These components are typically small, self-contained pieces of UI with specific functionalities.
* **client**: Contains files and components related to the client functionality of the application.
* **delivery**: Contains files and components related to the delivery functionality of the application.
* **manager**: Contains files and components related to the manager functionality of the application.
* **forgotPassword**: Contains files or components related to the forgot password functionality
* **header**: Contains files and components related to the header and navigation section of the application
* **login**: Contains files and components related to the login functionality.
* **passwordReset**: Contains files and components related to the password reset functionality.
* **signup**: Contains files and components related to the  registration functionality.
* **verifyEmail**: Contains files and components related to the email verification functionality
* **css**: Contains CSS files and stylesheets for styling of the application
* **Images**: A directory Application images.
* **app**: Contains the main application file and component, which serves as the entry point for the frontend application.
* **index**: The main index file that bootstraps and renders the frontend application.
* **Dockerfile**: Contains instructions for building a Docker image of the application.
* **gitignore**: Contains all files and directories should be ignored by Git version control.