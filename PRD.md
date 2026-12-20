# Product Requirements Document

## Product

**You Clipped It** is a public social platform for saving, organizing, finding, and sharing videos from multiple platforms. The product presents a personal visual library while allowing users to choose what they make discoverable.

## Product principles

- A saved video is a user's relationship to external content, not ownership of the external video itself.
- Personal library data is private by default. Collection visibility is an explicit choice: private, unlisted, or public.
- Public social features must not expose private notes or unrelated account data.
- Provider integrations use permitted metadata methods and a common internal content format.
- The experience should feel like a premium SaaS product: graphite dark mode, purple accents, responsive layouts, and visually rich video cards.

## First milestone: personal library foundation

The first milestone is a working web application with:

1. Account registration, login, and logout.
2. A protected dashboard.
3. A personal library of saved videos.
4. The ability to save a YouTube video by URL.
5. Collections with private, unlisted, and public visibility.
6. Tags for organizing saved videos.

This milestone establishes a data model that can support later social features. It does not include implementing follows, a social feed, comments, likes, public profile pages, or cross-platform saving beyond YouTube.

## Functional requirements

### Authentication and account

- Users can register and sign in through Supabase Auth.
- Protected pages require a valid authenticated session.
- Account identifiers used by application data come from the trusted authentication subject, not a client-provided owner value.

### Dashboard and library

- An authenticated user can view their saved videos as responsive visual cards.
- The UI provides useful loading, empty, and recoverable error states.
- A user's saved relation can contain their organization data, including private notes and collection/tag associations, without changing the shared external content record.

### Saving YouTube videos

- Users can submit a supported YouTube URL and save a reference to its video.
- Input is validated and normalized before lookup or persistence.
- Metadata is retrieved through an allowed YouTube API method, subject to current terms, quota, attribution, and caching rules. The implementation must not scrape YouTube pages.
- A provider lookup failure must be shown as recoverable. Store a valid external reference only when the data model and UX explicitly support incomplete metadata; do not invent title, thumbnail, or channel data.
- Duplicate handling is based on the normalized provider identity, while allowing each user to have their own saved relationship.

### Collections and tags

- Users can create and manage their own collections and tags and organize their saved items.
- Collections support `private`, `unlisted`, and `public` visibility.
- Private collections are available only to their owner. Unlisted collections are available through a non-guessable share link but are not listed as public discovery content. Public collections may be discovered according to later product rules.
- Collection visibility does not grant access to private notes or other account data.

## Later social capabilities

The architecture should support, but the first milestone does not implement:

- Public profiles with an explicit public profile projection.
- Following and follower relationships.
- Sharing public and unlisted collections.
- Discovery of public collections and content.
- Additional video platforms through provider-specific adapters.

These features require their own product decisions, acceptance criteria, and security review before implementation.

## Non-functional requirements

- TypeScript strict mode and responsive behavior across common screen sizes.
- RLS enabled and policies defined from the first database migration.
- Server-side authorization and database policies protect user-owned data; UI visibility is not an access control.
- No secrets or provider credentials in source code or client-side bundles.
- Public APIs expose only intentionally public profile and collection data. Private notes, email addresses, and user-specific saved state are excluded.

## First-milestone acceptance criteria

- A user can register, sign in, sign out, and reach a protected dashboard.
- An authenticated user can save a valid YouTube URL and see the resulting item in their own library.
- A user can create collections with each supported visibility and organize saved items using collections and tags.
- An unauthenticated user cannot read or modify private library data; one user cannot read or modify another user's private data.
- Public and unlisted collection access follows the documented visibility model, while private notes and unrelated user data remain inaccessible.
- The UI adapts to mobile and desktop widths and includes loading, empty, and error states.
- The implementation passes the repository's configured type check and lint checks; relevant behavior is verified by documented tests or manual checks.

## Open product decisions

- Whether accounts require email confirmation and which sign-in methods are supported at launch.
- Whether unlisted links grant read-only access to collection contents and whether link revocation/rotation is required at launch.
- Whether saved items can appear in more than one collection and how uncategorized items are presented.
- What public profile fields and public collection discovery rules are appropriate for the social milestone.
