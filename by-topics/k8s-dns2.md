# Kubernetes DNS Practice Set, Part 2

15 questions covering topics not in Part 1: CoreDNS plugins, forwarding loops, CoreDNS availability, reverse DNS, dual-stack, resolver differences, node-level DNS, transport issues, observability, ExternalDNS, service mesh, and legacy discovery.

**Assumptions:** CoreDNS runs in `kube-system` and is managed through the `coredns` ConfigMap. Try each question before moving on. Every question ends with a **Verify** line.

## Table of Contents

- [Q1: Cache TTL tuning](#q1-cache-ttl-tuning)
- [Q2: Rewriting names with the rewrite plugin](#q2-rewriting-names-with-the-rewrite-plugin)
- [Q3: Forwarding loop](#q3-forwarding-loop)
- [Q4: CoreDNS high availability](#q4-coredns-high-availability)
- [Q5: Reverse DNS for a Service](#q5-reverse-dns-for-a-service)
- [Q6: Dual-stack AAAA records](#q6-dual-stack-aaaa-records)
- [Q7: Alpine search-domain behavior](#q7-alpine-search-domain-behavior)
- [Q8: systemd-resolved stub address](#q8-systemd-resolved-stub-address)
- [Q9: Truncated responses and TCP fallback](#q9-truncated-responses-and-tcp-fallback)
- [Q10: Intermittent 5-second lookup delay](#q10-intermittent-5-second-lookup-delay)
- [Q11: CoreDNS metrics and alerting](#q11-coredns-metrics-and-alerting)
- [Q12: ExternalDNS from a Service annotation](#q12-externaldns-from-a-service-annotation)
- [Q13: Environment-variable service discovery](#q13-environment-variable-service-discovery)
- [Q14: Pod A records with the kubernetes plugin](#q14-pod-a-records-with-the-kubernetes-plugin)
- [Q15: DNS in a service mesh](#q15-dns-in-a-service-mesh)

---

## Q1: Cache TTL tuning

CoreDNS answers from its cache for external names, but external records change often and the team wants a 30-second maximum cache lifetime for successful answers and 5 seconds for negative answers. Edit the `cache` plugin settings, then explain what would happen to cluster Service records if you also set a very large cache value globally.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup -type=A www.example.com` returns repeated answers with a TTL no higher than 30 seconds in consecutive queries.

---

## Q2: Rewriting names with the rewrite plugin

Applications call `api.old.internal`, which must resolve to `api.prod.svc.cluster.local` without changing application code. Add a `rewrite` rule in the Corefile, then explain why the rewrite must come before the `kubernetes` plugin block.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup api.old.internal` returns the same address as `api.prod.svc.cluster.local`.

---

## Q3: Forwarding loop

CoreDNS pods enter `CrashLoopBackOff` with `plugin/loop: Loop detected` in their logs. The node's `/etc/resolv.conf` points to `127.0.0.1` and CoreDNS forwards upstream to `/etc/resolv.conf`. Explain the loop, then fix it by changing the `forward` target and add the `loop` plugin check.

**Verify:** `kubectl get pods -n kube-system -l k8s-app=kube-dns` shows Running pods, and `kubectl logs -n kube-system -l k8s-app=kube-dns` contains no `Loop detected` message.

---

## Q4: CoreDNS high availability

A single CoreDNS replica is a cluster-wide DNS single point of failure. Scale the `coredns` Deployment to 3 replicas, add a PodDisruptionBudget that keeps at least 2 pods available, and add pod anti-affinity so replicas spread across nodes.

**Verify:** `kubectl get pdb -n kube-system coredns` shows `ALLOWED DISRUPTIONS` of at least 1 when 3 replicas are running, and `kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide` shows the replicas on different nodes.

---

## Q5: Reverse DNS for a Service

A Service `billing` in namespace `finance` has ClusterIP `10.96.45.12`. Find the PTR record that CoreDNS serves for that IP, state its exact form, and explain which plugin answers PTR queries for cluster IPs.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup 10.96.45.12` returns `billing.finance.svc.cluster.local`.

---

## Q6: Dual-stack AAAA records

A Service `web` in namespace `edge` is configured with `ipFamilyPolicy: PreferDualStack`. Explain how the A and AAAA records differ for this Service, then query the IPv6 record for the Service and confirm a pod with `ipFamilies` set to IPv4 only gets a different answer.

**Verify:** `kubectl run t -n edge --rm -it --image=busybox:1.36 -- nslookup -type=AAAA web.edge.svc.cluster.local` returns an IPv6 address on a dual-stack cluster.

---

## Q7: Alpine search-domain behavior

A Java application running on Alpine resolves external names slowly, while the same image on Debian does not. Explain how musl handles the `search` list and `ndots` differently from glibc, and add a `dnsConfig` option that makes the pod behave closer to glibc for these lookups.

**Verify:** `kubectl exec -n apps alpine-app -- cat /etc/resolv.conf` shows the `options` line you added, and `kubectl exec -n apps alpine-app -- nslookup www.example.com` completes in under a second.

---

## Q8: systemd-resolved stub address

A node's `/etc/resolv.conf` points to `127.0.0.53`. A pod copies that address into `dnsConfig.nameservers`, and DNS fails from inside the pod. Explain why, then change the pod to use the kubelet's default resolver path so it resolves through CoreDNS.

**Verify:** `kubectl exec -n dns-lab probe -- cat /etc/resolv.conf` shows the CoreDNS ClusterIP as the nameserver, and `kubectl exec -n dns-lab probe -- nslookup kubernetes.default` succeeds.

---

## Q9: Truncated responses and TCP fallback

A Service returns a large set of records and clients see truncated answers. Explain how UDP truncation signals the client to retry over TCP, then confirm TCP DNS works to CoreDNS and identify the port that must be open in any NetworkPolicy that restricts DNS.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup -vc kubernetes.default` succeeds over TCP.

---

## Q10: Intermittent 5-second lookup delay

Pods in namespace `legacy` intermittently wait exactly 5 seconds on DNS lookups. The cause is a race between parallel A and AAAA queries that conntrack drops on the same source port. Apply the `single-request-reopen` option to the affected pods, then explain why it works and what tradeoff it introduces.

**Verify:** `kubectl exec -n legacy <pod> -- cat /etc/resolv.conf` shows `single-request-reopen`, and repeated `time nslookup kubernetes.default` runs stay well under 5 seconds.

---

## Q11: CoreDNS metrics and alerting

CoreDNS exposes Prometheus metrics on port 9153. Query the request count metric, then write one alert rule that fires when the SERVFAIL response rate exceeds 5 percent over 5 minutes. Name the metric labels you filter on.

**Verify:** `kubectl port-forward -n kube-system deploy/coredns 9153:9153` in one terminal, then `curl -s localhost:9153/metrics | grep coredns_dns_responses_total` returns counter lines.

---

## Q12: ExternalDNS from a Service annotation

A Service `public-api` of type `LoadBalancer` should get a DNS record `api.example.com` created automatically in the external DNS provider. Add the ExternalDNS annotation and explain which component creates the record and what must be running for it to happen.

**Verify:** `kubectl get svc -n edge public-api -o jsonpath='{.metadata.annotations}'` shows the hostname annotation, and `dig +short api.example.com` returns the load balancer address after propagation.

---

## Q13: Environment-variable service discovery

A pod in namespace `shop` reads `CART_SERVICE_HOST` to find the cart Service, but it fails when the Service is created after the pod. Explain why environment variables are populated only at pod start, then switch the pod to DNS-based discovery.

**Verify:** `kubectl exec -n shop <pod> -- env | grep CART_SERVICE` shows nothing after the change, and `kubectl exec -n shop <pod> -- nslookup cart.shop.svc.cluster.local` resolves.

---

## Q14: Pod A records with the kubernetes plugin

A workload needs DNS names for pods themselves, not just Services. Enable pod A records in the `kubernetes` plugin block, then explain how the pod IP dashes format works and why `pods insecure` is considered a weaker mode.

**Verify:** `kubectl run t -n default --rm -it --image=busybox:1.36 -- nslookup 10-244-1-5.default.pod.cluster.local` resolves to the pod IP, using a real pod IP from your cluster.

---

## Q15: DNS in a service mesh

An Istio-enabled namespace `mesh` resolves Service names through the sidecar. Explain what DNS proxying does and how it changes resolution compared with plain CoreDNS, then verify the sidecar answers for a Service in the mesh.

**Verify:** `kubectl exec -n mesh deploy/client -c istio-proxy -- pilot-agent request GET /dns` or the equivalent `istioctl proxy-config` command shows the Service entry, and `kubectl exec -n mesh deploy/client -- nslookup <svc>.mesh.svc.cluster.local` succeeds.
