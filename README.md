# Camaguru

A photo-sharing app that lets you capture webcam photos, add overlays, and publish them to a gallery.

**Stack:** Vanilla JavaScript and Nginx, Node.js 20 and TypeScript, PostgreSQL 13.

## Run locally

Install Docker with Docker Compose. From the repository root:

```sh
cp front/app/env_example.js front/app/env.js
cat > .env <<'EOF'
DB_HOST=db
DB_USER=camaguru
DB_PASSWD=camaguru-local
DB_NAME=camaguru
API_AUTHORIZATION_TOKEN=local-dev
EOF

docker compose build
docker compose up -d db
```

Compose installs the npm and system dependencies during the build. Once `docker compose exec db pg_isready -U camaguru -d camaguru` reports that PostgreSQL is accepting connections, run `docker compose up` and open [localhost:3000](http://localhost:3000).

For account activation and password-reset emails, add `SEND_GRID_MAIL_API_KEY` and `SEND_GRID_MAIL_SENDER` to `.env`.
