# VM Setup

This page covers everything from downloading Ubuntu to taking your first snapshot.

---

## Why Ubuntu Server, Not Desktop?

The lab is **100% terminal-based**. Desktop wastes ~1.5 GB of RAM on a GUI you never use.

| | Ubuntu Server 24.04 | Ubuntu Desktop 24.04 |
|--|--|--|
| GUI | None — terminal only | GNOME desktop |
| RAM idle | ~400 MB | ~1.5 GB |
| RAM for K8s | ~11.5 GB of 12 GB | ~10.5 GB of 12 GB |
| ISO size | ~2 GB | ~5 GB |
| Lab tools | ✅ All CLI | ✅ But wasteful |

---

## Host Machine Requirements

| Resource | Minimum | Recommended |
|---|---|---|
| Host RAM | 16 GB | 32 GB |
| Host CPU | Quad-core | 6-core+ |
| Host Disk free | 200 GB | 500 GB |
| Hypervisor | VMware Workstation Pro 25 | VMware Workstation Pro 25 |
| Alternative | VirtualBox 7+ | VirtualBox 7+ |

---

## Step 1 — Download Ubuntu 24.04 LTS Server

```
https://ubuntu.com/download/server
```

File: `ubuntu-24.04.x-live-server-amd64.iso`

---

## Step 2 — Create VM in VMware

1. **File → New Virtual Machine → Custom (Advanced)**
2. Hardware compatibility: **Workstation 17.x**
3. Select the `.iso` file
4. Guest OS: **Linux → Ubuntu 64-bit**
5. VM name: `k8s-security-lab`
6. **Processors:**
   - Processors: `2`, Cores per processor: `2` (= 4 vCPUs)
   - ⚠️ **☑ Virtualize Intel VT-x/EPT or AMD-V/RVI** ← **REQUIRED**
7. **Memory:** `12288 MB`
8. **Network:** NAT
9. **Disk:** 120 GB → Store as single file → Thin Provision
10. Finish

> **VirtualBox alternative:** Settings → System → Processor → ☑ Enable Nested VT-x/AMD-V

---

## Step 3 — Install Ubuntu Server

Boot the VM and follow the installer:

| Screen | Choice |
|---|---|
| Language | English |
| Keyboard | Your layout |
| Type of install | Ubuntu Server (not minimised) |
| Network | DHCP (default) |
| Storage | Use entire disk — **disable LVM** |
| Profile | Username: `labuser`, server: `k8s-lab` |
| **SSH** | **☑ Install OpenSSH server** ← important |
| Snaps | Skip all |

Installation takes ~5–10 minutes. Reboot when prompted.

---

## Step 4 — Run Setup Scripts

SSH into the VM or use the VMware console:

```bash
# Update and install git
sudo apt-get update && sudo apt-get install -y git

# Clone the repo
git clone https://github.com/YOUR_USERNAME/k8s-security-lab.git
cd k8s-security-lab
chmod +x scripts/*.sh

# Run in order
sudo bash scripts/01_base_setup.sh    # ~10 min — containerd, K8s, kind, helm
bash scripts/02_cka_cluster.sh        # ~5 min  — kind cluster + Calico
sudo bash scripts/03_cks_tools.sh     # ~5 min  — Falco, Trivy, kube-bench
sudo bash scripts/04_sec540_tools.sh  # ~10 min — LocalStack, Vault, Terraform
```

---

## Step 5 — Verify Everything Works

```bash
source ~/.bashrc

kubectl get nodes                      # → 3 nodes Ready
falco --version                        # → Falco x.x.x
trivy --version                        # → Trivy x.x.x
vault version                          # → Vault vx.x.x
terraform version                      # → Terraform vx.x.x
localstack-start && sleep 8            # start LocalStack
awslocal s3 ls                         # → no error (empty list)
```

---

## Step 6 — Take the Baseline Snapshot

> **This is the most important step.** Restore this snapshot before every lab session.

1. VMware: **VM → Snapshot → Take Snapshot**
2. Name: `BASELINE-READY`
3. Description: `All scripts run, kind cluster ready, all tools verified`
4. Click **Take Snapshot**

**Restore before each lab:**
VMware → **VM → Snapshot → Snapshot Manager → BASELINE-READY → Go To**

---

## Switching Between Cluster Modes

```bash
cka-mode    # activates kind cluster   (CKA practice)
cks-mode    # activates kubeadm cluster (CKS practice — run script 05 first)
```

To set up the CKS kubeadm cluster:
```bash
sudo bash scripts/05_cks_cluster.sh   # ~5 min
cks-mode
kubectl get nodes
```

---

## Accessing Web UIs from Your Host

All services bind to VM ports. Access them in **your host browser** using the VM's IP:

```bash
# Find VM IP
ip addr show | grep 'inet ' | grep -v 127
```

| Service | URL | Credentials |
|---|---|---|
| Harbor | `http://<VM_IP>:30080` | admin / Harbor12345 |
| DefectDojo | `http://<VM_IP>:8080` | admin / admin123 |
| Grafana | `http://<VM_IP>:3000` | admin / prom-operator |
| Vault | `http://<VM_IP>:8200` | token: root |
| MinIO | `http://<VM_IP>:9001` | minioadmin / minioadmin123 |

---

➡️ Next: [[Architecture]]

