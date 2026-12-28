# devsecops-platform

Workflows GitHub Actions réutilisables pour les dépôts applicatifs.

## Workflows

| Workflow | Objectif | Outils |
|---|---|---|
| `python-ci.yml` | Qualité et sécurité Python | ruff, pytest, couverture, bandit, pip-audit |
| `node-ci.yml` | Build et tests Node.js | build, tests, npm audit |
| `security-baseline.yml` | Contrôles de sécurité | gitleaks, Trivy config, Semgrep |
