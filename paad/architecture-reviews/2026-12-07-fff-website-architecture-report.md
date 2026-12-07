# Architecture Report — fff-website

* **Date:** 2026-12-07
* **Model:** not recorded
* **PAAD version:** paad:agentic-architecture v2.1.0
* **Commit:** 669f50e0b73ae83ecf16afb0e49e23c956a43aa1
* **Languages:** TypeScript — Next.js 15 (App Router), React 19, NextAuth v5 (beta), Prisma + SQLite, Tailwind v4, web-push, sharp, TipTap, marked
* **Key directories:** `src/app/(app)/` (pages), `src/app/api/` (route handlers), `src/modules/<id>/` (admin, calendar, chat, content, files, forum, klub100, notifications, profile + `registry.ts`), `src/lib/` (auth, storage, push, realtime, activity, i18n, integrations), `src/components/`, `prisma/`, `deploy/`, `.github/workflows/`
* **Scope:** full repository

## Repo Overview

A private, login-protected community site for a small friend group, built as one Next.js monolith with a single SQLite database. It runs as one Docker container behind Caddy on one Hetzner host and is deployed by GitHub Actions. Features are organised as modules (`src/modules/<id>/` for server actions and client components, `src/app/(app)/<id>/` for pages), listed in a typed registry that drives the nav and the dashboard. Cross-cutting infrastructure lives in `src/lib/`: the S3-shaped storage seam, the web-push pipeline, the in-process SSE realtime bus, i18n with Danish as the source of truth, and auth split into an edge-safe config and a Prisma-backed module. The repo has 197 source files (about 32k lines including the dictionaries and the 875-line Prisma schema), 32 migrations and 154 commits. There is no test suite.

## Strengths

### [S-01] Storage is an S3-shaped seam and the only code that touches `fs`
- **Category:** S3 Loose coupling (+S14 Simple, pragmatic abstractions)
- **Impact:** High
- **Explanation:** Every byte goes through opaque flat keys: writes take a stream (`saveUploadStream`) and reads are `openObject(key, range)`, which maps directly onto GetObject plus Range. No other file in `src/` imports `fs`, so the planned S3 migration really is a one-file change. Half-written objects are deleted.
- **Evidence:** `src/lib/storage.ts:8-23,50-79,130-141` (`saveUploadStream`, `openObject`), excerpt: "it is the only place in the codebase that touches `fs`"
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [S-02] Uploads fail loudly instead of storing corrupt bytes; the zip stream respects backpressure
- **Category:** S7 Robust error handling (+S12 Resilience patterns)
- **Impact:** High
- **Explanation:** The upload route compares the bytes it received with the declared `x-file-size` and rejects and deletes a truncated body, so a size cap reintroduced anywhere in the chain fails visibly instead of storing a grey-banded photo. The zip stream pauses JSZip whenever the consumer's `desiredSize <= 0`.
- **Evidence:** `src/app/api/files/upload/route.ts:79-82`, excerpt: "if (declaredSize > 0 && size !== declaredSize) { await deleteObject(storedName); … \"truncated\""; `src/app/api/files/zip/route.ts:84-90`
- **Found by:** Integration & Data, Error Handling & Observability

### [S-03] A typed module registry is the single source of features and visibility
- **Category:** S1 Clear modular boundaries (+S4 Stable dependency direction)
- **Impact:** Medium
- **Explanation:** `modules` and `modulesForUser` decide which features exist and who sees them, and both the layout and the dashboard consume them. The registry's only import is a type. The auth split (`auth.config.ts` with no database, `auth.ts`) and `en satisfies typeof da` keep the core contracts compile-checked.
- **Evidence:** `src/modules/registry.ts:1,18-58` (`ModuleId`, `modulesForUser`), excerpt: "import type { ExtraRole } from \"@/lib/roles\";"
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [S-04] No file-level import cycles; lib and components almost never reach into modules
- **Category:** S4 Dependency direction is stable
- **Impact:** Medium
- **Explanation:** An SCC analysis over every `@/` and relative import found no file-level cycles. Relative imports never cross module directories. Only two files in `lib/` and `components/` import feature modules (see F-05).
- **Evidence:** `src/lib/badge.ts:3` and `src/components/mark-seen.tsx:6` are the only upward imports; relative `../` imports appear only inside `src/modules/files/viewer/`
- **Found by:** Coupling & Dependencies

### [S-05] Narrow, purpose-built seams between modules, including a shared content kernel
- **Category:** S3 Loose coupling (+S1)
- **Impact:** Medium
- **Explanation:** Calendar reaches the forum only through four idempotent functions in `forum/events.ts`. Other modules build file links with the URL helpers in `files/types`. Calendar and forum both parse rich text and claim inline assets through the `content` module instead of keeping their own copies.
- **Evidence:** `src/modules/forum/events.ts:12,31,47,58,76`; `src/modules/files/types.ts:60-83` (`fileUrl`, `thumbUrl`, `downloadUrl`); `src/modules/content/assets.ts:81-90` (`claimAssets`), excerpt: "where: { id: { in: ids }, folderId: null, uploadedById: userId }"
- **Found by:** Coupling & Dependencies, Structure & Boundaries

