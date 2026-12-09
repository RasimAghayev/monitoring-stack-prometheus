# monitoring-stack-prometheus

A complete Prometheus monitoring stack with Alertmanager, Grafana, Node Exporter, and Kubernetes integration.

## Features

- Prometheus for metrics collection and querying
- Alertmanager for alert routing and deduplication
- Grafana for visualization and dashboards
- Node Exporter for host metrics
- kube-state-metrics for Kubernetes object metrics
- Prometheus Operator for Kubernetes-native management
- ServiceMonitor and PodMonitor CRDs
- Pre-configured dashboards and alerting rules
- Multi-cluster federation support
- Long-term storage (Thanos/Cortex) ready

## Structure

```
.
├── prometheus/              # Prometheus configuration
│   ├── prometheus.yml       # Main config
│   ├── rules/               # Alerting rules
│   │   ├── node-alerts.yml
│   │   ├── kubernetes-alerts.yml
│   │   └── application-alerts.yml
│   └── service-discovery/   # SD configs
├── alertmanager/            # Alertmanager configuration
│   ├── alertmanager.yml     # Main config
│   ├── templates/           # Notification templates
│   └── routes/              # Routing configs
├── grafana/                 # Grafana configuration
│   ├── dashboards/          # Dashboard JSONs
│   │   ├── kubernetes/
│   │   ├── node/
│   │   ├── prometheus/
│   │   └── application/
│   ├── datasources/         # Datasource configs
│   └── provisioning/        # Provisioning configs
├── exporters/               # Exporter deployments
│   ├── node-exporter/
│   ├── kube-state-metrics/
│   ├── cadvisor/
│   ├── blackbox-exporter/
│   └── postgres-exporter/
├── kubernetes/              # Kubernetes manifests
│   ├── operator/            # Prometheus Operator
│   ├── servicemonitors/     # ServiceMonitor CRDs
│   ├── podmonitors/         # PodMonitor CRDs
│   ├── prometheusrules/     # PrometheusRule CRDs
│   └── rbac/                # RBAC manifests
├── helm/                    # Helm charts
│   └── prometheus-stack/    # kube-prometheus-stack chart values
├── docker-compose/          # Docker Compose for local dev
└── docs/                    # Documentation
```

## Quick Start

### Kubernetes (Helm)

```bash
# Add Prometheus community repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install with custom values
helm install monitoring prometheus-community/kube-prometheus-stack \
  -f helm/prometheus-stack/values.yaml \
  --namespace monitoring \
  --create-namespace
```

### Kubernetes (Raw Manifests)

```bash
# Apply operator
kubectl apply -k kubernetes/operator/

# Apply monitoring stack
kubectl apply -k kubernetes/
```

### Docker Compose (Local Development)

```bash
cd docker-compose
docker-compose up -d

# Access:
# Prometheus: http://localhost:9090
# Alertmanager: http://localhost:9093
# Grafana: http://localhost:3000 (admin/admin)
```

## Components

| Component | Version | Port | Description |
|-----------|---------|------|-------------|
| Prometheus | 2.47+ | 9090 | Metrics collection |
| Alertmanager | 0.26+ | 9093 | Alert routing |
| Grafana | 10.2+ | 3000 | Visualization |
| Node Exporter | 1.7+ | 9100 | Host metrics |
| kube-state-metrics | 2.10+ | 8080 | K8s object metrics |
| Prometheus Operator | 0.68+ | - | K8s operator |

## Default Dashboards

- Kubernetes Cluster Overview
- Node Exporter Full
- Prometheus Stats
- Alertmanager Overview
- Application RED Metrics

## Default Alerts

- InstanceDown (node down)
- HighCPUUsage
- HighMemoryUsage
- DiskSpaceLow
- KubernetesPodNotReady
- KubernetesDeploymentReplicasMismatch

## Development

### Prerequisites

- Kubernetes 1.28+
- Helm 3.12+
- kubectl
- kustomize
- promtool (for rule testing)

### Validation

```bash
# Validate Prometheus config
promtool check config prometheus/prometheus.yml

# Validate rules
promtool check rules prometheus/rules/*.yml

# Lint Helm values
helm lint helm/prometheus-stack/

# Validate K8s manifests
kustomize build kubernetes/ | kubectl apply --dry-run=client -f -
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.