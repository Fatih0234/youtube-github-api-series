# GitPulse: GitHub API Discovery Notes

## Project Context: GitPulse
GitPulse is a local repository health monitor. Its goal is to provide a "pulse" of any GitHub repository by tracking its activity, popularity trends, and community health.

## Target Health Metrics & Endpoints

### 1. Basic Pulse (Vital Signs)
- **Endpoint:** `GET /repos/{owner}/{repo}`
- **Metrics:** `stargazers_count`, `forks_count`, `open_issues_count`, `pushed_at`.
- **Purpose:** Quick snapshot of the repository's current state and last activity.

### 2. Activity Pulse (The "Heartbeat")
- **Endpoint:** `GET /repos/{owner}/{repo}/stats/participation`
- **Metrics:** `all` (array of commit counts for the last 52 weeks).
- **Purpose:** Visualize the repository's activity level over the past year.
- **Note:** This endpoint might return a `202 Accepted` if the stats are being computed. We must handle retries.

### 3. Popularity Trends (Growth)
- **Endpoint:** `GET /repos/{owner}/{repo}/stargazers`
- **Header:** `Accept: application/vnd.github.star+json`
- **Metrics:** `starred_at` timestamp for each user.
- **Purpose:** By fetching these timestamps, we can calculate growth curves (e.g., "Stars per month").
- **Constraint:** Requires pagination to get the full history.

### 4. Community Health Score
- **Endpoint:** `GET /repos/{owner}/{repo}/community/profile`
- **Metrics:** `health_percentage`, presence of `README`, `LICENSE`, `CONTRIBUTING`.
- **Purpose:** Gauge how well-maintained and "open" the project is.

## Authentication (The GitPulse Requirement)

### Why we need a Personal Access Token (PAT)
1. **Higher Rate Limits:** GitPulse might need to fetch thousands of stargazers or multiple years of stats. 60 req/hr (unauthenticated) is insufficient; 5,000 req/hr (authenticated) is required.
2. **Private Repos:** If GitPulse is used for internal work, a PAT is mandatory to access non-public repositories.

### How to use a PAT in GitPulse
- **Header:** `Authorization: Bearer <YOUR_TOKEN>`
- **Creation:** Go to GitHub Settings -> Developer Settings -> Personal Access Tokens -> Tokens (classic).
- **Scope:** For GitPulse, the `repo` or `public_repo` scope is usually enough.

## Rate Limit Discovery
- **Endpoint:** `GET /rate_limit`
- **Purpose:** GitPulse should check this endpoint before starting a heavy ingestion task to avoid being throttled.

### WHY / TRY / PITFALL

- **WHY:** Using specific media types (like `star+json`) unlocks data that isn't in the default response, which is crucial for trend analysis.
- **TRY:** Fetch stargazers for a small repo with the `star+json` header and see the `starred_at` field.
- **PITFALL:** The Statistics endpoints (`/stats/*`) are computationally expensive for GitHub. They often return `202` while they "bake" the data. Your code must be ready to wait and retry.