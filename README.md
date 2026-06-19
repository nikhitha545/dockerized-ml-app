# Dockerized ML Application

A containerized Flask-based machine learning application, ensuring consistent and portable deployment across different environments.

## Tech Stack
Python, Flask, Docker, Docker Hub

## Features
- Flask-based ML application serving model predictions
- Fully containerized using Docker for environment consistency
- Dockerfile to package application code and dependencies
- Image published to Docker Hub for easy distribution and deployment

## How It Works
1. Flask application serves the ML model via REST API
2. Dockerfile defines the environment and dependencies
3. Docker image is built and tested locally
4. Image is pushed to Docker Hub for portable, production-ready deployment

## Future Improvements
- Add Docker Compose for multi-container setup
- Integrate with Kubernetes for orchestration
