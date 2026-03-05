# GitHub API Discovery Notes

## Goal
Understand the structure, authentication, pagination, and error patterns of the GitHub REST API (v3) to build a robust local repository health monitor (GitPulse).

## Key Endpoints to Explore
1.  **Get Repository:** `GET /repos/{owner}/{repo}` - Explore the core repository metadata structure.
2.  **List Stargazers:** `GET /repos/{owner}/{repo}/stargazers` - Test pagination and large list handling.
3.  **Get User Profile:** `GET /users/{username}` - Understand user metadata.
4.  **List Repository Languages:** `GET /repos/{owner}/{repo}/languages` - See how numerical/map data is returned.

## Authentication & Rate Limiting

- **No-Auth:** GitHub allows unauthenticated requests but limits them to **60 requests per hour** per IP address.
- **Authenticated (PAT):** Using a Personal Access Token increases the limit to **5,000 requests per hour**.

### WHY / TRY / PITFALL

- **WHY:** Rate limits protect the API from being overwhelmed. Authentication proves "who" you are, allowing for higher trust and higher limits.
- **TRY:** Check the response headers `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` after any request.
- **PITFALL:** If you are building a tool for others (like GitPulse), you must handle `403 Forbidden` responses that indicate rate limit exhaustion. Don't just assume a failure means the repo is missing.

## Pagination Strategy

GitHub uses the `Link` header for pagination. When a list of results is returned, the header contains links to the next, previous, first, and last pages.

- **Header Example:** `Link: <https://api.github.com/repos/google/flan/stargazers?page=2>; rel="next", <https://api.github.com/repos/google/flan/stargazers?page=400>; rel="last"`

### WHY / TRY / PITFALL

- **WHY:** Pagination prevents massive responses from overloading the network and the client. It follows the principle of "only fetch what you need."
- **TRY:** Use the `per_page` query parameter to adjust result size (max 100). Try setting `per_page=1` to easily trigger pagination.
- **PITFALL:** Don’t build page URLs yourself. Always parse the `Link` header to get the official next page URL, as the API might change its query parameter names in the future.

## Error Handling Patterns

GitHub returns a standardized JSON structure for errors, regardless of the status code.

- **Error Response Example:**
  ```json
  {
    "message": "Not Found",
    "documentation_url": "https://docs.github.com/rest/repos/repos#get-a-repository"
  }
  ```

### Common Error Status Codes
- **401 Unauthorized:** Occurs when an invalid or expired token is used.
- **403 Forbidden:** Most commonly seen when rate limits are exceeded.
- **404 Not Found:** Occurs when a repository or user doesn’t exist.
- **422 Unprocessable Entity:** Seen when request parameters are incorrectly formatted.

### WHY / TRY / PITFALL

- **WHY:** Standardized error formats make client-side handling consistent. You can use the `message` field to show helpful info to your users.
- **TRY:** Purposefully misspell a repository name in the `.http` file to see the 404 structure.
- **PITFALL:** Don’t just catch errors—log the `documentation_url` to make debugging easier during development.