### [S-06] Realtime is behind a typed event union; files cross to the client only as DTOs
- **Category:** S3 Loose coupling (+S6 Consistent API contracts)
- **Impact:** Medium
- **Explanation:** `RealtimeEvent` is a closed discriminated union, the EventEmitter is a private detail, and client components only `import type` from the module. Files rows are mapped through `fileSelect`/`toFileDTO`, so storage keys never leave the server.
- **Evidence:** `src/lib/realtime.ts:98-143` (`RealtimeEvent`), `:170-180` (`emitEvent`/`subscribe`); `src/modules/files/data.ts` (`toFileDTO`), excerpt: "storage keys never leave the server"
- **Found by:** Coupling & Dependencies, Integration & Data

### [S-07] Small, single-purpose modules where it matters
- **Category:** S2 High cohesion
- **Impact:** Medium
- **Explanation:** One isomorphic classifier (`files/kind.ts`) decides how every file is presented, and the upload route, upload client, viewer and icons all use it. The push pipeline is split into categories, preferences, sender and fan-out. Klub100's server actions are split by concern, with shared rules such as `computeIsCurator` in `shared.ts`.
- **Evidence:** `src/modules/files/kind.ts` (imported at `src/app/api/files/upload/route.ts:12`); `src/lib/notify.ts:43-51`, excerpt: "category: input.section"; `src/modules/klub100/{actions,lyrics-actions,playback-actions,search-actions,spotify-actions}.ts`
- **Found by:** Structure & Boundaries

### [S-08] Domain rules live in pure, dependency-free functions
- **Category:** S13 Domain modeling strength
- **Impact:** Medium
- **Explanation:** Recurrence math and ICS generation are pure exported functions. `recurrence.ts` imports only `fmt`/`Locale`, and `buildIcs` takes `baseUrl` as a parameter. Server actions reuse them to re-validate user-supplied dates. "New for you" is defined once in `sectionFilters`, so the badges and the activity list cannot disagree.
- **Evidence:** `src/modules/calendar/recurrence.ts:1`, excerpt: "import { fmt, type Locale } from \"@/lib/i18n\";"; `src/lib/activity.ts:58-97`, excerpt: "Shared so a badge can never disagree with the items it stands for."
- **Found by:** Structure & Boundaries, Security & Code Quality

### [S-09] The playback engine is framework-free, with injected side effects
- **Category:** S14 Simple, pragmatic abstractions
- **Impact:** Medium
- **Explanation:** The 834-line Klub100 live-mix state machine has no imports. Persistence and UI updates come in through `EngineCallbacks`, which keeps the hardest-to-get-right logic out of React and the server actions.
- **Evidence:** `src/modules/klub100/playback-engine.ts:165,172,209` (`EngineCallbacks`, `class PlaybackEngine`); the file has zero `import` lines
- **Found by:** Structure & Boundaries

### [S-10] Audit and notify side effects cannot break the action that triggered them; push honours the browser contract
- **Category:** S12 Resilience patterns (+S7)
- **Impact:** Medium
- **Explanation:** `logEvent` and `notifyMembers` catch and log their own errors. Push subscriptions that answer 404/410 are pruned. The service worker always shows a notification, falling back to the title "FFF", which is what a `userVisibleOnly` subscription requires (see F-07 for one gap).
- **Evidence:** `src/lib/push.ts:119-131`, excerpt: "if (statusCode === 404 || statusCode === 410) { stale.push(sub.id);"; `src/lib/audit.ts:13`, excerpt: "Must never throw"; `public/sw.js:39-64`, excerpt: "const title = data.title || \"FFF\";"
- **Found by:** Integration & Data, Error Handling & Observability

### [S-11] Desired-state and compare-and-set writes in key places
- **Category:** S12 Resilience patterns
- **Impact:** Medium
- **Explanation:** Mute and attendance take the wanted state and upsert it, so retries and double taps are safe. The preview route claims a thumbnail only while the column is still null and deletes the loser's bytes. DM creation recovers from the P2002 race. Unclaimed chat attachments are garbage-collected after 24 h.
- **Evidence:** `src/app/api/files/upload/preview/route.ts:44-52`, excerpt: "where: { id: file.id, thumbName: null }"; `src/modules/chat/conversation-actions.ts:78-83` (P2002 recovery); `src/modules/chat/actions.ts:717-740` (`setConversationMuted`)
- **Found by:** Integration & Data

### [S-12] External integrations: single-flight token refresh, typed errors, graceful degradation
- **Category:** S12 Resilience patterns (+S7, S9 Configuration discipline)
- **Impact:** Medium
- **Explanation:** Concurrent Spotify refreshes join one in-flight promise, which matters because Spotify rotates the refresh token on every use. `SpotifyAuthError` separates credential failures from transient ones, and the cause is logged while a localised message is returned. The lyrics cache is capped with separate TTLs for hits and misses. Push and Spotify become no-ops or show a notice when their keys are absent.
- **Evidence:** `src/lib/spotify.ts:240,266-271` (`refreshInFlight`); `src/modules/klub100/search-actions.ts:29-37`, excerpt: "if (e instanceof SpotifyAuthError) { return { error: t.errors.searchAuthFailed };"; `src/lib/push.ts:16`, excerpt: "const configured = Boolean(publicKey && privateKey);"
- **Found by:** Integration & Data, Error Handling & Observability

