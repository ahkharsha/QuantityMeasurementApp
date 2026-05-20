# Part 3: Single-Node Containerization

## Architecture Specifications
* **Infrastructure**: Migrated from 3 small EC2 instances to 1 powerful EC2 instance (`t3.medium`, Public IP: `40.192.100.13`, Private IP: `172.31.8.15`).
* **Networking**: Default AWS VPC.
* **Security Groups**: 
  * Inbound TCP 3000 (React Frontend).
  * Inbound TCP 8080 (Java Backend).
  * Inbound TCP 22 (SSH).
  * *MySQL (3306) is intentionally closed to the internet. Containers communicate internally.*

## Components
1. **Docker Engine**: Installed on the EC2 instance to isolate application dependencies from the host OS.
2. **Dockerfile.frontend**: Compiles the React UI using Node, then serves it using a lightweight alpine container.
3. **Dockerfile.backend**: A multi-stage build that compiles the Spring Boot `.jar` using Maven, then packages it into a minimal JRE container.
4. **docker-compose.yml**: Orchestrates all three containers (React, Java, MySQL 8.0) simultaneously on the single host.

## Deployment Method
* Manual Docker Execution.
* Run `docker compose up --build -d`. Docker creates an internal bridge network so `qma-backend` can resolve `mysql-db` by its container name instead of an IP address.
