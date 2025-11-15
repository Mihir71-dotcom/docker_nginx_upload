# NGINX Static App

## How to run locally
docker build -t my-nginx-app .
docker run -p 8080:80 my-nginx-app

Open in browser:
http://localhost:8080

## CI Pipeline
This project uses GitHub Actions CI which triggers on:
- push
- pull_request

CI steps:
1. Build Docker image
2. Run container
3. Curl smoke test
