# Flask Counter App with Docker & Kubernetes

This repository contains a simple Flask-based web application containerized using Docker and deployed using Kubernetes manifests.

## Project Overview

The application is a basic visitor counter built with Flask.  
Every time the homepage is refreshed, the counter increments and displays the number of visits.

The project demonstrates:

- Flask web application development
- Docker containerization
- Kubernetes deployment
- Kubernetes service configuration

## Tech Stack

- Python
- Flask
- Docker
- Kubernetes

## Project Structure

```bash
.
├── app.py
├── Dockerfile
├── deployment.yaml
├── services.yaml
└── README.md