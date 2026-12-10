Linux for Kubernetes — CKA Command Handbook
A practical Linux command reference for Kubernetes administrators and CKA candidates.

Primary environment: Ubuntu 24.04 / Debian-based systems
Focus: Package installation, systemd, processes, networking, storage, permissions, logs, and Kubernetes node troubleshooting.
The CKA exam is a Kubernetes administration exam, but many tasks require you to work directly on Linux nodes. Be comfortable moving between kubectl, systemctl, journalctl, dpkg, apt, crictl, and standard Linux utilities.

Table of Contents
1. Package Management: apt and dpkg
2. systemd and Services
3. Processes and Signals
4. Files, Directories, and Permissions
5. Text Processing and Searching
6. Networking and DNS
7. Kernel Modules and sysctl
8. Disks, Filesystems, and Mounts
9. SSH and File Transfer
10. Archives and Compression
11. Logs and System Troubleshooting
12. Kubernetes Node Troubleshooting
13. CKA Linux Practice Scenarios
14. Common Mistakes
15. Final Linux Command Cheat Sheet
1. Package Management: apt and dpkg
This is a high-priority section. Know the difference between apt and dpkg.
1.1 apt vs dpkg
Tool	Purpose
apt	Installs and manages packages from configured repositories; resolves dependencies
apt-get	Lower-level package-management interface, commonly used in scripts
apt-cache	Queries package metadata and repository information
dpkg	Installs, removes, and inspects local Debian .deb packages


Remember:
- apt usually downloads packages from repositories and resolves dependencies.
- dpkg works directly with .deb package files and does not automatically resolve missing dependencies.
- A .deb file is a Debian package.
1.2 Install a local .deb package
Method 1 — dpkg
sudo dpkg -i ./package.deb
Example:
sudo dpkg -i ./containerd.io_1.7.XX_amd64.deb
If dependencies are missing, dpkg may leave the package unconfigured.

Repair dependencies with:
sudo apt-get install -f
Then check the package:
dpkg -l | grep containerd
Method 2 — apt (often easier)
sudo apt install ./package.deb
apt can resolve and install dependencies from configured repositories.

Exam memory: If the task gives you a local .deb file, remember:
sudo dpkg -i package.deb
If dependency errors occur:
sudo apt-get install -f
1.3 Download a package without installing it
apt download <package>
Download a specific version:
apt download <package>=<version>
1.4 Install packages from repositories
sudo apt update
sudo apt install <package>
Install multiple packages:
sudo apt install curl wget vim
Install a specific version:
apt-cache policy <package>
sudo apt install <package>=<version>
Install without interactive prompts:
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y <package>
1.5 apt commands
Purpose	Command
Refresh package indexes	sudo apt update
Upgrade installed packages	sudo apt upgrade
Install package	sudo apt install <package>
Remove package, keep config	sudo apt remove <package>
Remove package and config	sudo apt purge <package>
Remove unused dependencies	sudo apt autoremove
Search packages	apt search <keyword>
Show package details	apt show <package>
Show available versions	apt-cache policy <package>
List package dependencies	apt-cache depends <package>
Fix broken dependencies	sudo apt-get install -f
Download package	apt download <package>
Clean downloaded package cache	sudo apt clean


1.6 dpkg commands
Purpose	Command
Install local package	sudo dpkg -i package.deb
List installed packages	dpkg -l
Find installed package	dpkg -l | grep <name>
Package details/status	dpkg -s <package>
List files installed by package	dpkg -L <package>
Find which package owns a file	dpkg -S /path/to/file
Remove package, keep config	sudo dpkg -r <package>
Purge package and config	sudo dpkg -P <package>
Show package contents before install	dpkg-deb -c package.deb
Extract package contents	dpkg-deb -x package.deb directory/
Inspect package metadata	dpkg-deb -I package.deb
Configure unpacked packages	sudo dpkg --configure -a
Show package architecture	dpkg --print-architecture


1.7 Package troubleshooting workflow
If a package installation fails:
# Inspect package state
dpkg -l | grep <package>

# Inspect package details
dpkg -s <package>

# Repair missing dependencies
sudo apt-get install -f

# Complete pending package configuration
sudo dpkg --configure -a

# Refresh repository indexes
sudo apt update

