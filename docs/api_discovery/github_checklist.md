# API Discovery Checklist: GitHub REST API (v3)

- [x] **Base URL:** `https://api.github.com`
- [x] **Authentication:** No-auth (60/hr) or PAT (5,000/hr).
- [x] **Auth Location:** Header `Authorization: Bearer <TOKEN>`
- [x] **Format:** JSON
- [x] **Pagination:** `Link` header with `rel` attributes.
- [x] **Rate Limiting:** `X-RateLimit-*` headers.
- [x] **Error Formats:** Standard JSON with `message` and `documentation_url`.
- [x] **Endpoints of Interest:** `/repos`, `/users`, `/repos/{owner}/{repo}/stargazers`, `/repos/{owner}/{repo}/languages`.