# AHStudio — Infra

> Infrastructure, configuration Docker et CI/CD d'AHStudio.

## Contenu

- **Docker** — configuration des conteneurs
- **Docker Compose** — orchestration locale
- **GitHub Actions** — pipelines CI/CD
- **Configuration serveur** — scripts de déploiement

## Structure

```
infra/
├── docker/            # Dockerfiles par service
├── compose/           # Fichiers Docker Compose
│   ├── docker-compose.yml         # Production
│   └── docker-compose.dev.yml     # Développement local
├── .github/
│   └── workflows/     # Pipelines GitHub Actions
└── scripts/           # Scripts de déploiement
```

## Lancer tous les services en local

```bash
# Démarrer tous les services
docker compose -f compose/docker-compose.dev.yml up -d

# Arrêter tous les services
docker compose -f compose/docker-compose.dev.yml down

# Voir les logs
docker compose logs -f
```

## Services

| Service | Port local | Description |
|---------|-----------|-------------|
| `api` | `8080` | API Spring Boot |
| `ui` | `3000` | Interface Next.js |
| `web` | `3001` | Site vitrine Next.js |
| `db` | `5432` | PostgreSQL |

## Licence

Privé — © 2025 AHStudio. Tous droits réservés.