# Retry installation
sudo apt install <package>
Important: remove vs purge
Command	Effect
apt remove package	Removes package binaries; configuration may remain
apt purge package	Removes package and system configuration files
apt autoremove	Removes automatically installed packages no longer needed


Important: package holds
Prevent a package from being upgraded:
sudo apt-mark hold kubelet kubeadm kubectl
Show held packages:
apt-mark showhold
Allow upgrades again:
sudo apt-mark unhold kubelet kubeadm kubectl
Kubernetes example: install a downloaded package
cd /tmp

sudo dpkg -i ./containerd.io_<version>_amd64.deb

# If dependencies are missing:
sudo apt-get install -f

# Verify:
dpkg -s containerd.io
systemctl status containerd
2. systemd and Services
Kubernetes components such as kubelet and containerd commonly run as systemd services.
2.1 Service management
Purpose	Command
Check service status	systemctl status kubelet
Start service	sudo systemctl start kubelet
Stop service	sudo systemctl stop kubelet
Restart service	sudo systemctl restart kubelet
Reload service configuration	sudo systemctl reload kubelet
Enable at boot	sudo systemctl enable kubelet
Disable at boot	sudo systemctl disable kubelet
Enable and start	sudo systemctl enable --now kubelet
Check whether enabled	systemctl is-enabled kubelet
Check whether active	systemctl is-active kubelet
List running services	systemctl list-units --type=service
Show unit definition	systemctl cat kubelet
Show unit properties	systemctl show kubelet
Reload systemd unit files	sudo systemctl daemon-reload


2.2 Understand daemon-reload vs restart
sudo systemctl daemon-reload
Tells systemd to reread unit files and drop-in configurations.
sudo systemctl restart kubelet
Stops and starts the service.

Remember: After changing a systemd unit or drop-in:
sudo systemctl daemon-reload
sudo systemctl restart kubelet
2.3 Inspect systemd unit files
Common locations:
/etc/systemd/system/
/run/systemd/system/
/lib/systemd/system/
/usr/lib/systemd/system/
Inspect the effective unit and overrides:
systemctl cat kubelet
Find the loaded unit path:
systemctl show kubelet -p FragmentPath -p DropInPaths
2.4 Create a systemd override
Create an override directory:
sudo mkdir -p /etc/systemd/system/kubelet.service.d
Create an override:
sudo tee /etc/systemd/system/kubelet.service.d/override.conf <<'EOF'
[Service]
Environment="EXAMPLE=value"
EOF
Apply it:
sudo systemctl daemon-reload
sudo systemctl restart kubelet
Important: overriding ExecStart
For a service that already has ExecStart=, clear the inherited command before defining a replacement:
[Service]
ExecStart=
ExecStart=/usr/bin/kubelet
A service of type simple generally permits one effective ExecStart= command. Multiple ExecStart= lines without resetting the previous value can cause a unit configuration error.
2.5 Common Kubernetes services
systemctl status kubelet
systemctl status containerd

journalctl -u kubelet -n 100
journalctl -u containerd -n 100
Note: In kubeadm clusters, the API server, scheduler, controller manager, and etcd are usually static Pods, not systemd services.
3. Processes and Signals
Use these commands when a process is stuck, consuming resources, or needs to be stopped.
3.1 Find processes
Purpose	Command
Show current processes	ps aux
Search for a process	ps aux | grep kubelet
Process tree	pstree -p
Find process by name	pgrep -a kubelet
Find PID using a name	pidof kubelet
Monitor processes	top
Interactive process monitor	htop (if installed)


3.2 Kill processes
kill <PID>
Send a specific signal:
kill -TERM <PID>
kill -KILL <PID>
Find and terminate by name:
pkill kubelet
Common signals
Signal	Number	Meaning
SIGHUP	1	Hangup; behavior depends on application
SIGINT	2	Interrupt
SIGKILL	9	Force termination; cannot be caught
SIGTERM	15	Request graceful termination


