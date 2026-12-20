# Roadmap

## Phase 0: Documentation and architecture review

**Status:** Documents prepared for review.

- Establish product scope, security rules, data boundaries, provider strategy, and social extension points.
- Resolve open decisions that affect first-milestone schema, privacy, or provider compliance before implementation.
- Review and approve the implementation plan separately.

## Phase 1: Application foundation

**Goal:** A working authenticated personal YouTube library with collections and tags, matching `PRD.md`.

1. Create the Next.js App Router project with TypeScript strict mode, Tailwind, linting, and environment variable validation.
2. Build the visual foundation: responsive graphite dark mode, purple accent, navigation, reusable video cards, and loading/empty/error states.
3. Configure Supabase Auth and safe server/browser clients. Add registration, login, logout, session handling, and protected dashboard routing.
4. Define and review the first PostgreSQL migration. Separate external content from user saves; add collections, tags, and required association tables/constraints/indexes. Enable RLS and add least-privilege policies in this migration.
5. Implement URL validation and the YouTube adapter using the selected allowed metadata method. Keep credentials server-side and handle quota, attribution, caching, and recoverable provider errors.
6. Implement personal library reads/writes, collection visibility behavior, and tag organization. Keep private notes and account data outside public projections.
7. Verify account, library, visibility, and cross-user isolation behavior; run type checking, linting, and relevant automated/manual checks.

**Exit criteria:** Meet all first-milestone acceptance criteria in `PRD.md`, including RLS isolation and private-data protection. Do not start social feed, follows, or public profile implementation as part of this phase.

## Phase 2: Public profiles and sharing

**Goal:** Add intentional, privacy-safe public identity and collection sharing.

- Define public profile fields and safe projections.
- Implement public collection pages and unlisted share access, including revocation/rotation and abuse controls as decided.
- Verify anonymous and authenticated access against RLS and server routes.

## Phase 3: Following and social discovery

**Goal:** Add follower relationships and discoverable public content.

- Define follow privacy, blocking/reporting, and public count rules.
- Implement follow relationships and a feed/discovery experience using public entities only.
- Add security and abuse review before public launch.

## Phase 4: Additional video platforms

**Goal:** Expand beyond YouTube while preserving the shared content model.

- Add one provider adapter at a time after terms, API availability, quotas, attribution, and caching are reviewed.
- Verify each adapter maps to the shared external content format and that provider-specific fields do not leak into unrelated domain logic.

## Dependencies and gates

- Phase 1 schema depends on resolving save cardinality, collection membership, tag scope, and public/unlisted access rules.
- Phase 1 YouTube work depends on a compliant metadata retrieval and caching decision.
- Phase 2 depends on explicit public profile fields and unlisted link lifecycle decisions.
- Phase 3 depends on social privacy and moderation decisions.
- Later providers depend on provider-specific API/terms review and the adapter contract.

## Not included in Phase 1

Follows, social feeds, comments, likes, public profile pages, broad public discovery, and providers other than YouTube.
