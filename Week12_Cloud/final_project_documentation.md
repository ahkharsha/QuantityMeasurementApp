# The Ultimate Project Documentation Guide (Expanded for Technical Review)

This guide has been significantly expanded to provide **15 high-impact screenshots**. It provides the EXACT terminal commands to copy and paste.

*Note: All directories have been updated to `harsha-kumar` to follow standard Linux/DevOps naming conventions.*

---

## Part 1: The Raw Monolith (No Docker)
**Goal:** Prove that the Spring Boot Java app and MySQL Database were running as raw Linux systemd services on two separate EC2 instances.

### Screenshot 1: MySQL Server (Database Node)
1. **Copy/Paste this to SSH in:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@16.112.223.183`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   sudo systemctl status mysql.service
   ```
3. **Take a screenshot showing the `active (running)` status of the raw MySQL database.**

### Screenshot 2: Backend Server (Application Node)
1. **Copy/Paste this to SSH in:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@18.60.110.74`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   sudo systemctl status quantity-measurement.service
   ```
3. **Take a screenshot showing the Spring Boot service running directly on the Ubuntu OS.**

### Screenshot 3: Backend Application Logs
1. **While still on the Backend Server (18.60.110.74), run:**
   `journalctl -u quantity-measurement.service -n 20 --no-pager`
2. **Take a screenshot showing the raw Java Spring Boot startup logs.**

---

## Part 2: First Automation (Jenkins)
**Goal:** Prove that you stopped manually compiling Java code and introduced a Jenkins Server.

### Screenshot 4: The Jenkins CI Pipeline
*(No SSH needed for this one!)*
1. Open your browser and go to: `http://16.112.122.225:8080`
2. If prompted, log in. (Username: `admin`, Password: `9282921a8fa6437ebdbaf9b64c1941f9` or the custom password you set).
3. Open your first build job.
4. **Take a screenshot of the "Console Output" showing Jenkins successfully running `mvn clean package`.**

### Screenshot 5: GitHub Webhook Integration
1. Open your GitHub Repository in the browser.
2. Go to **Settings -> Webhooks**.
3. **Take a screenshot showing the green checkmark next to your Jenkins Webhook URL. This proves true Continuous Integration.**

---

## Part 3: Containerization (Single-Node Docker)
**Goal:** Prove that you containerized all three components and ran them on a single EC2 instance using Docker Compose.

### Screenshot 6: The Custom Docker Images
1. **Copy/Paste this to SSH in:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@40.192.100.13`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   docker images
   ```
3. **Take a screenshot showing your custom built `qma-frontend` and `qma-backend` Docker images.**

### Screenshot 7: The Docker Containers
1. **While still on the Docker Host (40.192.100.13), Copy/Paste this:**
   ```bash
   clear
   docker ps -a
   ```
2. **Take a screenshot showing the three Docker containers (Frontend, Backend, MySQL) that successfully ran on this single machine.**

---

## Part 4: Network Isolation & Distributed Docker
**Goal:** Prove that you split the architecture across a custom VPC using Private/Public subnets, and used Jenkins as a NAT Gateway.

### Screenshot 8: The Jenkins NAT Gateway Routing
1. **Copy/Paste this to SSH in:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@18.60.43.231`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   sudo iptables -t nat -L -v -n
   ```
3. **Take a screenshot showing the `MASQUERADE` rule. This proves Jenkins was actively routing internet traffic for the private backend!**

