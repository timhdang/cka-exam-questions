# CKA Advanced Scenario Practice Set

**Level:** Advanced CKA\
**Format:** Hands-on, performance-based scenarios\
**Purpose:** Extend existing CKA study notes and practice tasks with
troubleshooting, multi-concept configuration, and verification
exercises.

## Practice Rules

-   Complete one scenario at a time.
-   Do not use hints or solutions unless requested.
-   Use imperative `kubectl` commands where practical.
-   Use YAML for resources that are not practical to create
    imperatively.
-   Do not delete and recreate existing resources when the task asks you
    to modify them.
-   Verify actual cluster state after every change.
-   No editor requirement: use any command-line editing method you are
    comfortable with.
-   Treat the challenge questions as follow-up checks of your
    understanding.

------------------------------------------------------------------------

# Part 1 --- Workloads and Scheduling

## 1. Pod Affinity, Anti-Affinity and Topology Spread

A cluster has three worker nodes:

  Node       Zone
  ---------- ------------
  worker-1   us-west-1a
  worker-2   us-west-1a
  worker-3   us-west-1b

Create Deployment `frontend` in namespace `production` with 3 replicas.

Requirements:

1.  Use image `nginx:1.25`.
2.  All Pods must run in zone `us-west-1a`.
3.  Pods must not run on the same node as another `frontend` Pod.
4.  Use required node affinity for the zone requirement.
5.  Use required pod anti-affinity based on `kubernetes.io/hostname`.
6.  Verify the scheduling distribution.

**Challenge:** What happens if only two eligible nodes exist? Explain
why the third Pod remains Pending.

## 2. Resource Requests, Limits and HPA

Namespace `apps` contains Deployment `api` with two replicas.

Configure it with:

1.  Image `nginx:1.25`.
2.  CPU request: `100m`.
3.  CPU limit: `500m`.
4.  Memory request: `128Mi`.
5.  Memory limit: `256Mi`.
6.  Create an HPA named `api-hpa`.
7.  Minimum replicas: 2.
8.  Maximum replicas: 6.
9.  Target CPU utilization: 60%.

Verify the HPA configuration and resource requests.

**Challenge:** The HPA displays `unknown` CPU utilization. Troubleshoot
the issue without deleting the Deployment or HPA.

## 3. PodDisruptionBudget and Node Maintenance

Namespace `production` contains Deployment `payment-api` with 3
replicas.

Requirements:

1.  Create a PDB named `payment-pdb`.
2.  Set `minAvailable: 2`.
3.  Drain worker-2.
4.  Observe whether Kubernetes permits the eviction.
5.  Verify the PDB status.
6.  Restore worker-2 to schedulable status.

**Challenge:** What happens if you change the Deployment to only 1
replica while the PDB still requires 2 available Pods?

------------------------------------------------------------------------

# Part 2 --- Services and Networking

## 4. Service with Incorrect Endpoints

Namespace `backend` contains:

-   Deployment `api`, 3 replicas.
-   Service `api-service`, port 80, targetPort 8080.

However, the Service has no endpoints.

Requirements:

1.  Identify why the Service has no endpoints.
2.  Fix the Service without recreating the Deployment.
3.  Verify EndpointSlices.
4.  Verify connectivity from another Pod.

**Challenge:** The Pods are Running and Ready, but the Service still has
no endpoints. Investigate the selector and Pod labels.

## 5. Advanced NetworkPolicy: Ingress and Egress

Namespace `payments` contains:

-   `frontend` Pods labelled `app=frontend`.
-   `api` Pods labelled `app=api`.
-   `database` Pods labelled `app=db`.

Create NetworkPolicies with these requirements:

1.  Database accepts TCP 5432 only from API Pods.
2.  API accepts TCP 8080 only from frontend Pods.
3.  API can connect to the database on TCP 5432.
4.  Frontend can connect to API on TCP 8080.
5.  All three workloads must retain DNS access to CoreDNS.
6.  Database cannot initiate connections to frontend or API.

Verify the connectivity matrix.

  Source     Destination   Expected
  ---------- ------------- ----------
  frontend   API:8080      Allow
  frontend   DB:5432       Deny
  API        DB:5432       Allow
  API        frontend      Deny
  DB         API           Deny
  All        CoreDNS:53    Allow

**Challenge:** Explain why allowing ingress on the database does not
automatically allow API egress.

## 6. CoreDNS and Service Discovery Troubleshooting

A cluster has these symptoms:

-   Pods can communicate using Pod IPs.
-   External DNS names resolve successfully.
-   Kubernetes Service names fail to resolve.
-   CoreDNS Pods are Running.

Requirements:

1.  Inspect the CoreDNS configuration.
2.  Identify the missing or incorrect DNS configuration.
3.  Fix the Corefile while preserving existing forwarding rules.
4.  Verify short-name resolution.
5.  Verify fully qualified Service DNS resolution.

**Challenge:** Explain the difference between:

``` text
api-service
api-service.payments
api-service.payments.svc.cluster.local
```

------------------------------------------------------------------------

# Part 3 --- Storage

## 7. PVC Stuck in Pending

You are given:

