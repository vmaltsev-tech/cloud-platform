# 🚀 Enterprise Cloud-Native Platform

Production-ready cloud platform built on Google Kubernetes Engine with GitOps, MLOps, FinOps, and complete observability.

## 📋 Project Overview

This is a comprehensive cloud-native platform demonstrating modern DevOps and Platform Engineering practices for 2025:

### Key Features:
- **Infrastructure**: GKE Autopilot cluster with high availability
- **GitOps**: ArgoCD for declarative deployments
- **Observability**: Prometheus, Grafana, Loki for full stack visibility
- **Security**: HashiCorp Vault, Kyverno policies, Falco runtime security
- **MLOps**: Complete ML lifecycle (MLflow, Kubeflow, KServe)
- **FinOps**: Real-time cost tracking and optimization
- **Frontend**: Modern Next.js 15 + React 19 web interface
- **Service Mesh**: Linkerd for mTLS and traffic management
- **CI/CD**: GitHub Actions with security scanning

## 🎯 Technology Stack

**Infrastructure:**
- Google Kubernetes Engine (GKE Autopilot)
- Terraform for Infrastructure as Code
- Helm for package management
- ArgoCD for GitOps

**Platform Services:**
- Linkerd (Service Mesh)
- Grafana + Loki + Prometheus (Observability)
- Vault (Secrets Management)
- Velero (Backup & Disaster Recovery)
- Cert-Manager (SSL/TLS automation)

**Development:**
- Next.js 15 (Frontend framework)
- React 19 (UI components)
- TypeScript (Type safety)
- TailwindCSS 4 (Styling)

**MLOps:**
- MLflow (Experiment tracking)
- Kubeflow (ML pipelines)
- KServe (Model serving)
- Feast (Feature store)

**Security:**
- Kyverno (Policy engine)
- Falco (Runtime security)
- Trivy + Snyk (Security scanning)

## 📁 Project Structure

cloud-platform/
├── terraform/ # Infrastructure as Code
│ ├── modules/ # Reusable Terraform modules
│ └── environments/ # Environment-specific configs
├── kubernetes/ # Kubernetes manifests
│ ├── base/ # Base configurations
│ └── overlays/ # Environment overlays
├── applications/ # Application code
│ ├── demo-app/ # Demo application
│ ├── platform-api/ # Platform API
│ └── monitoring/ # Monitoring configs
├── infrastructure/ # Platform components
│ ├── argocd/ # ArgoCD configuration
│ ├── monitoring/ # Grafana, Loki, Prometheus
│ ├── security/ # Vault, policies
│ ├── networking/ # Ingress, certificates
│ └── database/ # Database configurations
├── frontend/ # Next.js web UI
│ ├── src/ # Source code
│ ├── public/ # Static files
│ └── components/ # React components
├── docs/ # Documentation
│ ├── architecture/ # Architecture diagrams
│ ├── runbooks/ # Operational runbooks
│ └── api/ # API documentation
└── scripts/ # Automation scripts
├── setup/ # Setup scripts
├── maintenance/ # Maintenance scripts
└── backup/ # Backup/restore scripts

text

See [STRUCTURE.md](STRUCTURE.md) for detailed documentation.

## 🚀 Getting Started

### Prerequisites

- Ubuntu 20.04+ (or similar Linux distribution)
- Google Cloud account with $300+ credits
- 70-80 hours over 7 days for complete setup
- Basic knowledge of Kubernetes and cloud platforms

### Installation

Clone this repository
git clone <your-repo-url>
cd cloud-platform

Follow setup guides in documentation
Start with Day 0: Environment Setup
text

### Quick Commands

Check installation
./scripts/setup/check-installation.sh

Scale cluster to work mode
work-mode

Scale cluster to sleep mode (save costs)
sleep-mode

View all pods
k get pods -A

Access Grafana
kubectl port-forward -n monitoring svc/grafana 3000:80

text

## 📚 Documentation

Complete documentation available in `/docs/`:

- [Day 0: Environment Setup](docs/day0-setup.md)
- [Day 1: Infrastructure & Observability](docs/day1-infrastructure.md)
- [Day 2: Security & CI/CD](docs/day2-security-cicd.md)
- [Day 3: Service Mesh & Deployments](docs/day3-service-mesh.md)
- [Day 4: Database & Backup](docs/day4-database-backup.md)
- [Day 5: MLOps Platform](docs/day5-mlops.md)
- [Day 6: AI Ops & FinOps](docs/day6-ai-finops.md)
- [Day 7: SRE & Polish](docs/day7-sre-polish.md)

## 💰 Cost Optimization

Platform includes aggressive cost optimization:

- **Auto-scaling**: Nightly scale-down (23:00-09:00 MSK)
- **Spot Instances**: For dev/staging/ML workloads (60-70% savings)
- **Rightsizing**: Automatic resource optimization
- **Budget**: Real-time tracking with alerts

**Expected costs**: ~$194 for 7 days (with $314 budget)

## 🔒 Security

- ✅ No secrets in Git (enforced by .gitignore)
- ✅ All credentials in HashiCorp Vault
- ✅ Runtime security with Falco
- ✅ Network policies for isolation
- ✅ Regular security scanning (Trivy, Snyk)
- ✅ Pod Security Standards enforced
- ✅ Image signing with Cosign

## 📊 Project Status

- [ ] Day 0: Environment Setup (1 hour)
- [ ] Day 1: Infrastructure & Observability (10 hours)
- [ ] Day 2: Security & CI/CD (10 hours)
- [ ] Day 3: Service Mesh & Deployments (10 hours)
- [ ] Day 4: Database & Backup (8 hours)
- [ ] Day 5: MLOps Platform (9 hours)
- [ ] Day 6: AI Ops & FinOps (8 hours)
- [ ] Day 7: SRE & Final Polish (12 hours)

## 🎓 Learning Outcomes

By completing this project, you'll gain hands-on experience with:

- ✅ Production-grade Kubernetes platform
- ✅ GitOps workflows at scale
- ✅ Service mesh implementation
- ✅ Complete observability stack
- ✅ Enterprise security practices
- ✅ MLOps end-to-end
- ✅ FinOps and cost optimization
- ✅ SRE principles and chaos engineering
- ✅ Modern frontend development

## 🤝 Contributing

This is a learning and portfolio project. Feel free to:
- Fork and adapt for your needs
- Submit issues for questions
- Share improvements via pull requests

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

## 🙏 Acknowledgments

Built following industry best practices and inspired by:
- Google SRE Book
- Kubernetes Best Practices
- CNCF Cloud Native Landscape
- Platform Engineering principles
- The DevOps Handbook

---

**Budget**: $314 | **Duration**: 7 days | **Level**: Staff/Principal DevOps Engineer

**Status**: 🚧 In Progress | **Last Updated**: 2025-10-15