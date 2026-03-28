# Voting Application Deployment Guide

This is a multi-service voting application consisting of:
- **Vote Service**: Python Flask app for voting
- **Result Service**: Node.js app for displaying results
- **Worker Service**: .NET service for processing votes
- **Neon DB**: Serverless PostgreSQL database (cloud-based)
- **Redis**: Message queue for votes
- **Nginx**: Reverse proxy for routing requests

## Database Setup (Neon)

This project uses **Neon DB**, a serverless PostgreSQL platform. Before running the application:

1. Create a free account at https://console.neon.tech/
2. Follow the [Neon Setup Guide](./NEON_SETUP.md) to get your connection string
3. Update the `.env` file with your Neon connection string

## Local Development

1. Ensure Docker and Docker Compose are installed
2. Clone the repository
3. Set up Neon DB and get your connection string (see [Neon Setup Guide](./NEON_SETUP.md))
4. Copy `.env.example` to `.env` and update with your Neon connection string
5. Run `docker-compose up --build`
6. Access:
   - Voting: http://localhost
   - Results: http://localhost/results

## EC2 Deployment

### Prerequisites
- EC2 instance with Ubuntu/Debian
- Docker and Docker Compose installed
- Security group allowing ports 22, 80, 443

### Steps

1. **Launch EC2 Instance**
   ```bash
   # Install Docker
   sudo apt update
   sudo apt install docker.io docker-compose -y
   sudo systemctl start docker
   sudo systemctl enable docker
   sudo usermod -aG docker $USER
   ```

2. **Clone Repository**
   ```bash
   git clone <your-repo-url>
   cd deployment-task
   ```

3. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your Neon connection string (see NEON_SETUP.md)
   nano .env
   ```
   Set the `NEON_DATABASE_URL` with your actual Neon connection string.

4. **Verify Database Connection**
   - Ensure the votes table is created in Neon (see NEON_SETUP.md)
   - Test the connection string before deploying

5. **Run Application**
   ```bash
   docker-compose up -d --build
   ```

6. **Setup Nginx Reverse Proxy (Optional - for external SSL or advanced routing)**
   ```bash
   sudo apt install nginx -y
   sudo nano /etc/nginx/sites-available/voting-app
   ```
   Add configuration:
   ```
   server {
       listen 80;
       server_name your-domain.com;

       location / {
           proxy_pass http://localhost;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }
   }
   ```
   ```bash
   sudo ln -s /etc/nginx/sites-available/voting-app /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl reload nginx
   ```

7. **SSL with Let's Encrypt (Optional)**
   ```bash
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d your-domain.com
   ```

## Environment Variables

- `POSTGRES_USER`: Database username
- `POSTGRES_PASSWORD`: Database password
- `POSTGRES_DB`: Database name
- `REDIS_HOST`: Redis host (service name in Docker)
- `VOTE_PORT`: Port for vote service
- `RESULT_PORT`: Port for result service
- `DATABASE_URL`: Full database connection string
- `REDIS_CONNECTION_STRING`: Redis connection string

## Scaling

- Use Docker Swarm or Kubernetes for production scaling
- Add load balancers for multiple instances
- Configure external databases for persistence

## Jenkins CI/CD

1. **Install Jenkins on EC2**
   ```bash
   sudo apt update
   sudo apt install openjdk-11-jdk -y
   wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
   sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
   sudo apt update
   sudo apt install jenkins -y
   sudo systemctl start jenkins
   sudo systemctl enable jenkins
   ```

2. **Configure Jenkins**
   - Access Jenkins at http://your-ec2-ip:8080
   - Install suggested plugins
   - Create a new pipeline job
   - Copy the Jenkinsfile content
   - Configure Docker credentials in Jenkins
   - Set up webhook for automatic builds

3. **Jenkins Requirements**
   - Docker installed on Jenkins agent
   - Access to Docker registry
   - SSH access to deployment servers