### [S-13] Admin-visible audit log with stable, localised action keys
- **Category:** S8 Observability present
- **Impact:** Medium
- **Explanation:** Mutations across the modules write AuditLog rows that store a stable key plus a snapshot of the names involved. The text is rendered through i18n only when displayed, so the log stays readable in either language.
- **Evidence:** `src/app/(app)/admin/log/page.tsx:17-44` (`describeEvent`), excerpt: "return template ? fmt(template, params) : log.action;"
- **Found by:** Error Handling & Observability

### [S-14] Builds reproduce from the lockfile, and every declared dependency is used
- **Category:** S5 Dependency management hygiene
- **Impact:** Low
- **Explanation:** Docker and CI both run `npm ci`, and the Prisma CLI installed separately in the runtime image is pinned from the lockfile. Every runtime dependency is imported (`@tiptap/pm` is a required peer).
- **Evidence:** `Dockerfile:27`, excerpt: "prisma@$(node -p \"require('./package-lock.json').packages['node_modules/prisma'].version\")"; `.github/workflows/ci.yml:17`
- **Found by:** Coupling & Dependencies

## Flaws/Risks

### [F-01] Deletions cascade through rows but leave stored bytes behind
- **Category:** 26 Poor transactional boundaries (+17 No clear ownership of data)
- **Impact:** High
- **Explanation:** `deleteUser` is a bare `prisma.user.delete`. Cascades remove the member's FileItems (including photos in other people's event folders) and every Klub100 project they created, along with everyone's songs and cheers, and no storage object is deleted. When the last member leaves a group, `leaveGroup` deletes the conversation in a second, non-transactional write, and the attachment rows cascade while their bytes stay on disk. The member case is tracked as FFF-01; the group case is not.
- **Evidence:** `src/modules/admin/actions.ts:74-83`, excerpt: "await prisma.user.delete({ where: { id: userId } });"; `prisma/schema.prisma:665`, excerpt: "uploadedBy   User     @relation(fields: [uploadedById], references: [id], onDelete: Cascade)"; `src/modules/chat/conversation-actions.ts:221-229`, excerpt: "if (remaining.length === 0) { await prisma.conversation.delete("
- **Found by:** Integration & Data

### [F-02] No test suite; critical boundaries and date math are unguarded
- **Category:** 32 Missing or inadequate test coverage for critical paths
- **Impact:** High
- **Explanation:** There are no test files and no test runner, and CI runs only lint, typecheck and build. Nothing tests the inline-type allow-list, Range parsing, the truncated-upload check, JWT revalidation, recurrence/ICS or the unread-count invariants. Some of that logic is module-private (`INLINE_TYPES`, `parseRange`), so it cannot be tested without being exported first.
- **Evidence:** `.github/workflows/ci.yml:17-22` (`npm run lint` / `typecheck` / `build` only); `src/app/api/files/[id]/route.ts:28,39` (`INLINE_TYPES` and `parseRange` are not exported)
- **Found by:** Security & Code Quality

### [F-03] No error boundaries, so a thrown error dead-ends the installed PWA
- **Category:** 20 Weak error handling strategy
- **Impact:** High
- **Explanation:** There is no `error.tsx`, `global-error.tsx` or `not-found.tsx` anywhere under `src/app`. The action guards throw instead of returning `{ error }`, and most client transitions don't catch. A DB hiccup or an expired session therefore shows Next's stock English error page in a standalone window that has no back navigation. Tracked as FFF-03.
- **Evidence:** `find src/app -name error.tsx -o -name global-error.tsx -o -name not-found.tsx` returns nothing; `src/lib/auth.ts:109`, excerpt: "if (!session?.user?.id) throw new Error(\"Not authenticated\");"; `src/modules/forum/post-controls.tsx:36-37` (`startTransition` with no catch)
- **Found by:** Error Handling & Observability

### [F-04] The chat and files client views are god components
- **Category:** 2 God object
- **Impact:** Medium
- **Explanation:** `ConversationView` runs to about 1,170 lines with 26 `useState` and 11 `useEffect`. It owns the SSE connection, outbox and retry, editing, polls, reactions, read cursors, mentions, attachments and the iOS keyboard workaround, and it grew one feature at a time over 20 commits; F-06 and F-08 live inside it. `FileBrowser` runs to about 580 lines with 18 `useState`, covering selection, every sheet, sort, zip and navigation.
- **Evidence:** `src/modules/chat/channel-view.tsx:150-1319` (`export function ConversationView`); `src/modules/files/browser.tsx:62-643` (`export function FileBrowser`)
- **Found by:** Structure & Boundaries

