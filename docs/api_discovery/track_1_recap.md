# Track 1 Recap: API Discovery Pack

## Overview
Track 1 focused on the "Discovery" phase of working with the GitHub REST API. We successfully mapped out the core endpoints, authentication requirements, pagination strategies, and error patterns.

## Key Discoveries
- **Rate Limiting:** Unauthenticated access is severely limited (60 req/hr), making personal access tokens essential for any real-world use case.
- **Pagination:** GitHub’s use of the `Link` header is standard but requires careful parsing on the client side.
- **Error Handling:** Standardized error responses make it easy to provide feedback to users when things go wrong.

## Lessons Learned
- **Document Before Code:** Mapping the API first in a `.http` file saves time when implementing the real logic later.
- **WHY / TRY / PITFALL:** Adding teaching notes while exploring helps solidify understanding and provides a guide for others.