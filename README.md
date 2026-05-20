# Quantity Measurement App - Evolutionary Architecture & Cloud Deployment

This repository documents the complete evolutionary architecture of the Quantity Measurement App, transitioning from a raw manual monolith to a fully orchestrated Kubernetes GitOps deployment on AWS.

It is split into 5 distinct architectural phases. **Please click into each folder below to read a highly detailed architectural breakdown of the VPCs, Subnets, Security Groups, and Deployment Pipelines used for that specific phase.**

## Architecture Evolution Phases

*   **[Part 1: The Raw Monolith](./Part1_Raw_Monolith)**
    *   *Concept:* Manual deployment on bare-metal Ubuntu OS.
*   **[Part 2: Jenkins Automation](./Part2_Jenkins_Automation)**
    *   *Concept:* Introduction of Continuous Integration.
*   **[Part 3: Single-Node Containerization](./Part3_Single_Node_Docker)**
    *   *Concept:* Environment isolation via Docker.
*   **[Part 4: Distributed Docker & VPC Networking](./Part4_Distributed_Docker_VPC)**
    *   *Concept:* High Security via Private/Public Subnets and SSH Agent Forwarding.
*   **[Part 5: Enterprise Orchestration (Amazon EKS & GitOps)](./Part5_Kubernetes_EKS)**
    *   *Concept:* High Availability, Auto-Scaling, Persistent Storage, and Self-Healing via Kubernetes.

## Documentation
The `Week12_Cloud` folder contains the final project documentation guide and a series of 15+ architectural proof screenshots captured throughout the deployment process.
