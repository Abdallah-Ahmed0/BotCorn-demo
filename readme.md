# 🍿 BotCorn

**Describe a film, find the film.** A full-stack movie recommender that searches by meaning, with user accounts, personal libraries and its own data pipeline, containerized and deployed on AWS.

**[▶ Live demo](http://botcorn.ocry.com)**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-HNSW-4169E1)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-all--MiniLM--L6--v2-FFD21E?logo=huggingface&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20CloudFront-232F3E)

> This repository showcases the project. The application source code is kept separately.

<p align="center">
  <img src="assets/01-discover.png" alt="Home page with search and popular picks" width="380">
  <img src="assets/03-recommendations.png" alt="Search results page" width="380">
</p>
<p align="center">
  <img src="assets/02-sign-in.png" alt="Sign-in dialog" width="380">
  <img src="assets/04-movie-details.png" alt="Movie details with favorite and watched actions" width="380">
</p>

## Contents

- [Highlights](#highlights)
- [What’s new](#whats-new)
- [Architecture](#architecture)
- [Data pipeline](#data-pipeline)
- [Semantic search](#semantic-search)
- [Data model](#data-model)
- [API](#api)
- [Deployment and monitoring](#deployment-and-monitoring)
- [Engineering decisions](#engineering-decisions)
- [Limitations and next steps](#limitations-and-next-steps)

## Highlights

- Search by meaning in plain English, with an optional genre filter
- 22,306 movies, 15,702 of them searchable by their plot
- A resumable pipeline that collects and refreshes movie data
- A local embedding model, with no per-search API fee
- Accounts, favorites and watched history
- Argon2 password hashing, JWT authentication and rate-limited login
- Automated tests and deployment with a post-deploy health check
- Metrics and dashboards with Prometheus and Grafana

## What’s new

| | Before | Now |
|---|---|---|
| Search | TF-IDF keyword matching | Vector search with pgvector and HNSW |
| Movie data | CSV file loaded into memory | PostgreSQL tables |
| Text searched | Title, short overview, genres | Wikipedia plot summaries, plus title matching |
| Updates | One-off notebooks | Command-line pipeline |
| Catalogue | About 9,000 movies | 22,306 movies |

## Architecture

```mermaid
flowchart LR
    User([Visitor]) -->|HTTPS| CF[Amazon CloudFront]
    CF -->|HTTP| Nginx
    subgraph EC2[Amazon EC2 with Docker Compose]
        Nginx --> API[FastAPI with local embedding model]
        API --> DB[(PostgreSQL and pgvector)]
        Pipe[Update and embed jobs] --> DB
        Prom[Prometheus] -->|scrapes| API
        Prom -->|scrapes| Node[Node Exporter]
        Graf[Grafana] --> Prom
    end
    Sources[Wikidata, TMDB, Wikipedia] --> Pipe
    GH[GitHub Actions] -->|SSH deploy| EC2
```

External data sources are called by the pipeline, not while a user searches.

| Part | Technology |
|---|---|
| Web interface | HTML, CSS, JavaScript |
| API | Python, FastAPI |
| Database | PostgreSQL 16, pgvector 0.8.0 |
| Schema and models | SQLAlchemy, Alembic |
| Embeddings | sentence-transformers, `all-MiniLM-L6-v2` |
| Authentication | Argon2 (`pwdlib`), JWT (`PyJWT`) |
| Reverse proxy | Nginx |
| Observability | Prometheus, Node Exporter, Grafana |
| Delivery | Docker Compose, GitHub Actions |

## Data pipeline

```mermaid
flowchart TD
    A[Wikidata: TMDB IDs with an English article] --> B[Skip stored and excluded movies]
    B --> C[TMDB: titles, genres, poster]
    C --> D[Wikipedia: introduction and plot]
    D --> E[Commit batch and save position]
    E --> F[Embed new and changed plots]
```

- **Linked by ID, not title.** Wikidata stores each film’s TMDB ID next to its Wikipedia article, so remakes stay separate.
- **Resumable.** Batches of 50 are saved together with the pipeline’s position.
- **Fault tolerant.** Failed requests are retried with backoff, and one bad record does not stop the run.
- **Safe to rerun.** Rows are keyed by TMDB ID, and good values are not overwritten with empty ones.

## Semantic search

1. **Chunking.** Each plot is split into overlapping pieces that fit the model.
2. **Embedding.** `all-MiniLM-L6-v2` turns each piece into a 384-number vector on CPU.
3. **Indexing.** pgvector stores the vectors with an HNSW index using cosine distance.
4. **Searching.** The query is embedded with the same model and the nearest pieces are fetched.
5. **Ranking.** Pieces are grouped by movie, title matches go first, and up to 24 movies are returned.

A content hash means only new or changed plots are embedded again.

### Measurements

Taken with 12,826 plots indexed, on a server with 3.7 GB of RAM and no GPU.

| Measure | Value |
|---|---|
| Vectors stored | 56,948 |
| HNSW index size | 111 MB |
| Indexing 12,326 movies | 43 minutes |
| One filtered database query | 24 ms |
| End-to-end search, 20 queries | 83 ms to 1.35 s |
| Automated tests | 47 passing |

## Data model

```mermaid
erDiagram
    users ||--o{ favorites : saves
    users ||--o{ watched : tracks
    movies ||--o{ movie_chunks : "split into"
```

Two further tables let the pipeline resume (`movie_pipeline_progress`) and skip unsuitable records (`movie_pipeline_exclusions`). Schema changes are versioned with Alembic.

## API

| Action | Endpoint |
|---|---|
| Register, log in | `POST /api/v1/auth/register`, `POST /api/v1/auth/login` |
| Recommend | `POST /api/v1/recommendations/` |
| Favorites | `GET`, `POST /api/v1/favorites` and `DELETE /api/v1/favorites/{movie_id}` |
| Watched | `GET`, `POST /api/v1/watched` and `DELETE /api/v1/watched/{movie_id}` |
| Health | `GET /api/v1/health` |

Example search request:

```json
{ "query": "a thief who goes into people's dreams", "genre": "Action" }
```

## Deployment and monitoring

| AWS service | How it is used |
|---|---|
| **EC2** | Runs the Docker Compose stack |
| **CloudFront** | Public HTTPS address in front of the server |
| **Security groups** | Control which ports can be reached |

**Release flow:** a push to `main` runs the tests, connects to EC2 over SSH, updates the services and checks the health endpoint.

Grafana and Prometheus listen only on the server itself. Request counts and latency in Grafana:

![Grafana dashboard for the FastAPI service](assets/06-monitoring.png)

## Engineering decisions

- **pgvector over a separate vector database:** one database to run and back up.
- **A small local model over a hosted API:** no per-request fee, and searches are not sent to a model provider.
- **Plots for search, overviews for display:** plots carry the story detail, overviews read better on a movie card.
- **Staged rollout:** built on a database copy, backed up, indexed, then deployed.
- **Collation mismatch after the database image change:** fixed by reindexing and refreshing the collation version.
- **Genre filtering:** applied during candidate search, so valid matches are not cut away first.

## Limitations and next steps

- Ranking can miss: in one test, a one-line description of *Inception* placed it 17th. Next: a test set and reranking.
- Movies without a plot are found only by title or browsing. Next: recover plots from other article sections.
- Search is English only. Next: Arabic with a multilingual model.
- Discovery should restart after a full pass, so later additions are picked up.
- Recommendations based on each user’s favorites.
- Encrypt the connection between CloudFront and EC2.

## Data sources

Movie data comes from [TMDB](https://www.themoviedb.org), [Wikidata](https://www.wikidata.org) and [Wikipedia](https://en.wikipedia.org). Wikipedia text is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This product uses the TMDB API but is not endorsed or certified by TMDB.

## Author

**Abdallah Ahmed** · [GitHub](https://github.com/Abdallah-Ahmed0)
