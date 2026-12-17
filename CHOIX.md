# Choix techniques — Verdict API

Pour l'installation et le démarrage du projet, voir le [README.md](./README.md).

## Construction

- `python:3.12-slim-bookworm` : compromis entre taille et compatibilité.
- Multi-stage build : séparation du build et du runtime.
- `uv.lock` et cache BuildKit : reproductibilité et optimisation des builds.
- Utilisateur non-root (UID/GID 10001) : réduction des privilèges.

## Orchestration

- Réseau bridge dédié : communication entre services par DNS Docker.
- Healthchecks et `depends_on` : gestion de l'ordre de démarrage.
- Profil `test` : exécution indépendante des tests.
- `.env` : configuration externalisée.
- Docker Secrets : clé d'API montée dans un fichier, non versionnée.

## Incidents rencontrés

- **Permissions** : cache Hugging Face inaccessible à l'utilisateur non-root. Correction des droits UID/GID 10001.
- **Sécurité** : publication bloquée par 18 vulnérabilités HIGH corrigibles. Mise à jour des paquets Debian et reconstruction.

## Sécurité

Analyse complète :

```bash
docker run --rm \
  -v trivy-cache:/root/.cache/ \
  aquasec/trivy:latest image \
  --image-src remote \
  --severity HIGH,CRITICAL \
  ghcr.io/nick-khm/verdict-api:1.0.0 \
  > trivy-report-full.txt
```

Analyse avec Security Gate :

```bash
docker run --rm \
  -v trivy-cache:/root/.cache/ \
  aquasec/trivy:latest image \
  --image-src remote \
  --severity HIGH,CRITICAL \
  --ignore-unfixed --exit-code 1 \
  ghcr.io/nick-khm/verdict-api:1.0.0 \
  > trivy-report-gate.txt
```

Le rapport complet présente 86 détections HIGH et 2 CRITICAL sans correctif identifié, et aucune dans les dépendances Python pour ces sévérités.

La politique bloque les vulnérabilités HIGH et CRITICAL corrigibles. Les risques résiduels restent documentés.

## CI/CD

GitHub Actions automatise le build, les tests, le scan Trivy et la publication sur GHCR.

La publication est conditionnée au succès des tests et du Security Gate :

```yaml
severity: HIGH,CRITICAL
ignore-unfixed: true
exit-code: "1"
```

Image publiée : `ghcr.io/nick-khm/verdict-api:1.0.0`.