### [F-05] The generic push sender depends upward on chat, creating module-level cycles
- **Category:** 4 High/unstable dependencies (+5 Circular dependencies, module level)
- **Impact:** Medium
- **Explanation:** `sendPushToUsers` calls `getBadgeCount`, which imports chat's data layer. Chat imports `sendPushToUsers`, so chat→push→badge→chat forms a cycle, and every push from any module pays for chat's unread computation (see F-11). The shared `MarkSeen` component and chat both import the notifications module for a helper that just dispatches a window event, while notifications imports chat actions.
- **Evidence:** `src/lib/badge.ts:3`, excerpt: "import { chatUnreadCount, viewerFor } from \"@/modules/chat/data\";"; `src/lib/push.ts:100`, excerpt: "const badgeCount = await getBadgeCount(id).catch(() => undefined);"; `src/components/mark-seen.tsx:6`; `src/modules/notifications/muted-conversations.tsx:8`
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [F-06] A chat send retry duplicates the message and its push
- **Category:** 19 Lack of idempotency
- **Impact:** Medium
- **Explanation:** `clientId` is stored, but it is not unique and nothing looks it up. If a send commits but its response is lost (common on mobile), Retry creates a second message and sends a second push. A retry that carries attachments fails every time because they are already claimed, and `retrySend` passes `undefined` for `replyToId`, so the reply quote is lost.
- **Evidence:** `src/modules/chat/actions.ts:133`, excerpt: "clientId: clientId?.slice(0, 64) || null,"; `prisma/schema.prisma:241`, excerpt: "clientId       String?"; `src/modules/chat/channel-view.tsx:829`, excerpt: "deliverSend(item.clientId, item.body, undefined, item.attachmentIds);"
- **Found by:** Integration & Data

### [F-07] `sendPushToUsers` is documented as "Never throws" but its DB reads are unguarded
- **Category:** 20 Weak error handling strategy
- **Impact:** Medium
- **Explanation:** `recipientsWanting` and `pushSubscription.findMany` run outside any try. Chat calls the sender directly, after the message has been committed and broadcast, so a push-side DB error rejects an action that has already succeeded. The client then marks the message failed, and a retry duplicates it (F-06).
- **Evidence:** `src/lib/push.ts:59,70-78`, excerpt: "Never throws — a failed push must not break the action" vs "await recipientsWanting(" / "await prisma.pushSubscription.findMany("; `src/modules/chat/actions.ts:183-199`
- **Found by:** Error Handling & Observability

### [F-08] Chat edit, delete, react, vote and create-poll ignore the action's error
- **Category:** 20 Weak error handling strategy
- **Impact:** Medium
- **Explanation:** Edit clears the composer before awaiting and then discards the result, so a rejected edit loses the member's text without any message. Create-poll closes its sheet whatever the result. Delete, react and vote give no feedback at all.
- **Evidence:** `src/modules/chat/channel-view.tsx:741-751`, excerpt: "setText(\"\"); … await editMessage(target.id, body);"; `:861-865`, excerpt: "await createPoll(…); setShowPoll(false);"
- **Found by:** Error Handling & Observability

### [F-09] The error contract is inconsistent end to end
- **Category:** 34 Inconsistent error/logging conventions (+24 Inconsistent API contracts)
- **Impact:** Medium
- **Explanation:** The documented `{ error?, ok? }` contract varies between modules. Files adds `message?` and chat uses `ok?: true`, and the guards throw raw English instead of returning a result. At least seven hand-rolled client `run` helpers consume it differently, and only one maps a thrown action to `actionFailed`. Routes return plain-text "Unauthorized", kebab-case JSON codes or JSON English sentences for the same kinds of failure. The Klub100 playback actions return hard-coded English, which breaks the i18n rule in CLAUDE.md.
- **Evidence:** `src/modules/chat/conversation-info.tsx:67-80`, excerpt: "await action().catch(() => ({ error: t.errors.actionFailed }))" vs `src/modules/files/browser.tsx:209-226`, excerpt: "const result = await action();"; `src/app/api/files/upload/route.ts:33,56`, excerpt: "new NextResponse(\"Unauthorized\", { status: 401 })" / "{ error: \"folder-not-found\" }"; `src/modules/klub100/playback-actions.ts:22-24`, excerpt: "{ error: \"Project not found.\" as const }"
- **Found by:** Error Handling & Observability, Integration & Data

### [F-10] No observability plan beyond the audit log
- **Category:** 21 No observability plan
- **Impact:** Medium
- **Explanation:** All of `src` contains 10 ad-hoc `console.*` calls with mismatched prefixes, alongside 33 `.catch(() => {})` and 34 bare `catch {}`. There is no logger, request correlation, health route or container HEALTHCHECK. The only operator view is `docker compose logs`, and the audit log records user actions, not failures.
- **Evidence:** `src/lib/push.ts:122`, excerpt: "console.error(\"[push] send failed:\", statusCode ?? err);" vs `src/lib/auth.ts:52`, excerpt: "console.error(\"Session revalidation failed\", error);"; no HEALTHCHECK in `Dockerfile` or `deploy/docker-compose.yml`
- **Found by:** Error Handling & Observability

