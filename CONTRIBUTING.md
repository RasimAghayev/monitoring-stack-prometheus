# Contributing to monitoring-stack-prometheus

Thank you for your interest in contributing to monitoring-stack-prometheus! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/monitoring-stack-prometheus.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/monitoring-stack-prometheus.git
cd monitoring-stack-prometheus

# Install tools
# promtool, helm, kubectl, kustomize, jsonnet (for dashboards)
```

## Code Standards

### Configuration Style Guide

- Use YAML for all configs
- Follow Prometheus configuration best practices
- Use consistent naming for labels/annotations
- Document all alerting rules with runbooks
- Use templating for repeated configs
- Version dashboards with Grafana provisioning

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New dashboard, rule, or component
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add PostgreSQL exporter dashboard`

### Testing

- Validate Prometheus config: `promtool check config`
- Validate rules: `promtool check rules`
- Test dashboards: Import in Grafana UI
- Test in Kubernetes: `kubectl apply --dry-run=client`
- Lint Helm: `helm lint`

### Documentation

- Document all alerting rules with runbook URLs
- Update README.md for new components
- Include dashboard screenshots
- Document ServiceMonitor/PodMonitor configs

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Validate all configs
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Prometheus/Grafana versions
- Include relevant config snippets
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.