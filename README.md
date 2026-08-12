# SaaS Analytics.

A test page to compare and evaluate three analytics tools: *PostHog**, **Umami**, and **OpenReplay*.

## Running locally
```bash
npm install
npm run dev
```

### Environment variables
Copy `.env.example` to `.env` and fill in your own values.

## Umami self-hosted (Docker)
A local self-hosted Umami instance (app + PostgreSQL) is defined in `docker-compose.yml`.

```bash
docker compose up -d      # starts umami + db
docker compose ps         # confirm both containers healthy
docker compose down       # stop
```
Runs on `http://localhost:3000`. Default login `admin` / `umami`


## Comparison Notes & Results.
Check out [here](https://mariamelwirish.notion.site/SaaS-Analytics-Tools-Comparison-3ba72029a06f80dfa3acf5dce882aff4?source=copy_link).