### [F-11] Push fan-out runs inline in the request, with no timeout and a full badge computation per recipient
- **Category:** 16 Synchronous-only integration
- **Impact:** Medium
- **Explanation:** Senders await `sendPushToUsers`. For every recipient it computes `getBadgeCount` (a chat unread count per conversation plus four section counts) and then calls `webpush.sendNotification` without a timeout. A slow push service or a large audience delays the member's own action, and there is no queue or scheduler (FFF-10).
- **Evidence:** `src/lib/push.ts:98-116`, excerpt: "await webpush.sendNotification({ endpoint: …, keys: … }, bodyByUser.get(sub.userId)"; `src/modules/chat/actions.ts:183`, excerpt: "await sendPushToUsers(plainRecipients, {"
- **Found by:** Integration & Data

### [F-12] Spotify and LRCLIB calls have no timeouts or backoff, and a hung refresh blocks every waiting caller
- **Category:** 16 Synchronous-only integration
- **Impact:** Medium
- **Explanation:** None of the outbound `fetch` calls pass an AbortSignal or handle 429/Retry-After. Because token refresh is single-flight, one stalled refresh blocks every caller waiting on `refreshInFlight` until undici's default timeouts fire, which can be minutes into a live playback session.
- **Evidence:** `src/lib/spotify.ts:55,105,183,210` (`fetch(…)` with no `signal`); `src/lib/lrclib.ts:36`; `src/lib/spotify.ts:268-270`, excerpt: "pending = refreshUserToken(userId).finally("
- **Found by:** Integration & Data

### [F-13] Editor image uploads land unfiled in the shared files root and are never cleaned up
- **Category:** 17 No clear ownership of data
- **Impact:** Medium
- **Explanation:** `uploadContentAsset` creates a FileItem with `folderId` null and relies on a later `claimAssets`. Recurring events never get a folder, so their images are never claimed, and abandoned drafts and removed images are never claimed either. Chat solves the same problem with a pending state and GC; this path has neither, so the files pile up at the root every member browses.
- **Evidence:** `src/modules/content/actions.ts:28-36` (`prisma.fileItem.create` with no `folderId`); `src/modules/calendar/actions.ts:414-424,446`, excerpt: "kind === \"ADHOC\" ? await prisma.folder.create(…) : null" … "if (folder) await claimAssets("; `src/modules/files/data.ts:131-140` (`listFolder(null)`)
- **Found by:** Integration & Data

### [F-14] Each consumer repeats the attachment-folder lifecycle, and files hard-codes every owner
- **Category:** 9 Shotgun surgery (+17 No clear ownership of data)
- **Impact:** Medium
- **Explanation:** There is no files-owned API for creating an attachment folder. Calendar inlines `folder.create({ kind: "ATTACHMENT" })` three times and forum has its own `ensureThreadFolder`, none of them transactional. `sourceOf` and the Folder schema list event, occurrence and forum thread by hand. When the owner is deleted, the folder stays listed but locked forever: it cannot be renamed, moved or deleted, and it has no source.
- **Evidence:** `src/modules/calendar/actions.ts:417-421,518-521,638-641`, excerpt: "kind: \"ATTACHMENT\""; `src/modules/forum/actions.ts:68-86` (`ensureThreadFolder`); `src/modules/files/data.ts:199-232` (`sourceOf`); `src/modules/files/actions.ts:266`, excerpt: "if (folder.kind === \"ATTACHMENT\") {"
- **Found by:** Structure & Boundaries, Integration & Data

### [F-15] The storage and file-URL abstractions leak at the edges
- **Category:** 6 Leaky abstractions (+13 Inconsistent boundaries)
- **Impact:** Low
- **Explanation:** The Klub100 export runs `path.extname` on storage keys that are meant to be opaque, the only path arithmetic outside `storage.ts`. Content builds `/api/files/<id>` by hand, stores it in TipTap JSON and parses it back with a regex, so the route path is now part of the persisted data format. The `@deprecated deleteUpload` alias is still used in four files, and several routes read through `uploadStream` (which has no Range support) instead of the documented `openObject`.
- **Evidence:** `src/app/api/klub100/export/[id]/route.ts:58`, excerpt: "const ext = path.extname(song.cheers.storedName) || \".audio\";"; `src/modules/content/actions.ts:48`, excerpt: "url: `/api/files/${item.id}`,"; `src/modules/content/assets.ts:51`; `src/lib/storage.ts:113-114`, excerpt: "/** @deprecated use {@link deleteObject}. */ export const deleteUpload = deleteObject;"
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [F-16] Multi-step writes span DB and storage with no transaction or compensation; a GET backfill races
- **Category:** 26 Poor transactional boundaries (+12 Hidden side effects)
- **Impact:** Low
- **Explanation:** The upload routes store bytes and renditions and only then create the row, with no try/catch, so a failure leaves bytes that no row (and no GC) will ever find. `createEvent` and `ensureThreadFolder` chain several separate writes, so concurrent replies can create duplicate folders. The lazy rendition backfill on `GET ?v=thumb|display` says it claims only empty columns, but it runs an unconditional `update` against a stale read, so concurrent first views orphan bytes. Its failures are swallowed, so the image is decoded again on every request.
- **Evidence:** `src/app/api/files/upload/route.ts:60-63,114` (`saveUploadStream` … `prisma.fileItem.create`); `src/modules/forum/actions.ts:75-80`, excerpt: "if (!folderId) { const folder = await prisma.folder.create("; `src/app/api/files/[id]/route.ts:72-73`, excerpt: "Only the columns that are still empty are claimed" vs `:101-109` "await prisma.fileItem.update({ where: { id: file.id }, data });"
- **Found by:** Integration & Data, Error Handling & Observability

