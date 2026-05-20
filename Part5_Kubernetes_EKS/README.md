# Part 5: Enterprise Amazon EKS & GitOps

## Architecture Specifications
* **Infrastructure**: AWS Elastic Kubernetes Service (EKS).
  * Control Plane: Fully managed by AWS.
  * Worker Nodes: 2x `c7i-flex.large` EC2 instances managed by EKS Node Groups.
* **Networking**:
  * EKS created its own VPC spanning 3 Availability Zones (`ap-south-2a`, `ap-south-2b`, `ap-south-2c`) for extreme high availability.
  * AWS Elastic Load Balancer (ELB) automatically provisioned to route public traffic to the React pods.

## Components
1. **Frontend (`frontend-deployment.yaml`)**:
   * Deploys React UI as a highly available ReplicaSet.
   * Exposed via `LoadBalancer` Service.
   * `HorizontalPodAutoscaler` (HPA) configured to scale between 1 and 10 pods when CPU exceeds 50%.
2. **Backend (`backend-deployment.yaml`)**:
   * Deploys Java Spring Boot API.
   * Exposed via `ClusterIP` Service (Strictly internal to the cluster, entirely secure from the public internet).
3. **Database (`mysql-deployment.yaml`)**:
   * Deploys MySQL 8.0.
   * Uses `PersistentVolumeClaim` (PVC) to dynamically provision an AWS EBS Volume. This ensures data survives even if the MySQL pod crashes or moves to a different server!

## Deployment Method: GitOps
* **Automated via Jenkins (Public IP: `18.60.43.231`, Private IP: `10.0.5.53`) & `kubectl`**.
* The `Jenkinsfile` (included here) no longer uses SSH or SCP.
* Instead, Jenkins authenticates directly with the AWS EKS Control Plane (`aws eks update-kubeconfig`) and simply applies the declarative YAML blueprints from this folder (`kubectl apply -f ./k8s/`). 
* Kubernetes handles all the actual complex deployment, orchestration, and healing automatically.