-   PV `database-pv`: 5Gi, RWO, StorageClass `manual`.
-   PVC `database-pvc`: 10Gi, RWO, StorageClass `manual`.

The PVC remains Pending.

Requirements:

1.  Inspect the PV and PVC.
2.  Identify the binding problem.
3.  Correct the PVC or PV as appropriate.
4.  Verify the PVC reaches Bound.
5.  Do not delete and recreate the existing PV.

**Challenge:** What happens if the PV has `storageClassName: ""` while
the PVC omits `storageClassName`?

## 8. Storage Reclaim Policy and Recovery

A PVC named `app-data` was deleted. Its PV is now in `Released` status.

Requirements:

1.  Inspect the PV reclaim policy.
2.  Determine whether the underlying data is retained.
3.  Make the retained PV available for reuse.
4.  Verify that the PV can bind to a compatible new PVC.
5.  Preserve the existing data.

**Challenge:** Explain why a PV with `Retain` does not automatically
return to Available after its PVC is deleted.

------------------------------------------------------------------------

# Part 4 --- Cluster Administration and Troubleshooting

## 9. Broken Worker Node

Worker node `worker-2` is showing `NotReady`.

The following symptoms are reported:

-   Kubelet service is running.
-   Containerd is running.
-   Existing Pods are not responding.
-   New Pods remain Pending or fail to start.

Requirements:

1.  Inspect the node conditions.
2.  Check kubelet logs.
3.  Check container runtime health using `crictl`.
4.  Inspect CNI configuration and plugin status.
5.  Identify and correct the underlying problem.
6.  Verify the node returns to Ready.

**Challenge:** Explain how you distinguish a CNI failure from a
container runtime failure.

## 10. Broken Static Pod / Control Plane

The Kubernetes API server becomes unavailable after someone modifies a
control-plane manifest.

You have SSH access to the control-plane node.

Requirements:

1.  Inspect the static Pod manifests.
2.  Check the kubelet service.
3.  Inspect containers using `crictl`.
4.  Identify the broken control-plane component.
5.  Correct the manifest.
6.  Verify that the API server becomes available.

**Challenge:** Explain why deleting the API server Pod with
`kubectl delete pod` does not permanently remove it.

## 11. Certificate Expiration and API Access

The cluster administrator reports that Kubernetes API requests are
failing with TLS certificate errors.

Requirements:

1.  Inspect kubeadm certificate expiration.
2.  Identify expired certificates.
3.  Renew the required certificates.
4.  Restart affected control-plane components as appropriate.
5.  Verify API connectivity.

**Challenge:** Explain the difference between renewing a certificate and
replacing the cluster CA.

## 12. Deployment Rollout and Readiness Troubleshooting

Deployment `web` in namespace `production` has 3 replicas.

Symptoms:

-   Only 1 Pod is Ready.
-   Two Pods are Running but not Ready.
-   Service `web-service` has only one endpoint.
-   Deployment rollout is stuck.

Requirements:

1.  Inspect Deployment and ReplicaSet status.
2.  Inspect Pod events and readiness probes.
3.  Identify the readiness problem.
4.  Correct the Deployment without deleting it.
5.  Verify all three replicas become Ready.
6.  Verify Service endpoints contain all three Pods.

**Challenge:** Explain why a Running Pod does not necessarily appear in
a Service's endpoints.

------------------------------------------------------------------------

# Practice Tracking

Record your result after completing each scenario.

    \# Scenario                         Attempted   Completed   Needed hints   Review
  ---- -------------------------------- ----------- ----------- -------------- --------
     1 Pod affinity and anti-affinity   \[ \]       \[ \]       \[ \]          \[ \]
     2 Resources and HPA                \[ \]       \[ \]       \[ \]          \[ \]
     3 PDB and node maintenance         \[ \]       \[ \]       \[ \]          \[ \]
     4 Service endpoints                \[ \]       \[ \]       \[ \]          \[ \]
     5 Advanced NetworkPolicy           \[ \]       \[ \]       \[ \]          \[ \]
     6 CoreDNS troubleshooting          \[ \]       \[ \]       \[ \]          \[ \]
     7 PVC Pending                      \[ \]       \[ \]       \[ \]          \[ \]
     8 PV reclaim and recovery          \[ \]       \[ \]       \[ \]          \[ \]
     9 Broken worker node               \[ \]       \[ \]       \[ \]          \[ \]
    10 Static Pod and control plane     \[ \]       \[ \]       \[ \]          \[ \]
    11 Certificate expiration           \[ \]       \[ \]       \[ \]          \[ \]
    12 Rollout and readiness            \[ \]       \[ \]       \[ \]          \[ \]

## Recommended Practice Method

1.  Start with Advanced CKA difficulty.
2.  Complete one scenario at a time.
3.  Attempt each task without hints first.
4.  Verify every requirement, not just successful command execution.
5.  Review mistakes and repeat failed scenarios.
6.  Once comfortable, combine two or three concepts into timed
    troubleshooting exercises.

**Important:** These are original practice scenarios designed around the
topics in your existing study materials. They are not official CNCF exam
questions. Check the Kubernetes version and available APIs in your
practice cluster before attempting version-dependent tasks.