Best practice: Try kill -TERM first. Use kill -9 only when graceful termination fails.
3.3 Resource usage
free -h
uptime
top
ps aux --sort=-%mem | head
ps aux --sort=-%cpu | head
4. Files, Directories, and Permissions
4.1 Navigate and inspect
Purpose	Command
Current directory	pwd
List files	ls -l
Include hidden files	ls -la
Human-readable sizes	ls -lh
Change directory	cd /path
Create directory	mkdir -p /path/to/dir
Create empty file	touch file
Copy file	cp source destination
Copy directory	cp -r source destination
Move or rename	mv source destination
Remove file	rm file
Remove directory	rm -r directory
Remove directory without prompt	rm -rf directory
Show file type	file filename
Show filesystem usage	df -h
Show directory sizes	du -sh /path


Warning: rm -rf is destructive. Check the path carefully before executing it, especially as root.
4.2 Read files
cat file
less file
head file
head -n 20 file
tail file
tail -n 50 file
tail -f /var/log/syslog
4.3 Create files without an editor
Useful when you cannot or do not want to use Vim/Nano.
cat <<'EOF' | sudo tee /etc/example.conf
setting=value
another_setting=true
EOF
Append to a file:
echo "setting=value" | sudo tee -a /etc/example.conf
Overwrite a file:
echo "setting=value" | sudo tee /etc/example.conf
4.4 Ownership and permissions
Purpose	Command
Change owner	sudo chown user file
Change owner and group	sudo chown user:group file
Recursive ownership	sudo chown -R user:group directory
Change permissions	chmod 644 file
Executable permission	chmod +x script.sh
Recursive permissions	chmod -R 755 directory
Show file permissions	ls -l file
Show current user	whoami
Show groups	id


Common permissions
Permission	Meaning
644	Owner read/write; group and others read
600	Owner read/write only
755	Owner full access; group and others read/execute
700	Owner full access only
777	Everyone full access; generally avoid


Kubernetes examples
sudo chown root:root /etc/kubernetes/admin.conf
sudo chmod 600 /etc/kubernetes/admin.conf

sudo chmod 600 /etc/kubernetes/pki/etcd/server.key
Do not blindly change Kubernetes certificate ownership or permissions. Check the component's expected user and access requirements first.
5. Text Processing and Searching
These are extremely useful during CKA troubleshooting.
5.1 grep
Search for a string:
grep "error" file.log
Case-insensitive:
grep -i "error" file.log
Search recursively:
grep -r "kubelet" /etc/
Show line numbers:
grep -n "ExecStart" kubelet.service
Show matching lines and context:
grep -A 5 "error" file.log
grep -B 5 "error" file.log
grep -C 5 "error" file.log
5.2 sed
Replace text:
sed 's/old/new/' file
Replace every occurrence on each line:
sed 's/old/new/g' file
Edit a file in place:
sudo sed -i 's/old/new/g' /etc/example.conf
Delete a line matching a pattern:
sed -i '/pattern/d' file
Print a specific line range:
sed -n '10,20p' file
5.3 awk
Print columns:
awk '{print $1}' file
Print first and third columns:
awk '{print $1, $3}' file
Filter by a column:
awk '$3 == "Running" {print $1}' file
5.4 Pipes and redirection
command1 | command2
Examples:
ps aux | grep kubelet
kubectl get pods -A | grep Pending
journalctl -u kubelet | grep -i error
Redirect output:
command > output.txt
Append output:
command >> output.txt
Redirect errors:
command 2> error.txt
Redirect output and errors:
command > output.txt 2>&1
Discard output:
command > /dev/null 2>&1
5.5 Find files
find /etc -name "kubelet.conf"
find /etc -type f -name "*.yaml"
find /var/log -type f -mtime -1
Find executable files:
find /opt -type f -executable
6. Networking and DNS
6.1 IP and interfaces
Purpose	Command
Show interfaces and IPs	ip addr
Show interfaces briefly	ip -br addr
Show routes	ip route
Show link status	ip link
Show neighbor table	ip neigh
Show listening sockets	ss -tulpn
Show TCP connections	ss -tan
Show interface statistics	ip -s link