### [F-17] Toggle actions and Klub100 position assignment read then write and can race
- **Category:** 19 Lack of idempotency (+26)
- **Impact:** Low
- **Explanation:** `toggleReaction`, `toggleVote` and single-choice `votePoll` read the row and then create or delete it, unlike the desired-state pattern CLAUDE.md praises for mute. A double tap lands on the opposite state, concurrent calls throw P2002/P2025, and a single-choice poll can end up with two votes. `acceptSong` assigns `position: accepted + 1` with no unique constraint, and `attachCheers` deletes the old row before creating the new one.
- **Evidence:** `src/modules/klub100/actions.ts:315-322`, excerpt: "const existing = await prisma.klub100Vote.findUnique(" … `:346-349`, excerpt: "position: accepted + 1"; `src/modules/chat/actions.ts:556+` (`votePoll`)
- **Found by:** Integration & Data

### [F-18] Realtime is in-process and fire-and-forget
- **Category:** 1 Global mutable state (+16 Synchronous-only integration)
- **Impact:** Low
- **Explanation:** The bus, presence map and pending-offline timers are `globalThis` singletons, which is intentional for a single host but means a second instance would split delivery and presence. SSE events carry no `id:`, and the client resyncs only on `visibilitychange`, not when EventSource reconnects while the page is visible. Messages sent during a drop are therefore missed until reload, despite `realtime.ts` saying clients "rehydrate messages from SQLite".
- **Evidence:** `src/lib/realtime.ts:152-165`, excerpt: "const globalForRealtime = globalThis as unknown as { __fffRealtime?: Bus };"; `src/app/api/chat/stream/route.ts:64-65`, excerpt: "write(`data: ${JSON.stringify(event)}\n\n`)"; `src/modules/chat/channel-view.tsx:316-317`, excerpt: "on reconnect we simply resume receiving events"
- **Found by:** Structure & Boundaries, Integration & Data

### [F-19] Module ids, icons and accents are re-declared outside the registry; accents are untyped
- **Category:** 9 Shotgun surgery
- **Impact:** Low
- **Explanation:** `NavItem["id"]` restates the module union by hand instead of deriving it from `ModuleId`. Nav and the dashboard keep separate icon maps, even though CLAUDE.md says icons come from `nav.tsx`. `moduleAccents` is a `Record<string, …>`, so a missing accent compiles and then crashes at `moduleAccents[item.id].text`.
- **Evidence:** `src/components/ui.tsx:69`, excerpt: "export const moduleAccents: Record<string, ModuleAccent> = {"; `src/components/nav.tsx:18-40`; `src/app/(app)/page.tsx:23-31` (`moduleIcons`)
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [F-20] Read-side data access has no consistent home
- **Category:** 13 Inconsistent boundaries (+3 Tight coupling)
- **Impact:** Low
- **Explanation:** Only chat and files have a `data.ts`. 19 pages under `(app)` query Prisma inline. The forum thread page nests calendar includes and imports calendar helpers, so a calendar schema change has to be repeated in forum page code. Chat reads `calendarEvent` and `eventAttendance` directly instead of going through a calendar seam.
- **Evidence:** `src/app/(app)/forum/t/[id]/page.tsx:4,16-22`, excerpt: "import { prisma } from \"@/lib/db\";" + "@/modules/calendar/recurrence"; `src/modules/chat/actions.ts:511`, excerpt: "const event = await prisma.calendarEvent.findUnique({"; `src/modules/chat/data.ts:213`, excerpt: "await prisma.eventAttendance.count({"
- **Found by:** Structure & Boundaries, Coupling & Dependencies

### [F-21] Chat summaries and unread counts run per-conversation queries (N+1)
- **Category:** 15 Chatty service calls (in-process)
- **Impact:** Low
- **Explanation:** `conversationSummaries` issues three queries per visible conversation, and `chatUnreadCount` one count per conversation. The latter also runs once per push recipient via `getBadgeCount`. `files/unread.ts` already shows the batched alternative.
- **Evidence:** `src/modules/chat/data.ts:508-514`, excerpt: "const unread = await prisma.message.count({"; `:613-624`, excerpt: "conversations.map((conversation) => prisma.message.count({"
- **Found by:** Integration & Data

