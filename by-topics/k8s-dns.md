# Kubernetes DNS Practice Set

15 questions covering Kubernetes DNS, from pod resolver configuration to CoreDNS and NetworkPolicy.

**Assumptions:** the cluster runs CoreDNS in `kube-system`. Try each question before moving on. Every question ends with a **Verify** line that shows how to confirm your solution works.

## Table of Contents

- [Q1: Inspect pod DNS configuration](#q1-inspect-pod-dns-configuration)
- [Q2: Fully qualified names and ndots](#q2-fully-qualified-names-and-ndots)
- [Q3: Custom dnsConfig](#q3-custom-dnsconfig)
- [Q4: hostNetwork and dnsPolicy](#q4-hostnetwork-and-dnspolicy)
- [Q5: Headless Service DNS](#q5-headless-service-dns)
- [Q6: StatefulSet pod DNS](#q6-statefulset-pod-dns)
- [Q7: SRV records for named ports](#q7-srv-records-for-named-ports)
- [Q8: ExternalName Service](#q8-externalname-service)
- [Q9: Stub domain with CoreDNS](#q9-stub-domain-with-coredns)
- [Q10: Hosts plugin override](#q10-hosts-plugin-override)
- [Q11: Debugging a CoreDNS crash loop](#q11-debugging-a-coredns-crash-loop)
- [Q12: DNS latency with NodeLocal DNSCache](#q12-dns-latency-with-nodelocal-dnscache)
- [Q13: Troubleshooting a missing record](#q13-troubleshooting-a-missing-record)
- [Q14: Pod hostname and subdomain](#q14-pod-hostname-and-subdomain)
- [Q15: Restricting DNS with NetworkPolicy](#q15-restricting-dns-with-networkpolicy)

---

## Q1: Inspect pod DNS configuration

A pod named `probe` in namespace `dns-lab` is running. Determine its `/etc/resolv.conf` search domains, nameserver IP, and `ndots` value, and confirm the nameserver matches the `kube-dns` Service ClusterIP.

**Verify:** `kubectl exec -n dns-lab probe -- cat /etc/resolv.conf` and `kubectl get svc -n kube-system kube-dns -o jsonpath='{.spec.clusterIP}'` return matching IPs.

---

## Q2: Fully qualified names and ndots

In namespace `app`, a pod resolves `db` slowly and sometimes hits the wrong service. Explain why, then change the pod so that it resolves `db` directly without search-domain expansion. Do this without changing the Service name.

**Verify:** `kubectl exec -n app <pod> -- nslookup db` returns in under a second and only queries the service FQDN.

---

## Q3: Custom dnsConfig

Create a pod `custom-dns` in namespace `dns-lab` that uses `dnsPolicy: None`. It must use nameserver `10.96.0.10`, search domain `dns-lab.svc.cluster.local` and `example.internal`, and `ndots:2`.

**Verify:** `kubectl exec -n dns-lab custom-dns -- cat /etc/resolv.conf` shows exactly those values.

---

## Q4: hostNetwork and dnsPolicy

A pod with `hostNetwork: true` cannot resolve Service names. Fix it so it can still resolve cluster Service DNS names while keeping host networking.

**Verify:** `kubectl exec -n dns-lab hostpod -- nslookup kubernetes.default` succeeds.

---

## Q5: Headless Service DNS

Create a headless Service `web-headless` in namespace `ha` for pods labeled `app=web`. The service must return one A record per ready pod, not a ClusterIP.

**Verify:** `kubectl run t -n ha --rm -it --image=busybox:1.36 -- nslookup web-headless` returns one address per ready pod.

---

## Q6: StatefulSet pod DNS

Create a StatefulSet `redis` with 3 replicas in namespace `data` using headless Service `redis-hl`. Each pod must have a stable, resolvable DNS name. Give the exact FQDN for `redis-1`.

**Verify:** `kubectl run t -n data --rm -it --image=busybox:1.36 -- nslookup redis-1.redis-hl.data.svc.cluster.local` resolves to the pod IP.

---

## Q7: SRV records for named ports

A Service `api` in namespace `prod` exposes a port named `http` on TCP 8080. Write the SRV record query that discovers this port, and explain what must be true of the Service for the SRV record to exist.

**Verify:** `kubectl run t -n prod --rm -it --image=busybox:1.36 -- nslookup -type=SRV _http._tcp.api.prod.svc.cluster.local` returns the port.

---

## Q8: ExternalName Service

Create a Service `legacy-db` in namespace `apps` that maps to the external host `db.legacy.example.com`. A pod inside the cluster should resolve `legacy-db` to that CNAME.

**Verify:** `kubectl run t -n apps --rm -it --image=busybox:1.36 -- nslookup legacy-db` shows the CNAME to `db.legacy.example.com`.

---

## Q9: Stub domain with CoreDNS

Forward all queries for `corp.internal` to DNS server `10.50.0.53` without affecting other queries. Edit the CoreDNS configuration to do this, then restart CoreDNS so the change takes effect.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup host1.corp.internal` resolves through `10.50.0.53`, and `nslookup kubernetes.default` still works.

---

## Q10: Hosts plugin override

Add a static record so that `intranet.company.local` resolves to `10.20.30.40` inside the cluster, using the CoreDNS `hosts` plugin. Keep all other resolution unchanged.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup intranet.company.local` returns `10.20.30.40`.

---

## Q11: Debugging a CoreDNS crash loop

After a ConfigMap edit, CoreDNS pods are in `CrashLoopBackOff`. Identify the commands you would run to find the cause, and describe what a common mistake in the Corefile looks like.

**Verify:** `kubectl logs -n kube-system -l k8s-app=kube-dns --previous` shows the parse error, and `kubectl get pods -n kube-system -l k8s-app=kube-dns` shows Running after the fix.

---

## Q12: DNS latency with NodeLocal DNSCache

Your cluster shows high DNS latency under load. Describe how NodeLocal DNSCache helps, and list the steps to verify that pods are using the node-local cache address rather than the CoreDNS ClusterIP.

**Verify:** `kubectl exec -n dns-lab probe -- cat /etc/resolv.conf` shows the node-local nameserver IP, and `kubectl get pods -n kube-system -l k8s-app=node-local-dns` shows Running pods on every node.

---

## Q13: Troubleshooting a missing record

A pod can't resolve `orders.shop.svc.cluster.local`. The Service exists. List the checks you would perform in order to find the problem, starting from the client pod.

**Verify:** `kubectl get endpoints -n shop orders` shows at least one address, and `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup orders.shop.svc.cluster.local` returns it.

---

## Q14: Pod hostname and subdomain

Create a pod `worker-0` with hostname `worker-0` and subdomain `workers` in namespace `jobs`, backed by a headless Service `workers`. The pod must resolve as `worker-0.workers.jobs.svc.cluster.local`.

**Verify:** `kubectl run t -n jobs --rm -it --image=busybox:1.36 -- nslookup worker-0.workers.jobs.svc.cluster.local` returns the pod IP.

---

## Q15: Restricting DNS with NetworkPolicy

Namespace `secure` has a default-deny egress policy. Pods labeled `app=api` must still resolve names through CoreDNS, and nothing else. Write the policy and explain why the namespace selector must use `kubernetes.io/metadata.name` rather than a custom label.

**Verify:** `kubectl exec -n secure deploy/api -- nslookup kubernetes.default` succeeds, and `kubectl exec -n secure deploy/api -- wget -qO- -T3 https://example.com` times out.