6.2 Connectivity tests
ping -c 4 8.8.8.8
Test a TCP port:
nc -zv 10.0.0.10 6443
Test an HTTP endpoint:
curl -I https://kubernetes.io
Show detailed HTTP/TLS information:
curl -vk https://10.0.0.10:6443
Check a local listening port:
sudo ss -lntp | grep 6443
6.3 DNS troubleshooting
cat /etc/resolv.conf
Resolve a hostname:
getent hosts kubernetes.default.svc
If available:
nslookup kubernetes.default.svc
dig kubernetes.default.svc
Check the local hostname:
hostname
hostname -f
cat /etc/hosts
6.4 Firewall commands
Ubuntu systems may use UFW:
sudo ufw status
sudo ufw status verbose
Check firewall rules if nftables is available:
sudo nft list ruleset
If iptables is installed:
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
Do not flush firewall rules blindly. This can break Kubernetes networking or expose the node.
6.5 Kubernetes ports worth recognizing
Component	Common port
Kubernetes API server	TCP 6443
etcd client	TCP 2379
etcd peer	TCP 2380
Kubelet API	TCP 10250
kube-scheduler secure port	TCP 10259
kube-controller-manager secure port	TCP 10257


7. Kernel Modules and sysctl
Kubernetes networking and container runtimes rely on kernel features.
7.1 Load kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter
List loaded modules:
lsmod
lsmod | grep br_netfilter
Inspect module information:
modinfo br_netfilter
Persist modules across reboots:
cat <<'EOF' | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
7.2 Configure sysctl
Create configuration:
cat <<'EOF' | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF
Apply settings:
sudo sysctl --system
Check values:
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables
7.3 Important commands
Purpose	Command
Show all sysctl settings	sysctl -a
Query one setting	sysctl net.ipv4.ip_forward
Set temporarily	sudo sysctl -w net.ipv4.ip_forward=1
Apply config files	sudo sysctl --system
List loaded modules	lsmod
Load module	sudo modprobe <module>
Module information	modinfo <module>


Remember: sysctl -w changes a running setting, but does not make it persistent across reboot. Use a file under /etc/sysctl.d/ for persistence.
8. Disks, Filesystems, and Mounts
Storage troubleshooting is relevant to PVs, local volumes, etcd data, and container runtime directories.
8.1 Inspect disks
Purpose	Command
List block devices	lsblk
Show filesystem types and UUIDs	lsblk -f
Show disk usage	df -h
Show inode usage	df -i
Show directory size	du -sh /path
Show mounted filesystems	findmnt
Show mount table	mount
Show UUIDs	blkid


8.2 Mount a filesystem
sudo mount /dev/sdb1 /mnt/data
Create mount point:
sudo mkdir -p /mnt/data
Unmount:
sudo umount /mnt/data
Find what is using a mount point:
sudo lsof +f -- /mnt/data
Alternative:
sudo fuser -vm /mnt/data
8.3 Persistent mounts
Inspect:
cat /etc/fstab
After editing /etc/fstab, validate:
sudo findmnt --verify
Test mount entries:
sudo mount -a
Warning: Incorrect /etc/fstab entries can cause boot problems. Validate before rebooting.
8.4 Kubernetes storage paths to recognize
Path	Purpose
/var/lib/kubelet/	Kubelet state and mounted Pod volumes
/var/lib/containerd/	Containerd data
/var/lib/etcd/	Default kubeadm etcd data directory
/etc/kubernetes/manifests/	Static Pod manifests
/etc/kubernetes/pki/	Kubernetes certificates and keys


9. SSH and File Transfer
9.1 Connect to a node
ssh user@10.0.0.10
Specify a private key:
ssh -i ~/.ssh/id_rsa user@10.0.0.10
Specify a port:
ssh -p 2222 user@10.0.0.10
9.2 Copy files
Copy local file to remote host:
scp file.txt user@10.0.0.10:/tmp/
Copy remote file locally:
scp user@10.0.0.10:/tmp/file.txt .
Copy directory recursively:
scp -r directory/ user@10.0.0.10:/tmp/
9.3 rsync
rsync -avz directory/ user@10.0.0.10:/tmp/directory/
10. Archives and Compression
10.1 tar
Create archive:
tar -cvf backup.tar /etc/kubernetes/
Create compressed archive:
tar -czvf backup.tar.gz /etc/kubernetes/
Extract archive:
tar -xvf backup.tar
Extract compressed archive:
tar -xzvf backup.tar.gz
List archive contents:
tar -tzvf backup.tar.gz
Extract to a specific directory:
tar -xzvf backup.tar.gz -C /tmp/restore/
10.2 Compression quick reference
Format	Command
gzip file	gzip file
Decompress gzip	gunzip file.gz
Create tar.gz	tar -czvf archive.tar.gz directory/
Extract tar.gz	tar -xzvf archive.tar.gz
List tar.gz	tar -tzvf archive.tar.gz


