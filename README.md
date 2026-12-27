### Mooaz Sayyed · Platform / DevSecOps engineer · Abu Dhabi

I run Kubernetes platforms on-prem: GitOps, secrets, CI/CD security and recovery.

**What I've done in production**

- **Moved production and non-production to Argo CD GitOps.** A central Argo CD manages 76 applications across 4 clusters, using app-of-apps with one AppProject per environment. One shared Helm chart serves 57 of them. CI and CD are split: images are pinned by digest and promoted by a Git commit, and pipelines never hold cluster credentials. Rollback is a `git revert`.
- **Secrets:** OpenBao with External Secrets and Reloader, least-privilege policy per app and environment.
- **Pipeline security:** GitLab CI gates with Semgrep, Gitleaks, Trivy and OWASP ZAP, with results in DefectDojo.
- **Data and recovery:** Galera/ProxySQL, point-in-time recovery, restore drills.
- **Python:** most of a FastAPI agent platform for an NGO (volunteer), with an automated test suite, deployed on Cloud Run.

**Now building**

[`mintlayer-node-platform`](https://github.com/mooazsayyed/mintlayer-node-platform): running Mintlayer blockchain nodes on Kubernetes. Early work.

**Stack:** Kubernetes (RKE2) · Argo CD · Helm · GitLab CI / GitHub Actions · OpenBao · Traefik · MetalLB · Prometheus / Grafana / Loki · Terraform · Python

[mooazsayyed.com](https://mooazsayyed.com) · [LinkedIn](https://www.linkedin.com/in/mooazsayyed)
