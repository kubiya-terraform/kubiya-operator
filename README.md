# Kubiya Operator

A Kubernetes operator Helm chart for managing Kubiya resources in your cluster.

## Description

The Kubiya Operator is a Kubernetes controller that manages Kubiya resources, enabling automated workflows and intelligent operations within your Kubernetes environment. This Helm chart provides an easy way to deploy and configure the operator in your cluster.

## Prerequisites

- Kubernetes 1.19+
- Helm 3.0+

## Installation

### Add Helm Repository

```bash
helm repo add kubiya https://charts.kubiya.ai
helm repo update
```

### Install the Chart

```bash
helm install kubiya-operator kubiya/kubiya-operator
```

To install the chart with a specific release name:

```bash
helm install my-release kubiya/kubiya-operator
```

### Install from Local Directory

```bash
helm install kubiya-operator .
```

## Uninstalling the Chart

To uninstall/delete the `kubiya-operator` deployment:

```bash
helm delete kubiya-operator
```

This command removes all the Kubernetes components associated with the chart and deletes the release.

## Configuration

The following table lists the configurable parameters of the Kubiya Operator chart and their default values.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `replicaCount` | Number of operator replicas | `1` |
| `image.repository` | Operator image repository | `nginx` |
| `image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `image.tag` | Overrides the image tag | `""` (uses chart appVersion) |
| `imagePullSecrets` | Image pull secrets | `[]` |
| `nameOverride` | Override chart name | `""` |
| `fullnameOverride` | Override full chart name | `""` |
| `serviceAccount.create` | Create service account | `true` |
| `serviceAccount.automount` | Automount SA credentials | `true` |
| `serviceAccount.annotations` | SA annotations | `{}` |
| `serviceAccount.name` | SA name override | `""` |
| `podAnnotations` | Pod annotations | `{}` |
| `podLabels` | Pod labels | `{}` |
| `podSecurityContext` | Pod security context | `{}` |
| `securityContext` | Container security context | `{}` |
| `service.type` | Service type | `ClusterIP` |
| `service.port` | Service port | `80` |
| `ingress.enabled` | Enable ingress | `false` |
| `ingress.className` | Ingress class name | `""` |
| `ingress.annotations` | Ingress annotations | `{}` |
| `ingress.hosts` | Ingress hosts | `[{host: chart-example.local, paths: [{path: /, pathType: ImplementationSpecific}]}]` |
| `ingress.tls` | Ingress TLS config | `[]` |
| `resources` | CPU/Memory resource limits | `{}` |
| `livenessProbe` | Liveness probe config | `{httpGet: {path: /, port: http}}` |
| `readinessProbe` | Readiness probe config | `{httpGet: {path: /, port: http}}` |
| `autoscaling.enabled` | Enable HPA | `false` |
| `autoscaling.minReplicas` | Minimum replicas | `1` |
| `autoscaling.maxReplicas` | Maximum replicas | `100` |
| `autoscaling.targetCPUUtilizationPercentage` | Target CPU % | `80` |
| `volumes` | Additional volumes | `[]` |
| `volumeMounts` | Additional volume mounts | `[]` |
| `nodeSelector` | Node selector labels | `{}` |
| `tolerations` | Pod tolerations | `[]` |
| `affinity` | Pod affinity rules | `{}` |

### Specifying Values

Specify each parameter using the `--set key=value[,key=value]` argument to `helm install`. For example:

```bash
helm install kubiya-operator kubiya/kubiya-operator \
  --set replicaCount=2 \
  --set image.tag=latest
```

Alternatively, a YAML file that specifies the values for the parameters can be provided while installing the chart:

```bash
helm install kubiya-operator kubiya/kubiya-operator -f values.yaml
```

### Example Custom Values

```yaml
# values-custom.yaml
replicaCount: 2

image:
  repository: kubiya/operator
  tag: "v1.0.0"

resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

nodeSelector:
  kubernetes.io/os: linux
```

## Upgrading

To upgrade the chart with a new release:

```bash
helm upgrade kubiya-operator kubiya/kubiya-operator
```

## Security Considerations

- The operator runs with a dedicated ServiceAccount
- Configure RBAC permissions according to your security requirements
- Use image pull secrets for private registries
- Set appropriate security contexts and pod security policies
- Review and configure network policies as needed

## Troubleshooting

### Check Pod Status

```bash
kubectl get pods -l app.kubernetes.io/name=kubiya-operator
```

### View Logs

```bash
kubectl logs -l app.kubernetes.io/name=kubiya-operator
```

### Verify Installation

```bash
helm list
helm status kubiya-operator
```

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

Copyright 2023 Kubiya.ai

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

## Support

For support and questions, please:
- Open an issue on GitHub
- Visit our documentation at https://docs.kubiya.ai
- Contact us at support@kubiya.ai
