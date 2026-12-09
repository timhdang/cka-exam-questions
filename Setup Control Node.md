# Ubuntu + containerd + kubeadm + Calico Installation

This guide installs a single-node Kubernetes control plane on Ubuntu
using containerd and Calico.

> **Version note:** This guide uses the Kubernetes `v1.35` APT
> repository. Keep the Kubernetes signing-key URL and repository URL on
> the same minor version. The Calico manifest version below is
> `v3.33.1`; check the Calico compatibility documentation before using a
> different Kubernetes release.

## 1. Disable swap

``` bash
sudo swapoff -a

# Disable swap permanently
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

Verify:

``` bash
swapon --show
```

No output means swap is disabled.

## 2. Load kernel modules

``` bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter
```

## 3. Configure sysctl

``` bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sudo sysctl --system
```

Verify:

``` bash
lsmod | grep -E 'overlay|br_netfilter'
sysctl net.ipv4.ip_forward
```

Expected IPv4 forwarding value:

``` text
net.ipv4.ip_forward = 1
```

## 4. Install and configure containerd

``` bash
sudo apt-get update
sudo apt-get install -y containerd

sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Enable systemd cgroups:

``` bash
sudo sed -i \
  's/SystemdCgroup = false/SystemdCgroup = true/' \
  /etc/containerd/config.toml
```

Restart and enable containerd:

``` bash
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Verify:

``` bash
sudo systemctl is-active containerd
grep -n 'SystemdCgroup' /etc/containerd/config.toml
```

Expected cgroup setting:

``` toml
SystemdCgroup = true
```

## 5. Install Kubernetes prerequisites

``` bash
sudo apt-get update

sudo apt-get install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gpg

sudo mkdir -p /etc/apt/keyrings
```

Download the Kubernetes v1.35 signing key:

``` bash
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.35/deb/Release.key \
  | sudo gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

Add the Kubernetes repository:

``` bash
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.35/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

Install Kubernetes components:

``` bash
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## 6. Initialize the Kubernetes control plane

The pod network CIDR must match the Calico IP pool configured in the
next section.

``` bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

Configure `kubectl` for the current user:

``` bash
mkdir -p "$HOME/.kube"
sudo cp -i /etc/kubernetes/admin.conf "$HOME/.kube/config"
sudo chown "$(id -u):$(id -g)" "$HOME/.kube/config"
```

Check the node and system pods:

``` bash
kubectl get nodes
kubectl get pods -A
```

The node may show `NotReady` until the CNI plugin is installed.

## 7. Install Calico CNI

Install the Tigera operator:

``` bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/tigera-operator.yaml
```

Download the Calico custom resources:

``` bash
curl -LO https://raw.githubusercontent.com/projectcalico/calico/v3.33.1/manifests/custom-resources.yaml
```

Inspect the configured IP pool:

``` bash
grep -A 8 'ipPools:' custom-resources.yaml
```

Ensure the Calico pool CIDR matches the kubeadm pod network CIDR:

``` yaml
cidr: 192.168.0.0/16
```

Apply the custom resources:

``` bash
kubectl create -f custom-resources.yaml
```

Watch Calico pods:

``` bash
kubectl get pods -n calico-system -w
```

Press `Ctrl+C` after the pods become ready.

Verify:

``` bash
kubectl get nodes
kubectl get pods -A
```

## 8. Allow workloads on the control-plane node (single-node lab only)

For a single-node lab, remove the control-plane taint so ordinary
workloads can be scheduled there:

``` bash
kubectl taint nodes --all node-role.kubernetes.io/control-plane-
```

Verify:

``` bash
kubectl describe node | grep -i taint
```

For a production cluster, normally keep the control-plane taint and run
workloads on worker nodes.

## 9. Final verification checklist

``` bash
# Swap should be disabled
swapon --show

# Container runtime should be active
sudo systemctl is-active containerd

# Confirm containerd uses systemd cgroups
grep -n 'SystemdCgroup' /etc/containerd/config.toml

# Kubernetes versions
kubeadm version
kubectl version

# Nodes and system pods
kubectl get nodes -o wide
kubectl get pods -A

# Calico pods
kubectl get pods -n calico-system

# Node taints
kubectl describe node | grep -i taint
```

## 10. Azure networking considerations

If the VM is hosted in Azure, review the Network Security Group (NSG)
and host firewall rules.

Common Kubernetes ports include:

  Port    Protocol   Purpose
  ------- ---------- -----------------------
  6443    TCP        Kubernetes API server
  10250   TCP        Kubelet API

Additional node-to-node ports depend on the CNI configuration. For
Calico, allow the traffic required by the selected networking mode (for
example, BGP or VXLAN) between cluster nodes. Do not expose
cluster-internal ports broadly to the public internet.

For SSH access, allow TCP 22 only from trusted source IP addresses.

## Official documentation

-   Kubernetes kubeadm installation:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
-   Creating a kubeadm cluster:
    https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
-   Calico documentation: https://docs.tigera.io/calico/latest/
-   Azure network security groups:
    https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview
