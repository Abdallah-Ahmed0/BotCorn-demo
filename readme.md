# 🍿 BotCorn

**Describe your mood, get a movie.** A full-stack movie recommender with user accounts and personal libraries, containerized and deployed on AWS.

**[▶ Live demo](https://d1w4j2b71qtpz4.cloudfront.net)**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20CloudFront-232F3E)

> This repository showcases the project. The application source code is kept separately.

<p align="center">
  <img src="assets/01-discover.png" alt="Home page with search and popular picks" width="380">
  <img src="assets/03-recommendations.png" alt="Results for a murder mystery search" width="380">
</p>
<p align="center">
  <img src="assets/02-sign-in.png" alt="Sign-in dialog" width="380">
  <img src="assets/04-movie-details.png" alt="Movie details with favorite and watched actions" width="380">
</p>

## Highlights

- Natural-language search with an optional genre filter
- Accounts, favorites and watched history stored in PostgreSQL
- Argon2 password hashing, JWT authentication and rate-limited login
- Versioned REST API with validated request and response schemas
- Automated test and deploy pipeline with a post-deploy health check
- Metrics and dashboards with Prometheus and Grafana

## Architecture

```mermaid
flowchart LR
    User([Visitor]) -->|HTTPS| CF[Amazon CloudFront]
    CF -->|HTTP| Nginx
    subgraph EC2[Amazon EC2 with Docker Compose]
        Nginx --> API[FastAPI]
        API --> Rec[TF-IDF recommender]
        CSV[(Movie catalogue CSV)] --> Rec
        API --> DB[(PostgreSQL)]
        Prom[Prometheus] -->|scrapes| API
        Prom -->|scrapes| Node[Node Exporter]
        Graf[Grafana] --> Prom
    end
    GH[GitHub Actions] -->|SSH deploy| EC2
```

## Application parts

| Part | Responsibility |
|---|---|
| Web interface | HTML, CSS and JavaScript pages for search, sign-in, favorites and watched titles |
| API | FastAPI routes for recommendations, authentication, libraries and health |
| Recommender | scikit-learn TF-IDF vectors ranked by cosine similarity |
| Authentication | Argon2 hashing (`pwdlib`), short-lived JWTs (`PyJWT`), attempt limits |
| Data layer | SQLAlchemy models and Alembic migrations |
| Reverse proxy | Nginx forwards requests and hides `/metrics` |
| Observability | Prometheus, Node Exporter and Grafana |

## How recommendations work

1. At startup, each movie’s title, overview and genres are combined into searchable text.
2. The text is turned into TF-IDF vectors (unigrams and bigrams, English stop words removed).
3. The search prompt is vectorized the same way and ranked by cosine similarity.

This is keyword-based matching: fast and easy to explain, but it does not understand synonyms.

## API

| Action | Endpoint |
|---|---|
| Register, log in | `POST /api/v1/auth/register`, `POST /api/v1/auth/login` |
| Recommend | `POST /api/v1/recommendations/` |
| Favorites | `GET`, `POST /api/v1/favorites` and `DELETE /api/v1/favorites/{movie_id}` |
| Watched | `GET`, `POST /api/v1/watched` and `DELETE /api/v1/watched/{movie_id}` |
| Health | `GET /api/v1/health` |

## AWS deployment

| Service | How it is used |
|---|---|
| **EC2** | Runs the whole Docker Compose stack |
| **CloudFront** | Public HTTPS address in front of the server |
| **Security groups** | Control which ports can be reached on the instance |

**Release flow:** a push to `main` runs the tests, connects to EC2 over SSH, pulls the code, restarts the service and checks the health endpoint.

## Data and monitoring

PostgreSQL tables, managed with Alembic migrations:

![Database tables: users, favorites, watched and alembic_version](assets/05-database.png)

Request counts and latency in Grafana:

![Grafana dashboard for the FastAPI service](assets/06-monitoring.png)

## Engineering decisions

- **TF-IDF over a hosted AI model:** no per-request cost or external dependency.
- **CSV for movies, PostgreSQL for user data:** the catalogue is read-only, while accounts and libraries change.
- **Private monitoring:** Grafana and Prometheus listen only on the server itself.
- **A bug worth fixing:** genre filtering ran after the top results were cut, which lost valid matches. Filtering now happens before the cut.

## Next steps

- Encrypt the connection between CloudFront and EC2
- Semantic search with embeddings
- Recommendations based on each user’s favorites

## Author

**Abdallah Ahmed** · [GitHub](https://github.com/Abdallah-Ahmed0)
