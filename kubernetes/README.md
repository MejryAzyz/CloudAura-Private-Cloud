# CloudAura Kubernetes Manifest

This file contains all Kubernetes resources required to deploy the CloudAura platform on a Kubernetes cluster.The main deployment manifest is located at:
kubernetes/manifests/k8s-deployment.yaml

## Included Resources

### 1. Namespace

Creates a dedicated namespace (`cloudaura1`) to isolate all CloudAura resources.

### 2. Secrets

Stores sensitive information such as:

* Database credentials
* JWT secret
* Payment provider keys (Stripe, PayPal)
* AI service API keys (Gemini, Groq, HuggingFace, ElevenLabs)
* OAuth credentials (Google, Facebook, GitHub)
* Email credentials
* External service credentials (Twilio, Stream Chat, SightEngine, etc.)

### 3. ConfigMaps

Provides application configuration including:

* Backend and frontend URLs
* Database connection settings
* CORS configuration
* Upload settings
* Currency settings
* Feature flags

Also contains the NGINX reverse proxy configuration used by the frontend.

### 4. Persistent Volume Claims (PVCs)

Creates persistent storage for:

* MySQL database data
* Uploaded files

### 5. MySQL Database

Deploys a MySQL 8.0 database along with an internal Kubernetes service.

### 6. Backend Application

Deploys the CloudAura Spring Boot backend application, configures environment variables, mounts storage volumes, and exposes the service within the cluster.

### 7. Frontend Application

Deploys the CloudAura frontend (Angular + NGINX), applies custom NGINX configuration, and exposes it through a LoadBalancer service.

### 8. AI Service

Deploys the CloudAura AI service and exposes it through a dedicated LoadBalancer service.

### 9. Services

Creates Kubernetes Services to enable communication between:

* Frontend ↔ Backend
* Backend ↔ Database
* External users ↔ Frontend
* External users ↔ AI Service

### 10. Horizontal Pod Autoscalers (HPA)

Configures automatic scaling for:

* Backend
* Frontend
* AI Service

based on CPU and/or memory utilization.

## Deployment Summary

The manifest deploys a complete CloudAura stack consisting of:

* MySQL Database
* Spring Boot Backend API
* Angular Frontend
* AI Service
* Persistent Storage
* Internal Networking
* Autoscaling Configuration
* Secrets Management

All resources are deployed inside the `cloudaura1` namespace.
