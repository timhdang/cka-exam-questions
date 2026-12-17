CKA NetworkPolicy Practice Set

Q1: Default Deny with DNS Exception
Namespace payments contains pods labeled app=api and app=worker.

Create a NetworkPolicy named lockdown that:
- Denies all ingress and egress for every pod in payments.
- Allows all pods to send DNS queries (UDP and TCP port 53) to
  CoreDNS in kube-system.
- Selects CoreDNS pods using the label k8s-app=kube-dns.
- Does not allow any other egress.
Q2: AND vs. OR Selector Semantics
In namespace shop, create a NetworkPolicy named frontend-only that
applies to pods labeled tier=db.

It should allow ingress on TCP port 5432 only from pods labeled
tier=backend that are in namespaces labeled env=prod.

Pods labeled tier=backend in non-prod namespaces must be denied.

Explain in one sentence: Why would a separate - podSelector and
- namespaceSelector entry produce a different result?
Q3: Port Ranges and Named Ports
Namespace media has a Deployment whose container exposes a port named
metrics (containerPort: 9102).

Create a NetworkPolicy named scrape-metrics on pods labeled
app=transcoder that:
1. Allows ingress to the named port metrics only from pods labeled
   role=prometheus in namespace monitoring.
2. Adds a second rule allowing TCP ports 30000 through 30010
   inclusive from any source in the cluster.
Q4: ipBlock with Exceptions
Create a NetworkPolicy named egress-internet in namespace batch for
pods labeled job=scraper.

Requirements:
- Allow egress to 0.0.0.0/0 on TCP port 443.
- Exclude 10.0.0.0/8 and 172.16.0.0/12.
- Allow DNS egress to kube-system as well; otherwise, the scraper
  cannot resolve hostnames.
Q5: Policy Union Behavior
Namespace auth has pods labeled app=identity. Two NetworkPolicies
already exist:
- Policy A selects app=identity and allows ingress on TCP port
  8443 from team=web.
- Policy B selects app=identity and allows ingress on TCP port
  8443 from team=mobile.
A new pod labeled team=partner in namespace auth tries to reach
identity on port 8443.

Tasks:
1. Predict whether the connection succeeds.
2. Write a third policy named allow-partner-readonly that permits
   that pod only to GET-like traffic on port 8443.
3. Explain what you can and cannot enforce with a standard
   NetworkPolicy here, and what you would use instead.
Q6: Empty Selector Traps
Write a single NetworkPolicy in namespace ops that:
- Denies all ingress to every pod in the namespace.
- Allows egress from every pod in the namespace to any pod in the same
  namespace on any port.
Then explain what happens if you omit policyTypes entirely in a policy
that only contains an ingress section.
Q7: Debugging a Broken Policy
A developer applied this policy, and now the reports pods cannot reach
warehouse on port 5432.

Find the bug and fix it.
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
Also confirm whether the ipBlock entry widens access beyond the stated
intent, and fix it if so.
Q8: Multi-Namespace, Multi-Policy Design
You have three namespaces:
- api (label name=api)
- web (label name=web)
- admin (label name=admin)
Pods in namespace api labeled app=core must:
1. Accept ingress on port 8080 from web pods labeled
   app=frontend.
2. Accept ingress on port 8080 from admin pods labeled
   app=console, only when the source is in the admin namespace.
3. Make egress to any pod on TCP port 5432 in namespace data
   labeled app=postgres.
4. Make DNS egress to kube-system.
Write the full policy. Note whether policyTypes must list both
Ingress and Egress.
Q9: Restricting Egress to a Service IP
Pods labeled app=checkout in namespace store must only reach:
- The Kubernetes API server.
- A payment gateway at IP 203.0.113.50 on TCP port 443.
Using ipBlock for the gateway and a rule for the API server, write the
egress policy.

Explain why restricting egress to a ClusterIP Service address may not
work as expected, and what the policy should reference instead.
Q10: Full Isolation Audit
Namespace legacy has five Deployments. Some have no NetworkPolicy,
while others have overlapping policies.

Write a command sequence that:
1. Lists every NetworkPolicy in legacy with its podSelector and
   policyTypes.
2. Identifies every pod that is not selected by any policy (and is
   therefore open).
3. Applies a default-deny-all-ingress policy named
   default-deny-ingress to the namespace.
Use kubectl commands and jq or -o custom-columns where useful.

Then state how you would confirm the policy works from a test pod in
another namespace.
