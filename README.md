# Quantity Measurement App - Cloud & GitOps Hub (`QuantityMeasurementApp`)

Flagship architecture, CI/CD, containerization, and Amazon EKS GitOps hub for the **Quantity Measurement App** ecosystem, documenting the 5-phase cloud evolution from bare-metal EC2 monolith to Kubernetes orchestration on AWS.

---

## Ecosystem Repositories

| Repository | Role | Verified Details |
| :--- | :--- | :--- |
| **[QuantityMeasurementApp](https://github.com/ahkharsha/QuantityMeasurementApp)** *(this repo)* | Cloud & GitOps Hub | 5-phase AWS deployment blueprints, Dockerfiles, Jenkinsfiles, Kubernetes manifests (`Part1`-`Part5`), and deployment proof (`Week12_Cloud`) |
| **[QuantityMeasurementApp-Springboot](https://github.com/ahkharsha/QuantityMeasurementApp-Springboot)** | Core REST API (Java / Spring Boot 3.4.0) | 11 `/api/v1/quantities/*` endpoints, Spring Data JPA, OpenAPI/Swagger; **17/17 JUnit 5 & Mockito tests passing** (`12` `@SpringBootTest` + `5` `@WebMvcTest` MockMvc) |
| **[QuantityMeasurementApp-React](https://github.com/ahkharsha/QuantityMeasurementApp-React)** | Frontend UI (React) | Client application containerized in `Part3`-`Part5` |
| **[QuantityMeasurementApp-Node](https://github.com/ahkharsha/QuantityMeasurementApp-Node)** | Node.js Service | Node.js backend service companion repository |
| **[QuantityMeasurementApp-Infrastructure](https://github.com/ahkharsha/QuantityMeasurementApp-Infrastructure)** | Infrastructure | Infrastructure-as-Code / environment configurations |

---

## Architecture Evolution Phases

1. **[Part 1: The Raw Monolith](./Part1_Raw_Monolith)**
   - Manual deployment on two Amazon EC2 instances in the default VPC running `mysql.service` and `quantity-measurement.service` via Linux `systemd`.
2. **[Part 2: Jenkins Continuous Integration](./Part2_Jenkins_Automation)**
   - Dedicated Jenkins EC2 build node triggered by GitHub webhooks (`cloud-deployment` branch) running `mvn clean package`, `scp` artifact transfer, and service restarts.
3. **[Part 3: Single-Node Containerization](./Part3_Single_Node_Docker)**
   - Multi-stage `Dockerfile.backend`, `Dockerfile.frontend`, and `docker-compose.yml` isolating the React UI, Spring Boot API, and MySQL 8.0 on a single `t3.medium` Docker host.
4. **[Part 4: Distributed Docker & Custom VPC Networking](./Part4_Distributed_Docker_VPC)**
   - Custom VPC (`10.0.0.0/16`) separating a Public Subnet (`10.0.0.0/17`: Jenkins NAT gateway + React frontend) from a Private Subnet (`10.0.128.0/17`: isolated Spring Boot API + MySQL), with images pushed to AWS ECR via automated Jenkins SSH-agent pipelines.
5. **[Part 5: Enterprise Orchestration (Amazon EKS & GitOps)](./Part5_Kubernetes_EKS)**
   - Managed AWS EKS cluster across 3 Availability Zones (`ap-south-2a`, `ap-south-2b`, `ap-south-2c`) with `2x c7i-flex.large` worker nodes, Kubernetes `LoadBalancer` + `HorizontalPodAutoscaler` (`1`-`10` pods at 50% CPU) for React, internal `ClusterIP` service for Spring Boot, AWS EBS `PersistentVolumeClaim` for MySQL 8.0, and Jenkins `kubectl apply -f ./k8s/` GitOps deployments.

---

## Deployment Verification & Proof Artifacts

- See [`Week12_Cloud/final_project_documentation.md`](./Week12_Cloud/final_project_documentation.md) and the [`Week12_Cloud`](./Week12_Cloud) directory for the 15+ captured EC2, Jenkins, Docker, VPC NAT, and EKS `kubectl` verification screenshots.