11. Logs and System Troubleshooting
11.1 journalctl
Purpose	Command
All system logs	journalctl
Logs for a service	journalctl -u kubelet
Last 50 lines	journalctl -u kubelet -n 50
Follow live logs	journalctl -u kubelet -f
Logs since boot	journalctl -b
Previous boot	journalctl -b -1
Errors only	journalctl -p err
Logs since time	journalctl --since "1 hour ago"
Logs until time	journalctl --until "10 minutes ago"
Service logs with details	journalctl -xeu kubelet


11.2 Traditional log files
ls -lah /var/log/
tail -f /var/log/syslog
tail -f /var/log/kern.log
On Ubuntu, systemd journal is often the quickest place to start for kubelet and containerd service failures.
11.3 System information
uname -a
uname -r
cat /etc/os-release
hostnamectl
uptime
free -h
df -h
12. Kubernetes Node Troubleshooting
This section combines Linux commands with Kubernetes-specific tools.
12.1 Important Kubernetes directories
Path	Purpose
/etc/kubernetes/admin.conf	Administrator kubeconfig
/etc/kubernetes/kubelet.conf	Kubelet kubeconfig
/etc/kubernetes/manifests/	Static Pod manifests
/etc/kubernetes/pki/	Certificates and keys
/var/lib/kubelet/	Kubelet data
/var/lib/containerd/	Containerd data
/etc/containerd/config.toml	Containerd configuration
/etc/cni/net.d/	CNI configuration
/opt/cni/bin/	CNI plugin binaries


12.2 Kubelet troubleshooting workflow
# 1. Check service state
systemctl status kubelet

# 2. Inspect recent logs
journalctl -u kubelet -n 100 --no-pager

# 3. Follow live logs
journalctl -u kubelet -f

# 4. Inspect service configuration
systemctl cat kubelet

# 5. Verify binary
command -v kubelet
ls -l "$(command -v kubelet)"

# 6. Restart if appropriate
sudo systemctl restart kubelet

# 7. Verify cluster state
kubectl get nodes
12.3 Containerd troubleshooting workflow
# Service
systemctl status containerd

# Runtime information
sudo crictl info

# Running containers
sudo crictl ps

# All containers
sudo crictl ps -a

# Images
sudo crictl images

# Containerd logs
journalctl -u containerd -n 100

# Socket
ls -l /run/containerd/containerd.sock
If crictl cannot find the runtime endpoint, inspect its configuration and the actual containerd socket. Do not assume every system uses the same CRI socket.

Example /etc/crictl.yaml:
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
12.4 Static Pod troubleshooting
# List static Pod manifests
ls -la /etc/kubernetes/manifests/

# Inspect a manifest
cat /etc/kubernetes/manifests/kube-apiserver.yaml

# Find static Pod containers
sudo crictl ps -a

# Inspect container logs
sudo crictl logs <container-id>

# Inspect kubelet logs
journalctl -u kubelet -n 100
Important: Kubelet watches the static Pod manifest directory. Do not leave backup YAML files in /etc/kubernetes/manifests/; kubelet may interpret them as additional manifests.
12.5 Certificate troubleshooting
# Check kubeadm-managed certificate expiration
sudo kubeadm certs check-expiration

# Inspect certificate dates
openssl x509 -in /etc/kubernetes/pki/apiserver.crt \
  -noout -dates

# Inspect issuer and subject
openssl x509 -in /etc/kubernetes/pki/apiserver.crt \
  -noout -issuer -subject

# Inspect certificate details
openssl x509 -in /etc/kubernetes/pki/apiserver.crt \
  -noout -text
12.6 etcd troubleshooting
# Find etcd container
sudo crictl ps -a | grep etcd

# Inspect etcd logs
sudo crictl logs <container-id>

# Inspect static Pod manifest
cat /etc/kubernetes/manifests/etcd.yaml

# Check snapshot file
ls -lh /opt/backup/etcd-snapshot.db
Use the endpoint and TLS paths from the actual etcd configuration when running etcdctl.
13. CKA Linux Practice Scenarios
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
