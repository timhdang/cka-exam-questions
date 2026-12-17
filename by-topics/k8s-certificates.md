# Kubernetes Certificates Practice Set

18 questions covering the certificates that hold a Kubernetes cluster together: the API server, kubelet, etcd, the CSR API, kubeconfig files, expiry checks, renewal, and inspection with `openssl`.

**Assumptions:** a kubeadm-built cluster (v1.28 or later) with control-plane access over SSH. Certificates live in `/etc/kubernetes/pki` unless a question says otherwise. Try each question before moving on. Every question ends with a **Verify** line.

## Table of Contents

- [Q1: Map the PKI directory](#q1-map-the-pki-directory)
- [Q2: Inspect the API server serving certificate](#q2-inspect-the-api-server-serving-certificate)
- [Q3: Check certificate expiry](#q3-check-certificate-expiry)
- [Q4: Verify a leaf certificate against the CA](#q4-verify-a-leaf-certificate-against-the-ca)
- [Q5: Find the SANs the API server accepts](#q5-find-the-sans-the-api-server-accepts)
- [Q6: Add a SAN to the API server certificate](#q6-add-a-san-to-the-api-server-certificate)
- [Q7: Inspect a kubeconfig's embedded client certificate](#q7-inspect-a-kubeconfigs-embedded-client-certificate)
- [Q8: Create a user certificate with openssl](#q8-create-a-user-certificate-with-openssl)
- [Q9: Grant the user access through the CSR API](#q9-grant-the-user-access-through-the-csr-api)
- [Q10: Approve and sign a CSR](#q10-approve-and-sign-a-csr)
- [Q11: Kubelet client and server certificates](#q11-kubelet-client-and-server-certificates)
- [Q12: Kubelet certificate rotation](#q12-kubelet-certificate-rotation)
- [Q13: Renew control-plane certificates](#q13-renew-control-plane-certificates)
- [Q14: etcd peer and server certificates](#q14-etcd-peer-and-server-certificates)
- [Q15: Service account signing keys](#q15-service-account-signing-keys)
- [Q16: Diagnose an expired certificate](#q16-diagnose-an-expired-certificate)
- [Q17: Certificate-authority-data mismatch](#q17-certificate-authority-data-mismatch)
- [Q18: Rotate the cluster CA](#q18-rotate-the-cluster-ca)

---

## Q1: Map the PKI directory

List every certificate and key under `/etc/kubernetes/pki`, and state which CA signs the API server serving certificate, the kubelet client certificate, and the etcd peer certificate. Identify which files belong to the cluster CA and which belong to the etcd CA.

**Verify:** `sudo find /etc/kubernetes/pki -name "*.crt" -exec openssl x509 -noout -subject -issuer -in {} \;` prints a subject and issuer line for every certificate, and the issuers match the CA names you wrote down.

---

## Q2: Inspect the API server serving certificate

Read the API server serving certificate at `/etc/kubernetes/pki/apiserver.crt`. Report its subject, issuer, validity dates, and the Subject Alternative Names. Explain why the SANs matter for clients that connect by IP or by DNS name.

**Verify:** `sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text | grep -A1 "Subject Alternative Name"` prints the SAN list.

---

## Q3: Check certificate expiry

Use kubeadm to report expiry dates for every control-plane certificate. Identify the earliest expiry, and explain why kubeadm does not show the CA expiry in the same table as the leaf certificates.

**Verify:** `sudo kubeadm certs check-expiration` prints a table with a `RESIDUAL TIME` column for each certificate, and the CA section lists the CA expiry separately.

---

## Q4: Verify a leaf certificate against the CA

Confirm that `apiserver.crt` was signed by `ca.crt` using `openssl verify`. Then explain what the command checks, and what error appears if you verify it against the etcd CA instead.

**Verify:** `sudo openssl verify -CAfile /etc/kubernetes/pki/ca.crt /etc/kubernetes/pki/apiserver.crt` prints `OK`, and the same command with `etcd/ca.crt` prints an error.

---

## Q5: Find the SANs the API server accepts

Find every DNS name and IP address the API server certificate accepts, including the in-cluster `kubernetes.default.svc` names and the service ClusterIP. Explain which one a pod uses when it reads `KUBERNETES_SERVICE_HOST`.

**Verify:** `sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -ext subjectAltName` lists `kubernetes.default`, `kubernetes.default.svc`, and the ClusterIP, and the ClusterIP matches `kubectl get svc kubernetes -o jsonpath='{.spec.clusterIP}'`.

---

## Q6: Add a SAN to the API server certificate

A load balancer at `api.example.internal` (IP `10.0.0.100`) now fronts the API server, and clients get a TLS error. Add both the DNS name and the IP as SANs using kubeadm's `apiServer.certSANs` setting, then regenerate the certificate.

**Verify:** `sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -ext subjectAltName` includes `api.example.internal` and `10.0.0.100`, and `curl -k https://api.example.internal:6443/healthz` returns `ok` without a name mismatch error.

---

## Q7: Inspect a kubeconfig's embedded client certificate

Extract the client certificate embedded in `/etc/kubernetes/admin.conf`, decode it, and report its subject. Explain what the subject's `CN` and `O` fields mean for RBAC.

**Verify:** `grep client-certificate-data /etc/kubernetes/admin.conf | awk '{print $2}' | base64 -d | openssl x509 -noout -subject` prints `O = system:masters` and `CN = kubernetes-admin`.

---

## Q8: Create a user certificate with openssl

Create a private key and a CSR for user `alice` in group `developers` using openssl. Use 2048-bit RSA, and set `CN` and `O` correctly. Keep the key on the local machine and send only the CSR to the cluster.

**Verify:** `openssl req -in alice.csr -noout -subject` prints `subject=O = developers, CN = alice`.

---

## Q9: Grant the user access through the CSR API

Submit `alice.csr` to the Kubernetes CSR API as a `CertificateSigningRequest` with `signerName: kubernetes.io/kube-apiserver-client` and usage `client auth`. Then explain why the request stays `Pending` until someone approves it.

**Verify:** `kubectl get csr alice-csr` shows `Pending`, and `kubectl describe csr alice-csr` shows the requested subject and signer name.

---

## Q10: Approve and sign a CSR

Approve the `alice-csr` request, extract the signed certificate, and build a kubeconfig for `alice` using her key and the signed certificate. Then explain which component performs the signing and which CA key it uses.

**Verify:** `kubectl get csr alice-csr` shows `Approved,Issued`, and `kubectl --kubeconfig=alice.kubeconfig auth whoami` shows user `alice` and group `developers`.

---

## Q11: Kubelet client and server certificates

Each kubelet has two certificates: a client certificate it uses to talk to the API server, and a serving certificate for the kubelet API on port 10250. Find both on a worker node, identify their paths in the kubelet config, and state which CA signs each one.

**Verify:** `sudo grep -E "tlsCertFile|tlsPrivateKeyFile|rotateCertificates" /var/lib/kubelet/config.yaml` lists the serving certificate paths, and `sudo openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -issuer` shows the cluster CA.

---

## Q12: Kubelet certificate rotation

Enable automatic client certificate rotation on a worker node by setting `rotateCertificates: true` and `serverTLSBootstrap: true`. Explain why the serving certificate needs a separate CSR approval, and find the pending serving CSR after restarting the kubelet.

**Verify:** `kubectl get csr` shows a CSR with `signerName` `kubernetes.io/kubelet-serving` in state `Pending`, and approving it with `kubectl certificate approve <name>` changes it to `Approved,Issued`.

---

## Q13: Renew control-plane certificates

Renew every control-plane certificate with kubeadm, then restart the static control-plane pods so they load the new files. Explain why the kubelet and etcd must also be restarted, and why `admin.conf` must be copied to `~/.kube/config` again.

**Verify:** `sudo kubeadm certs check-expiration` shows a residual time of about one year for every renewed leaf certificate, and `kubectl get nodes` works after the restart.

---

## Q14: etcd peer and server certificates

The etcd cluster uses separate peer and server certificates signed by the etcd CA. Inspect `/etc/kubernetes/pki/etcd/server.crt` and `peer.crt`, identify their SANs, and explain why peers use a different certificate from clients.

**Verify:** `sudo openssl x509 -in /etc/kubernetes/pki/etcd/server.crt -noout -ext subjectAltName` lists the node IP and `localhost`, and `sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt --key=/etc/kubernetes/pki/etcd/healthcheck-client.key endpoint health` returns healthy.

---

## Q15: Service account signing keys

Service account tokens are signed with a key pair, not a TLS CA. Locate the signing key and public key used by the API server, and explain what breaks if the public key stops matching the signing key. Verify the pair matches.

**Verify:** `sudo openssl rsa -in /etc/kubernetes/pki/sa.key -pubout 2>/dev/null | diff - /etc/kubernetes/pki/sa.pub && echo MATCH` prints `MATCH`.

---

## Q16: Diagnose an expired certificate

A worker node's kubelet logs `x509: certificate has expired or is not yet valid`. Walk through the steps to find which certificate expired, confirm it on the node, and recover the node without rebuilding it.

**Verify:** `sudo openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -enddate` shows a future date, and `kubectl get node <node>` reports `Ready`.

---

## Q17: Certificate-authority-data mismatch

After copying a kubeconfig from another cluster, `kubectl` fails with `certificate signed by unknown authority`. Explain how to compare the `certificate-authority-data` in the kubeconfig with the cluster's CA, and fix the file.

**Verify:** `kubectl config view --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}' | base64 -d | openssl x509 -noout -subject` matches `sudo openssl x509 -in /etc/kubernetes/pki/ca.crt -noout -subject`, and `kubectl get nodes` succeeds.

---

## Q18: Rotate the cluster CA

Plan a CA rotation for the cluster CA without downtime. Describe the order in which you replace the CA, reissue leaf certificates, and update kubeconfigs and the `certificate-authority-data` in each client. Explain why trust must include both old and new CA during the transition.

**Verify:** `sudo openssl x509 -in /etc/kubernetes/pki/ca.crt -noout -enddate` shows the new expiry date, and `kubectl get nodes` succeeds from a client whose kubeconfig was updated last.
