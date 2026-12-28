# collector-catalogue

Application `catalogue-service` de Collector.shop. L'environnement local (PostgreSQL, RabbitMQ, Keycloak) et la pipeline commune sont dans `collector-infra`.

## Lancer en local

```bash
npm install
npm run build:packages
cp .env.example .env
npm run build
npm run migrate:local
npm run start:local
```

## Vérifier

```bash
npm run verify
```
