# Project Rules

## Scope and change control

- Treat `PRD.md` as the product scope, `ARCHITECTURE.md` as the system and data design, and `ROADMAP.md` as the delivery sequence. Update related documents together when an approved decision changes.
- Keep implementation work within the currently approved milestone. A roadmap item is not implementation authorization by itself.
- Prefer the smallest design that meets current needs while preserving the explicit social and multi-platform extension points in `ARCHITECTURE.md`.

## Technology and code

- Use Next.js App Router, TypeScript with `strict: true`, Tailwind CSS, Supabase Auth, and Supabase PostgreSQL when implementation is approved.
- Keep domain and platform-independent logic separate from Next.js UI and provider integrations.
- Validate all external input at the application boundary. Treat URLs, provider metadata, and client-supplied identifiers as untrusted.
- Do not add dependencies without a concrete need; document material architectural choices in `ARCHITECTURE.md`.

## Security and privacy

- PostgreSQL Row Level Security (RLS) is mandatory from the first database migration. Every table exposed through Supabase APIs must have RLS enabled and explicit policies.
- Default to least privilege and private user data. Policies must distinguish ownership, collection visibility, and any future social relationship; public access must never imply access to private notes or other user data.
- Never put service role keys, OAuth secrets, API keys, or other credentials in source control or client bundles. Use environment configuration and server-only secrets.
- Do not rely on UI checks for authorization. Enforce access in database policies and, where needed, trusted server code.
- Public profile and collection reads must expose only an explicitly defined public projection. Do not expose private notes, email addresses, or internal user data through public APIs.
- Keep externally sourced content metadata distinct from a user's saved relationship and its private fields.

## Provider integrations

- Integrate each video platform through a separate adapter that maps permitted provider data into the shared external content format defined in `ARCHITECTURE.md`.
- Follow each provider's current API terms, quota rules, attribution requirements, and permitted caching behavior. Do not scrape provider pages as a metadata fallback.
- Make provider failures and unavailable metadata recoverable; a valid saved reference must not silently become fabricated metadata.

## Quality and documentation

- For implementation changes, run the relevant type checks, linting, and tests when available, and report what was run and any limits.
- Keep migrations forward-only and reviewable. Include corresponding RLS policies and indexes with the schema changes they protect or support.
- Document consequential product, privacy, and data-model decisions, including unresolved decisions, rather than silently embedding assumptions in code.
