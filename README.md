# CloudAura — Private Cloud Infrastructure Platform

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

CloudAura is a private cloud infrastructure platform designed and deployed as part of an academic cloud computing project at ESPRIT.

The project demonstrates the design, deployment, automation, monitoring, and management of a production-inspired private cloud environment using OpenStack, Kubernetes, Infrastructure as Code, and modern DevOps practices.

---

## Project Overview

CloudAura provides a complete private cloud environment capable of hosting and managing modern cloud-native applications.

The platform includes:

* OpenStack-based Infrastructure as a Service (IaaS)
* Kubernetes container orchestration
* Infrastructure automation
* Monitoring and observability
* Application deployment and scalability
* Security and network management

One of the applications deployed on CloudAura is **YallaTN**, a smart tourism platform for Tunisia.

---

## Key Highlights

### OpenStack Private Cloud

* 1 Controller Node
* 4 Compute Nodes
* Nova (Compute)
* Neutron (Networking)
* Cinder (Block Storage)
* Swift (Object Storage)
* Glance (Image Management)
* Horizon Dashboard
* Heat (Infrastructure as Code)

### Kubernetes Platform

* 1 Master Node
* 2 Worker Nodes
* Containerized workloads
* Service discovery
* Resource management
* Scalable deployments

### Automation & DevOps

* Ansible automation
* Infrastructure as Code
* Automated provisioning
* CI/CD integration

### Monitoring & Observability

* Prometheus
* Grafana
* Metrics collection
* Infrastructure monitoring
* Application monitoring

---

## Architecture

### Physical Architecture

See:

docs/architecture/physical_architecture.png

### Logical Architecture

See:

docs/architecture/logical_architecture.png

---

## Repository Structure

```text
CloudAura-Private-Cloud
│
├── .github/                     
│   └── workflows/
│       └── deploy.yml
│ 
├── ansible/
│   ├── group_vars/
│   │   ├── all.yml
│   │   └── k8s_masters.yml
│   ├── roles/
│   │   ├── common/
│   │   ├── kubernetes/
│   │   └── monitoring/
│   ├── deploy-test-pod.yml      
│   ├── inventory.ini
│   ├── playbook-reference.yml   
│   └── setup-ssh.yml
│   
│
├── ci-cd/                       
│   ├── diagrams/
│   │   ├── cicd-flow.png
│   │   └── github-actions.png   
│   └── README.md
│
├── docs/
│   ├── architecture/
│   │   ├── physical_architecture.png
│   │   ├── logical_architecture.png
│   │   └── ARCHITECTURE.md
│   │
│   └── deployment-guide.md
│
├── docker/                      
│   ├── docker-compose/
│   │   └── docker-compose.yml
│   └── Dockerfiles/
│       ├── Backend.Dockerfile
│       ├── Frontend.Dockerfile
│       └── ML.Dockerfile
│
├── kubernetes/
│   ├── manifests/
│   ├── helm/
│   └── README.md
│
├── monitoring/
│   ├── grafana.png
│   ├── prometheus.png
│   └── README.md
│
├── openstack/
│   ├── heat-templates/
│   │   └── heat-stack-example.yaml
│   ├── horizon.png
│   └── README.md
│
├── LICENSE
└── README.md
```

---

## Technologies

* OpenStack
* Kubernetes
* Docker
* Ansible
* Prometheus
* Grafana
* Linux
* Bash
* Networking
* Infrastructure as Code

---

## Use Case

CloudAura was used to deploy and host YallaTN, a cloud-native tourism platform developed as part of the same academic initiative.

The application repository can be found here:

[YallaTN Repository](https://github.com/MejryAzyz/YallaTn)

---

## Lessons Learned

Through this project we gained hands-on experience in:

* Private cloud deployment
* Infrastructure automation
* Kubernetes orchestration
* Monitoring and observability
* DevOps practices
* Cloud-native application deployment
* Security and network management

---

## License

Apache License 2.0
