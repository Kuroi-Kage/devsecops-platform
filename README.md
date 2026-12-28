# devsecops-platform

Workflows GitHub Actions réutilisables pour les dépôts applicatifs.

## Workflows

| Fichier | Rôle |
|---|---|
| python-ci.yml | ruff, pytest et couverture, bandit, pip-audit |
| node-ci.yml | build, tests, npm audit |
| security-baseline.yml | gitleaks, Trivy config, Semgrep |

## Versions

| Tag | Statut |
|---|---|
| v0.1.0 | À ne pas utiliser (faute de frappe dans python-ci) |
| v0.1.1 | python-ci et node-ci |
| v0.2.0 | À ne pas utiliser (security-baseline mal indenté) |
| v0.2.1 | python-ci, node-ci et security-baseline (recommandée) |

