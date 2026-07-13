# Vault-Secrets-Operator-VSO-Setup-Guide
instructions
# Vault Secrets Operator (VSO) Setup Guide

End-to-end walkthrough for wiring a Kubernetes workload to Vault via VSO, including live secret rotation with automatic pod restarts.

**Namespace:** `kriss`
**Vault K8s auth role:** `kriss-test-vso`
**Secret path:** `kv-v2/kriss-test-vso/mysecret`

---

## 1. Create the dedicated ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: test-vso-sa
  namespace: kriss
```

## 2. Create the VaultAuth resource

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultAuth
metadata:
  name: vault-auth-test-vso
  namespace: kriss
spec:
  method: kubernetes
  mount: kubernetes
  kubernetes:
    role: kriss-test-vso
    serviceAccount: test-vso-sa
    audiences:
    - vault
```

## 3. Create the matching Vault Kubernetes auth role

```bash
vault write auth/kubernetes/role/kriss-test-vso \
    bound_service_account_names=test-vso-sa \
    bound_service_account_namespaces=kriss \
    policies=kriss-test-vso \
    ttl=1h
```

## 4. Create the Vault policy granting read access

```bash
vault policy write kriss-test-vso - <<EOF
path "kv-v2/data/kriss-test-vso/mysecret" {
  capabilities = ["read"]
}
EOF
```

## 5. Create the VaultStaticSecret (with rollout restart wired in)

```yaml
apiVersion: secrets.hashicorp.com/v1beta1
kind: VaultStaticSecret
metadata:
  name: test-vso-secret
  namespace: kriss
spec:
  vaultAuthRef: vault-auth-test-vso
  mount: kv-v2
  type: kv-v2
  path: kriss-test-vso/mysecret
  destination:
    name: test-vso-secret
    create: true
  refreshAfter: 30s
  rolloutRestartTargets:
  - kind: Deployment
    name: test-vso-app
```

## 6. Create the Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-vso-app
  namespace: kriss
spec:
  replicas: 1
  selector:
    matchLabels:
      app: test-vso-app
  template:
    metadata:
      labels:
        app: test-vso-app
    spec:
      serviceAccountName: test-vso-sa
      containers:
      - name: test-app
        image: adregistry.fnal.gov/external/alpine:latest
        command: ["/bin/sh", "-c"]
        args:
        - >
          while true; do
            echo "--- Checking Secret ---";
            if [ -f /vault/secrets/username ]; then
              echo "Secret from file: $(cat /vault/secrets/username)"
            else
              echo "Secret file not found yet..."
            fi
            echo "Secret from Env: $MY_ENV_SECRET"
            sleep 10;
          done
        env:
        - name: MY_ENV_SECRET
          valueFrom:
            secretKeyRef:
              name: test-vso-secret
              key: password
        volumeMounts:
        - name: secret-volume
          mountPath: /vault/secrets
      volumes:
      - name: secret-volume
        secret:
          secretName: test-vso-secret
```

## 7. Apply everything, in dependency order

```bash
kubectl apply -f service-account.yaml
kubectl apply -f vault-auth.yaml
kubectl apply -f vault-static-secret.yaml
kubectl apply -f deployment.yaml
```

## 8. Verify the chain

```bash
kubectl get vaultauth -n kriss
kubectl get vaultstaticsecret -n kriss
kubectl get secret test-vso-secret -n kriss
kubectl get pods -n kriss
```

## 9. Watch the logs

```bash
kubectl logs -f -l app=test-vso-app -n kriss
```

Expect to see both the file and env var values printing every 10 seconds:

```
--- Checking Secret ---
Secret from file: <username value>
Secret from Env: password1
```

## 10. Test live secret rotation + auto-restart

Update the secret in Vault:

```bash
vault kv patch kv-v2/kriss-test-vso/mysecret username=rollouttest456
```

Watch for the automatic rollout restart:

```bash
kubectl get pods -n kriss -w
```

You should see the old pod terminate and a new one spin up (triggered by `rolloutRestartTargets`), with the new logs reflecting the updated env var value.

---

## Architecture Summary

| Component | Purpose |
|---|---|
| `ServiceAccount` (`test-vso-sa`) | Kubernetes identity the workload authenticates as |
| `VaultAuth` | Tells VSO how to log in to Vault using that ServiceAccount |
| Vault K8s auth role | Vault-side binding of ServiceAccount → policy |
| Vault policy | Grants read access to the specific secret path |
| `VaultStaticSecret` | Defines what secret to sync and where to put it |
| Kubernetes `Secret` (`test-vso-secret`) | The synced result, consumable like any native K8s Secret |
| `Deployment` | Consumes the secret via env var and/or file mount |
| `rolloutRestartTargets` | Forces pod restarts on secret change, so env vars pick up updates too |

**Delivery method comparison:**

| Delivery Method | Live Updates? |
|---|---|
| Environment variable | No — requires pod restart |
| File mount | Yes — updates within ~60s automatically |
