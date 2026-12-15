# CKA Hard Practice Set: Services, NodePort, and EndpointSlices

Twelve runnable exercises on ClusterIP, NodePort, headless and ExternalName Services, and EndpointSlices. Each exercise has a **Setup** block that creates the broken state, a **Task**, and a **Check** block.

**Lab rules**

- Use a disposable cluster. Never run these against a cluster you care about.
- Everything runs in the namespace `svc-lab`. The Reset block at the end deletes it.
- Setup blocks create broken objects on purpose. Do not read ahead for solutions. Use `kubectl describe`, `kubectl get endpointslices`, and `kubectl logs` to diagnose.
- The test app is `registry.k8s.io/e2e-test-images/agnhost`. Its `netexec` mode serves `/hostname`, which returns the Pod name, so you can see which backend answered.

---

## Lab 0: Shared Setup

Run this once before starting Exercise 1.

```bash
kubectl create namespace svc-lab
kubectl -n svc-lab run client --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl -n svc-lab wait --for=condition=Ready pod/client --timeout=60s
```

Test from the client Pod with:

```bash
kubectl -n svc-lab exec client -- wget -qO- -T2 http://<service-name>:<port>/hostname
```

---

## Exercise 1: Selector Mismatch

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: {app: web-v2}
  template:
    metadata:
      labels: {app: web-v2}
    spec:
      containers:
      - name: web
        image: registry.k8s.io/e2e-test-images/agnhost:2.45
        args: ["netexec", "--http-port=8080"]
        ports: [{containerPort: 8080, name: http}]
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports:
  - port: 80
    targetPort: http
MANIFEST
```

**Task:** Requests to `web:80` currently fail. Make the Service route to the web Pods without changing the Deployment's labels.

**Check**

```bash
kubectl -n svc-lab get endpointslices -l kubernetes.io/service-name=web -o jsonpath='{.items[*].endpoints[*].addresses}' | grep -q . && echo PASS || echo FAIL
kubectl -n svc-lab exec client -- wget -qO- -T2 http://web:80/hostname && echo PASS
```

---

## Exercise 2: Wrong targetPort

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-port
spec:
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: 9090
MANIFEST
```

**Task:** Connections to `web-port:80` are refused. Find the port the Pods actually listen on and fix the Service. Do not change the Deployment.

**Check**

```bash
kubectl -n svc-lab exec client -- wget -qO- -T2 http://web-port:80/hostname && echo PASS
```

---

## Exercise 3: Named targetPort Mismatch

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-named
spec:
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: web
MANIFEST
```

**Task:** `web-named` has no working backends even though the selector matches. Work out why the named target port does not resolve, then fix it so traffic reaches the Pods.

**Check**

```bash
kubectl -n svc-lab get endpointslices -l kubernetes.io/service-name=web-named -o jsonpath='{.items[*].endpoints[*].addresses}' | grep -q . && echo PASS || echo FAIL
```

---

## Exercise 4: Multi-Port Service Rejected

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-multi
spec:
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: 8080
  - port: 443
    targetPort: 8443
MANIFEST
```

**Task:** The apply above fails. Fix the manifest so both ports are kept and the Service is created.

**Check**

```bash
kubectl -n svc-lab get service web-multi -o jsonpath='{.spec.ports[*].name}' | wc -w | grep -q 2 && echo PASS || echo FAIL
```

---

## Exercise 5: NodePort Out of Range

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-np
spec:
  type: NodePort
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 80
MANIFEST
```

**Task:** The apply fails. Create the NodePort Service on port `30080` instead.

**Check**

```bash
kubectl -n svc-lab get service web-np -o jsonpath='{.spec.ports[0].nodePort}' | grep -q 30080 && echo PASS || echo FAIL
```

---

## Exercise 6: Expose an Existing Service on NodePort

**Setup**

```bash
kubectl -n svc-lab create service clusterip web-expose --tcp=80:8080
kubectl -n svc-lab patch service web-expose -p '{"spec":{"selector":{"app":"web-v2"}}}'
```

**Task:** `web-expose` should be reachable from outside the cluster on port `30081` of any node. Change its type without changing its ClusterIP.

**Check**

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s -m 3 http://$NODE_IP:30081/hostname && echo PASS
```

---

## Exercise 7: Headless Service Returns No Records

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  selector: {app: web}
  ports:
  - port: 8080
