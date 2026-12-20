# Video Indexer Enabled by Arc on Azure Local
This doc will guide you through the process of enabling Video Indexer on Azure Local.

## Infra Prerequisites
1. Azure Local cluster is up and running.
2. Kubernetes - Azure Arc enabled Kubernetes cluster is up and running.
3. Networking extension
4. Storage provisioner (disk.csi.akshci.com) set as the default storage class

## Prerequisites
Install the following extensions and charts on the Azure Arc enabled Kubernetes cluster:
### Setup RWX Storage Class
1. Install the Azure Container Storage extension
Follow the steps in the [Docs](https://learn.microsoft.com/en-us/azure/azure-arc/container-storage/prepare-linux-edge-volumes)
TL;DR:
```bash
export RG="YOUR_RESOURCE_GROUP_NAME"
export CLUSTER_NAME="YOUR_CLUSTER_NAME"
```
- Install Cert Manager
```bash
az k8s-extension create --cluster-name "${CLUSTER_NAME}" --name "azure-cert-manager" --resource-group "${RG}" --cluster-type connectedClusters --extension-type Microsoft.CertManagement --scope cluster
```
-  Install the Azure Container Storage enabled by Azure Arc extension
```bash
az k8s-extension create --resource-group "${RG}" --cluster-name "${CLUSTER_NAME}" --cluster-type connectedClusters --name azure-arc-containerstorage --extension-type microsoft.arc.containerstorage```
- Add the [EdgeStorageConfiguration](https://learn.microsoft.com/en-us/azure/azure-arc/container-storage/install-edge-volumes?tabs=arc#configuration-crd)
1. Create a file named edgeConfig.yaml with the following contents:
```yaml
apiVersion: arccontainerstorage.azure.net/v1
kind: EdgeStorageConfiguration
metadata:
  name: edge-storage-configuration
spec:
  defaultDiskStorageClasses:
    - "default"
```
2. To apply this .yaml file, run:
```bash
kubectl apply -f edgeConfig.yaml
```
3. Validate that the storage class is ready
```bash
kubectl get EdgeStorageConfiguration
kubectl get storageclass
```
`EdgeStorageConfiguration` should have running status.  
The `unbacked-sc` storage class should have been created
### Cluster Networking
1. Make sure that the networking extension (metallb) is installed
2. Make sure that a load balancer is configured 
### Setup a Gateway
Expose Video Indexer through a [Kubernetes Gateway](https://gateway-api.sigs.k8s.io/).
> **Note:** The NGINX Ingress controller is retired. The extension still creates an NGINX Ingress by default for backward compatibility; installing it with `gateway.enabled=true` (version `<TBD_VERSION>` or later) attaches its route to a Gateway named `vi-gateway` in the extension namespace instead. Existing NGINX setups keep working; to move one to the Gateway, follow [Migrate from NGINX Ingress](../aks/AKS-CLUSTER-SETUP.md#migrate-from-nginx-ingress). The previous NGINX setup steps are [here](https://github.com/Azure-Samples/azure-video-indexer-samples/blob/a8a498b07126be895cae581a321431422156eaad/VideoIndexerEnabledByArc/AzureLocal/Readme.md#setup-ingress-controller).

The example below installs the Gateway API and [Istio](https://istio.io/latest/docs/tasks/traffic-management/ingress/gateway-api/) as the Gateway controller. Any Gateway API controller that can connect to an HTTPS backend with a custom CA works.
1. Install the Gateway API and Istio:
```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
helm install istio-base istio/base -n istio-system --create-namespace --version 1.31.5 --wait
helm install istiod istio/istiod -n istio-system --version 1.31.5 --wait
```
2. Create the Gateway and the backend TLS rule. The `DestinationRule` makes the Gateway connect to Video Indexer over HTTPS and verify its certificate with the CA in the extension's `vi-tls-secret`.
```bash
kubectl create namespace video-indexer
cat <<EOF | kubectl apply -f -
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: vi-gateway
  namespace: video-indexer
spec:
  gatewayClassName: istio
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        certificateRefs:
          - name: vi-gateway-certificate
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: vi-gateway-backend
  namespace: video-indexer
spec:
  host: "*.video-indexer.svc.cluster.local"
  exportTo: ["."]
  trafficPolicy:
    tls:
      mode: SIMPLE
      credentialName: vi-tls-secret
      subjectAltNames: ["*.video-indexer.svc.cluster.local"]
EOF
```
3. Check the ExternalIP assigned to the Gateway service (***172.22.86.120*** in the example below)
```bash
kubectl get svc vi-gateway-istio -n video-indexer
```
| NAME             | TYPE         | CLUSTER-IP     | EXTERNAL-IP   | PORT(S)                         | AGE |
|------------------|--------------|----------------|---------------|---------------------------------|-----|
| vi-gateway-istio | LoadBalancer | 10.105.115.144 | 172.22.86.120 | 15021:31538/TCP,443:30617/TCP   | 1m  |

4. Create the Gateway's TLS certificate. This example uses a self-signed certificate for the external IP; use your own certificate for production.
```bash
export GATEWAY_IP="172.22.86.120"
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=${GATEWAY_IP}" -addext "subjectAltName=IP:${GATEWAY_IP}" \
  -keyout gateway.key -out gateway.crt
kubectl create secret tls vi-gateway-certificate -n video-indexer --cert gateway.crt --key gateway.key
kubectl wait --for=condition=Programmed gateway/vi-gateway -n video-indexer --timeout=5m
```

> Note the endpoint URI will be in the format https://<EXTERNAL-IP> (e.g. https://172.22.86.120)

> **Caution:** Video Indexer API calls carry access tokens in the URL query string. If you enable Istio access logs, exclude query strings from the log format.

## Video Indexer Setup
### Create a Video Indexer account
### Install the Video Indexer Enabled By Arc Extension
Follow the steps in the [Docs](https://learn.microsoft.com/en-us/azure/azure-video-indexer/arc/azure-video-indexer-enabled-by-arc-quickstart). 
Deployment can be done from the portal or CLI
> During the installation use the `unbacked-sc` storage class and the endpoint from the previous section, and set `gateway.enabled=true` 