### [F-22] Limits and environment config are spread across files and kept in sync by comments
- **Category:** 22 Configuration sprawl (+28 Magic numbers/strings)
- **Impact:** Low
- **Explanation:** The upload cap lives in five places, not the four CLAUDE.md lists, and Caddy's decimal `210MB` leaves only about 0.28 MB of headroom over 200 MiB. Each module reads `process.env` with its own normalisation and nothing validates it at boot. The two `.env.example` files diverge from each other and from the Dockerfile. The zip route re-types 150 MB instead of importing `MAX_SAVE_BYTES`, and audit action keys are an untyped `string`.
- **Evidence:** `src/modules/content/actions.ts:9`, excerpt: "const MAX_FILE_SIZE = 200 * 1024 * 1024; // matches serverActions.bodySizeLimit"; `deploy/Caddyfile:6,24`, excerpt: "max_size 210MB"; `src/app/api/files/zip/route.ts:22`, excerpt: "const MAX_TOTAL_BYTES = 150 * 1024 * 1024;"; `src/lib/audit.ts:17`, excerpt: "action: string;"
- **Found by:** Error Handling & Observability

### [F-23] Silent failure: blanket swallowing and a test that always reports success
- **Category:** 20 Weak error handling strategy
- **Impact:** Low
- **Explanation:** `deleteObject` ignores every unlink error, not just ENOENT, so a volume or permissions fault leaks storage unseen. `processImage` turns every error into `null` without logging. `sendTestNotification` returns `ok` even when push is unconfigured or nothing was delivered, and the `pushConfigured()` helper that could detect this is never called.
- **Evidence:** `src/lib/storage.ts:110`, excerpt: "await unlink(storedPath(storedName)).catch(() => {});"; `src/modules/notifications/actions.ts:71-83`, excerpt: "await sendPushToUsers([session.user.id], {…}); return { ok: true };"
- **Found by:** Error Handling & Observability

### [F-24] The forum index page writes to the database on every render
- **Category:** 12 Hidden side effects
- **Impact:** Low
- **Explanation:** The page upserts the seeded "Begivenheder" category on every GET. On single-connection SQLite that takes a write lock on a read path, for seed data a migration could own.
- **Evidence:** `src/app/(app)/forum/page.tsx:20`, excerpt: "await ensureEventsCategory();"; `src/modules/forum/events.ts:12-24`, excerpt: "return prisma.forumCategory.upsert({"
- **Found by:** Error Handling & Observability

### [F-25] Dead exports and comments that describe mechanisms the code no longer uses
- **Category:** 31 Dead code / unused dependencies (+34)
- **Impact:** Low
- **Explanation:** Eight exports are referenced only at their own definition. `next.config.ts` says uploads go through server actions, but files now upload through a raw-bytes route. The zip route describes a hidden-form POST that the browser follows, which is exactly the navigation pattern CLAUDE.md forbids; the client actually uses `fetch` and `saveBlob`.
- **Evidence:** `src/lib/push.ts:21` (`pushConfigured`), `src/lib/realtime.ts:188` (`isOnline`), `src/modules/calendar/recurrence.ts:117` (`occurrencesInRange`), plus `isViewable`, `hasThumbnail`, `UserIcon`, `RotateCcwIcon`, `CheckCircleIcon`; `next.config.ts:8`, excerpt: "// Uploads (images, small videos, documents) go through server actions."; `src/app/api/files/zip/route.ts:11`, excerpt: "A POST from a hidden form rather than a GET link"
- **Found by:** Security & Code Quality, Error Handling & Observability

## Coverage Checklist

Statuses count this report's findings only; routed findings are in the security file's checklist.

### Flaw/Risk Types 1–34
| # | Type | Status | Finding |
|---|------|--------|---------|
| 1 | Global mutable state | Observed | #F-18 |
| 2 | God object | Observed | #F-04 |
| 3 | Tight coupling | Observed | #F-20 |
| 4 | High/unstable dependencies | Observed | #F-05 |
| 5 | Circular dependencies | Observed (module level; no file-level cycles) | #F-05 |
| 6 | Leaky abstractions | Observed | #F-15 |
| 7 | Over-abstraction | Not observed | — |
| 8 | Premature optimization | Not observed | — |
| 9 | Shotgun surgery | Observed | #F-14, #F-19 |
| 10 | Feature envy / anemic domain model | Not observed | — |
| 11 | Low cohesion | Not observed | — |
| 12 | Hidden side effects | Observed | #F-16, #F-24 |
| 13 | Inconsistent boundaries | Observed | #F-15, #F-20 |
| 14 | Distributed monolith | Not applicable (single process, single container) | — |
| 15 | Chatty service calls | Observed (in-process N+1) | #F-21 |
| 16 | Synchronous-only integration | Observed | #F-11, #F-12, #F-18 |
| 17 | No clear ownership of data | Observed | #F-01, #F-13, #F-14 |
| 18 | Shared database across services | Not applicable (single service) | — |
| 19 | Lack of idempotency | Observed | #F-06, #F-17 |
| 20 | Weak error handling strategy | Observed | #F-03, #F-07, #F-08, #F-23 |
| 21 | No observability plan | Observed | #F-10 |
| 22 | Configuration sprawl | Observed | #F-22 |
| 23 | Dependency injection misuse | Not observed | — |
| 24 | Inconsistent API contracts | Observed | #F-09 |
| 25 | Business logic in the UI | Not observed | — |
| 26 | Poor transactional boundaries | Observed | #F-01, #F-16 |
| 27 | Temporal coupling | Not observed | — |
| 28 | Magic numbers/strings everywhere | Observed | #F-22 |
| 29 | "Utility" dumping ground | Not observed | — |
| 30 | Security as an afterthought | See security file | see paad/security/ |
| 31 | Dead code / unused dependencies | Observed | #F-25, #F-15 |
| 32 | Missing test coverage for critical paths | Observed | #F-02 |
| 33 | Hard-coded credentials or secrets in source | See security file | see paad/security/ |
| 34 | Inconsistent error/logging conventions | Observed | #F-09, #F-25 |

