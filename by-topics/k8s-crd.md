# Kubernetes CRD Practice Set

15 questions covering CustomResourceDefinitions: schema design, validation, versions, conversion, subresources, printer columns, RBAC, and custom controllers.

**Assumptions:** a cluster running Kubernetes 1.28 or later with `kubectl` access and cluster-admin rights. Use `apiextensions.k8s.io/v1` for every CRD. Try each question before moving on. Every question ends with a **Verify** line.

## Table of Contents

- [Q1: Create a minimal CRD](#q1-create-a-minimal-crd)
- [Q2: Structural schema with validation](#q2-structural-schema-with-validation)
- [Q3: Required fields and enums](#q3-required-fields-and-enums)
- [Q4: Default values](#q4-default-values)
- [Q5: Namespaced versus cluster-scoped](#q5-namespaced-versus-cluster-scoped)
- [Q6: Serving multiple versions](#q6-serving-multiple-versions)
- [Q7: Storage version and conversion](#q7-storage-version-and-conversion)
- [Q8: Status subresource](#q8-status-subresource)
- [Q9: Scale subresource](#q9-scale-subresource)
- [Q10: Printer columns](#q10-printer-columns)
- [Q11: Short names and categories](#q11-short-names-and-categories)
- [Q12: CEL validation rules](#q12-cel-validation-rules)
- [Q13: Immutable fields](#q13-immutable-fields)
- [Q14: RBAC for a custom resource](#q14-rbac-for-a-custom-resource)
- [Q15: Designing a reconcile loop](#q15-designing-a-reconcile-loop)

---

## Q1: Create a minimal CRD

Create a CRD for a custom resource `Backup` in the group `example.com`, with plural `backups`, singular `backup`, and kind `Backup`. Use version `v1`, namespaced scope, and a schema that accepts any object under `spec`. Then create one `Backup` named `nightly` in namespace `ops`.

**Verify:** `kubectl get crd backups.example.com` shows the CRD, and `kubectl get backup -n ops nightly` returns the object.

---

## Q2: Structural schema with validation

Rewrite the `Backup` CRD so `spec` requires two fields: `schedule` (string, pattern for a cron expression) and `retentionDays` (integer, minimum 1, maximum 365). Explain what a "structural schema" means and why Kubernetes requires one for `apiextensions.k8s.io/v1`.

**Verify:** `kubectl apply -f` of a `Backup` with `retentionDays: 0` is rejected with a validation error, and a valid manifest is accepted.

---

## Q3: Required fields and enums

Add an enum field `storageClass` with allowed values `standard`, `archive`, and `cold`. Make `storageClass` required, and make `retentionDays` required too. Then show the exact error you get from creating a `Backup` that omits `storageClass`.

**Verify:** `kubectl apply -f bad-backup.yaml` fails with a message containing `Required value`, and a complete manifest succeeds.

---

## Q4: Default values

Set `storageClass` to default to `standard` in the schema so users can omit it. Explain why defaults only apply when the field is absent, and why `default` requires the field to be non-required.

**Verify:** `kubectl apply` a `Backup` without `storageClass`, then `kubectl get backup nightly -n ops -o jsonpath='{.spec.storageClass}'` returns `standard`.

---

## Q5: Namespaced versus cluster-scoped

Create a second CRD `ClusterBackupPolicy` in group `example.com` with cluster scope. Explain how `scope` changes the resource path in the API, and what breaks if you try to create a cluster-scoped object with `-n ops`.

**Verify:** `kubectl get clusterbackuppolicies` works without a namespace, and `kubectl api-resources --api-group=example.com` shows `NAMESPACED` as `false` for the new kind.

---

## Q6: Serving multiple versions

Add version `v2beta1` to the `Backup` CRD. Give it a field `retention` that replaces `retentionDays`. Serve both versions, but keep `v1` as the storage version. Explain why only one version can be the storage version at a time.

**Verify:** `kubectl get crd backups.example.com -o jsonpath='{.spec.versions[*].name}'` lists both versions, and `kubectl get backups.v2beta1.example.com -n ops` returns objects.

---

## Q7: Storage version and conversion

With two served versions, a `v2beta1` object must store and read back correctly from `v1`. Set `spec.conversion.strategy` to `None` for now, and explain what field renames would break without a conversion webhook. Then describe the webhook configuration you would need for a field rename.

**Verify:** `kubectl get backup nightly -n ops -o yaml` and `kubectl get backups.v2beta1.example.com nightly -n ops -o yaml` show the same underlying data with the expected field names.

---

## Q8: Status subresource

Enable the `status` subresource on `Backup`. Patch the status of `nightly` with `lastRunTime` and `phase: Succeeded`. Explain why a normal `kubectl apply` of the spec does not change status once the subresource is enabled.

**Verify:** `kubectl patch backup nightly -n ops --subresource=status --type=merge -p '{"status":{"phase":"Succeeded"}}'` succeeds, and `kubectl get backup nightly -n ops -o jsonpath='{.status.phase}'` returns `Succeeded`.

---

## Q9: Scale subresource

Add a `scale` subresource to a `Worker` CRD in group `example.com` so `kubectl scale` works. Map `spec.replicas` to the scale path and `status.readyReplicas` to the status path. Explain what a HorizontalPodAutoscaler needs from this subresource.

**Verify:** `kubectl scale worker sample -n ops --replicas=3` succeeds, and `kubectl get worker sample -n ops -o jsonpath='{.spec.replicas}'` returns `3`.

---

## Q10: Printer columns

Add `additionalPrinterColumns` to the `Backup` CRD so `kubectl get backups` shows the schedule, the phase from status, and the age. Explain the difference between a `jsonPath` column and the default `NAME` and `AGE` columns.

**Verify:** `kubectl get backups -n ops` shows `SCHEDULE`, `PHASE`, and `AGE` headers.

---

## Q11: Short names and categories

Give `Backup` the short name `bk` and add it to the `all` category. Explain how categories let `kubectl get all` include custom resources, and what the tradeoff is.

**Verify:** `kubectl get bk -n ops` returns the same objects as `kubectl get backups -n ops`, and `kubectl get all -n ops` includes `backups`.

---

## Q12: CEL validation rules

Add an `x-kubernetes-validations` rule to `Backup` that rejects `retentionDays` values greater than 30 when `storageClass` is `cold`. Explain why CEL rules run on the API server without a webhook, and what the rule sees as `self`.

**Verify:** `kubectl apply` of a cold-storage `Backup` with `retentionDays: 60` fails with your rule's message, and `retentionDays: 30` succeeds.

---

## Q13: Immutable fields

Mark `spec.storageClass` as immutable using a CEL rule that compares `self` with `oldSelf`. Attempt to change the value of an existing `nightly` object, then explain why `oldSelf` is only present on updates.

**Verify:** `kubectl patch backup nightly -n ops --type=merge -p '{"spec":{"storageClass":"archive"}}'` is rejected with your rule's message.

---

## Q14: RBAC for a custom resource

Create a ClusterRole `backup-editor` that allows `get`, `list`, `watch`, `create`, `update`, and `patch` on `backups` in group `example.com`, plus `update` on `backups/status`. Bind it to user `alice` in namespace `ops` only. Explain why the `status` subresource needs its own rule.

**Verify:** `kubectl auth can-i update backups/status --as=alice -n ops --subresource=status` returns `yes`, and `kubectl auth can-i delete backups --as=alice -n ops` returns `no`.

---

## Q15: Designing a reconcile loop

Write the reconcile logic for `Backup` in pseudocode. It must read `spec.schedule`, create a Kubernetes Job for the next run, update `status.phase`, and requeue. Explain why the controller must be idempotent, and what happens if it crashes between creating the Job and updating status.

**Verify:** `kubectl get jobs -n ops -l backup=nightly` shows exactly one Job per scheduled run after repeated reconciles, and `kubectl get backup nightly -n ops -o jsonpath='{.status.phase}'` reflects the latest run.