MANIFEST
```

**Task:** DNS for `web-headless` returns no addresses. Fix the Service so DNS returns the IP address of each ready backend Pod.

**Check**

```bash
kubectl -n svc-lab exec client -- nslookup web-headless | grep -c 'Address' | grep -qv '^0$' && echo PASS || echo FAIL
```

---

## Exercise 8: Readiness Hides the Endpoint

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 2
  selector:
    matchLabels: {app: api}
  template:
    metadata:
      labels: {app: api}
    spec:
      containers:
      - name: api
        image: registry.k8s.io/e2e-test-images/agnhost:2.45
        args: ["netexec", "--http-port=8080"]
        ports: [{containerPort: 8080}]
        readinessProbe:
          httpGet: {path: /does-not-exist, port: 8080}
          periodSeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
```

**Task:** The `api` Service has zero ready endpoints. Work out what the EndpointSlice is telling you, then fix the cause. Do not change the Service.

**Check**

```bash
kubectl -n svc-lab get endpointslices -l kubernetes.io/service-name=api -o jsonpath='{.items[*].endpoints[*].conditions.ready}' | grep -q true && echo PASS || echo FAIL
```

---

## Exercise 9: Service Without Selector and a Manual EndpointSlice

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  ports:
  - name: postgres
    port: 5432
    targetPort: 5432
MANIFEST
```

**Task:** `external-db` has no selector, so no endpoints are created automatically. Create an EndpointSlice so that `external-db:5432` forwards to the external address `10.99.0.10:5432`. Use the label that links an EndpointSlice to its Service. The port name in the slice must match the Service's port name.

**Check**

```bash
kubectl -n svc-lab get endpointslices -l kubernetes.io/service-name=external-db -o jsonpath='{.items[0].endpoints[0].addresses[0]}' | grep -q 10.99.0.10 && echo PASS || echo FAIL
```

---

## Exercise 10: ExternalName Service Across Namespaces

**Setup**

```bash
kubectl create namespace svc-lab-other
kubectl -n svc-lab-other apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: {app: api}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
```

**Task:** Pods in `svc-lab` must reach the `api` Service in `svc-lab-other` by the short name `api`. Create an ExternalName Service in `svc-lab` that points to `api.svc-lab-other.svc.cluster.local`.

**Check**

```bash
kubectl -n svc-lab exec client -- nslookup api | grep -q 'svc-lab-other' && echo PASS || echo FAIL
```

---

## Exercise 11: Change Type Without Changing ClusterIP

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-type
spec:
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
kubectl -n svc-lab get service web-type -o jsonpath='{.spec.clusterIP}' > /tmp/web-type-ip.txt
```

**Task:** Change `web-type` to NodePort on port `30082`. Its ClusterIP must stay the same as the value saved in `/tmp/web-type-ip.txt`.

**Check**

```bash
[ "$(kubectl -n svc-lab get service web-type -o jsonpath='{.spec.clusterIP}')" = "$(cat /tmp/web-type-ip.txt)" ] && \
kubectl -n svc-lab get service web-type -o jsonpath='{.spec.type} {.spec.ports[0].nodePort}' | grep -q 'NodePort 30082' && echo PASS || echo FAIL
```

---

## Exercise 12: Session Affinity

**Setup**

```bash
kubectl -n svc-lab apply -f - <<'MANIFEST'
apiVersion: v1
kind: Service
metadata:
  name: web-sticky
spec:
  selector: {app: web-v2}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
```

**Task:** Requests from the `client` Pod to `web-sticky` should keep reaching the same backend. Enable client-IP session affinity with a timeout of 300 seconds.

**Check**

```bash
kubectl -n svc-lab get service web-sticky -o jsonpath='{.spec.sessionAffinity} {.spec.sessionAffinityConfig.clientIP.timeoutSeconds}' | grep -q 'ClientIP 300' && echo PASS || echo FAIL
for i in 1 2 3 4 5; do kubectl -n svc-lab exec client -- wget -qO- -T2 http://web-sticky:80/hostname; echo; done | sort -u | wc -l | grep -q '^1$' && echo PASS || echo FAIL
```

---

## Reset

```bash
kubectl delete namespace svc-lab svc-lab-other --ignore-not-found
rm -f /tmp/web-type-ip.txt
```
