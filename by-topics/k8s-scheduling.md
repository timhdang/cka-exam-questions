# Kubernetes Scheduling Practice Set

18 hard questions covering the kube-scheduler and the rules that control where pods run: node selection, affinity, topology spread, taints and tolerations, priority and preemption, resource requests, drains, and debugging.

**Assumptions:** a multi-node cluster (at least 3 worker nodes) with the default kube-scheduler. Label and taint nodes as each question requires. Try each question before moving on. Every question ends with a **Verify** line.

## Table of Contents

- [Q1: Required node affinity with OR logic](#q1-required-node-affinity-with-or-logic)
- [Q2: Preferred affinity weights](#q2-preferred-affinity-weights)
- [Q3: Pod anti-affinity for spreading](#q3-pod-anti-affinity-for-spreading)
- [Q4: Pod affinity for co-location](#q4-pod-affinity-for-co-location)
- [Q5: Topology spread constraints](#q5-topology-spread-constraints)
- [Q6: Spread constraints with unsatisfiable behavior](#q6-spread-constraints-with-unsatisfiable-behavior)
- [Q7: Taints with NoSchedule and tolerations](#q7-taints-with-noschedule-and-tolerations)
- [Q8: NoExecute eviction with tolerationSeconds](#q8-noexecute-eviction-with-tolerationseconds)
- [Q9: Tolerating all taints for a DaemonSet](#q9-tolerating-all-taints-for-a-daemonset)
- [Q10: Priority classes and preemption](#q10-priority-classes-and-preemption)
- [Q11: Requests versus limits in scheduling](#q11-requests-versus-limits-in-scheduling)
- [Q12: Diagnosing a Pending pod](#q12-diagnosing-a-pending-pod)
- [Q13: Cordon and drain with a PodDisruptionBudget](#q13-cordon-and-drain-with-a-poddisruptionbudget)
- [Q14: nodeName bypasses the scheduler](#q14-nodename-bypasses-the-scheduler)
- [Q15: Running a second scheduler](#q15-running-a-second-scheduler)
- [Q16: Static pods](#q16-static-pods)
- [Q17: Scheduling gates](#q17-scheduling-gates)
- [Q18: Combining affinity, spread, and taints](#q18-combining-affinity-spread-and-taints)

---

## Q1: Required node affinity with OR logic

Create a Deployment `ingest` with 3 replicas. Its pods must run only on nodes labeled `disktype=ssd` **or** `disktype=nvme`, and must not run on a node labeled `maintenance=true`. Use `requiredDuringSchedulingIgnoredDuringExecution` and explain how `nodeSelectorTerms` and `matchExpressions` combine.

**Verify:** `kubectl get pods -l app=ingest -o wide` shows every pod on a node with one of the allowed labels, and none on a `maintenance=true` node.

---

## Q2: Preferred affinity weights

Deployment `cache` (3 replicas) should prefer nodes in zone `us-east-1a` with weight 80, and prefer nodes with `cpu=high` with weight 20. Both are soft preferences. Write the affinity block, then explain which node wins when a node has the zone label but not the CPU label, and which wins when only the CPU label is present.

**Verify:** `kubectl describe pod -l app=cache` shows the pods scheduled, and `kubectl get pods -l app=cache -o wide` shows the zone-matching nodes chosen when capacity allows.

---

## Q3: Pod anti-affinity for spreading

Deployment `api` (4 replicas) must never place two replicas on the same node. Use required pod anti-affinity with `topologyKey: kubernetes.io/hostname`. Then scale to 6 replicas and explain what happens to the extra pods on a 4-node cluster.

**Verify:** `kubectl get pods -l app=api -o wide` shows no two pods on the same node, and `kubectl describe pod <pending-pod>` shows a `didn't match pod anti-affinity rules` event after scaling to 6.

---

## Q4: Pod affinity for co-location

Deployment `web` must schedule only on nodes that already run a pod labeled `app=redis`, using `topologyKey: kubernetes.io/hostname`. Write the affinity block and explain what happens if no node currently runs a `redis` pod.

**Verify:** `kubectl get pods -o wide -l app=web` shows every `web` pod on a node that also has an `app=redis` pod.

---

## Q5: Topology spread constraints

Deployment `frontend` (6 replicas) should spread evenly across zones using label `topology.kubernetes.io/zone` with `maxSkew: 1`. Use `whenUnsatisfiable: DoNotSchedule`, then explain how `maxSkew` is calculated.

**Verify:** `kubectl get pods -l app=frontend -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName` plus a node-to-zone lookup shows each zone's pod count differs by at most 1.

---

## Q6: Spread constraints with unsatisfiable behavior

Repeat Q5 but with `whenUnsatisfiable: ScheduleAnyway` and a second constraint spreading across hostnames with `maxSkew: 2`. Explain why `ScheduleAnyway` changes the failure mode, and what the scheduler does with the pod when constraints cannot be met.

**Verify:** Cordon all nodes in one zone with `kubectl cordon`, scale `frontend` to 8, and confirm with `kubectl get pods -l app=frontend` that all pods are Running rather than Pending.

---

## Q7: Taints with NoSchedule and tolerations

Taint node `worker-2` with `dedicated=gpu:NoSchedule`. Create a Deployment `trainer` that must run on that node, and a Deployment `web` that must not. Write the toleration for `trainer` and explain why a toleration alone does not guarantee placement on `worker-2`.

**Verify:** `kubectl get pods -o wide` shows `trainer` pods on `worker-2` only if the node selector is also set, and no `web` pods on `worker-2`.

---

## Q8: NoExecute eviction with tolerationSeconds

Taint node `worker-3` with `maintenance=true:NoExecute`. Deployment `logger` must tolerate this taint for exactly 120 seconds, then be evicted. Write the toleration, then explain the difference between `NoSchedule` and `NoExecute` for pods already running on the node.

**Verify:** `kubectl get pods -o wide | grep worker-3` shows `logger` pods present immediately after tainting, and gone roughly 120 seconds later.

---

## Q9: Tolerating all taints for a DaemonSet

A DaemonSet `node-exporter` must run on every node, including control-plane and tainted nodes. Write the tolerations block, then explain why an empty `key` with `operator: Exists` matches every taint.

**Verify:** `kubectl get pods -n monitoring -l app=node-exporter -o wide` shows one pod on every node, including tainted ones.

---

## Q10: Priority classes and preemption

Create a PriorityClass `critical-batch` with value `100000`. Fill the cluster with low-priority pods, then deploy a pod using this class. Explain how preemption chooses victims, and what `preemptionPolicy: Never` changes.

**Verify:** `kubectl get pods -o wide` shows a low-priority pod evicted to make room, and `kubectl describe pod <critical-pod>` shows a `Preempted` event for the victim.

---

## Q11: Requests versus limits in scheduling

A pod requests `cpu: 2` and limits `cpu: 4`. Explain which value the scheduler uses for placement, then create a case where the pod stays Pending even though the node's actual CPU usage is low.

**Verify:** `kubectl describe node <node>` shows `Allocated resources` with requests, and `kubectl describe pod <pending-pod>` shows `Insufficient cpu` when requests exceed remaining allocatable CPU.

---

## Q12: Diagnosing a Pending pod

A Deployment `report` has pods stuck in `Pending` after a node label change. Walk through the commands you would run in order to find the scheduling reason, and list which event text tells you about affinity, taints, and resources.

**Verify:** `kubectl describe pod <pending-pod>` shows an event starting with `0/N nodes are available`, and the reason text identifies the failing predicate.

---

## Q13: Cordon and drain with a PodDisruptionBudget

Node `worker-1` must be drained for maintenance. Deployment `payments` (3 replicas) has a PodDisruptionBudget with `minAvailable: 2`. Describe the drain command you would run, then explain what happens if the PDB would be violated, and when `--disable-eviction` would be dangerous.

**Verify:** `kubectl get nodes` shows `worker-1` as `SchedulingDisabled` after cordon, and `kubectl get pdb payments-pdb` shows `ALLOWED DISRUPTIONS` at 1 before the drain.

---

## Q14: nodeName bypasses the scheduler

Create a pod `direct` with `nodeName: worker-2` set manually. Explain what the scheduler does with this pod, what happens if `worker-2` lacks enough CPU, and why this bypasses taints and affinity rules.

**Verify:** `kubectl get pod direct -o wide` shows `worker-2`, and `kubectl describe pod direct` shows no `Scheduled` event from `default-scheduler`.

---

## Q15: Running a second scheduler

Deploy a custom scheduler named `gpu-scheduler` and create a pod that uses it through `schedulerName`. Explain what happens if the scheduler named in the pod does not exist.

**Verify:** `kubectl get pod <pod> -o wide` stays Pending when `gpu-scheduler` is not running, then shows a node after you deploy it, and `kubectl describe pod <pod>` names `gpu-scheduler` in the Scheduled event.

---

## Q16: Static pods

On `worker-3`, create a static pod `static-web` by placing a manifest in the kubelet's static pod directory. Explain how the kubelet schedules static pods without the kube-scheduler, and what happens if you try to delete the mirror pod through the API.

**Verify:** `kubectl get pods -A -o wide | grep static-web` shows the mirror pod with the node name suffix, and `kubectl delete pod static-web-worker-3` recreates it.

---

## Q17: Scheduling gates

Create a pod `gated` with a `schedulingGates` entry named `wait-for-quota`. Explain what the scheduler does with the pod while the gate exists, then remove the gate so the pod can be scheduled.

**Verify:** `kubectl get pod gated` shows `SchedulingGated` before the change, and `kubectl get pod gated -o wide` shows a node after the gate is removed.

---

## Q18: Combining affinity, spread, and taints

A cluster has three zones. Deployment `checkout` (6 replicas) must run only on nodes labeled `tier=app`, spread evenly across zones with `maxSkew: 1`, and must tolerate `dedicated=app:NoSchedule`. Write the complete pod template spec, then explain which rule the scheduler evaluates first and why one wrong label breaks the whole deployment.

**Verify:** `kubectl get pods -l app=checkout -o wide` shows all 6 pods Running on `tier=app` nodes, with zone counts differing by at most 1.
