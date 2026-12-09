# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project structure
- Prometheus monitoring stack
- Grafana dashboards and Alertmanager config
- CI/CD pipeline with GitHub Actions

### Changed
- N/A

### Deprecated
- N/A

### Removed
- N/A

### Fixed
- N/A

### Security
- N/A

## [1.0.0] - 2024-01-15

### Added
- Initial release
- Prometheus configuration with service discovery
- Alertmanager with routing and templates
- Grafana dashboards (Kubernetes, Node, Prometheus, Application)
- Alerting rules (Node, Kubernetes, Application)
- Exporters (Node, kube-state-metrics, cAdvisor, Blackbox, PostgreSQL)
- Kubernetes manifests with Prometheus Operator
- Helm values for kube-prometheus-stack
- Docker Compose for local development

---

## Version History

- 1.0.0 - Initial release