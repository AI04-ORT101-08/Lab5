# AI Engineering Log – Khoa Anh

## Entry 1 – US-02 Task status (Lab 3)
**Plan the agent produced:** see `docs/notes/us-02.md`: split app/index for testability, add API tests for the two US-02 criteria, add a Move button in the client, no new endpoints.
**What I changed in the plan:** kept scope to the status story only (no drag and drop); reused the existing PUT instead of a new PATCH endpoint.
**What the agent got wrong / what I had to fix:**
- First test script used a single `.env`, which would have run tests against the dev database; moved to `.env.test`.
- (Add anything else you observe when you run it.)
**What I would do differently:** write the failing test first, then the code.

## Entry 2 - Testing with AI (Lab 4)
- Wrote US-05 (filter by assignee) tests first; committed red (`test: US-05 acceptance tests (failing)`: 3 server + 1 client failing), then implemented. Tests were not modified during implementation.
- Weak test found: "saves an assignee and stores a blank one as null" only checked the POST response, so it would still pass if the DB write was wrong. Fixed to read the row back with Prisma.
- Also noticed: the test "returns every task when no filter is given" passes before the feature exists. It is a regression guard, not an acceptance test, so I kept it but do not count it for US-05.
- Chromium download for Playwright was very slow locally; E2E verified in CI instead (update this line once CI is green).
- E2E caught a real collision: the new "Filter by assignee" label made getByLabel("Assignee") ambiguous (strict mode violation). Fixed the locator with `{ exact: true }` instead of loosening the test.
