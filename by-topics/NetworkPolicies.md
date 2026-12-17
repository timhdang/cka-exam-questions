CKA NetworkPolicy Practice Set (10 Hard Questions)

Each question assumes a cluster with a CNI that enforces NetworkPolicy (Calico or Cilium). Use kubectl and write YAML to files. Answers are at the end, so try each question before checking.

Q1: Default deny with DNS exception

Namespace payments contains pods labeled app=api and app=worker. Create a NetworkPolicy named lockdown that denies all ingress and egress for every pod in payments, except that all pods may send DNS queries (UDP and TCP port 53) to CoreDNS in kube-system. CoreDNS pods carry the label k8s-app=kube-dns. Do not allow any other egress.

Q2: AND vs. OR selector semantics

In namespace shop, create a NetworkPolicy named frontend-only that applies to pods labeled tier=db. It should allow ingress on TCP 5432 only from pods labeled tier=backend that are in namespaces labeled env=prod. Pods labeled tier=backend in non-prod namespaces must be denied. Explain in one sentence why a separate - podSelector and - namespaceSelector entry would produce a different result.

Q3: Port ranges and named ports

Namespace media has a deployment whose container exposes a port named metrics (containerPort 9102). Create a NetworkPolicy scrape-metrics on pods labeled app=transcoder that allows ingress to the named port metrics only from pods labeled role=prometheus in namespace monitoring. Then add a second rule allowing TCP ports 30000 through 30010 inclusive from any source in the cluster.

Q4: ipBlock with exceptions

Create a NetworkPolicy egress-internet in namespace batch for pods labeled job=scraper. Allow egress to 0.0.0.0/0 on TCP 443, but exclude 10.0.0.0/8 and 172.16.0.0/12. Allow DNS egress to kube-system as well, otherwise the scraper cannot resolve hostnames.

Q5: Policy union behavior

Namespace auth has pods labeled app=identity. Two NetworkPolicies already exist:

Policy A selects app=identity and allows ingress on TCP 8443 from team=web.
Policy B selects app=identity and allows ingress on TCP 8443 from team=mobile.

A new pod labeled team=partner in namespace auth tries to reach identity on 8443. Predict whether it succeeds, then write a third policy allow-partner-readonly that permits that pod only to GET-like traffic on port 8443. Explain what you can and cannot enforce with a standard NetworkPolicy here, and what you would use instead.

Q6: Empty selector traps

Write a single NetworkPolicy in namespace ops that:

Denies all ingress to every pod in the namespace.
Allows egress from every pod in the namespace to any pod in the same namespace on any port.

Then explain what happens if you omit policyTypes entirely in a policy that only contains an ingress section.

Q7: Debugging a broken policy

A developer applied this policy and now the reports pods cannot reach warehouse on 5432. Find the bug and fix it.

yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-reports
  namespace: warehouse
spec:
  podSelector:
    matchLabels:
      app: warehouse
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          team: analytics
      podSelector:
        matchLabels:
          app: reports
    - ipBlock:
        cidr: 10.0.0.0/8
    ports:
    - protocol: TCP
      port: 5432

Also confirm whether the ipBlock entry widens access beyond the stated intent, and fix it if so.

Q8: Multi-namespace, multi-policy design

You have three namespaces: api (label name=api), web (label name=web), and admin (label name=admin). Pods in api labeled app=core must:

Accept ingress on 8080 from web pods labeled app=frontend.
Accept ingress on 8080 from admin pods labeled app=console, only when the request is in the admin namespace.
Make egress to any pod on TCP 5432 in namespace data labeled app=postgres.
Make DNS egress to kube-system.

Write the full policy. Note whether policyTypes must list both Ingress and Egress.

Q9: Restricting egress to a service IP

Pods labeled app=checkout in namespace store must only reach the Kubernetes API server and a payment gateway at IP 203.0.113.50 on TCP 443. Using ipBlock for the gateway and a rule for the API server, write the egress policy. Explain why restricting egress to a ClusterIP Service address may not work as expected, and what the policy should reference instead.

Q10: Full isolation audit

Namespace legacy has five deployments. Some have no NetworkPolicy and others have overlapping ones. Write a command sequence that:

Lists every NetworkPolicy in legacy with its podSelector and policyTypes.
Identifies every pod that is not selected by any policy (and is therefore open).
Applies a default-deny-all-ingress policy named default-deny-ingress to the namespace.

Use kubectl commands and jq or -o custom-columns where useful. Then state how you would confirm the policy works from a test pod in another namespace.
