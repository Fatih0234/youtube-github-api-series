# GitPulse API Discovery Checklist: GitHub REST API

- [x] **Base URL:** `https://api.github.com`
- [x] **Primary Auth Method:** Personal Access Token (PAT).
- [x] **Required Auth Header:** `Authorization: Bearer <TOKEN>`
- [x] **Key "Pulse" Metrics:**
    - [x] Stargazers count (Popularity)
    - [x] Open issues count (Maintenance Load)
    - [x] Pushed_at (Recent Activity)
    - [x] Weekly commit participation (Continuity)
- [x] **Trend Support:** Verified `application/vnd.github.star+json` media type for stargazer timestamps.
- [x] **Health Indicators:** Verified `/community/profile` endpoint for health percentage.
- [x] **Rate Limit Discovery:** Verified `/rate_limit` endpoint for monitoring capacity.
- [x] **Pagination Logic:** Uses `Link` header; essential for fetching historical stargazer trends.
- [x] **Error Patterns:** Standardized JSON with `message`. Handle `403` specifically for rate limit exhaustion.
- [x] **Edge Case Handling:** Stats endpoints (`/stats/participation`) require `202` polling logic.