# Django Blog Project - Sprint 3

## Overview

This project is a containerized Django Blog application deployed on an AWS EC2 instance using Docker and GitHub Actions CI/CD.

Sprint 3 focuses on deploying the Django blog application to EC2, connecting it with the AWS RDS MySQL database, building Docker images, pushing them to AWS ECR, and automatically deploying the latest version through GitHub Actions.

## Objective

Deploy the containerized Django blog application to an EC2 instance using a CI/CD pipeline, configure it to use the RDS database, and make it publicly accessible.

## Technologies Used

- Python 3.10
- Django
- MySQL
- AWS RDS
- AWS EC2
- AWS ECR
- Docker
- Docker Compose
- GitHub Actions
- Nginx
- Ubuntu Server

## Features Implemented

- Django blog application containerized using Docker
- MySQL/RDS database configuration
- EC2 instance setup for hosting the application
- Docker installed and enabled on EC2
- Application deployed publicly on EC2 using port 8000
- GitHub Actions CI/CD workflow configured
- Docker image built and pushed to AWS ECR
- EC2 pulls the latest image from ECR during deployment
- Database migrations executed inside the running container
- Screenshots added for Docker container status and application access

## EC2 Setup

An EC2 instance was created with the following configuration:

- Name: django-blog-server
- AMI: Ubuntu Server 24.04 LTS
- Instance type: t2.micro
- Public IP enabled
- Security group rules:
  - SSH port 22
  - HTTP port 80
  - HTTPS port 443
  - Django application port 8000

## SSH Access

To connect to the EC2 instance:

    chmod 400 your-key.pem
    ssh -i your-key.pem ubuntu@your-ec2-public-ip

Example:

    ssh -i blog_project.pem ubuntu@3.84.148.60

## Software Installed on EC2

System packages were updated:

    sudo apt update && sudo apt upgrade -y

Required packages were installed:

    sudo apt install -y python3 python3-pip nginx

Docker was installed:

    sudo apt install -y apt-transport-https ca-certificates curl software-properties-common
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
    sudo apt update
    sudo apt install -y docker-ce

Docker was started and enabled on startup:

    sudo systemctl start docker
    sudo systemctl enable docker

Docker Compose was installed:

    sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose

## Docker Deployment

The Django application was packaged into a Docker image.

Common Docker commands used:

    sudo docker ps
    sudo docker images
    sudo docker logs blog_web

To stop and remove an old container:

    sudo docker stop blog_web
    sudo docker rm blog_web

To run the Django container:

    sudo docker run -d --name blog_web -p 8000:8000 blog_project-web

## AWS RDS Configuration

The Django application was configured to use an AWS RDS MySQL database.

Database configuration used by the application:

    DB_NAME=blog_db
    DB_USER=coursera
    DB_PASSWORD=coursera
    DB_HOST=<rds-endpoint>
    DB_PORT=3306

Database migrations were applied inside the Docker container:

    sudo docker exec blog_web python manage.py migrate

## AWS ECR Setup

An AWS ECR repository was used to store the Docker image.

Repository name:

    blog_project-web

The GitHub Actions workflow builds the Docker image, tags it with the commit SHA, and pushes it to ECR.

## GitHub Actions CI/CD

A GitHub Actions workflow was configured in:

    .github/workflows/deploy.yml

The deployment workflow performs the following steps:

1. Checkout source code
2. Configure AWS credentials
3. Login to Amazon ECR
4. Build Docker image
5. Push Docker image to ECR
6. Find the running EC2 instance public IP
7. SSH into EC2
8. Stop and remove old container
9. Pull latest Docker image from ECR
10. Run updated container
11. Run Django migrations

## GitHub Secrets Required

The following GitHub repository secrets are required:

    AWS_ACCESS_KEY_ID
    AWS_SECRET_ACCESS_KEY
    EC2_SSH_PRIVATE_KEY

These secrets are configured in:

    GitHub Repository → Settings → Secrets and variables → Actions

## Nginx Configuration

Nginx was installed for reverse proxy setup.

Example Nginx configuration:

    server {
        listen 80;
        server_name your_domain.com;

        location / {
            proxy_pass http://localhost:8000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }

Enable the site:

    sudo ln -s /etc/nginx/sites-available/blog_project /etc/nginx/sites-enabled
    sudo nginx -t
    sudo systemctl restart nginx

For Sprint 3 testing, the Django application was also verified directly through:

    http://<EC2_PUBLIC_IP>:8000/

## Application URLs

Localhost test on EC2:

    http://127.0.0.1:8000/

Public endpoint test:

    http://<EC2_PUBLIC_IP>:8000/

## Useful Commands

Check Docker containers:

    sudo docker ps

Check Docker images:

    sudo docker images

Check application logs:

    sudo docker logs blog_web

Check EC2 disk space:

    df -kh

Check running ports:

    sudo ss -tulnp

Check Nginx status:

    sudo systemctl status nginx

Restart Nginx:

    sudo systemctl restart nginx

Run migrations inside container:

    sudo docker exec blog_web python manage.py migrate

## Issues Encountered and Fixes

### Docker permission issue

Issue:

    permission denied while trying to connect to the docker API at unix:///var/run/docker.sock

Fix:

    sudo usermod -aG docker ubuntu
    newgrp docker

### EC2 public endpoint not loading

Issue:

Application worked on localhost but not from browser.

Fix:

- Verified Django was running on 0.0.0.0:8000
- Verified EC2 security group allowed port 8000
- Verified Docker container port mapping 8000:8000

### Nginx upstream connection refused

Issue:

    connect() failed (111: Connection refused) while connecting to upstream

Fix:

- Checked if backend application was running
- Verified port 8000 was listening
- Restarted Docker container and Nginx

### Docker image cleanup

Issue:

EC2 disk usage became high due to multiple old Docker images.

Fix:

    sudo docker system prune -a -f
    sudo docker volume prune -f

## Security Notes

- PEM private key is not committed to GitHub
- AWS credentials are stored in GitHub Actions secrets
- EC2 SSH key is stored as a GitHub secret
- Database credentials are passed as environment variables
- Docker images are stored securely in AWS ECR

## Screenshots

1. Docker containers running:
![Docker](images/docker-containers-running.png)

2. Django app homepage (localhost):
![Local](images/django-homepage-local.png)

3. Django app homepage (endpoint):
![Endpoint](images/django-homepage-endpoint.png)

## Final Checklist

- EC2 instance created
- Docker installed on EC2
- Django app containerized
- RDS database connected
- ECR repository configured
- GitHub Actions workflow configured
- Docker image pushed to ECR
- EC2 deployment completed
- Application accessible on public endpoint
- Required screenshots added
