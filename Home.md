# Diverx — Kubernetes Security Lab (KSL)

<div align="center">
<img src="https://github.com/amgadmag/k8s-security-lab/blob/main/logo.png" width="160" alt="Diverx KSL Logo"/>

**Full exam lab for CKA · CKS · SANS SEC540 — one VM, zero cloud spend.**

</div>

---

## Welcome

This wiki is the complete reference for the **Diverx Kubernetes Security Lab (KSL)** — a self-contained, offline-capable environment that prepares you for three certifications on a single **Ubuntu 24.04 LTS Server** VM.

| Certification | Issuer | Pass | Time |
|---|---|---|---|
| **CKA** Certified Kubernetes Administrator | CNCF | 66% | 2 hrs |
| **CKS** Certified Kubernetes Security Specialist | CNCF | 67% | 2 hrs |
| **GCSA** GIAC Cloud Security Automation (SEC540) | SANS | 71% | 3 hrs open-book |

---

## Quick Navigation

| Section | Description |
|---|---|
| [[VM Setup]] | Download Ubuntu Server, create VM, run scripts |
| [[Architecture]] | How the lab is designed; cluster modes explained |
| [[CKA Labs]] | All 6 CKA lab exercises with commands |
| [[CKS Labs]] | All 6 CKS lab exercises with commands |
| [[SEC540 Labs]] | All 20 SEC540 labs (Day 1–5) |
| [[Tools Reference]] | Every tool, its purpose, port, and usage |
| [[Study Path]] | 20-week structured plan to all 3 certs |
| [[Cheatsheet]] | Exam-day command reference |
| [[Troubleshooting]] | Common issues and fixes |
| [[AIS Labs]] | AI Infrastructure Security — LLM, MLOps, K8s AI workloads |
| [[Contributing]] | How to add labs and submit PRs |

---

## What's Inside the Lab

```
k8s-security-lab/
├── scripts/          # 5 Ubuntu 24.04 setup scripts
├── labs/cka/         # 6 CKA exercise guides
├── labs/cks/         # 6 CKS exercise guides
├── labs/sec540/      # 20 SEC540 labs (Day 1–5)
├── manifests/        # K8s YAMLs + Terraform
├── policies/         # OPA Gatekeeper + Kyverno
├── configs/          # Falco rules, AppArmor, seccomp, Vault
└── docs/             # Cheatsheet, study path, diagrams
```

---

## 60-Second Quick Start

```bash
# 1. On Ubuntu 24.04 LTS Server VM
sudo apt-get update && sudo apt-get install -y git
git clone https://github.com/YOUR_USERNAME/k8s-security-lab.git
cd k8s-security-lab && chmod +x scripts/*.sh

# 2. Run setup scripts
sudo bash scripts/01_base_setup.sh    # containerd, K8s tools
bash scripts/02_cka_cluster.sh        # kind 3-node + Calico
sudo bash scripts/03_cks_tools.sh     # Falco, Trivy, kube-bench
sudo bash scripts/04_sec540_tools.sh  # LocalStack, Vault, Terraform

# 3. Verify
source ~/.bashrc && kubectl get nodes  # 3 nodes Ready

# 4. Snapshot: VMware → VM → Snapshot → "BASELINE-READY"
```

---

## License & Disclaimer

MIT License — free for personal exam preparation.

> Not affiliated with CNCF, Linux Foundation, or SANS Institute.

