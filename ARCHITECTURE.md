# Architecture

## Status and scope

This document describes the intended architecture for the first milestone and its extension points. It does not authorize implementation of the application or later social features.

## System shape

- **Web application:** Next.js App Router with TypeScript strict mode and Tailwind CSS.
- **Authentication and data:** Supabase Auth and PostgreSQL, accessed through server-side Supabase clients for trusted operations and scoped clients for user operations.
- **Database security:** PostgreSQL RLS is the primary row-level authorization boundary from the first migration. Server code does not replace RLS.
- **Provider boundary:** Platform adapters retrieve and normalize external video metadata into a provider-neutral content representation.

Proposed source layout:

```text
src/
  app/                 # App Router routes, layouts, and route handlers
  components/          # Shared UI components
  features/
    auth/
    library/
    collections/
    tags/
  lib/
    supabase/          # Browser/server clients and environment access
    providers/         # Shared provider contract and adapters
    validation/
  types/
supabase/
  migrations/
```

## Domain model

External content and a user's saved relationship to that content are separate concepts.

### External content

An `external_contents` record represents a provider-owned video reference and normalized metadata, independent of any one user's library. Candidate fields include an internal ID, provider key, provider video ID, canonical URL, title, description, thumbnail URL, creator/channel label, duration, and metadata timestamps. Provider identity should be unique by `(provider, provider_video_id)` where reliable. External provider fields are untrusted input and are not user-owned.

### User save

A `saved_videos` record represents one user's relationship to external content. Candidate fields include an internal ID, `user_id`, `external_content_id`, private notes, and timestamps. Enforce one save per user and external content unless product rules later permit multiple saved instances. User-specific organization belongs to this layer or its association tables, never on the shared external content row.

### Organization

- `collections` are owned by a user and have a visibility enum/check value: `private`, `unlisted`, or `public`.
- A join relation such as `collection_items` connects saved videos to collections. This allows the same saved video to appear in more than one collection if that product decision is retained.
- `tags` are owned by a user; a join relation such as `saved_video_tags` associates tags with that user's saved videos.
- All ownership columns are tied to the authenticated Supabase user ID and protected by RLS, including checks across joins.

These are architectural entities, not database objects created in this documentation phase.

## Social extension points

The initial model should not couple external content to a single owner's privacy. Later additions can include:

- `profiles` keyed to the auth user, with explicit public fields separate from private account data.
- A directed `follows` relationship with policies for reading public counts or relationship state according to product rules.
- Public collection discovery and unlisted sharing through a dedicated, high-entropy share token or equivalent access mechanism.
- A future activity/feed model that references public entities rather than exposing private `saved_videos` rows.

Public profile and collection endpoints must return explicit projections. They must never serialize private notes, email addresses, private collection data, or another user's saved state. Unlisted access should be checked through a narrowly scoped server/database policy and must not make the collection discoverable by enumeration.

## RLS and access model

RLS is enabled in the first migration for every table reachable through Supabase APIs. Policies are deny-by-default and use the authenticated subject (`auth.uid()`) for ownership.

- Users may select and mutate their own saves, collections, tags, and join rows, with policies verifying ownership on both sides of each relationship.
- Anonymous users cannot access private library rows.
- Public access is granted only for explicitly public collection surfaces and safe public profile projections. The policy must not expose private notes or account fields.
- Unlisted collection reads require the share credential/access path and remain read-only unless explicitly designed otherwise.
- Service-role credentials are server-only and must not be used to bypass a missing policy in ordinary user flows.
- Policies, constraints, and indexes are introduced together in reviewable migrations. RLS tests should cover cross-user access and visibility cases when implementation begins.

## Provider adapter contract

Define a small provider-neutral contract, for example:

```ts
type ProviderKey = "youtube" | (string & {});

interface ExternalVideo {
  provider: ProviderKey;
  providerVideoId: string;
  canonicalUrl: string;
  title?: string;
  description?: string;
  thumbnailUrl?: string;
  creatorName?: string;
  durationSeconds?: number;
}

interface VideoProviderAdapter {
  identify(input: string): { providerVideoId: string; canonicalUrl: string } | null;
  fetchMetadata(providerVideoId: string): Promise<ExternalVideo>;
}
```

The exact type can evolve during implementation, but each adapter must validate provider identifiers, normalize permitted metadata, and report provider errors without fabricating data. YouTube metadata should be obtained through an allowed official API method, such as YouTube Data API when appropriate, after confirming current terms, quota, attribution, and caching restrictions. API credentials are server-only. Other platforms receive separate adapters that emit the same internal format; no scraping fallback is permitted.

## Application boundaries

- Parse and validate user input at route/action boundaries.
- Keep authenticated user context server-derived.
- Use server-rendered or server-mediated flows for protected reads and mutations where appropriate; use scoped Supabase access so RLS remains active.
- Keep provider credentials and privileged database clients out of client components.
- Render public data from explicit safe projections, not full database rows.

## Architectural decisions and unresolved choices

### Decisions

- Separate provider content records from per-user saved relations.
- Use RLS as a baseline from the first migration.
- Model collection visibility explicitly as private, unlisted, and public.
- Use separate provider adapters that normalize to a shared internal content format.
- Keep public profile fields and public response projections separate from private account and library data.

### Open technical decisions

- YouTube API method, quota strategy, attribution display, and allowable metadata cache duration.
- Whether external content rows are globally shared or partitioned by a privacy boundary, and how metadata refresh ownership is handled.
- Exact unlisted share-token storage, hashing, rotation, revocation, and rate limiting.
- Supabase SSR/client library version and exact session refresh pattern for the Next.js version selected.
- Whether tags are global per user or scoped to a collection, and the final many-to-many behavior for saved videos.
- Whether user profile fields are stored in a `profiles` table, Supabase Auth metadata, or a deliberately split approach.
- Whether provider metadata failures allow saving a reference with incomplete metadata.
