Docker – Flask & Redis Containerisation

A hands-on Docker project demonstrating containerisation, multi-container networking and persistent storage using Flask, Redis and Docker Compose.

Routes

Route	What it does
/	Welcome page
/count	Increments the visits key in Redis and displays the total

Project Structure

flask-redis-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── redis/
│   └── Dockerfile
├── docker-compose.yml
└── screenshots/

How to Run

Build and start the application:

docker compose up --build

Then open:

* http://localhost:5000/
* http://localhost:5000/count

Stop the containers:

docker compose down

Key Decisions

Decision	Why
Separate Flask and Redis containers	Keeps services isolated
Pinned Redis image version	Ensures reproducible builds
No exposed Redis port	Keeps the database internal
Docker Compose networking	Allows services to communicate
Named volume at /data	Persists Redis data
Flask runs on 0.0.0.0	Allows external connections to the container

Proving Persistence

Test	Result
Restart without named volume	Counter resets
Restart with named volume	Counter continues

This demonstrates how Docker volumes preserve data beyond the container lifecycle.

Challenges & Solutions

1. Flask container stopped running

Used detached mode to keep the container running in the background.

2. Redis connection error

Configured Docker Compose networking so Flask could communicate with Redis using its service name.

3. Empty Compose file error

Saved the YAML configuration before running Docker Compose.

4. Port conflicts

Stopped and removed previous containers before starting the application again.

What I Learned

* Difference between Docker images and containers.
* Container isolation and networking.
* Building images using Dockerfiles.
* Managing multiple services with Docker Compose.
* Using Redis for application data.
* Persistent storage using Docker volumes.
* Troubleshooting container and networking issues.

Next Improvements

* Add Redis health checks.
* Replace Flask development server with Gunicorn.
* Add a .dockerignore file.
* Scale the Flask service.
* Explore Kubernetes deployment.

⸻

Learning Docker one container at a time. 
