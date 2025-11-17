# Raspberry Pi 5 Kubernetes Homelab Setup Guide

This guide describes how to set up a lightweight Kubernetes (k3s) cluster on four Raspberry Pi 5 boards with NVMe SSDs and integrate TrueNAS for shared storage, using the **official k3s-ansible** playbooks.

---

## 1. Overview

**Cluster goals:**
- Learn and experiment with Kubernetes (k3s).
- Run lightweight self-hosted apps.
- Integrate shared storage via TrueNAS NFS.

**Hardware:**
| Component | Details |
|------------|----------|
| Raspberry Pi 5 | 4 units, 8 GB RAM each |
| Storage | 128 GB NVMe SSD (via HAT) |
| Network | Gigabit Ethernet |
| OS | Raspberry Pi OS Lite (64-bit) |
| External NAS | TrueNAS at `192.168.7.100` |

**Cluster topology:**
| Role | Hostname | IP Address |
|------|-----------|------------|
| Master | `k3s-master` | `192.168.7.201` |
| Worker | `k3s-worker1` | `192.168.7.202` |
| Worker | `k3s-worker2` | `192.168.7.203` |
| Worker | `k3s-worker3` | `192.168.7.204` |

---

## 2. Base OS Setup

1. **Flash Raspberry Pi OS Lite (64-bit)** onto the NVMe SSD using Raspberry Pi Imager.
2. **Enable SSH** by creating an empty file named `ssh` in the boot partition.
3. **Set hostname** for each Pi:
   ```bash
   sudo hostnamectl set-hostname k3s-master   # or k3s-worker1, etc.
   ```
4. **Configure static IP** in `/etc/dhcpcd.conf`:
   ```bash
   interface eth0
   static ip_address=192.168.7.201/24
   static routers=192.168.7.1
   static domain_name_servers=192.168.7.1
   ```
5. **Enable cgroups** for Kubernetes:
   Edit `/boot/firmware/cmdline.txt` and append:
   ```text
   cgroup_enable=cpuset cgroup_enable=memory cgroup_memory=1
   ```
6. **Reboot** the system.

---

## 3. k3s Installation (using Ansible)

This guide uses the official **[k3s-ansible](https://github.com/k3s-io/k3s-ansible)** repository for cluster deployment and management.

### 3.1 Prerequisites
- Control node (your laptop or management VM) with **Ansible** and **Git** installed.
- SSH key-based authentication set up from your control node to all Raspberry Pi nodes.

Install Ansible and clone the repository:
```bash
sudo apt update && sudo apt install -y ansible git

git clone https://github.com/k3s-io/k3s-ansible.git
cd k3s-ansible
```

### 3.2 Inventory configuration
Edit `inventory/my-cluster/hosts.ini`:
```ini
[k3s_cluster:children]
server
agent

[server]
k3s-master ansible_host=192.168.7.201 ansible_user=pi

[agent]
k3s-worker1 ansible_host=192.168.7.202 ansible_user=pi
k3s-worker2 ansible_host=192.168.7.203 ansible_user=pi
k3s-worker3 ansible_host=192.168.7.204 ansible_user=pi
```

### 3.3 Customize variables
Update `inventory/my-cluster/group_vars/all.yml` if needed:
```yaml
k3s_version: v1.31.0+k3s1
ansible_user: pi
device_interface: eth0
```

### 3.4 Deploy the cluster
Run the playbook:
```bash
ansible-playbook site.yml -i inventory/my-cluster/hosts.ini
```

Once finished, retrieve the kubeconfig:
```bash
scp pi@192.168.7.201:/etc/rancher/k3s/k3s.yaml ~/.kube/config
```

Verify access:
```bash
kubectl get nodes -o wide
```

---

## 4. Storage Integration (TrueNAS NFS)

### 4.1 Create NFS Share on TrueNAS
1. On TrueNAS, create a dataset (e.g., `K8sShared`).
2. Enable NFS service.
3. Add an NFS share for the dataset, allowing access from the Pi subnet `192.168.7.0/24`.

### 4.2 Deploy NFS External Provisioner
Apply the YAML manifest provided in [`manifests/nfs-storage.yaml`](./manifests/nfs-storage.yaml):
```bash
kubectl apply -f manifests/nfs-storage.yaml
```

Verify:
```bash
kubectl get storageclass
```
Expected output:
```
nfs-client (default)
```

Now, any PVC created without specifying a `storageClassName` will use this NFS storage by default.

---

## 5. Verification

Create a quick test deployment (optional):
```bash
kubectl run test --image=nginx --port=80
kubectl expose pod test --type=NodePort --port=80
kubectl get svc
```
Then visit the NodePort in your browser.

---

## 6. Maintenance

- **Check cluster health:** `kubectl get nodes -o wide`
- **Upgrade k3s:** rerun the `ansible-playbook` command with updated version in `group_vars`.
- **Backups:**
  - For cluster state: use `k3s etcd-snapshot save`.
  - Store snapshots on TrueNAS.
- **Logs:** `/var/log/syslog` or `journalctl -u k3s`.

---

## 7. Future Expansions
- Add a second master node for HA.
- Install monitoring stack (`Prometheus + Grafana`).
- Deploy GitOps tools (ArgoCD or Flux).
- Integrate Nginx Proxy Manager as ingress controller.

---

**End of Document**

