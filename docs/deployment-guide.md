# Deployment Guide

This guide explains step-by-step how to deploy CloudAura / YallaTN in a lab environment using OpenStack Heat templates and Ansible for configuration, then deploy applications to Kubernetes using Helm.

See `docs/architecture/ARCHITECTURE.md` for design details.

Sections:
- Prepare OpenStack credentials
- Provision infrastructure (Heat)
- Configure nodes (Ansible)
- Initialize Kubernetes cluster
- Deploy Helm charts
- Configure Monitoring
