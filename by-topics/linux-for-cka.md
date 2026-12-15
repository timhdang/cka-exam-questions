# CKA Practice Scenarios

A hands-on practice set for Kubernetes administrators preparing for the Certified Kubernetes Administrator (CKA) exam.

**How to use this guide:** Work through each scenario on a disposable lab cluster or VM. Figure out the commands yourself, and verify the result before moving on.

## Table of Contents

**Linux and Node Scenarios**

- [1. Install a Local Debian Package](#scenario-1--install-a-local-debian-package)
- [2. Repair a Failed Kubelet Service](#scenario-2--repair-a-failed-kubelet-service)
- [3. Find Which Process Uses Port 6443](#scenario-3--find-which-process-uses-port-6443)
- [4. Kernel Module Missing](#scenario-4--kernel-module-missing)
- [5. Enable IP Forwarding](#scenario-5--enable-ip-forwarding)
- [6. Find a Configuration File](#scenario-6--find-a-configuration-file)
- [7. Troubleshoot Disk Space](#scenario-7--troubleshoot-disk-space)
- [8. Inspect DNS and Network Connectivity](#scenario-8--inspect-dns-and-network-connectivity)
- [9. Find and Inspect a Running Container](#scenario-9--find-and-inspect-a-running-container)
- [10. Repair a Broken Package Installation](#scenario-10--repair-a-broken-package-installation)

**Kubernetes Scenarios**

- [11. Back Up and Restore etcd](#scenario-11--back-up-and-restore-etcd)
- [12. Upgrade a Control Plane Node](#scenario-12--upgrade-a-control-plane-node)
- [13. Drain and Return a Worker Node](#scenario-13--drain-and-return-a-worker-node)
- [14. Join a New Worker Node](#scenario-14--join-a-new-worker-node)
- [15. Check Certificate Expiration](#scenario-15--check-certificate-expiration)
- [16. Fix a Pod Stuck in Pending](#scenario-16--fix-a-pod-stuck-in-pending)
- [17. Schedule Around a Taint](#scenario-17--schedule-around-a-taint)
- [18. Recover a Crashing Static Pod](#scenario-18--recover-a-crashing-static-pod)
- [19. Debug a Service With No Endpoints](#scenario-19--debug-a-service-with-no-endpoints)
- [20. Fix a Pending PersistentVolumeClaim](#scenario-20--fix-a-pending-persistentvolumeclaim)
- [21. Create a Scoped ServiceAccount](#scenario-21--create-a-scoped-serviceaccount)
- [22. Restrict Traffic With a NetworkPolicy](#scenario-22--restrict-traffic-with-a-networkpolicy)
- [23. Debug DNS Resolution Inside a Cluster](#scenario-23--debug-dns-resolution-inside-a-cluster)
- [24. Enforce a Namespace Resource Limit](#scenario-24--enforce-a-namespace-resource-limit)
- [25. Prepare a Node for Kubernetes](#scenario-25--prepare-a-node-for-kubernetes)
- [26. Locate the Kubelet Config Source](#scenario-26--locate-the-kubelet-config-source)

---

## Linux and Node Scenarios

## Scenario 1 — Install a Local Debian Package

**Difficulty:** Medium | **Time:** 5 minutes

You receive:

```
/tmp/containerd.io_1.7.XX_amd64.deb
```

### Tasks

1. Inspect the package metadata.
2. Install the package.
3. Identify and resolve dependency errors if any occur.
4. Verify the package is installed.
5. Verify the containerd service is running.

---

## Scenario 2 — Repair a Failed Kubelet Service

**Difficulty:** Hard | **Time:** 8 minutes

Kubelet is failing with:

```
Active: failed
status=203/EXEC
```

### Tasks

1. Find the actual kubelet binary.
2. Inspect the systemd unit.
3. Identify the incorrect `ExecStart`.
4. Fix the unit or create a drop-in override.
5. Apply the change so systemd picks it up.
6. Restart kubelet.
7. Verify the node becomes healthy.

---

## Scenario 3 — Find Which Process Uses Port 6443

**Difficulty:** Medium | **Time:** 5 minutes

The Kubernetes API server is not reachable from your workstation.

### Tasks

1. Check whether anything listens on TCP port 6443.
2. Identify the process.
3. Check its state.
4. Inspect the relevant logs, including the API server container and kubelet logs.

---

## Scenario 4 — Kernel Module Missing

**Difficulty:** Medium | **Time:** 5 minutes

Kubelet reports networking-related problems.

### Tasks

1. Check whether `br_netfilter` is loaded.
2. Load `br_netfilter`.
3. Load `overlay`.
4. Make both modules load automatically on every boot.
5. Verify they are loaded.

---

## Scenario 5 — Enable IP Forwarding

**Difficulty:** Medium | **Time:** 5 minutes

IPv4 forwarding is disabled on a node.

### Tasks

1. Check the current value.
2. Enable forwarding immediately.
3. Make the setting survive a reboot.
4. Apply the configuration.
5. Verify the setting.

---

## Scenario 6 — Find a Configuration File

**Difficulty:** Easy | **Time:** 3 minutes

You need to find `kubelet.conf` on the node.

### Tasks

1. Locate the file under `/etc`.
2. Print its contents.
3. Find the line that sets a specific key, such as `clusterDNS`, and show its line number.

---

## Scenario 7 — Troubleshoot Disk Space

**Difficulty:** Medium | **Time:** 5 minutes

A node reports disk pressure.

### Tasks

1. Check filesystem usage.
2. Check inode usage.
3. Find the largest directories under `/var`.
4. Inspect how much storage containerd is using.
5. Identify safe cleanup opportunities.

**Constraint:** Do not manually delete containerd or kubelet internal data directories. Use supported runtime and Kubernetes cleanup procedures.

---

## Scenario 8 — Inspect DNS and Network Connectivity

**Difficulty:** Medium | **Time:** 5 minutes

A worker node cannot reach the API server.

### Tasks

1. Check the node's IP addresses.
2. Check its routing table.
3. Test basic connectivity to the API server IP.
4. Test whether TCP port 6443 is reachable.
5. If the API server is referenced by hostname, confirm that the name resolves and check the DNS configuration.

---

## Scenario 9 — Find and Inspect a Running Container

**Difficulty:** Medium | **Time:** 5 minutes

A Kubernetes container on a node is failing.

### Tasks

1. List all containers on the node, including stopped ones.
2. Identify the failed container.
3. Inspect its logs.
4. Inspect its configuration and state details.
5. Identify the reason for the failure.

---

## Scenario 10 — Repair a Broken Package Installation

**Difficulty:** Medium | **Time:** 5 minutes

A previous package installation was interrupted and left the system in a partial state.

### Tasks

1. Inspect the status of installed packages.
2. Complete any pending package configuration.
3. Repair missing dependencies.
4. Verify the package is fully installed and healthy.

---

## Kubernetes Scenarios

## Scenario 11 — Back Up and Restore etcd

**Difficulty:** Hard | **Time:** 15 minutes

The cluster's etcd data must be backed up before a maintenance window.

### Tasks

1. Locate the etcd endpoint, certificates, and key files used by the API server.
2. Take a snapshot of etcd and save it to `/var/backups/etcd-snapshot.db`.
3. Verify the snapshot is valid.
4. Simulate a restore by restoring the snapshot to a new data directory, `/var/lib/etcd-restored`.
5. Describe what must change in the etcd static Pod manifest to use the restored data.

---

## Scenario 12 — Upgrade a Control Plane Node

**Difficulty:** Hard | **Time:** 15 minutes

The control plane node runs an older Kubernetes version and must be upgraded by one minor version.

### Tasks

1. Check which versions are available to upgrade to.
2. Upgrade the kubeadm tool first.
3. Plan the upgrade and confirm the target version.
4. Apply the control plane upgrade.
5. Upgrade the kubelet and kubectl on the node.
6. Confirm the node reports the new version and is `Ready`.

---

## Scenario 13 — Drain and Return a Worker Node

**Difficulty:** Medium | **Time:** 8 minutes

You need to perform maintenance on a worker node without disrupting workloads more than necessary.

### Tasks

1. Safely evict the workloads from the node. Handle DaemonSet-managed Pods and any Pods with local data.
2. Confirm the node is unschedulable and that Pods moved elsewhere.
3. Return the node to service.
4. Confirm new Pods can be scheduled on it.

---

## Scenario 14 — Join a New Worker Node

**Difficulty:** Medium | **Time:** 10 minutes

A new worker machine must join an existing kubeadm cluster.

### Tasks

1. Confirm the machine meets the prerequisites: container runtime, kubelet, and the required kernel and sysctl settings.
2. Generate a valid join command from the control plane. The original token may have expired.
3. Run the join command on the new node.
4. Confirm the node appears as `Ready` in the cluster.

---

## Scenario 15 — Check Certificate Expiration

**Difficulty:** Medium | **Time:** 5 minutes

Before a planned upgrade, you need to confirm that no cluster certificate expires within the next 30 days.

### Tasks

1. Check the expiration date of every kubeadm-managed certificate.
2. Identify any certificate expiring within 30 days.
3. Renew the expiring certificates.
4. Restart the affected control plane components.
5. Verify that the API server is still reachable and serving the new certificate.

---

## Scenario 16 — Fix a Pod Stuck in Pending

**Difficulty:** Medium | **Time:** 8 minutes

A Deployment named `web` in the `shop` namespace has a Pod stuck in `Pending`.

### Tasks

1. Find the Pending Pod.
2. Determine why the scheduler cannot place it.
3. Fix the cause without deleting the Deployment.
4. Confirm the Pod reaches `Running`.

---

## Scenario 17 — Schedule Around a Taint

**Difficulty:** Medium | **Time:** 8 minutes

A worker node named `worker-2` has been tainted, and a workload must still run on it.

### Tasks

1. Identify the taint on `worker-2`.
2. Create a Pod named `batch-job` in the `jobs` namespace that runs on `worker-2`. It must tolerate the taint and must not be scheduled anywhere else.
3. Verify the Pod is running on `worker-2`.
4. Remove the taint and confirm nothing else changed on the node.

---

## Scenario 18 — Recover a Crashing Static Pod

**Difficulty:** Hard | **Time:** 10 minutes

The kube-scheduler on the control plane is crash-looping after a configuration change.

### Tasks

1. Find the static Pod manifest that controls the scheduler.
2. Identify the error preventing the scheduler from starting.
3. Fix the manifest.
4. Confirm the scheduler is `Running` and that new Pods get scheduled.

**Constraint:** Do not leave backup copies of the manifest in the manifest directory. The kubelet will treat them as static Pods.

---

## Scenario 19 — Debug a Service With No Endpoints

**Difficulty:** Medium | **Time:** 8 minutes

A Service named `api` in the `backend` namespace returns connection errors, and its endpoints list is empty.

### Tasks

1. Compare the Service's selector with the labels on the Pods.
2. Identify the mismatch.
3. Fix the problem so the Service has endpoints.
4. Verify traffic reaches a Pod through the Service.

---

## Scenario 20 — Fix a Pending PersistentVolumeClaim

**Difficulty:** Medium | **Time:** 8 minutes

A PersistentVolumeClaim named `data-pvc` in the `storage-lab` namespace stays in `Pending`.

### Tasks

1. Check the claim's requested size, access mode, and storage class.
2. Find a PersistentVolume or StorageClass that can satisfy it.
3. Fix the claim or supply the missing volume.
4. Mount the claim in a Pod and confirm the Pod can write to it.

---

## Scenario 21 — Create a Scoped ServiceAccount

**Difficulty:** Medium | **Time:** 10 minutes

A monitoring tool needs to read Pods and their logs in the `monitoring` namespace, and nothing else.

### Tasks

1. Create a ServiceAccount named `metrics-reader` in `monitoring`.
2. Grant it read-only access to Pods and Pod logs in that namespace only.
3. Verify the permission with an impersonation check: it should succeed for Pods and fail for Secrets and for other namespaces.

---

## Scenario 22 — Restrict Traffic With a NetworkPolicy

**Difficulty:** Hard | **Time:** 12 minutes

In the `payments` namespace, Pods labeled `app=db` should accept connections only from Pods labeled `app=api`. All other ingress to them must be blocked.

### Tasks

1. Confirm that the Pods currently accept traffic from any source.
2. Create a NetworkPolicy that enforces the rule.
3. Verify an `app=api` Pod can connect to a `db` Pod.
4. Verify a Pod with a different label cannot connect.

---

## Scenario 23 — Debug DNS Resolution Inside a Cluster

**Difficulty:** Medium | **Time:** 8 minutes

Pods in the cluster cannot resolve Service names, but Pods can reach Service IP addresses directly.

### Tasks

1. Check that the cluster DNS Pods are running.
2. Check the DNS address that Pods are configured to use.
3. Test resolution of a Service name from a temporary debug Pod.
4. Identify and fix the cause.

---

## Scenario 24 — Enforce a Namespace Resource Limit

**Difficulty:** Medium | **Time:** 8 minutes

The `team-a` namespace must not be able to request more than 2 CPU and 4Gi of memory in total.

### Tasks

1. Create a ResourceQuota in `team-a` that enforces this limit.
2. Try to create a Deployment that exceeds the quota and observe the error.
3. Create a Deployment that fits within the quota and confirm it runs.

---

## Scenario 25 — Prepare a Node for Kubernetes

**Difficulty:** Medium | **Time:** 10 minutes

A fresh Linux machine must meet the requirements for running kubelet before kubeadm is used on it.

### Tasks

1. Confirm swap is disabled now and will stay disabled after a reboot.
2. Confirm the kernel modules and sysctl settings required for Pod networking are loaded and persistent.
3. Confirm the container runtime uses the systemd cgroup driver, matching kubelet.
4. Confirm the required ports are free on the node.

---

## Scenario 26 — Locate the Kubelet Config Source

**Difficulty:** Medium | **Time:** 6 minutes

You need to know where the kubelet on a node is getting its configuration from, because the settings in one file are being overridden.

### Tasks

1. Identify the kubelet's configuration file and any flags or drop-in files that also affect it.
2. Determine which setting actually takes effect when two sources disagree.
3. Make a change that only applies to this node and confirm it took effect.
