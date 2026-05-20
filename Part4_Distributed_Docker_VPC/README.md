# Part 4: Distributed Docker & Custom VPC Security

## Architecture Specifications
* **Infrastructure**: 
  * Jenkins CI/CD NAT Gateway (Public IP: `18.60.43.231`, Private IP: `10.0.5.53`)
  * Public Frontend Node (Public IP: `16.112.31.13`, Private IP: `10.0.4.113`)
  * Private Backend Node (Private IP Only: `10.0.128.66`)
  * AWS ECR (Elastic Container Registry) to store built images.
* **Networking (Custom VPC)**: 
  * **VPC**: 10.0.0.0/16
  * **Public Subnet**: 10.0.0.0/17 (Internet Gateway attached). Holds Jenkins and the Frontend.
  * **Private Subnet**: 10.0.128.0/17 (No Internet Gateway). Holds the Backend and Database. Reaches the internet through Jenkins acting as a NAT Gateway.
* **Security Groups**: 
  * **Public SG**: Allows TCP 8080 (Jenkins), TCP 3000 (Frontend), TCP 22 (SSH) from anywhere.
  * **Private SG**: Allows TCP 8080, TCP 3306, TCP 22 **ONLY** from the 10.0.0.0/16 VPC CIDR. Completely blocks public internet access.

## Deployment Method
* **Automated Jenkins Pipeline with SSH Agent Forwarding**.
* The `Jenkinsfile` (included here):
  1. Builds Docker images and dynamically pushes them to AWS ECR.
  2. SSHes into the Public Frontend Node and deploys a `docker-compose.yml` pulling the React image from ECR.
  3. SSHes into the Private Backend Node and deploys a `docker-compose.yml` pulling the Java image from ECR and starting a MySQL container.
* This is a massive security upgrade, entirely protecting the Database and API from direct public access.
