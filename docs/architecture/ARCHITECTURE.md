# Architecture

This document describes the high-level architecture of CloudAura: how OpenStack provisions infrastructure, where Kubernetes runs, and how monitoring and CI/CD integrate.

```mermaid
graph TB
  subgraph OpenStack
    Heat[Heat]
    Nova[Nova]
    Neutron[Neutron]
    Cinder[Cinder]
  end
  subgraph Kubernetes
    CP[Control Plane]
    Workers[Worker Nodes]
  end
  Heat -->|provisions| Kubernetes
  Kubernetes -->|metrics| Prometheus[Prometheus]
  Prometheus -->|visualize| Grafana[Grafana]
```

Files:
- `physical_architecture.png` — physical deployment diagram
- `logical_architecture.png` — logical component diagram
