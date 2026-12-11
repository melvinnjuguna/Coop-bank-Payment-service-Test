# payment-service Kubernetes Deployment

This repo contains the Kubernetes manifest (payment-service.yaml) to deploy the payment-service microservice inside the development namespace.

## Manifest Overview
- **Namespace:** development
- **ConfigMap:** payment-service-nginx-conf (configures Nginx to listen on port `8080`)
- **Deployment:** payment-service (3 replicas, CPU/memory requests & limits, readiness & liveness probes on port `8080`)
- **Service:** `payment-service` (`ClusterIP` exposing port `8080`)

## Deployment Instructions

1. **Apply the manifest:**
   ```bash
   kubectl apply -f payment-service.yaml
   ```

2. **Check rollout status:**
   ```bash
   kubectl -n development rollout status deploy/payment-service
   ```

3. **Verify all pods are Ready and Running:**
   ```bash
   kubectl -n development get pods
   ```

4. **Verify Service endpoints:**
   ```bash
   kubectl -n development get endpoints payment-service
   ```

5. **Test internal HTTP connectivity:**
   ```bash
   kubectl -n development run tmp --rm -it --image=busybox --restart=Never -- wget -qO- -S http://payment-service:8080
   ```
