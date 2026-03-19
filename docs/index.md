# Foodie Project: Deployment, Testing & Optimization

This guide provides a comprehensive overview of the tools and processes used for deployment, testing, and performance optimization in the Foodie project.

---

## Deployment

### Docker & Containerization

*   **Builder Stage**: Uses `uv` for fast dependency resolution and compiles only what is necessary.
*   **Runtime Stage**: A lean Python-slim image that only contains the virtual environment and application code.
*   **Orchestration**: Managed via `docker-compose.prod.yml` for production.

### Production Stack
*   **Nginx**: Acts as a reverse proxy, handles SSL termination, and serves static files.
*   **Gunicorn**: A production-grade WSGI HTTP Server.
*   **PostgreSQL**: The primary relational database.
*   **Redis**: Used as a message broker for Celery and for caching.
*   **Certbot**: Automatically provisions and renews SSL certificates from Let's Encrypt.

---

## CI/CD Pipeline
The project utilizes **GitHub Actions** for an automated pipeline that ensures code quality before every deployment.

1.  **Testing Phase**: Runs the full `pytest` suite against a fresh PostgreSQL and Redis instance on every push to the main branches.
2.  **Build Phase**: If tests pass, a new Docker image is built and pushed to the **GitHub Container Registry (GHCR)**.
3.  **Deployment Phase**: The pipeline SSHs into the **EC2 Production Server**, pulls the latest image, manages SSL certificates, and restarts the services with zero downtime.
<br>
![Pipeline Flow Diagram](images/pipeline_flow.png)

---

## Testing Strategy
Tests are written using the **pytest** framework, maintaining an 80%+ code coverage threshold to ensure stability.

### Tools Used
*   **Pytest & Pytest-Django**: The primary testing framework.
*   **Pytest-Cov**: Automated coverage reporting integrated.
*   **Factory-Boy**: Used for creating object factories that simulate complex database relationships.
*   **Faker**: Generates thousands of unique, realistic data points for testing multitenancy and performance at scale.

#### Coverage Analysis
<iframe src="images/htmlcov/index.html" style="width: 100%; height: 600px; border: 1px solid #ddd; border-radius: 8px; margin-top: 15px;"></iframe>

---

## Performance & Optimization Tools

### 1. Locust (Load Testing)
Used to simulate high-concurrency traffic patterns.

*   **Command**: `locust`
*   **Usage**: Run and visit `http://localhost:8089`. It helps verify that the API can handle 1000+ concurrent users.

#### Performance Analysis: `python manage.py runserver`

<iframe src="images/locust_report_runserver.html" style="width: 100%; height: 600px; border: 1px solid #ddd; border-radius: 8px; margin-top: 15px;"></iframe>

#### Performance Analysis: `gunicorn foodie.wsgi:application`
Performance report using Gunicorn (4 workers, 2 threads):

<iframe src="images/locust_report_gunicorn.html" style="width: 100%; height: 600px; border: 1px solid #ddd; border-radius: 8px; margin-top: 15px;"></iframe>

### 2. Django Silk
A developer tool for deep inspection of database performance.

*   **URL**: `/silk/`
*   **Purpose**: Identify and eliminate N+1 query problems in real-time.

![Silk SQL Profiler](images/silk.png)

#### Database Query Optimization
Performance benchmarking was conducted using **100,000+ temporary records** to measure API response times in Postman. The results demonstrate the significant impact of utilizing Django's `.only()` optimization in conjunction with `select_related` and `prefetch_related`.

![with_only](images/with_only.png)
![without_only](images/without_only.png) 

### 3. Pyinstrument
A statistical profiler that records the entire call stack to find code bottlenecks.

*   **Usage**: Add `?profile` to any URL or check the `/profiles/` directory for saved reports.
*   **Output**: Renders highly readable flame graphs.

*   **Example**: Profiling report for the `list cuisines` API:

<iframe src="images/list_cuisines.html" style="width: 100%; height: 600px; border: 1px solid #ddd; border-radius: 8px; margin-top: 15px;"></iframe>

### 4. New Relic (Application Monitoring)
Integrated into the production environment for real-time error tracking and APM (Application Performance Monitoring).
<br>
![New Relic Dashboard](images/new_relic.png)

---
