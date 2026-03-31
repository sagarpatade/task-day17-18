# Day 17 & 18: Containerizing an Nginx Web Server with Docker

This repository contains the configuration to build a custom Nginx web server Docker image, run it locally, and publish it to Docker Hub. This project demonstrates core containerization concepts, moving away from local environment dependencies to a portable, stateless architecture.

## 🏗️ Project Structure

```text
day17-docker/
├── Dockerfile           # The recipe to build the Docker image
└── index.html           # The custom HTML file served by Nginx


⚙️ Prerequisites
To build and run this container, you need:

Docker Engine installed and running on your local machine (or WSL/Linux environment).

A Docker Hub account (if you intend to push the image to a public registry).

🚀 Local Development & Testing
Follow these steps to build and test the container on your local machine.

1. Build the Docker Image
Navigate to the project directory containing the Dockerfile and run the build command. The -t flag assigns a readable tag to your image.

docker build -t my-nginx-app .

2. Run the Container
Start the container in detached mode (-d) and map port 80 inside the container to port 8080 on your local host (-p 8080:80).

docker run -d -p 8080:80 my-nginx-app


3. Verify the Deployment
Open your web browser and navigate to:

http://localhost:8080

You should see the custom HTML page rendering successfully.

4. Clean Up (Optional)
To stop the running container, find its ID and issue the stop command:

docker ps
docker stop <CONTAINER_ID>

🌍 Publishing to Docker Hub
To share this image globally so it can be pulled onto any server (like an AWS EC2 instance), it must be pushed to a container registry.

1. Authenticate with Docker Hub

docker login

2. Tag the Image
Docker Hub requires images to be namespaced with your exact username. Replace <your-username> with your actual Docker Hub ID.

docker tag my-nginx-app <your-username>/my-nginx-app:v1

3. Push the Image
Upload the tagged image to the public registry.

docker push <your-username>/my-nginx-app:v1

📥 Pulling on a Remote Server
Once pushed, you can log into any server in the world with Docker installed and run this single command to instantly deploy the application:

docker run -d -p 80:80 <your-username>/my-nginx-app:v1