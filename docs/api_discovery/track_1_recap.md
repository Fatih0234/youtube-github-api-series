# Track 1 Recap: GitPulse API Discovery Pack

## Overview
Track 1 focused on the project-specific discovery for **GitPulse**, a local GitHub repository health monitor. We identified the exact endpoints and data points needed to track "vital signs" (stars/forks), "heartbeat" (commit activity), and "growth" (stargazer trends).

## Key Discoveries for GitPulse
- **Trend Data:** We discovered that using `Accept: application/vnd.github.star+json` is essential for GitPulse to calculate growth curves, as it provides the `starred_at` timestamps not found in the default response.
- **Activity Stats:** The `/stats/participation` and `/stats/commit_activity` endpoints provide the 52-week historical data needed for the "pulse" visualization, but require handling `202 Accepted` responses.
- **Community Health:** The `/community/profile` endpoint provides an automated health percentage and file checklist (README, LICENSE), which is a key metric for GitPulse.

## Technical Considerations
- **PAT Required:** For trend analysis and large data fetching, a Personal Access Token is mandatory to avoid the 60 req/hr rate limit.
- **Rate Limit Monitoring:** GitPulse will need to actively monitor `/rate_limit` to ensure it doesn't get throttled during heavy ingestion.

## Lessons Learned
- **Context is King:** Moving from a "generic" discovery to a "GitPulse-specific" discovery uncovered critical technical requirements (like custom media types and 202 status codes) that were initially missed.
- **API Capabilities as Product Features:** The discovery process helped define what GitPulse can actually do (e.g., trend analysis) based on what the API makes available.