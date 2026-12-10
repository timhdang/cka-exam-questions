CKA Linux Practice Scenarios
Complete these without looking at the command reference.
Scenario 1 — Install a Local Debian Package
Difficulty: Medium | Time: 5 minutes

You receive:
/tmp/containerd.io_1.7.XX_amd64.deb
Tasks
1. Inspect the package metadata.
2. Install the package using dpkg.
3. Identify and resolve dependency errors if any occur.
4. Verify the package is installed.
5. Verify the containerd service.
Hints
- dpkg-deb -I
- dpkg -i
- apt-get install -f
- dpkg -s
- systemctl status
Scenario 2 — Repair a Failed Kubelet Service
Difficulty: Hard | Time: 8 minutes

Kubelet is failing:
Active: failed
status=203/EXEC
Tasks
1. Find the actual kubelet binary.
2. Inspect the systemd unit.
3. Identify the incorrect ExecStart.
4. Fix the unit or create a drop-in override.
5. Reload systemd.
6. Restart kubelet.
7. Verify the node becomes healthy.
Hints
- command -v
- systemctl cat
- systemctl daemon-reload
- systemctl restart
- journalctl -u kubelet
Scenario 3 — Find Which Process Uses Port 6443
Difficulty: Medium | Time: 5 minutes

The Kubernetes API server is not reachable.
Tasks
1. Check whether anything listens on TCP port 6443.
2. Identify the process.
3. Check its state.
4. Inspect the relevant logs.
Hints
sudo ss -lntp | grep 6443
ps aux | grep kube-apiserver
journalctl -u kubelet -n 100
Remember: In kubeadm, the API server is usually a static Pod, so inspect its container and kubelet logs too.
Scenario 4 — Kernel Module Missing
Difficulty: Medium | Time: 5 minutes

Kubelet reports networking-related problems.
Tasks
1. Check whether br_netfilter is loaded.
2. Load br_netfilter.
3. Load overlay.
4. Persist both modules.
5. Verify they are loaded.
Hints
- lsmod
- modprobe
- /etc/modules-load.d/
Scenario 5 — Enable IP Forwarding
Difficulty: Medium | Time: 5 minutes

IPv4 forwarding is disabled.
Tasks
1. Check the current value.
2. Enable forwarding immediately.
3. Make it persistent.
4. Apply sysctl configuration.
5. Verify the setting.
Hints
- sysctl -w
- /etc/sysctl.d/
- sysctl --system
Scenario 6 — Find a Configuration File
Difficulty: Easy | Time: 3 minutes

You need to find kubelet.conf on the node.
Tasks
1. Search under /etc.
2. Print the file contents.
3. Search for a specific configuration key.
4. Display matching line numbers.
Hints
- find
- cat
- grep -n
Scenario 7 — Troubleshoot Disk Space
Difficulty: Medium | Time: 5 minutes

