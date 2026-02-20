# Friend Memorial App - Helm Chart

This Helm chart deploys the Friend memorial Flask application to Kubernetes with HTTPS support.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.2.0+
- NGINX Ingress Controller installed
- cert-manager installed (for automatic HTTPS certificates)

## Installing the Chart

1. **Update the domain in `values.yaml`**:
   Replace `friend.example.com` with your actual domain.

2. **Install the chart**:
   ```bash
   helm install friend ./helm-chart
   ```

3. **Install with custom values**:
   ```bash
   helm install friend ./helm-chart \
     --set ingress.hosts[0].host=yourdomain.com \
     --set ingress.tls[0].hosts[0]=yourdomain.com
   ```

## Configuration

The following table lists the configurable parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of replicas | `2` |
| `image.repository` | Image repository | `vadymhyrenko/friend` |
| `image.tag` | Image tag | `latest` |
| `service.type` | Service type | `ClusterIP` |
| `service.port` | Service port | `80` |
| `ingress.enabled` | Enable ingress | `true` |
| `ingress.className` | Ingress class name | `nginx` |
| `ingress.hosts[0].host` | Hostname | `friend.example.com` |

## Upgrading

```bash
helm upgrade friend ./helm-chart
```

## Uninstalling

```bash
helm uninstall friend
```

## HTTPS Setup

The chart uses cert-manager to automatically provision Let's Encrypt SSL certificates. Make sure:

1. cert-manager is installed in your cluster
2. A ClusterIssuer named `letsencrypt-prod` is configured
3. Your domain DNS points to your cluster's ingress IP

### Example ClusterIssuer

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

## Accessing the Application

Once deployed, access your application at:
- https://yourdomain.com (or the domain you configured)

The application will automatically redirect HTTP to HTTPS.

