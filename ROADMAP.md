# TeachMeter Roadmap (Server & Mobile)

> Scope: [`teachmeter-server`](https://github.com/Teach-Meter/teachmeter-server) and [`teachmeter-mobile`](https://github.com/Teach-Meter/teachmeter-mobile) (excluding `teachmeter-web`).

## Current Baseline
- **Server (`teachmeter-server`)**: Fastify 5 + TypeScript + Prisma 7 + Redis + Sentry + OpenAPI (`/docs`) deployed on Cloud Run. Core CRUD exists for Auth, Users, Profiles, Positions, Profile Reviews, Institutes, Institute Reviews, Lookup, and Health.
- **Mobile (`teachmeter-mobile`)**: Flutter 3 + Riverpod + GoRouter + generated Dio/Retrofit API clients + Firebase Analytics. Auth, Home, Teachers list/details/reviews, Institutes list, and User Drawer are wired up.

---

## Phase 1 — Security, Stability & Dev Foundations
*Fix correctness gaps and make local/CI workflows reliable before adding features.*

### Server
- **Migrate Authentication to Supabase Auth (Issues #8, #36)**:
  - Add `auth_id String @unique @db.Uuid` to `public.users` in `prisma/schema.prisma` (keeping existing `Int` primary/foreign keys intact).
  - Update `src/hooks/auth-hooks.ts` to verify Supabase JWTs via JWKS and resolve `auth_id -> public.users` (with Redis caching).
  - Replace `/auth/login`, `/register`, `/refresh`, `/logout` with a 2-step profile onboarding endpoint (`username`, `dob`, `sex`, `phone` with existing validation/profanity checks) and remove `bcryptjs` / custom refresh-token rotation.
  - Provides email verification (`users.verified`), password reset, OAuth, and resolves Issue #8.
- **Soft deletes (Issue #30)**: Add `deleted_at` to core tables in `prisma/schema.prisma` (`users`, `academics_profiles`, `institutes`, `positions`, reviews) and filter soft-deleted rows in services to preserve audit trails and avoid cascading data loss.
- **Reproducible test DB (Issue #35)**: Fix the broken test environment (`DATABASE_URL` in `.env` pointing to a missing Supabase tenant) with a local Docker Postgres or dedicated test DB, plus JWT mock / Supabase local CLI support for Vitest so `pnpm test:run` and the Husky `pre-push` hook pass reliably.

### Mobile
- **Integrate `supabase_flutter` & 2-step onboarding**: Replace custom cookie-jar/refresh-token auth with `supabase_flutter`, wire the auth state stream into `AuthNotifier`, pass Supabase `session.accessToken` in Dio `Authorization: Bearer`, configure Google/Apple OAuth & deep links for email verification/password resets, and add a "Complete Profile" onboarding screen.
- **Package rebrand cleanup**: Rename internal package from `insight_campus` to `teachmeter_mobile` in `pubspec.yaml` and imports, and verify Android/iOS application IDs and display names.
- **Baseline CI & tests**: Add GitHub Actions for `flutter analyze` and `flutter test`, plus initial unit tests for `AuthNotifier` and repositories.

---

## Phase 2 — API Contract Polish & Client Sync
*Clean up the OpenAPI spec so generated mobile clients are strongly typed and maintainable.*

### Server
- **Enum serialization (Issue #33)**: Convert `anyOf` string-constant unions in TypeBox schemas to single `type: "string"` with `enum: [...]`.
- **Explicit HTTP status codes (Issue #32)**: Replace generic `2XX` response schemas with explicit `200`, `201`, and `204` codes.
- **Clean relational field names (Issue #22)**: Map raw Prisma relation names (e.g., `users` → `reviewer`, `users_academics_profiles_claimed_byTousers` → `claimed_by_user`) in response serializers.
- **Contacts CRUD**: Expose endpoints for `profile_contacts` and `institute_contacts`.

### Mobile
- **Regenerate API layer**: Re-run `swagger_parser` + `build_runner` against the updated OpenAPI spec and adapt repositories/notifiers to the cleaned DTOs.

---

## Phase 3 — Core Product Completeness (MVP Feature Parity)
*Complete the primary user journeys across search, institutes, and community contributions.*

### Server
- **Search, filtering & sorting (Issue #27)**: Implement full-text search (PostgreSQL `pg_trgm` / `tsvector`), multi-criteria filtering (city, institute, position type, rating range), and sorting (top-rated, most-reviewed, newest) on `/profiles` and `/institutes`.
- **Profile & institute claiming**: Build verification and claim workflows leveraging `claimed_by` / `claimed_at` on `academics_profiles` and `institutes`.
- **Redis read caching**: Cache high-traffic read endpoints (`/lookup/*`, top-rated teachers, featured institutes) with TTL + invalidation on review mutations.

### Mobile
- **Institute Details & Reviews**: Implement the missing institute details route showing institute metadata, affiliated teachers, and institute review listing/submission.
- **Search & filter UX**: Wire up the search bar on `home_screen.dart` and add filter/sort sheets to Teachers and Institutes screens.
- **Create & edit flows**: Allow users to add missing teachers, positions, and institutes; edit/delete their own reviews; and update their own account profile from `user_drawer.dart`.
- **Claim profile flow**: UI for teachers/admins to request profile or institute ownership.

---

## Phase 4 — Multimodal Reviews, Media & Engagement
*Move beyond text-only ratings into a richer social evaluation platform.*

### Server
- **Media uploads**: Integrate **Supabase Storage** (leveraging native Supabase Auth RLS policies) with signed upload URLs for teacher `profile_pic`, `cover_pic`, and review attachments.
- **Multimodal reviews (Issue #25)**: Extend reviews with optional course/subject tags, media attachments, helpfulness upvotes, and a flagging/reporting queue for moderation.
- **Notifications**: Add notification records and Firebase Cloud Messaging (FCM) push delivery for review activity, helpfulness milestones, and claim updates.

### Mobile
- **Image & media support**: Profile/cover image upload, attachment picker in `review_submission_dialog.dart`, and media gallery in review cards.
- **Notifications center**: Wire up the notification bell in `home_screen.dart` with FCM push handling and deep linking via `router.dart`.
- **Engagement actions**: Upvote/helpful toggles, shareable deep links to teacher/institute pages, and in-app report/flag dialog.

---

## Phase 5 — AI & Discovery Intelligence
*Differentiate TeachMeter with high-signal insights (Issue #26).*

### Server
- **AI Review Summaries**: Periodic/cached LLM-generated "Student Consensus" summaries (strengths, teaching style, grading strictness) per teacher and institute.
- **Semantic / natural-language search**: Vector embeddings (`pgvector`) to support queries like *"lenient algorithms professors in Lahore"*.
- **Smart moderation**: LLM-assisted toxicity, defamation, and spam screening to complement the static profanity keyword filter.
- **Analytics & leaderboards**: Department/institute rankings, rating distribution histograms, and rating trends over time.

### Mobile
- **AI Summary card**: Collapsible consensus summary at the top of teacher and institute detail pages.
- **Rankings & visual breakdowns**: Category radar/bar charts and top-rated leaderboards on the Home screen.

---

## Phase 6 — Production Hardening & Store Launch
*Prepare for public release and sustained operations.*

### Server
- Formal Prisma migration workflow (`prisma migrate deploy` in CI/CD), database backups, Sentry release/performance tracking, and load testing on Cloud Run.

### Mobile
- Offline caching & graceful error states, Sentry/Crashlytics integration, accessibility audit, widget & integration tests, and automated Android (Play Store) + iOS (App Store / TestFlight) release pipelines.
