## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New dashboard
- [ ] New alerting rule
- [ ] New exporter integration
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing component
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Helm values update
- [ ] Kubernetes manifest update
- [ ] Security improvement

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Prometheus config: `promtool check config`
- [ ] Rules: `promtool check rules`
- [ ] Dashboards: Imported and tested in Grafana
- [ ] Kubernetes: `kubectl apply --dry-run=client` or deployed to test cluster
- [ ] Helm: `helm lint` and `helm template`
- [ ] Alertmanager: Config validated

## Checklist

- [ ] My code follows Prometheus/Grafana best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex configurations
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new validation warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] Alerting rules have runbook URLs
- [ ] Dashboards have proper titles/descriptions
- [ ] Labels follow Prometheus naming conventions
- [ ] RBAC updated if needed

## Screenshots (if applicable)

## Additional Notes