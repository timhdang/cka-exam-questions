# CKA Hard Practice Set: Ingress, HTTPRoute, and Gateway API

Twelve runnable exercises on Ingress routing, TLS, path rewriting, and Gateway API resources (Gateway, HTTPRoute, ReferenceGrant). Each exercise has a **Setup** block that creates the broken state, a **Task**, and a **Check** block.

**Note on scope:** Ingress is core networking material for CKA. Gateway API may or may not be in your current exam curriculum, so check the current CKA curriculum before spending heavy time on Exercises 8 to 12.

**Lab rules**

- Use a disposable cluster. Never run these against a cluster you care about.
- Everything runs in the namespaces `ing-lab`, `gw-lab`, and `gw-backend`. The Reset block deletes them.
- Setup blocks create broken objects on purpose. Do not read ahead for solutions. Use `kubectl describe`, controller logs, and `curl -v` to diagnose.
- The test app is `registry.k8s.io/e2e-test-images/agnhost`. Its `netexec` mode serves `/hostname`, which returns the Pod name.

---

## Lab 0: Shared Setup

### 0a. Prerequisites

1. Install an Ingress controller. These exercises assume `ingress-nginx`, with the class named `nginx`.
2. Install the Gateway API CRDs and a Gateway controller that supports HTTPRoute, such as Envoy Gateway or Traefik. Confirm a GatewayClass exists:

```bash
kubectl get gatewayclass
```

3. Find the address you will test against, and export it:

```bash
export INGRESS_IP=<external IP or node IP of the ingress-nginx controller>
export INGRESS_PORT=<port for HTTP on that address, 80 or a NodePort>
export GW_IP=<address of the Gateway, from: kubectl -n gw-lab get gateway lab-gw -o jsonpath='{.status.addresses[0].value}'>
export GW_PORT=<port of the Gateway listener>
```

### 0b. Namespaces and Shared Backends

```bash
kubectl create namespace ing-lab
kubectl create namespace gw-lab
kubectl create namespace gw-backend
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 2
  selector:
    matchLabels: {app: app}
  template:
    metadata:
      labels: {app: app}
    spec:
      containers:
      - name: app
        image: registry.k8s.io/e2e-test-images/agnhost:2.45
        args: ["netexec", "--http-port=8080"]
        ports: [{containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  selector: {app: app}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
```

Test the Ingress path from your workstation with:

```bash
curl -s -m 3 -H "Host: <hostname>" http://$INGRESS_IP:$INGRESS_PORT/<path>
```

---

## Exercise 1: Host Header Mismatch

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-host
spec:
  ingressClassName: nginx
  rules:
  - host: app.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
```

**Task:** Requests with `Host: app.lab.local` return 404 from the controller. Find out why the rule does not match the request, then fix it so the request reaches the `app` Service. The hostname `app.lab.local` must stay in the Ingress.

**Check**

```bash
curl -s -m 3 -H "Host: app.lab.local" http://$INGRESS_IP:$INGRESS_PORT/hostname && echo PASS
```

---

## Exercise 2: Wrong Backend Port

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-port
spec:
  ingressClassName: nginx
  rules:
  - host: port.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 8080}
MANIFEST
```

**Task:** Requests to `port.lab.local` return a 503 from the controller. Find the port the backend Service exposes and fix the Ingress.

**Check**

```bash
curl -s -m 3 -H "Host: port.lab.local" http://$INGRESS_IP:$INGRESS_PORT/hostname && echo PASS
```

---

## Exercise 3: pathType Exact Versus Prefix

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-path
spec:
  ingressClassName: nginx
  rules:
  - host: path.lab.local
    http:
      paths:
      - path: /api
        pathType: Exact
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
```

**Task:** `/api/hostname` returns 404, but `/api` alone should be the only exact match. Change the Ingress so that `/api` and everything beneath it reach the backend.

**Check**

```bash
curl -s -m 3 -H "Host: path.lab.local" http://$INGRESS_IP:$INGRESS_PORT/api/hostname && echo PASS
```

---

## Exercise 4: Ingress Ignored by the Controller

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-class
spec:
  ingressClassName: nginx-legacy
  rules:
  - host: class.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
```

