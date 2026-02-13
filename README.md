# MongoDB + OpenShift Workshop

**Operator Version (Enterprise):** `1.33.0`

This repository contains the assets and OpenShift manifests to run the workshop described in the PDF.

## Contents
- `docs/` Workshop PDF
- `manifests/` OpenShift YAML manifests

## Prerequisites
- OpenShift CLI (`oc`) configured
- Cluster access with permissions to create namespaces and workloads

## Quick Start

### 1) Apply MongoDB Controllers (CRDs + Operator)
Download the official MongoDB **Enterprise Kubernetes Operator** manifests (latest Enterprise Advanced).
Example (pin to the latest Enterprise Operator release version):
```bash
curl -L -o manifests/90-operator-crds.yaml https://raw.githubusercontent.com/mongodb/mongodb-enterprise-kubernetes/1.33.0/crds.yaml
curl -L -o manifests/91-mongodb-enterprise-openshift.yaml https://raw.githubusercontent.com/mongodb/mongodb-enterprise-kubernetes/1.33.0/mongodb-enterprise-openshift.yaml
```

Then apply:
```bash
oc apply -f manifests/90-operator-crds.yaml
oc apply -f manifests/91-mongodb-enterprise-openshift.yaml
```

### 2) Install and Configure Ops Manager
```bash
oc apply -f manifests/07-ops-manager-admin-secret.yaml
oc apply -f manifests/08-ops-manager.yaml
```

Create your organization config and API keys (update values first):
```bash
oc apply -f manifests/09-org-configmap.yaml
oc apply -f manifests/10-ops-manager-api-secret.yaml
```

### 3) Create Standalone Cluster
```bash
oc apply -f manifests/13-mongodb-user-secret.yaml
oc apply -f manifests/11-standalone.yaml
```

### 4) Create Replica Set Cluster
```bash
oc apply -f manifests/13-mongodb-user-secret.yaml
oc apply -f manifests/12-replicaset.yaml
```

### 5) Optional Workshop Resources
```bash
oc apply -f manifests/00-namespace.yaml
oc apply -f manifests/01-secret.yaml
oc apply -f manifests/02-pvc.yaml
oc apply -f manifests/03-statefulset.yaml
oc apply -f manifests/04-service.yaml
oc apply -f manifests/05-mongo-client-job.yaml
oc apply -f manifests/06-route.yaml
oc apply -f manifests/14-servicemonitor.yaml
oc apply -f manifests/15-prometheus-agent-configmap.yaml
```

### 6) Expose MongoDB Port Using OpenShift Route
```bash
oc apply -f manifests/06-route.yaml
oc -n mongodb-workshop get route mongodb
```
Use the host returned by the route for external access.

## Ops Manager + Prometheus Integration

### 1) Enable Prometheus in MongoDB Agent
```bash
oc apply -f manifests/15-prometheus-agent-configmap.yaml
```
Restart MongoDB Agent pods to pick up the new configuration.

### 2) Configure ServiceMonitor
```bash
oc apply -f manifests/14-servicemonitor.yaml
```

### 3) Enable Prometheus in Ops Manager
```bash
curl -X PATCH "http://{OPS_MANAGER_HOST}/api/public/v1.0/groups/{GROUP_ID}/thirdPartyIntegrations" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {API_KEY}" \
  -d '{ "prometheus": { "enabled": true } }'
```

## Verify
```bash
oc -n mongodb-workshop get pods
oc -n mongodb-workshop logs job/mongo-client
```

## Connect
```bash
oc -n mongodb-workshop port-forward svc/mongodb 27017:27017
```

Then connect locally:
```bash
mongosh "mongodb://admin:admin123@localhost:27017/admin"
```

## External Access (Route)
```bash
oc -n mongodb-workshop get route mongodb
```
Use the host returned by the route for external access.

## Notes
- Change credentials in `manifests/01-secret.yaml` before production use.
- Storage class defaults are used; adjust PVC if your cluster requires a specific storage class.
- The job `mongo-client` only validates connectivity.
- Replace the placeholder operator manifests with the official MongoDB **Enterprise Kubernetes Operator** YAMLs.

## Uninstall Ops Manager
```bash
oc delete mdb cluster-standalone
oc delete persistentvolumeclaim/data-cluster-standalone-0
oc delete mdb cluster-replicaset
oc delete persistentvolumeclaim/data-cluster-replicaset-0
oc delete persistentvolumeclaim/data-cluster-replicaset-1
oc delete persistentvolumeclaim/data-cluster-replicaset-2
oc delete opsmanager ops-manager
oc delete persistentvolumeclaim/data-ops-manager-db-0
oc delete persistentvolumeclaim/data-ops-manager-db-1
oc delete persistentvolumeclaim/data-ops-manager-db-2
oc delete route route-ops-manager
oc delete deployment.apps/mongodb-kubernetes-operator
oc get opsmanager,mongodb,sts,deploy,svc,pvc | grep -i ops-manager
oc delete project your-project
```

## Upgrade Replica Set (Community 7.0.12 → Enterprise 7.0.19)
```bash
oc patch mongodb cluster-replicaset --type merge -p '{"spec":{"version":"7.0.19-ent"}}'
oc describe mongodb cluster-replicaset
```

Optional: re-expose port 27017 for Compass
```bash
oc patch mongodb/cluster-replicaset --type merge -p '{"spec":{"externalAccess":{"enabled":true,"type":"LoadBalancer"}}}'
oc get svc
```