A node reports disk pressure.
Tasks
1. Check filesystem usage.
2. Check inode usage.
3. Find large directories under /var.
4. Inspect containerd storage usage.
5. Identify safe cleanup opportunities.
Hints
df -h
df -i
du -sh /var/*
du -sh /var/lib/containerd
Warning: Do not manually delete containerd or kubelet internal data directories. Use supported runtime and Kubernetes cleanup procedures.
Scenario 8 — Inspect DNS and Network Connectivity
Difficulty: Medium | Time: 5 minutes

A worker cannot reach the API server.
Tasks
1. Check its IP address.
2. Check its routing table.
3. Test connectivity to the API server IP.
4. Test TCP port 6443.
5. Inspect DNS configuration if a hostname is used.
Hints
ip -br addr
ip route
ping -c 4 <api-server-ip>
nc -zv <api-server-ip> 6443
cat /etc/resolv.conf
getent hosts <api-server-hostname>
Scenario 9 — Find and Inspect a Running Container
Difficulty: Medium | Time: 5 minutes

A Kubernetes container is failing.
Tasks
1. List all containers.
2. Identify the failed container.
3. Inspect its logs.
4. Inspect container details.
5. Identify the failure.
Hints
sudo crictl ps -a
sudo crictl logs <container-id>
sudo crictl inspect <container-id>
Scenario 10 — Repair a Broken Package Installation
Difficulty: Medium | Time: 5 minutes

A previous package installation was interrupted.
Tasks
1. Inspect package status.
2. Complete pending package configuration.
3. Repair missing dependencies.
4. Verify package status.
Hints
dpkg -l
sudo dpkg --configure -a
sudo apt-get install -f
dpkg -s <package>
14. Common Mistakes
Mistake	Correct approach
Trying to install a .deb with apt install package.deb from an arbitrary current directory	Use sudo apt install ./package.deb or sudo dpkg -i package.deb
dpkg -i reports missing dependencies	Run sudo apt-get install -f
Changing a systemd unit but not reloading systemd	Run sudo systemctl daemon-reload
Restarting kubelet without inspecting logs	Check journalctl -u kubelet first
Using kill -9 immediately	Try SIGTERM first
Changing sysctl only with -w	Persist settings under /etc/sysctl.d/
Forgetting sudo for system-level changes	Use sudo where required
Confusing df and du	df reports filesystem usage; du reports directory/file usage
Assuming a port is open because a process exists	Check listening sockets with ss
Editing a static Pod manifest and leaving a backup in the manifest directory	Store backups outside /etc/kubernetes/manifests/
Deleting runtime data to free disk space	Use supported cleanup procedures
Assuming crictl always knows the socket	Inspect /etc/crictl.yaml and runtime configuration


15. Final Linux Command Cheat Sheet
Package Management
sudo apt update
sudo apt install <package>
sudo apt install ./package.deb
sudo dpkg -i package.deb
sudo apt-get install -f
sudo dpkg --configure -a
dpkg -l
dpkg -s <package>
dpkg -L <package>
dpkg -S /path/to/file
sudo apt remove <package>
sudo apt purge <package>
systemd
systemctl status kubelet
systemctl cat kubelet
sudo systemctl start kubelet
sudo systemctl stop kubelet
sudo systemctl restart kubelet
sudo systemctl enable --now kubelet
sudo systemctl daemon-reload
journalctl -u kubelet -n 100
journalctl -u kubelet -f
Processes
ps aux
ps aux | grep kubelet
pgrep -a kubelet
top
free -h
kill <PID>
kill -TERM <PID>
kill -9 <PID>
Files and Permissions
pwd
ls -lah
find /etc -name "*.yaml"
grep -rn "pattern" /etc/
cat file
less file
tail -f file
cp source destination
mv source destination
mkdir -p directory
chmod 644 file
chmod +x script.sh
chown user:group file
Networking
ip addr
ip -br addr
ip route
ip link
ss -tulpn
ss -lntp
ping -c 4 <IP>
nc -zv <IP> <PORT>
curl -vk https://<IP>:6443
cat /etc/resolv.conf
getent hosts <hostname>
Kernel and sysctl
lsmod
sudo modprobe overlay
sudo modprobe br_netfilter
modinfo br_netfilter
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl --system
Storage
lsblk
lsblk -f
df -h
df -i
du -sh /var/*
findmnt
mount
sudo mount /dev/sdb1 /mnt/data
sudo umount /mnt/data
blkid
Kubernetes Node Debugging
systemctl status kubelet
journalctl -u kubelet -n 100
systemctl status containerd
sudo crictl info
sudo crictl ps -a
sudo crictl images
sudo crictl logs <container-id>
ls /etc/kubernetes/manifests/
ls /etc/cni/net.d/
ls /opt/cni/bin/
kubeadm certs check-expiration
Recommended Memorization Order
Prioritize these command groups:
Priority	Topic	Must-know commands
1	Package management	apt, dpkg -i, apt-get install -f, dpkg -l
2	systemd	status, restart, enable, daemon-reload
3	Logs	journalctl -u, -n, -f, -xe
4	Files	cat, find, grep, sed, tee
5	Permissions	chmod, chown, ls -l
6	Networking	ip, ss, ping, curl, nc
7	Kernel	modprobe, lsmod, sysctl
8	Storage	lsblk, df, du, mount
9	Processes	ps, pgrep, kill, top
10	Runtime	crictl, containerd, kubelet


The 15 Commands I Would Never Want to Forget
# 1. Install a local Debian package
sudo dpkg -i package.deb

# 2. Repair missing dependencies
sudo apt-get install -f

# 3. Complete pending package configuration
sudo dpkg --configure -a

# 4. List installed packages
dpkg -l

# 5. Check service status
systemctl status kubelet

# 6. Restart service
sudo systemctl restart kubelet

# 7. Reload systemd configuration
sudo systemctl daemon-reload

# 8. Inspect service logs
journalctl -u kubelet -n 100

# 9. Find a file
find /etc -name "kubelet.conf"

# 10. Search file contents
grep -rn "pattern" /etc/

# 11. Inspect listening ports
ss -tulpn

# 12. Inspect IP and routes
ip -br addr
ip route

# 13. Load a kernel module
sudo modprobe br_netfilter

# 14. Apply sysctl configuration
sudo sysctl --system

# 15. Inspect container runtime
sudo crictl ps -a
Final Exam Mindset
When a Kubernetes node breaks, troubleshoot in layers:
Linux OS
   |
   +-- Package installed?
   |
   +-- systemd service running?
   |
   +-- Process healthy?
   |
   +-- Kernel modules and sysctl correct?
   |
   +-- Network connectivity working?
   |
   +-- Container runtime healthy?
   |
   +-- Kubelet healthy?
   |
   +-- Static Pods healthy?
   |
   +-- Kubernetes node Ready?
Goal: Be able to install packages, inspect services, diagnose Linux failures, and repair Kubernetes nodes without depending on a graphical interface or step-by-step instructions.