**Task:** `class.lab.local` gets no response from the controller and the Ingress has no address. Find the mismatch and fix it without creating a new IngressClass.

**Check**

```bash
curl -s -m 3 -H "Host: class.lab.local" http://$INGRESS_IP:$INGRESS_PORT/hostname && echo PASS
```

---

## Exercise 5: Path Rewrite

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-rewrite
spec:
  ingressClassName: nginx
  rules:
  - host: rewrite.lab.local
    http:
      paths:
      - path: /legacy
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
```

**Task:** Requests to `rewrite.lab.local/legacy/hostname` must reach the backend as `/hostname`. Use the ingress-nginx regex and rewrite annotations so the `/legacy` prefix is removed.

**Check**

```bash
curl -s -m 3 -H "Host: rewrite.lab.local" http://$INGRESS_IP:$INGRESS_PORT/legacy/hostname && echo PASS
```

---

## Exercise 6: TLS Secret Name Typo

**Setup**

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 30 -subj "/CN=secure.lab.local" \
  -keyout /tmp/secure.key -out /tmp/secure.crt 2>/dev/null
kubectl -n ing-lab create secret tls secure-tls --cert=/tmp/secure.crt --key=/tmp/secure.key
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-tls
spec:
  ingressClassName: nginx
  tls:
  - hosts: [secure.lab.local]
    secretName: secure-tls-old
  rules:
  - host: secure.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
```

**Task:** HTTPS requests to `secure.lab.local` present the controller's default fake certificate instead of the one you created. Fix the Ingress so it uses the correct TLS secret.

**Check**

```bash
curl -sk -m 3 --resolve secure.lab.local:443:$INGRESS_IP https://secure.lab.local/hostname && echo PASS
echo | openssl s_client -connect $INGRESS_IP:443 -servername secure.lab.local 2>/dev/null | openssl x509 -noout -subject | grep -q secure.lab.local && echo PASS
```

---

## Exercise 7: Two Ingresses for the Same Host

**Setup**

```bash
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-root
spec:
  ingressClassName: nginx
  rules:
  - host: shop.lab.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app
            port: {number: 80}
MANIFEST
kubectl -n ing-lab apply -f - <<'MANIFEST'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shop-cart
spec:
  ingressClassName: nginx
  rules:
  - host: shop.lab.local
    http:
      paths:
      - path: /cart
        pathType: Prefix
        backend:
          service:
            name: cart
            port: {number: 80}
MANIFEST
```

(Create a second Service named `cart` that points at the `app` Deployment, the same way as Lab 0b, before you test.)

**Task:** Requests to `shop.lab.local/cart/hostname` return the root backend's response, not the `cart` Service's response. Figure out which Ingress controller behavior causes this and fix it so `/cart` routes to `cart` while `/` still routes to `app`.

**Check**

```bash
curl -s -m 3 -H "Host: shop.lab.local" http://$INGRESS_IP:$INGRESS_PORT/cart/hostname && echo PASS
```

---

## Exercise 8: Gateway Listener Hostname Mismatch

**Setup**

```bash
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: lab-gw
spec:
  gatewayClassName: <your-gateway-class>
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: gw.lab.local
    allowedRoutes:
      namespaces:
        from: All
MANIFEST
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
spec:
  parentRefs:
  - name: lab-gw
  hostnames: [web.lab.local]
  rules:
  - backendRefs:
    - name: app
      namespace: ing-lab
      port: 80
MANIFEST
```

(Replace `<your-gateway-class>` with the GatewayClass name you found in Lab 0a. The `app` Service lives in `ing-lab`, so this route also references a cross-namespace backend. Exercise 9 explains how to allow it. For this exercise, ignore that part of the status.)

**Task:** The HTTPRoute is not attached to the Gateway. Check the route's `status.parents` condition and the listener's hostname. Fix the route so it attaches.

**Check**

```bash
kubectl -n gw-lab get httproute app-route -o jsonpath='{.status.parents[0].conditions[?(@.type=="Accepted")].status}' | grep -q True && echo PASS || echo FAIL
```

---

## Exercise 9: Cross-Namespace Backend Without ReferenceGrant