### Screenshot 9: The Private Backend Node
1. **While still logged into the Jenkins Gateway (18.60.43.231), jump into the private node:**
   `ssh ubuntu@10.0.128.66`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   docker ps -a
   ```
3. **Take a screenshot. This proves the backend container was running on a fully isolated server with no public IP.**
4. *Type `exit` to go back to Jenkins.*

### Screenshot 10: The Public Frontend Node
1. **Open a brand new terminal on your local Windows PC and Copy/Paste this to SSH in:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@16.112.31.13`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   docker ps -a
   ```
3. **Take a screenshot showing the React container exposed to the public internet.**

---

## Part 5: Enterprise Orchestration (Amazon EKS & GitOps)
**Goal:** Prove that you migrated to automated Kubernetes clustering with live Auto-Scaling and Telemetry monitoring.

### Screenshot 11: The Kubernetes Worker Nodes
1. **Copy/Paste this to SSH into your Kubernetes control center:**
   `ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@18.60.43.231`
2. **Copy/Paste this:**
   ```bash
   mkdir ~/harsha-kumar
   cd ~/harsha-kumar
   clear
   kubectl get nodes -o wide
   ```
3. **Take a screenshot showing your two AWS `c7i-flex.large` servers providing raw compute for your cluster.**

### Screenshot 12: The Kubernetes Pods & Deployments
1. **While still logged into Jenkins (18.60.43.231), copy/paste this to filter out the messy monitoring pods:**
   ```bash
   clear
   kubectl get pods,deployments,svc -l 'app in (qma-frontend, qma-backend, mysql-db)' -o wide
   ```
2. **Take a screenshot showing your React, Java, and MySQL Pods distributed across the worker nodes, along with the `LoadBalancer` service.**

### Screenshot 13: Helm Release Validation
1. **Copy/Paste this:**
   ```bash
   clear
   helm ls -A
   ```
2. **Take a screenshot showing the `kube-prometheus-stack` successfully deployed via Helm.**

### Screenshot 14: The HPA Auto-Scaler Target
1. **Copy/Paste this:**
   ```bash
   clear
   kubectl get hpa
   ```
2. **Take a screenshot showing the Auto-Scaler targets (e.g. `1%/50%`). This proves you implemented Resource Requests & Limits.**

### Screenshot 15: Grafana Telemetry Dashboard
*(No SSH needed for this one!)*
1. Open your browser and go to the Grafana Load Balancer IP: `http://18.60.88.195`
2. Log in with Username: `admin`, Password: `pq2EvayIB7PMzEhDTHF4LDGgent6q0hlWY0MtYbJ`
3. Navigate to **Dashboards -> General -> Kubernetes / Compute Resources / Namespace (Workloads)**
4. Change the Namespace dropdown at the top to `default`.
5. **Take a screenshot of the massive CPU and Memory graphs for `qma-frontend` and `qma-backend`.**

### Screenshot 16: Simulating the DDoS Attack (Live Auto-Scaling)
1. **While still logged into Jenkins (18.60.43.231), copy/paste this command to launch the hacker pod:**
   ```bash
   kubectl run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://qma-frontend:3000; done"
   ```
2. **Open a second terminal window (or duplicate your session), SSH back into Jenkins (`ssh -i C:\Users\ha3001\Downloads\aws-key.pem ubuntu@18.60.43.231`), and run this to watch the CPU spike in real-time:**
   ```bash
   kubectl get hpa -w
   ```
3. **Take a screenshot showing the terminal on the left running the infinite `wget` loop, and the terminal on the right showing the HPA CPU usage crossing 50% and spinning up new clones!**

### Screenshot 17: The GitOps CI/CD Pipeline (Jenkins -> EKS)
*(No SSH needed for this one!)*
1. Open your browser and go to your Jenkins UI: `http://18.60.43.231:8080` (This is the NAT Gateway Jenkins instance used for Part 4/5).
2. Open your latest `QMA-GitOps-Pipeline` build job.
3. Click on **Console Output**.
4. **Take a screenshot showing Jenkins successfully running `aws eks update-kubeconfig` and `kubectl apply -f ./infrastructure/k8s/`. This is the ultimate proof that your entire deployment is 100% automated via GitOps!**

### Screenshot 18: The Live Frontend Application
*(No SSH needed for this one!)*
1. While logged into Jenkins (`18.60.43.231`), run `kubectl get svc qma-frontend` to get your custom AWS Load Balancer URL.
2. Open your browser and paste the massive `http://...elb.amazonaws.com:3000` URL into the address bar.
3. **Take a screenshot of your beautiful, working React UI. Make sure the AWS ELB address is clearly visible in the browser's search bar so your mentor knows it is running live in the cloud!**

### Screenshot 19: The Secure Backend & Database Connection
*(Since our Backend is a `ClusterIP`, it is safely hidden from the internet. The best way to prove it is working is by checking its internal logs!)*
1. While logged into Jenkins (`18.60.43.231`), copy/paste this command:
   ```bash
   kubectl logs deployment/qma-backend --tail=20
   ```
2. **Take a screenshot showing the Java Spring Boot logs. You should clearly see `Started QuantityMeasurementApplication` and `HikariPool-1 - Added connection` (which proves your Java backend successfully connected to your MySQL Persistent Volume Claim!)**
