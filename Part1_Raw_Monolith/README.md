# Part 1: The Raw Monolith

## Architecture Specifications
* **Infrastructure**: 2 distinct Amazon EC2 Instances (`t2.micro` or similar).
* **Networking**: Both instances deployed in the Default AWS VPC, residing in Public Subnets with assigned Elastic/Public IPs.
* **Security Groups**: 
  * Backend Node: Inbound TCP 8080 (App) & 22 (SSH).
  * Database Node: Inbound TCP 3306 (MySQL) from Backend IP & 22 (SSH).

## Components
1. **Database Node (Public IP: `16.112.223.183`, Private IP: `172.31.13.156`)**: 
   * Runs `mysql.service` directly on the Ubuntu OS.
   * Root password and `springuser` manually configured via MySQL CLI.
2. **Backend Node (Public IP: `18.60.110.74`, Private IP: `172.31.12.150`)**: 
   * Runs Java 21 Spring Boot app directly on Ubuntu.
   * `quantity-measurement.service` systemd daemon (included in this folder) keeps the `.jar` running continuously.
   * App connects to DB via `application.properties` pointing to the DB Node's IP.

## Deployment Method
* 100% manual. SSH into the Backend Node, run `mvn package`, and execute `java -jar`.