**Setup**

```bash
kubectl -n gw-backend apply -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels: {app: backend}
  template:
    metadata:
      labels: {app: backend}
    spec:
      containers:
      - name: backend
        image: registry.k8s.io/e2e-test-images/agnhost:2.45
        args: ["netexec", "--http-port=8080"]
        ports: [{containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector: {app: backend}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend-route
spec:
  parentRefs:
  - name: lab-gw
  rules:
  - matches:
    - path: {type: PathPrefix, value: /backend}
    backendRefs:
    - name: backend
      namespace: gw-backend
      port: 80
MANIFEST
```

**Task:** The `backend-route` HTTPRoute shows `ResolvedRefs=False`. Allow only this route to reference the `backend` Service in `gw-backend`, and nothing else. Use the Gateway API mechanism designed for cross-namespace references.

**Check**

```bash
kubectl -n gw-lab get httproute backend-route -o jsonpath='{.status.parents[0].conditions[?(@.type=="ResolvedRefs")].status}' | grep -q True && echo PASS || echo FAIL
```

---

## Exercise 10: Weighted Traffic Split

**Setup**

```bash
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v1
spec:
  replicas: 1
  selector:
    matchLabels: {app: app-v1}
  template:
    metadata:
      labels: {app: app-v1}
    spec:
      containers:
      - name: app
        image: registry.k8s.io/e2e-test-images/agnhost:2.45
        args: ["netexec", "--http-port=8080"]
        ports: [{containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata:
  name: app-v1
spec:
  selector: {app: app-v1}
  ports:
  - port: 80
    targetPort: 8080
MANIFEST
```

Create `app-v2` the same way with the label `app-v2`, and a Service named `app-v2`.

**Task:** Create an HTTPRoute named `split` on the `lab-gw` Gateway that sends about 90 percent of traffic to `app-v1` and 10 percent to `app-v2`, using weights on the backend references. Requests to `/split` should be served.

**Check**

```bash
kubectl -n gw-lab get httproute split -o jsonpath='{.spec.rules[0].backendRefs[*].weight}' | grep -q '90' && echo PASS || echo FAIL
for i in $(seq 1 50); do curl -s -m 2 http://$GW_IP:$GW_PORT/split/hostname; echo; done | sort | uniq -c
# expect: a mix of app-v1 and app-v2 Pod names, with app-v1 roughly 9 times as often
```

---

## Exercise 11: Header-Based Routing

**Setup**

```bash
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: header-route
spec:
  parentRefs:
  - name: lab-gw
  rules:
  - matches:
    - path: {type: PathPrefix, value: /hdr}
    backendRefs:
    - name: app-v1
      port: 80
MANIFEST
```

**Task:** Requests to `/hdr` that include the header `x-env: canary` must go to `app-v2`. All other requests to `/hdr` must still go to `app-v1`. Add a second rule with a header match. Order the rules so the more specific match wins.

**Check**

```bash
curl -s -m 2 -H "x-env: canary" http://$GW_IP:$GW_PORT/hdr/hostname | grep -q app-v2 && echo PASS || echo FAIL
curl -s -m 2 http://$GW_IP:$GW_PORT/hdr/hostname | grep -q app-v1 && echo PASS || echo FAIL
```

---

## Exercise 12: Redirect Filter

**Setup**

```bash
kubectl -n gw-lab apply -f - <<'MANIFEST'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: old-path
spec:
  parentRefs:
  - name: lab-gw
  rules:
  - matches:
    - path: {type: PathPrefix, value: /old}
    backendRefs:
    - name: app-v1
      port: 80
MANIFEST
```

**Task:** Requests to `/old` must return a permanent redirect (HTTP 301) to `/new`, without ever reaching a backend. Replace the backend rule with a RequestRedirect filter. Keep the route name `old-path`.

**Check**

```bash
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' http://$GW_IP:$GW_PORT/old
# expect: 301 with a redirect URL ending in /new
```

---

## Reset

```bash
kubectl delete namespace ing-lab gw-lab gw-backend --ignore-not-found
rm -f /tmp/secure.key /tmp/secure.crt
```
