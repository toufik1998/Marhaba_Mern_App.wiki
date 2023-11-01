# Docker configuration 
## 1 Create Dockerfile
(CMD) docker build -t node-app .

We use Dockerfile to build a Docker image for a Node.js Express backend application
Now! Let's go through each section of the Dockerfile:
1.1: FROM node:18.12-alpine
This line specifies the base image for the Docker image. In this case, it uses the node:18.12-alpine image, which is a lightweight Alpine Linux-based image with Node.js installed.

1.2: RUN mkdir -p /usr/src/app
     WORKDIR /usr/src/app
These two lines create a directory /usr/src/app inside the container and set it as the working directory. This is where the application code will be placed.

1.3: COPY package*.json ./
     RUN npm install --silent
These lines copy the package.json and package-lock.json files from the host to the container's current directory (which is /usr/src/app). Then, it runs npm install to install the dependencies specified in the package files. The --silent flag is used to suppress npm's log output during the installation process.

1.4: COPY . .
This line copies all the files and directories from the current directory on the host (where the Dockerfile resides) to the current directory in the container (/usr/src/app). This includes the application source code.

1.5: EXPOSE 1111
This line exposes port 1111 on the container. It informs Docker that the container will listen on port 1111, but it doesn't actually publish the port to the host machine. It's up to the person running the container to map the exposed port to a port on the host machine.

1.6: CMD ["npm","run", "dev"]
This line specifies the command to run when the container is started. It executes the npm run dev command, which typically starts the Node.js application in development mode. The npm run dev command is defined in the scripts section of the package.json file.

## Create Docker compose 
(CMD) docker-compose up
### Explanation
The docker-compose.yml file sets up a multi-container application with three services: server, mongo, and client. Here's a summary of what it does:

The "server" service:

Builds a container for a Node.js server application using the Dockerfile in the ./server directory.
Sets the container name to mynode-app.
Runs the command npm run dev inside the container.
Mounts the ./server/ directory from the host to /usr/src/app inside the container, allowing live code reloading during development.
Maps port 1111 on the host to port 1111 in the container, allowing access to the server service from the host machine.
Depends on the "mongo" service, ensuring that the "mongo" service is started before the server service.
Reads environment variables from the ./server/.env file.
Sets the NODE_ENV environment variable to development.

.The "mongo" service:

Uses the official mongo image from Docker Hub.
Creates a volume named data-volume for persisting the MongoDB data.
Maps port 27017 on the host to port 27017 in the container, allowing access to the MongoDB service from the host machine.

.The "client" service:

Builds a container for a client application using the Dockerfile in the ./client directory.
Sets the container name to myreact-app.
Runs the command npm start inside the container.
Mounts the ./client/ directory from the host to /usr/src/app inside the container, allowing live code reloading during development.
Depends on the "server" service, ensuring that the "server" service is started before the client service.
Maps port 3000 on the host to port 3000 in the container, allowing access to the client application from the host machine.

.The volumes section:

Defines a named volume called data-volume that is used by the "mongo" service to persist the MongoDB data.

.In summary, this docker-compose.yml file orchestrates the deployment and configuration of a Node.js server, a MongoDB database, and a client application. It sets up the necessary dependencies, environment variables, volume mounts, and port mappings to run the application as a set of interconnected containers.

