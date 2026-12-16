# CKA Practice Lab: kubeadm Setup & Cluster Troubleshooting

Hands-on Kubernetes administration exercises covering cluster initialization, node management, runtime failures, networking, certificates, etcd recovery, and upgrades.

## Table of Contents

- [Practice Overview](#practice-overview)
- [Exercise 1: Bootstrap a Kubernetes Control Plane](#exercise-1--bootstrap-a-kubernetes-control-plane)
- [Exercise 2: Kubelet Service Failure](#exercise-2--kubelet-service-failure)
- [Exercise 3: Worker Node Cannot Join](#exercise-3--worker-node-cannot-join-the-cluster)
- [Exercise 4: Broken CNI](#exercise-4--troubleshoot-a-broken-cni)
- [Exercise 5: etcd Snapshot and Restore](#exercise-5--etcd-snapshot-and-restore)
- [Exercise 6: Certificate Expiration](#exercise-6--certificate-expiration)
- [Exercise 7: Control Plane Component Recovery](#exercise-7--control-plane-component-not-running)
- [Exercise 8: kubeadm Cluster Upgrade](#exercise-8--kubeadm-cluster-upgrade)
- [Troubleshooting Command Reference](#troubleshooting-command-reference)
- [Recommended Practice Order](#recommended-practice-order)
- [Practice Method](#practice-method)

---

## Practice Overview

| # | Exercise | Difficulty | Time |
|---|---|---|---|
| 1 | Bootstrap Control Plane | Medium | 15 min |
| 2 | Kubelet Service Failure | Hard | 10 min |
| 3 | Worker Node Join Failure | Medium–Hard | 12 min |
| 4 | CNI Troubleshooting | Hard | 12 min |
| 5 | etcd Snapshot and Restore | Hard | 15 min |
| 6 | Certificate Expiration | Medium–Hard | 10 min |
| 7 | Control Plane Recovery | Hard | 12 min |
| 8 | Cluster Upgrade | Hard | 15 min |

**Lab environment:** Ubuntu 24.04, containerd, kubeadm, kubelet, kubectl.

**Practice rules:**
- Use a real kubeadm cluster or disposable VMs.
- Diagnose before making changes.
- Prefer imperative commands and shell heredocs.
- Validate every fix.
- Avoid relying on prewritten solutions.

---

## Exercise 1 — Bootstrap a Kubernetes Control Plane

**Difficulty:** Medium | **Time:** 15 minutes

### Scenario

You have a fresh Ubuntu 24.04 server named `master01`.

Initialize a Kubernetes cluster using kubeadm.

### Requirements

1. Configure required kernel modules.
2. Configure sysctl parameters.
3. Install and configure containerd.
4. Ensure containerd uses `SystemdCgroup = true`.
5. Install kubelet, kubeadm, and kubectl.
6. Initialize the control plane:
   - Pod CIDR: `10.244.0.0/16`
   - Kubernetes version: Installed version.
7. Configure kubectl for the current user.
8. Install Flannel CNI.
9. Make the control-plane node schedulable.

### Validation

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl describe node master01
```

**Expected result:**
- Node becomes `Ready`.
- CoreDNS becomes `Running`.
- Flannel becomes `Running`.
- Application pods can schedule on `master01`.

---

## Exercise 2: Kubelet Service Failure
1. Identify the problem

The unit file has two problems:

Two ExecStart= lines in the main unit. For a Type=simple service, systemd allows only one ExecStart=. With two, it refuses to load the unit, so the scenario's 203/EXEC output doesn't quite match the file shown.
The path /usr/bin/kubelet is probably wrong. 203/EXEC means systemd tried to run the path and failed, usually because the file is missing or not executable.
2. Find the actual binary
bash
command -v kubelet
ls -l /usr/bin/kubelet /usr/local/bin/kubelet
file "$(command -v kubelet)"

Use whichever path exists and is executable. Suppose /usr/local/bin/kubelet is the real one.

3. Correct the service configuration

Use a drop-in so the original unit stays untouched. The empty ExecStart= clears the inherited command before the new one is set:

bash
sudo systemctl edit kubelet
ini
[Service]
ExecStart=
ExecStart=/usr/local/bin/kubelet

If the base unit is the file with two ExecStart= lines, edit it directly instead, keeping only one line, and back it up first.

4 to 6. Reload, restart, verify
bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
systemctl status kubelet
journalctl -u kubelet -n 50 --no-pager
kubectl get nodes

The node should move from NotReady to Ready once kubelet starts and the control plane is healthy.

Bonus

How systemd handles multiple ExecStart= directives: For Type=oneshot, multiple ExecStart= lines run one after another. For Type=simple, forking, or notify, systemd allows only one, and it rejects the unit if there are more. Its error is: "Service has more than one ExecStart= setting, which is only allowed for Type=oneshot services."

How a drop-in override resets an inherited command: A drop-in's list of ExecStart= values is appended to the base unit's list, and a bare ExecStart= clears the list. So the sequence ExecStart= then ExecStart=/new/path replaces the original command instead of adding a second one. Without the empty line, you'd get two commands and the unit would fail to load.

Error scenarios

Each scenario gives the setup, the expected error, and the cleanup. Run them one at a time on a test node, and undo each before starting the next. Use sudo systemctl revert kubelet, daemon-reload, and restart kubelet between them.

a) 203/EXEC

Setup: Point the service at a path that doesn't exist.

ini
[Service]
ExecStart=
ExecStart=/opt/nowhere/kubelet

Expected: Active: failed (Result: exit-code) with status=203/EXEC.

Fix: Point ExecStart at the real binary, or run chmod +x on it.

b) unknown flag

Setup: Add a flag kubelet doesn't have.

ini
[Service]
ExecStart=
ExecStart=/usr/bin/kubelet --bogus-flag

Expected: Error: unknown flag: --bogus-flag, with status=1/FAILURE.

Fix: Remove the flag.

c) failed to load kubelet config file

Setup: Set a config path that doesn't exist, through the variable in your unit.

ini
[Service]
Environment="KUBELET_CONFIG_ARGS=--config=/nonexistent/kubelet-config.yaml"

Expected: failed to load kubelet config file, path: /nonexistent/kubelet-config.yaml, error: open ...: no such file or directory

Fix: Remove the drop-in.

d) dial unix ...containerd.sock: no such file or directory

Setup: Point the runtime endpoint at a missing socket.

ini
[Service]
Environment="KUBELET_EXTRA_ARGS=--container-runtime-endpoint=unix:///run/non-existent/containerd.sock"

Expected: Log lines showing dial unix /run/non-existent/containerd.sock: connect: no such file or directory. The service may stay active while retrying.

Fix: Remove the drop-in, then restart kubelet.

e) connection refused on port 6443

Setup: Point kubelet's kubeconfig at a closed port. Back up the file first.

bash
sudo cp /etc/kubernetes/kubelet.conf /root/kubelet.conf.bak
sudo sed -i 's/:6443/:6444/' /etc/kubernetes/kubelet.conf
sudo systemctl restart kubelet

Expected: dial tcp <ip>:6444: connect: connection refused in the journal.

Fix: sudo cp /root/kubelet.conf.bak /etc/kubernetes/kubelet.conf, then restart kubelet.

f) x509: certificate has expired or is not yet valid

Setup: Make a test certificate that has already expired, and use it as a CA for curl.

bash
openssl req -x509 -newkey rsa:2048 -nodes -keyout /tmp/expired.key -out /tmp/expired.crt \
  -days 1 -subj "/CN=test" -not_before 20200101000000Z -not_after 20200102000000Z 2>/dev/null
openssl s_server -accept 8443 -cert /tmp/expired.crt -key /tmp/expired.key -www &
curl --cacert /tmp/expired.crt https://127.0.0.1:8443/

If your openssl doesn't support -not_before, skip this scenario or use faketime.

Expected: curl: (60) SSL certificate problem: certificate has expired

Fix: kill %1 and delete /tmp/expired.*.

g) network plugin is not ready: cni config uninitialized

Setup: Move the CNI config out of the way on a test worker node, after draining it.

bash
sudo mkdir -p /root/cni-backup
sudo mv /etc/cni/net.d/* /root/cni-backup/
sudo systemctl restart containerd kubelet

Expected: Logs contain cni config uninitialized, and the node shows Ready=False.

Fix: sudo mv /root/cni-backup/* /etc/cni/net.d/, restart containerd and kubelet, then uncordon the node.

h) status=1/FAILURE

Setup: Start kubelet with swap enabled. Kubelet refuses to run with swap on by default, and exits with code 1. Turn swap on first if it's off:

bash
sudo swapon -a
sudo systemctl restart kubelet

Expected: Main process exited, code=exited, status=1/FAILURE, and the journal shows running with swap on is not supported, please disable swap!

Fix: sudo swapoff -a (and comment out the swap line in /etc/fstab if you want it to stay off after reboot), then restart kubelet.

## Exercise 3 — Worker Node Cannot Join the Cluster

**Difficulty:** Medium–Hard | **Time:** 12 minutes

### Scenario

You have:

- Control plane: `master01`
- Worker: `worker01`

You execute:

```bash
kubeadm join 10.0.0.10:6443 \
  --token abcdef.0123456789abcdef \
  --discovery-token-ca-cert-hash sha256:xxxx
```

The join fails with:

```text
[ERROR CRI]: container runtime is not running
```

### Tasks

1. Check containerd status.
2. Verify the CRI socket.
3. Check whether the CRI plugin is disabled.
4. Verify the containerd cgroup driver.
5. Fix the runtime.
6. Retry the join.

### Useful Commands

```bash
systemctl status containerd

crictl info

containerd config dump

ls -l /run/containerd/containerd.sock

journalctl -u containerd -n 50
```

### Validation

```bash
kubectl get nodes
kubectl describe node worker01
```

---

## Exercise 4 — Troubleshoot a Broken CNI

**Difficulty:** Hard | **Time:** 12 minutes

### Scenario

Your cluster has three nodes.

```bash
kubectl get nodes
```

Output:

```text
NAME       STATUS
master01   NotReady
worker01   NotReady
worker02   NotReady
```

CoreDNS:

```bash
kubectl get pods -n kube-system
```

Output:

```text
coredns-xxx       Pending
coredns-yyy       Pending
kube-proxy-xxx    Running
```

You discover:

- containerd is healthy.
- kubelet is healthy.
- All nodes are registered.
- No CNI pods are running.

### Tasks

1. Identify why the nodes are `NotReady`.
2. Inspect the CNI configuration directory.
3. Inspect `/etc/cni/net.d/`.
4. Verify CNI binaries exist in `/opt/cni/bin/`.
5. Install or repair the CNI plugin.
6. Verify CoreDNS scheduling and networking.

### Useful Commands

```bash
ls -la /etc/cni/net.d/

ls -la /opt/cni/bin/

kubectl get pods -A

kubectl describe node master01

journalctl -u kubelet -n 100
```

### Bonus

Explain the difference between:
- CNI
- kube-proxy

---

## Exercise 5 — etcd Snapshot and Restore

**Difficulty:** Hard | **Time:** 15 minutes

### Scenario

Your control-plane node experienced data corruption.

You have an etcd snapshot:

```text
/opt/backup/etcd-snapshot.db
```

Your etcd data directory:

```text
/var/lib/etcd
```

TLS certificates:

```text
/etc/kubernetes/pki/etcd/ca.crt
/etc/kubernetes/pki/etcd/server.crt
/etc/kubernetes/pki/etcd/server.key
```

### Tasks

1. Identify the etcd endpoint and inspect the static pod configuration.
2. Verify the snapshot.
3. Stop the etcd static pod safely by moving its manifest outside `/etc/kubernetes/manifests/`.
4. Restore the snapshot into `/var/lib/etcd-restore`.
5. Update the etcd static pod manifest to use the restored directory.
6. Ensure ownership and permissions are correct.
7. Restore the manifest and allow kubelet to recreate etcd.
8. Verify etcd and cluster health.

### Useful Commands

```bash
kubectl get pods -n kube-system

crictl ps -a

etcdctl endpoint health

etcdutl snapshot status /opt/backup/etcd-snapshot.db

ls -l /etc/kubernetes/manifests/
```

> **Important:** etcd is a static pod in a typical kubeadm control plane. You may need to work directly with `/etc/kubernetes/manifests/etcd.yaml`. Use the endpoint, certificates, and data-directory settings from the actual manifest rather than assuming defaults.

---

## Exercise 6 — Certificate Expiration

**Difficulty:** Medium–Hard | **Time:** 10 minutes

### Scenario

The Kubernetes API server is unavailable.

Inspection reveals that the API server certificate has expired.

### Tasks

1. Inspect certificate expiration.
2. Identify which certificates are expired.
3. Renew the required certificates using kubeadm.
4. Restart affected control-plane components as needed.
5. Verify API server connectivity.

### Useful Commands

```bash
kubeadm certs check-expiration

kubeadm certs renew all

openssl x509 \
  -in /etc/kubernetes/pki/apiserver.crt \
  -noout -dates -issuer -subject
```

### Bonus

Explain the purpose of these certificates:

| Certificate | Purpose |
|---|---|
| `apiserver.crt` | API server serving certificate |
| `apiserver-kubelet-client.crt` | API server authentication to kubelet |
| `front-proxy-client.crt` | Front-proxy client authentication |
| `ca.crt` | Cluster CA certificate |

---

## Exercise 7 — Control Plane Component Not Running

**Difficulty:** Hard | **Time:** 12 minutes

### Scenario

Your API server is working, but the scheduler is missing.

```bash
kubectl get pods -n kube-system
```

Output:

```text
NAME                         READY   STATUS
etcd-master01                1/1     Running
kube-apiserver-master01      1/1     Running
kube-controller-manager...   1/1     Running
```

No scheduler pod appears.

You inspect:

```bash
ls /etc/kubernetes/manifests/
```

Output:

```text
etcd.yaml
kube-apiserver.yaml
kube-controller-manager.yaml
```

### Tasks

1. Identify why the scheduler is missing.
2. Find or recreate the scheduler static pod manifest.
3. Verify scheduler health.
4. Create a test Deployment.
5. Confirm that its Pod gets scheduled.

### Useful Commands

```bash
ls -la /etc/kubernetes/manifests/

kubectl get pods -n kube-system

kubectl get events -A \
  --sort-by=.metadata.creationTimestamp

journalctl -u kubelet -n 100
```

### Bonus

Explain:
- How kubelet manages static Pods.
- How their mirror Pods appear in the API server.

---

## Exercise 8 — kubeadm Cluster Upgrade

**Difficulty:** Hard | **Time:** 15 minutes

### Scenario

Your cluster currently runs Kubernetes `v1.35.x`.

Upgrade it to the next supported minor version, following Kubernetes version-skew and upgrade documentation.

### Tasks

1. Check the current Kubernetes version.
2. Check available kubeadm package versions.
3. Upgrade kubeadm on the control plane.
4. Run the kubeadm upgrade plan.
5. Apply the upgrade.
6. Upgrade kubectl and kubelet on the control plane.
7. Restart kubelet.
8. Drain the worker.
9. Upgrade kubeadm, kubelet, and kubectl on the worker.
10. Uncordon the worker.

### Useful Commands

```bash
kubectl version

kubeadm version

kubeadm upgrade plan

kubeadm upgrade apply <version>

kubectl drain worker01 --ignore-daemonsets

kubectl uncordon worker01
```

### Validation

```bash
kubectl get nodes
kubectl get pods -A
kubectl version
```

> **Note:** Follow the package-repository and version-pinning steps for your operating system. Upgrade one minor version at a time; do not skip minor releases.

---

## Troubleshooting Command Reference

### Node and Runtime

| Purpose | Command |
|---|---|
| Kubelet status | `systemctl status kubelet` |
| Kubelet logs | `journalctl -u kubelet -xe` |
| Containerd status | `systemctl status containerd` |
| Container runtime info | `crictl info` |
| List containers | `crictl ps -a` |
| List images | `crictl images` |
| Systemd service config | `systemctl cat kubelet` |
| Reload systemd | `systemctl daemon-reload` |

### Networking and CNI

| Purpose | Command |
|---|---|
| CNI configuration | `ls /etc/cni/net.d/` |
| CNI binaries | `ls /opt/cni/bin/` |
| List all Pods | `kubectl get pods -A` |
| Describe node | `kubectl describe node <node>` |

### Control Plane and Certificates

| Purpose | Command |
|---|---|
| Static Pod manifests | `ls /etc/kubernetes/manifests/` |
| Certificate expiration | `kubeadm certs check-expiration` |
| Renew certificates | `kubeadm certs renew all` |
| Cluster info | `kubectl cluster-info` |
| API resources | `kubectl api-resources` |

### etcd

| Purpose | Command |
|---|---|
| etcd health | `etcdctl endpoint health` |
| Snapshot status | `etcdutl snapshot status <snapshot>` |
| List etcd containers | `crictl ps -a` |

### General Troubleshooting

| Purpose | Command |
|---|---|
| Recent cluster events | `kubectl get events -A --sort-by=.metadata.creationTimestamp` |
| Node details | `kubectl describe node <node>` |
| All Pods | `kubectl get pods -A` |
| Cluster version | `kubectl version` |

---

## Recommended Practice Order

Follow this order to build troubleshooting skills progressively.

1. Kubelet failure (`203/EXEC`)
2. Worker cannot join cluster
3. CNI troubleshooting
4. Control-plane static Pod recovery
5. etcd snapshot and restore
6. Certificate expiration
7. Fresh kubeadm bootstrap
8. Kubernetes upgrade

---

## Practice Method

For each scenario:

1. Read the symptoms and identify the likely failure domain.
2. Run diagnostic commands before changing anything.
3. Fix the root cause rather than masking the symptom.
4. Validate the affected component and the overall cluster.
5. Explain what failed, why it failed, and how you verified the fix.

### Suggested Starting Point

Start with **Exercise 2 — Kubelet Service Failure**.

Understanding systemd, kubelet, containerd, and static Pods provides a foundation for the other kubeadm troubleshooting tasks.

---

**Goal:** Be able to diagnose, repair, and validate a broken Kubernetes cluster without relying on step-by-step instructions.
