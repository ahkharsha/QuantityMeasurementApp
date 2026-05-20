# Part 2: Jenkins Continuous Integration

## Architecture Specifications
* **Infrastructure**: Added a 3rd EC2 Instance (Jenkins Server Public IP: `16.112.122.225`, Private IP: `172.31.9.229`) to the existing Part 1 architecture.
* **Networking**: Jenkins deployed in the Default AWS VPC (Public Subnet) so it can reach out to GitHub and communicate with the Backend Node.
* **Security Groups**: 
  * Jenkins Node: Inbound TCP 8080 (UI access) & 22 (SSH).
  * Backend Node: Modified to allow Inbound TCP 22 (SSH) strictly from the Jenkins Node IP to securely transfer the `.jar` file.

## Components
1. **Jenkins Server**: 
   * Java 17 and Jenkins installed via `apt-get`.
   * Maven installed to compile Spring Boot code.
   * Configured with a GitHub Webhook to trigger builds on push to the `cloud-deployment` branch.

## Deployment Method
* **Automated (Push-based)**. The `Jenkinsfile` (included in this folder) acts as a pipeline that:
  1. Clones the GitHub repo.
  2. Runs `mvn clean package`.
  3. Uses `scp` to securely copy the generated `.jar` file to the Backend EC2 instance.
  4. Uses `ssh` to restart the `quantity-measurement.service` on the Backend.
