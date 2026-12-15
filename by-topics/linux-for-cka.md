# CKA Practice Scenarios: Control Node, Kubelet, and Linux

A hands-on practice set focused on the control plane node, the kubelet, the kube-apiserver, and the Linux pieces they depend on: kernel modules, systemd services, networking, and storage.

**How to use this guide:** Work through each scenario on a disposable lab VM or cluster. Figure out the commands yourself, and verify the result before moving on.

## Table of Contents

**Linux Foundations**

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

**Kubelet and Control Node**

- [11. Kube-apiserver Static Pod Will Not Start](#scenario-11--kube-apiserver-static-pod-will-not-start)
- [12. Kubelet Cannot Reach the Container Runtime](#scenario-12--kubelet-cannot-reach-the-container-runtime)
- [13. Cgroup Driver Mismatch](#scenario-13--cgroup-driver-mismatch)
- [14. Kubelet Points at the Wrong API Server](#scenario-14--kubelet-points-at-the-wrong-api-server)
- [15. Static Pods Are Not Being Started](#scenario-15--static-pods-are-not-being-started)
- [16. Kubelet Reports Missing CNI Plugins](#scenario-16--kubelet-reports-missing-cni-plugins)
- [17. Kernel Modules Missing After Reboot](#scenario-17--kernel-modules-missing-after-reboot)
- [18. Kubelet Refuses to Start With Swap Enabled](#scenario-18--kubelet-refuses-to-start-with-swap-enabled)
- [19. Port 10250 Is Taken by Another Process](#scenario-19--port-10250-is-taken-by-another-process)
- [20. Host Firewall Blocks the Control Plane](#scenario-20--host-firewall-blocks-the-control-plane)
- [21. Kube-apiserver Cannot Reach etcd](#scenario-21--kube-apiserver-cannot-reach-etcd)
- [22. Read Control Plane Logs With the API Down](#scenario-22--read-control-plane-logs-with-the-api-down)
- [23. Tune Kubelet Settings Through a Config File](#scenario-23--tune-kubelet-settings-through-a-config-file)
- [24. Control Node Rebooted and Did Not Recover](#scenario-24--control-node-rebooted-and-did-not-recover)

---

## Linux Foundations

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

## Kubelet and Control Node

## Scenario 11 — Kube-apiserver Static Pod Will Not Start

**Difficulty:** Hard | **Time:** 10 minutes

After a change to the control node, the kube-apiserver no longer comes up. Nothing responds on port 6443.

### Tasks

1. Find the kube-apiserver static Pod manifest and confirm the kubelet is trying to run it.
2. Find the container for kube-apiserver, including any exited ones, and read its logs.
3. Identify the bad flag or path in the manifest, such as a certificate file that does not exist.
4. Fix the manifest and confirm the API server becomes reachable on 6443.

---

## Scenario 12 — Kubelet Cannot Reach the Container Runtime

**Difficulty:** Medium | **Time:** 8 minutes

Kubelet is running but logs repeated errors about connecting to the container runtime. No Pods start on the node.

### Tasks

1. Find the endpoint kubelet is configured to use for the container runtime.
2. Confirm the runtime service is running and that its socket exists.
3. Correct the mismatch between kubelet and the runtime.
4. Restart the affected service and confirm kubelet reports healthy.

---

## Scenario 13 — Cgroup Driver Mismatch

**Difficulty:** Hard | **Time:** 10 minutes

Kubelet fails at startup and its logs mention a cgroup driver mismatch between kubelet and the container runtime.

### Tasks

1. Find the cgroup driver configured in kubelet.
2. Find the cgroup driver configured in the container runtime.
3. Make them match, using the configuration file for the one that is wrong.
4. Restart the runtime and kubelet in the correct order.
5. Verify the node returns to `Ready`.

---

## Scenario 14 — Kubelet Points at the Wrong API Server

**Difficulty:** Medium | **Time:** 8 minutes

A worker node shows as `NotReady`. Its kubelet logs show authentication or connection errors to the API server.

### Tasks

1. Identify the kubeconfig file kubelet uses.
2. Check the server address and certificate data in that file.
3. Confirm the address is reachable from the node.
4. Fix the kubeconfig and restart kubelet.
5. Verify the node reports `Ready` again.

---

## Scenario 15 — Static Pods Are Not Being Started

**Difficulty:** Medium | **Time:** 8 minutes

You placed a new static Pod manifest in the expected directory, but no container appears.

### Tasks

1. Find the directory kubelet is configured to watch for static Pods.
2. Compare it with the directory where you placed the manifest.
3. Check the manifest for a YAML or syntax error that kubelet would reject.
4. Fix the problem and confirm the static Pod runs.

---

## Scenario 16 — Kubelet Reports Missing CNI Plugins

**Difficulty:** Medium | **Time:** 8 minutes

Kubelet logs say no CNI network configuration can be found, and the node stays `NotReady`.

### Tasks

1. Check the directories where kubelet expects CNI configuration and plugin binaries.
2. Confirm which of them are empty or missing.
3. Identify which component is responsible for installing them on this node.
4. Verify kubelet reports the network as ready.

---

## Scenario 17 — Kernel Modules Missing After Reboot

**Difficulty:** Medium | **Time:** 8 minutes

After a reboot, the node no longer has the networking modules Kubernetes needs, and a previously working setup breaks. Someone wrote a module-loading file, but the names in it are wrong.

### Tasks

1. Find the module-loading configuration file and check its contents.
2. Identify any module name that does not exist on this kernel.
3. Correct the file.
4. Load the modules without rebooting and verify they are present.
5. Confirm they will load on the next boot.

---

## Scenario 18 — Kubelet Refuses to Start With Swap Enabled

**Difficulty:** Medium | **Time:** 6 minutes

Kubelet fails to start on a node, and its logs complain that swap is enabled. Swap was re-enabled by a system update.

### Tasks

1. Confirm swap is active.
2. Turn swap off for the current session.
3. Find the place where swap is re-enabled at boot and disable it there.
4. Start kubelet and verify it runs.
5. Reboot the node and confirm swap stays off.

---

## Scenario 19 — Port 10250 Is Taken by Another Process

**Difficulty:** Medium | **Time:** 6 minutes

Kubelet logs show that its port is already in use. The control plane cannot reach kubelet for logs and exec.

### Tasks

1. Find which process is listening on the kubelet port.
2. Determine whether that process should be running on this node.
3. Stop and disable it if it should not be there.
4. Restart kubelet and confirm it owns the port.

---

## Scenario 20 — Host Firewall Blocks the Control Plane

**Difficulty:** Hard | **Time:** 10 minutes

Nodes cannot reach the control plane's API server, but the API server is running and listening locally.

### Tasks

1. Confirm the API server responds from the control node itself.
2. Confirm it does not respond from a worker node.
3. Inspect the host firewall rules on the control node.
4. Add a rule that allows the required port and confirm workers can reach it.
5. Verify the rule persists after a reboot.

---

## Scenario 21 — Kube-apiserver Cannot Reach etcd

**Difficulty:** Hard | **Time:** 10 minutes

The kube-apiserver runs but reports that it cannot connect to etcd. Every `kubectl` command fails.

### Tasks

1. Find the etcd endpoint and certificate paths given to kube-apiserver.
2. Confirm etcd is running and listening on the expected address.
3. Confirm the certificate files exist at the paths configured.
4. Fix the mismatch and confirm the API server returns to healthy.

---

## Scenario 22 — Read Control Plane Logs With the API Down

**Difficulty:** Medium | **Time:** 6 minutes

`kubectl` cannot connect, so you cannot use `kubectl logs` for control plane Pods. You need the logs another way.

### Tasks

1. Find the container runtime used on the control node.
2. List the control plane containers, including exited ones.
3. Read the logs of the kube-apiserver and etcd containers.
4. Identify the most recent error in each.

---

## Scenario 23 — Tune Kubelet Settings Through a Config File

**Difficulty:** Medium | **Time:** 8 minutes

The worker node should allow a maximum of 50 Pods and reserve memory for system processes. Settings must survive a restart.

### Tasks

1. Find the kubelet configuration file in use.
2. Set the maximum Pods to 50.
3. Set a system-reserved memory value of 512Mi.
4. Restart kubelet and verify the node's reported capacity and allocatable values.

---

## Scenario 24 — Control Node Rebooted and Did Not Recover

**Difficulty:** Hard | **Time:** 15 minutes

The control node was rebooted for maintenance. Afterward, the API server, scheduler, and controller manager are all down.

### Tasks

1. Check whether the container runtime and kubelet started.
2. Check whether the required kernel modules and sysctl settings are present.
3. Check whether swap came back on.
4. Check whether the control plane static Pods are running.
5. Fix every failure you find, then confirm the node returns to `Ready`.
