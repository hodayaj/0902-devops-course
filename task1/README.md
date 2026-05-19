# Flask-helloworld - Docker Setup Guide

## Prerequisites

Make sure the following tools are installed:

* Docker

---

## Build the Docker Image

Run the following command in the project directory:

docker build -t my-app .

This will create a Docker image named `my-app`.

---

## Run the Container

To run the container locally:

docker run -d -p 5000:5000 my-app

* `-d` runs the container in detached mode (in the background)
* `-p 5000:5000` maps port 5000 from the container to your local machine

---

## Access the Application

Open your browser and go to:

http://localhost:5000

You should see:

Hello, World!

---

## Using Docker Compose (Optional)

To build and run using Docker Compose:

docker-compose up --build

---

## Stop the Container

To stop the running container:

docker ps

Copy the container ID and run:

docker stop <container_id>

---

## Notes

This application is a simple Flask-based service and does not require persistent storage, so Docker volumes are not used in this setup.

Done by Hodaya Jacob
hodaya.ja@gmail.com