### Strength Categories S1–S14
| # | Category | Status | Finding |
|---|----------|--------|---------|
| S1 | Clear modular boundaries | Observed | #S-03, #S-05 |
| S2 | High cohesion | Observed | #S-07 |
| S3 | Loose coupling | Observed | #S-01, #S-05, #S-06 |
| S4 | Dependency direction is stable | Observed | #S-03, #S-04 |
| S5 | Dependency management hygiene | Observed | #S-14 |
| S6 | Consistent API contracts | Observed (partial; undercut by #F-09) | #S-06 |
| S7 | Robust error handling | Observed | #S-02, #S-10, #S-12 |
| S8 | Observability present | Observed (audit log only) | #S-13 |
| S9 | Configuration discipline | Observed (partial; see #F-22) | #S-12 |
| S10 | Security built-in | See security file | see paad/security/ |
| S11 | Testability & coverage | Not observed (testable pure seams exist in #S-08, #S-09, but there are no tests; see #F-02) | — |
| S12 | Resilience patterns | Observed | #S-10, #S-11, #S-12 |
| S13 | Domain modeling strength | Observed | #S-08 |
| S14 | Simple, pragmatic abstractions | Observed | #S-01, #S-09 |

## Hotspots

1. `src/modules/chat/` — the risk hotspot. It holds the god component (F-04), the non-idempotent send and its retry (F-06, F-07, F-08), the N+1 summaries (F-21), and chat's role at the centre of the push→badge cycle (F-05).
2. `src/lib/push.ts` + `src/lib/badge.ts` — every module's notifications go through an inline, untimed fan-out that depends on chat internals (F-05, F-07, F-11).
3. `src/lib/storage.ts` + `src/app/api/files/` — the strong core to protect (S-01, S-02, S-11). Its edges are where problems accumulate: deletion paths that skip storage (F-01), uncompensated multi-step writes and the backfill race (F-16), and abstraction leaks (F-15).

## Next Questions

1. When a member is deleted, what should happen to shared content they created, such as event photos, Klub100 projects, and other members' songs within those projects?
2. Is the site expected to stay on a single process indefinitely, or is a second instance on the roadmap? The realtime bus, presence and caches all assume one.
3. Which push sends need to finish before the user's action returns, and which could be deferred if a scheduler existed (FFF-10)?
4. What is the intended home for read queries: a `data.ts` per module, or inline in pages? Should the CLAUDE.md module pattern say so?
5. Which flows are worth covering first once a test runner exists, given that the recurrence, ICS, kind and Range logic are already pure functions?

## Analysis Metadata

- **Agents dispatched:** 5 specialists in parallel — Structure & Boundaries (1, 2, 9, 10, 11, 13, 29 / S1, S2, S13, S14), Coupling & Dependencies (3–8, 23, 27 / S3–S5), Integration & Data (14–19, 24, 26 / S6, S12), Error Handling & Observability (12, 20–22, 25, 28, 34 / S7–S9), Security & Code Quality (30–33 / S10, S11) — then 1 verifier. Each ran as a general-purpose subagent carrying the paad-analyst rules, because the plugin was not installed in this environment.
- **Scope:** full repository; 197 source files (TS/TSX/JS/MJS/CSS/Prisma/shell, migrations excluded), plus deploy/, Dockerfile, .github/workflows/, docs/
- **Raw findings:** 109 (35 strengths, 74 flaws)
- **Verified findings:** 105. The verifier consolidated them into 79 entries, and the reports consolidate related entries further: 39 here and 20 in the security file.
- **Filtered out:** 4 (SB-F6, SB-F8, SB-F10, SQ-F13)
- **By impact:** strengths 2 high, 11 medium, 1 low; flaws 3 high, 11 medium, 11 low (this report's findings only; routed findings are excluded)
- **Security:** 20 finding(s) written to paad/security/agentic-architecture-2026-12-07-fff-website.md
- **Steering files consulted:** CLAUDE.md, README.md, docs/DEPLOYMENT.md, docs/backlog.md, docs/website-review-2026-08.md, docs/klub100-prd.md, docs/klub100-phase2-prd.md, .claude/skills/verify/SKILL.md
