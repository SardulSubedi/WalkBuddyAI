# PROJECT_SPEC.md — WalkBuddyAI

> **THIS FILE IS THE SINGLE SOURCE OF TRUTH.**
> Every coding subagent (Composer 2.5) is stateless and has **no memory of prior conversations**. Before writing any code, you MUST read this entire file. After completing work, you MUST update the **Implementation Roadmap & Live Task Board** (check off `[x]` finished tasks, add discovered sub-tasks) and the **Change Log** at the bottom. Treat this document as the authoritative record of architecture, schema, conventions, and progress.

---

## 1. Project Overview

**WalkBuddyAI** is a personal-safety AI companion mobile app for iOS and Android. A user opens the app and starts a continuous, real-time **video + audio call** with an AI agent. The agent walks with them (figuratively), watching the live video feed, listening to audio, and tracking location while holding a natural conversation.

If the AI detects a potential physical threat (kidnapping, assault, being followed, a struggle, distress in the user's voice), it triggers an **Emergency Escalation Protocol**:

1. **Detection** — multimodal model flags a high-risk situation.
2. **Verification** — AI pauses the conversation and demands the user prove they are safe, via a secure **PIN** OR a **face-in-frame + verbal "I'm okay"** check.
3. **Action** — if the user fails to verify within a timeout, the app calls a (simulated) emergency dispatch API, attaching live GPS location and a situation summary.

All video and audio is **chunked and uploaded continuously** to secure cloud storage during the call so footage survives even if the device is lost/destroyed, and is available for later investigation.

### MVP Goals (Definition of Done for the MVP)

- [ ] A user can register with real name, email, phone, and a government ID photo upload.
- [ ] A user can start a live call: their camera + mic stream to the AI; the AI responds with synthesized voice and on-screen captions.
- [ ] The AI continuously receives video frames + audio and can converse naturally.
- [ ] Background location is tracked during an active call.
- [ ] Video/audio is chunked and uploaded to Supabase Storage during the call (resilient to brief network loss).
- [ ] When a threat is (or is simulated to be) detected, the verification flow runs (PIN or face+voice).
- [ ] On verification failure/timeout, a simulated emergency API is called with location + situation payload, and the event is logged.
- [ ] All call sessions, chunks, and escalation events are recorded in the database.

### Explicit Non-Goals for the MVP

- Real integration with real police/911 dispatch (we **simulate** it via a mock endpoint).
- On-device ML threat detection (threat detection runs server-side / via the multimodal model).
- Payment, subscriptions, social features.
- Multi-language support (English only for MVP).
- Apple/Google production store submission (we target dev/TestFlight/internal builds).

---

## 2. Tech Stack & Environment

> **Pin these versions.** If a version is unavailable, pick the nearest stable release and **record the substitution in the Change Log**. Always prefer Expo-compatible libraries (see Subagent Guidelines).

### Core

| Layer | Technology | Version / Notes |
|---|---|---|
| Language | TypeScript | `^5.4` (strict mode ON) |
| Framework | React Native via **Expo** | Expo SDK **51** (use latest stable 51.x) |
| Navigation | Expo Router | `^3.x` (file-based routing) |
| Runtime (mobile) | React Native | bundled with Expo SDK 51 (RN 0.74.x) |
| Backend / BaaS | **Supabase** | Auth + Postgres + Storage + Edge Functions |
| Supabase client | `@supabase/supabase-js` | `^2.x` |
| AI Engine | **Gemini 2.0 Multimodal Live API** (primary) | over WebSockets; OpenAI Realtime API as documented fallback |
| State management | Zustand | `^4.x` (lightweight, async-friendly) |
| Server-state / caching | TanStack Query | `^5.x` (for REST/DB reads) |

### Package Manager & Tooling

- **Package manager:** `npm` (committed `package-lock.json`). Do not mix in `yarn`/`pnpm`.
- **Node:** `>=18.18 <21`.
- **Linting/format:** ESLint (`expo lint` config) + Prettier. Run before marking a task done.
- **Env management:** `react-native-dotenv` or Expo's `app.config.ts` + `process.env.EXPO_PUBLIC_*`. Secrets that must NOT ship in the client (service-role key, AI API key) live ONLY in Supabase Edge Functions / server env.

### Key Expo / RN Libraries (verify Expo SDK 51 compatibility before installing)

| Purpose | Library | Notes |
|---|---|---|
| Camera + frame capture | `expo-camera` | Primary. For continuous frame grabbing during a call. |
| Audio capture/playback | `expo-av` (or `expo-audio` if stable in SDK 51) | Record mic; play AI TTS audio. |
| Background location | `expo-location` + `expo-task-manager` | `startLocationUpdatesAsync` with a background task. |
| Background upload | `expo-file-system` (uploadAsync) + `expo-background-task`/`expo-task-manager` | Resumable/queued chunk uploads off the UI thread. |
| Secure storage (PIN, tokens) | `expo-secure-store` | Encrypted keychain/keystore. |
| Local PIN hashing | `expo-crypto` | Never store raw PIN. |
| Image picker (ID upload) | `expo-image-picker` | Government ID capture. |
| Permissions | built into the above modules | Request granularly, explain why. |
| WebSockets | native `WebSocket` API (built into RN) | For AI Live API streaming. |
| Notifications (optional MVP) | `expo-notifications` | Alert user during verification countdown. |

> ⚠️ **EAS Dev Build required.** Continuous camera frame streaming, background location, and background uploads exceed Expo Go's capabilities. The app MUST run on an **EAS development build** (`expo-dev-client`), not Expo Go. Document this in the README during setup.

---

## 3. System Architecture & Data Flow

### 3.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     MOBILE APP (Expo RN)                   │
│                                                            │
│  Camera ─┐                                                 │
│  Mic ────┼─► Capture layer ─► WS Client ─┐                 │
│  GPS ────┘                                │                 │
│                                            ▼                 │
│  Chunk Recorder ─► Upload Queue ─► Supabase Storage         │
│                                            │                 │
│  UI (Expo Router screens) ◄── Zustand store│                 │
└────────────────────────────────────────────┼───────────────┘
                                              │ (WSS)
                  ┌───────────────────────────┼───────────────┐
                  │     Supabase Edge Function (AI Relay)       │
                  │  - holds AI provider API key (server-side)  │
                  │  - proxies WS frames/audio to Gemini Live   │
                  │  - receives AI events (text, audio, alerts) │
                  │  - writes CallLogs / EscalationEvents       │
                  └───────────────┬─────────────────────────────┘
                                  │
                ┌─────────────────┼──────────────────┐
                │  Gemini 2.0 Multimodal Live API     │
                │  (video frames + audio in, AI out)  │
                └─────────────────────────────────────┘

                  Supabase Postgres  ◄── DB reads/writes (RLS)
                  Supabase Storage   ◄── ID images, video/audio chunks
                  Mock Emergency API ◄── simulated 911 dispatch
```

**Key architectural decision — AI Relay via Edge Function:** The AI provider API key must **never** be embedded in the mobile client. The app opens a WebSocket to a **Supabase Edge Function (the "AI Relay")**, which authenticates the user (Supabase JWT), then maintains the upstream WebSocket to Gemini Live, forwarding media in and AI events out. The relay is also the trusted place to persist `call_logs` and `escalation_events`. (If a Deno Edge Function cannot sustain long-lived WS in your environment, fall back to a tiny Node WS relay deployed separately — record the decision in the Change Log.)

### 3.2 Frontend Folder / Component Structure

```
WalkBuddyAI/
├── app/                              # Expo Router (file-based routes)
│   ├── _layout.tsx                   # Root layout, providers (Supabase, Query, Zustand init)
│   ├── index.tsx                     # Splash / auth gate (redirects based on session)
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── sign-in.tsx
│   │   ├── sign-up.tsx               # name, email, phone, password
│   │   └── onboarding-id.tsx         # government ID upload step
│   ├── (app)/
│   │   ├── _layout.tsx               # authed stack; ensures onboarding complete
│   │   ├── home.tsx                  # "Start Walk" entry screen
│   │   ├── call.tsx                  # ACTIVE AI CALL screen (camera + captions + controls)
│   │   ├── verify.tsx                # Emergency verification modal/screen (PIN or face+voice)
│   │   ├── history.tsx               # past call logs
│   │   └── settings.tsx             # emergency contacts, PIN setup, permissions
│   └── +not-found.tsx
│
├── src/
│   ├── lib/
│   │   ├── supabase.ts               # Supabase client singleton
│   │   ├── env.ts                    # typed env access
│   │   └── logger.ts
│   ├── services/
│   │   ├── ws/
│   │   │   ├── AiSocket.ts           # WebSocket client to AI Relay (connect, send, events)
│   │   │   ├── protocol.ts           # message framing types & (de)serialization
│   │   │   └── mediaEncoder.ts       # frame → base64/jpeg, audio PCM chunking
│   │   ├── media/
│   │   │   ├── FrameSampler.ts       # samples camera frames at N fps off UI thread
│   │   │   ├── AudioStreamer.ts      # mic capture → PCM/opus chunks
│   │   │   └── ChunkRecorder.ts      # records call to local files, splits into chunks
│   │   ├── upload/
│   │   │   ├── UploadQueue.ts        # persistent queue, retry/backoff, background-safe
│   │   │   └── storage.ts            # Supabase Storage put/signed-url helpers
│   │   ├── location/
│   │   │   └── BackgroundLocation.ts # task-manager registration + updates
│   │   ├── escalation/
│   │   │   ├── EscalationManager.ts  # state machine: monitoring→verifying→dispatched/cleared
│   │   │   ├── verification.ts       # PIN check (hashed) + face/voice check orchestration
│   │   │   └── emergencyApi.ts       # calls the simulated dispatch endpoint
│   │   └── auth/
│   │       └── session.ts
│   ├── stores/
│   │   ├── useAuthStore.ts
│   │   ├── useCallStore.ts           # call state, captions, AI status, escalation state
│   │   └── useSettingsStore.ts
│   ├── components/
│   │   ├── call/CaptionFeed.tsx
│   │   ├── call/CallControls.tsx
│   │   ├── call/AiStatusBadge.tsx
│   │   ├── verify/PinPad.tsx
│   │   ├── verify/FaceCheck.tsx
│   │   └── common/                   # Button, Screen, Spinner, etc.
│   ├── hooks/
│   │   ├── usePermissions.ts
│   │   ├── useAiCall.ts              # ties AiSocket + media + store together
│   │   └── useBackgroundLocation.ts
│   ├── theme/                        # colors, spacing, typography
│   └── types/                        # shared TS types (DB rows, protocol, domain)
│
├── supabase/
│   ├── migrations/                   # SQL schema migrations (source of truth for DB)
│   ├── functions/
│   │   ├── ai-relay/                 # WebSocket relay to Gemini Live
│   │   ├── emergency-dispatch/       # simulated 911 endpoint
│   │   └── _shared/                  # CORS, auth helpers
│   └── seed.sql
│
├── assets/
├── app.config.ts                     # Expo config (permissions strings, plugins)
├── eas.json                          # EAS build profiles (dev-client)
├── .env.example
├── package.json
├── tsconfig.json
└── PROJECT_SPEC.md                   # (this file)
```

### 3.3 Supabase Database Schema

> SQL lives in `supabase/migrations/`. Every table has **Row Level Security (RLS) enabled**. Users can only read/write their own rows. Service-role (used by Edge Functions) bypasses RLS for trusted writes.

> Note: `users` profile rows reference `auth.users` (Supabase's managed auth table). We store the app profile in `public.profiles` but the spec names it conceptually "Users".

#### Table: `profiles` (the "Users" table)

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `uuid` | **PK**, = `auth.users.id` (FK, on delete cascade) |
| `full_name` | `text` | NOT NULL (real legal name) |
| `email` | `text` | NOT NULL, unique (mirrors auth email) |
| `phone` | `text` | NOT NULL (E.164 format) |
| `id_document_path` | `text` | Storage path to government ID image; NULL until uploaded |
| `id_verified` | `boolean` | default `false` (manual/auto review flag) |
| `pin_hash` | `text` | hashed safety PIN (NULL until set). **Never store raw PIN.** |
| `onboarding_complete` | `boolean` | default `false` |
| `created_at` | `timestamptz` | default `now()` |
| `updated_at` | `timestamptz` | default `now()` (trigger to auto-update) |

#### Table: `emergency_contacts` (the "Contacts" table)

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `uuid` | **PK**, default `gen_random_uuid()` |
| `user_id` | `uuid` | **FK** → `profiles.id` (on delete cascade), NOT NULL |
| `name` | `text` | NOT NULL |
| `phone` | `text` | NOT NULL (E.164) |
| `relationship` | `text` | nullable (e.g. "Mom", "Roommate") |
| `is_primary` | `boolean` | default `false` |
| `notify_on_escalation` | `boolean` | default `true` |
| `created_at` | `timestamptz` | default `now()` |

#### Table: `call_logs` (the "CallLogs" table)

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `uuid` | **PK**, default `gen_random_uuid()` |
| `user_id` | `uuid` | **FK** → `profiles.id`, NOT NULL |
| `started_at` | `timestamptz` | NOT NULL, default `now()` |
| `ended_at` | `timestamptz` | nullable (set when call ends) |
| `status` | `text` | enum-like: `active` \| `completed` \| `escalated` \| `dispatched` \| `error` |
| `start_location` | `jsonb` | `{ lat, lng, accuracy, ts }` |
| `end_location` | `jsonb` | nullable |
| `last_known_location` | `jsonb` | updated periodically during call |
| `transcript_summary` | `text` | nullable (AI conversation summary) |
| `escalation_triggered` | `boolean` | default `false` |
| `created_at` | `timestamptz` | default `now()` |

#### Table: `video_chunks` (the "VideoChunks" table)

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `uuid` | **PK**, default `gen_random_uuid()` |
| `call_id` | `uuid` | **FK** → `call_logs.id` (on delete cascade), NOT NULL |
| `user_id` | `uuid` | **FK** → `profiles.id`, NOT NULL (denormalized for RLS) |
| `sequence` | `integer` | NOT NULL (chunk order within call, 0-based) |
| `storage_path` | `text` | NOT NULL (path in `call-media` bucket) |
| `media_type` | `text` | `video` \| `audio` \| `av` |
| `duration_ms` | `integer` | nullable |
| `size_bytes` | `bigint` | nullable |
| `chunk_location` | `jsonb` | location at time of chunk |
| `upload_status` | `text` | `pending` \| `uploaded` \| `failed` |
| `recorded_at` | `timestamptz` | NOT NULL |
| `created_at` | `timestamptz` | default `now()` |

> **Unique constraint:** `(call_id, sequence)` to prevent duplicate chunk rows on retry.

#### Table: `escalation_events` (supporting table — required for the protocol)

| Column | Type | Constraints / Notes |
|---|---|---|
| `id` | `uuid` | **PK**, default `gen_random_uuid()` |
| `call_id` | `uuid` | **FK** → `call_logs.id`, NOT NULL |
| `user_id` | `uuid` | **FK** → `profiles.id`, NOT NULL |
| `trigger_reason` | `text` | what the AI/flag reported |
| `detected_at` | `timestamptz` | NOT NULL, default `now()` |
| `verification_method` | `text` | `pin` \| `face_voice` \| `none` |
| `verification_result` | `text` | `pending` \| `verified_safe` \| `failed` \| `timed_out` |
| `dispatched` | `boolean` | default `false` |
| `dispatch_payload` | `jsonb` | the data sent to the simulated emergency API |
| `dispatch_response` | `jsonb` | mock response |
| `resolved_at` | `timestamptz` | nullable |

#### Supabase Storage Buckets

| Bucket | Public? | Contents | Path convention |
|---|---|---|---|
| `id-documents` | **private** | government ID images | `{user_id}/id.{ext}` |
| `call-media` | **private** | video/audio chunks | `{user_id}/{call_id}/{sequence}.{ext}` |

> Access via **signed URLs** only. RLS/storage policies must restrict objects to their owning `user_id` (path-prefix policy). Edge Functions (service role) may read all for investigation tooling.

### 3.4 WebSocket Architecture (Streaming Without Lagging the App)

**Goal:** stream live video frames + audio to the AI with low latency, and receive AI text/audio/alerts — **without blocking the JS/UI thread** or saturating the network.

#### Connection lifecycle
1. App authenticates with Supabase → obtains JWT.
2. App opens `wss://<project>.functions.supabase.co/ai-relay?call_id=...` with the JWT in the connect message (first frame) or `Authorization` header.
3. Relay validates JWT, creates/loads the `call_logs` row, opens upstream WS to Gemini Live, and sends a `ready` event back.
4. App begins streaming media; relay forwards. AI events flow back over the same socket.
5. On hang-up / error, both sockets close; relay finalizes `call_logs.ended_at` + summary.

#### Message framing (`src/services/ws/protocol.ts`)
Use **JSON control messages** for events and **compact binary or base64 payloads** for media. Recommended envelope:

```jsonc
// Client → Relay
{ "t": "video", "seq": 12, "ts": 1719000000123, "mime": "image/jpeg", "data": "<base64>" }
{ "t": "audio", "seq": 40, "ts": 1719000000150, "mime": "audio/pcm;rate=16000", "data": "<base64>" }
{ "t": "control", "action": "start" | "stop" | "verify_result", "payload": {...} }

// Relay → Client
{ "t": "ai_text", "text": "I'm here with you. Where are you headed?" }
{ "t": "ai_audio", "mime": "audio/pcm;rate=24000", "data": "<base64>" }
{ "t": "alert", "level": "threat", "reason": "raised voices + sudden movement", "confidence": 0.82 }
{ "t": "status", "state": "ready" | "listening" | "thinking" }
```

#### Anti-lag rules (MANDATORY)
- **Frame rate throttling:** sample video at **1–2 fps** for the AI (NOT the camera's full 30/60 fps). Downscale frames to **≤ 512px** longest edge and JPEG-encode at moderate quality before sending. The on-screen camera preview stays smooth; only the *AI-bound* sample is throttled.
- **Audio chunking:** capture mic as small PCM/opus chunks (e.g., **20–100 ms** frames, 16 kHz mono) and stream continuously. Audio is the priority channel for conversation latency.
- **Backpressure / drop-old policy:** maintain a small bounded send queue. If `WebSocket.bufferedAmount` exceeds a threshold (e.g., 256 KB) **drop the oldest video frame** rather than queueing — never block. Audio frames get priority and are dropped last.
- **Off-thread work:** do JPEG encode / base64 / PCM packing in a way that avoids the JS UI thread where possible (use native modules' callbacks, `InteractionManager`, or batched timers). Never do heavy encoding inside React render.
- **Separate concerns:** the **AI stream** (throttled, lossy, low-res — for understanding) is *separate* from the **recording/upload pipeline** (full-quality chunks saved to Storage for evidence). They share the camera/mic capture but have different fidelity and reliability requirements.
- **Heartbeat & reconnect:** ping every ~15s; on disconnect, exponential backoff reconnect (1s,2s,4s… cap 30s). Buffer the most recent state so the call can resume; recording/upload continues locally during a network gap.
- **Time sync:** every media message carries `ts` (client epoch ms) and `seq` so the relay/AI can order frames and the recorder can align audio+video.

---

## 4. Privacy, Permissions & Performance

### Permissions (request lazily, explain clearly)
- **Camera** (`expo-camera`) — required to start a call. Explain: "WalkBuddy watches your surroundings during a walk."
- **Microphone** (`expo-av`) — required to converse and detect audio distress.
- **Location, Always/Background** (`expo-location`) — required so we can send your live location to help if you're in danger. Request **When-In-Use first**, then upgrade to **Always** with a dedicated rationale screen.
- iOS `Info.plist` / Android manifest strings are configured in `app.config.ts` (`NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSLocationAlwaysAndWhenInUseUsageDescription`, `UIBackgroundModes: location, audio`; Android `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE`).

### Background location
- Register a background task with `expo-task-manager` and start `Location.startLocationUpdatesAsync` with `accuracy: High`, a sensible `distanceInterval`/`timeInterval`, and a **foreground service notification on Android** ("WalkBuddy is keeping you safe").
- During an active call, push `last_known_location` updates to `call_logs` periodically (e.g., every 10–20s or every N meters). Keep the latest fix in memory for instant inclusion in an escalation payload.
- Stop background updates when the call ends to preserve battery/privacy.

### Background video chunking & upload (no UI-thread blocking)
- **Record locally first, upload second.** `ChunkRecorder` writes fixed-length chunks (e.g., 10–30s) to `expo-file-system` documentDirectory. Recording to disk is handled by the native recorder, not JS.
- `UploadQueue` is a **persistent** queue (its state survives app backgrounding/restart, e.g., stored via SecureStore/AsyncStorage or a SQLite table). It uploads chunks via `FileSystem.uploadAsync` (multipart/binary) to Supabase Storage with **retry + exponential backoff**, and only deletes the local file after a confirmed upload + DB row insert.
- Run uploads off the UI thread; use `expo-background-task`/`TaskManager` so queued uploads continue/resume when the app is backgrounded. Mark each `video_chunks.upload_status` as `pending → uploaded`/`failed`.
- Resilience: a brief network outage must NOT lose footage — chunks stay on disk until uploaded. On reconnect, the queue drains in order.

### Secure ID & data storage
- Government ID images go to the **private** `id-documents` bucket; access only via short-lived signed URLs. Never expose publicly.
- **PIN** is hashed client-side (`expo-crypto`, salted) and stored as `pin_hash`; the raw PIN is never transmitted or stored. PIN entry attempts are rate-limited locally.
- Auth tokens and the PIN salt live in `expo-secure-store` (Keychain/Keystore), never AsyncStorage.
- AI provider keys and Supabase service-role key live **only** server-side (Edge Function env). The client uses the **anon** key + user JWT.
- All network traffic over TLS/WSS. RLS enforced on every table. Storage policies path-scoped to `user_id`.

### Performance
- Keep React renders cheap during a call; route high-frequency media events through Zustand selectors / refs, not full re-renders.
- Camera preview at native fps; AI sampling throttled (see §3.4).
- Avoid base64 bloat where binary WS frames are feasible; if base64 is required by the provider, downscale aggressively.
- Battery: throttle location/frame rates; stop all background tasks promptly when a call ends.

---

## 5. Subagent Coding Guidelines (READ EVERY TIME)

1. **This file is law.** Read `PROJECT_SPEC.md` fully before coding. Follow the architecture, schema, naming, and folder structure exactly. If you must deviate, document why in the **Change Log** and update the relevant section.
2. **Update the task board.** When you finish a task, change its `[ ]` to `[x]` in §6. If you discover a needed sub-task, add it as a new checkbox in the correct phase. Never silently leave the board stale.
3. **One phase at a time, in order.** Do not start a later phase's tasks if earlier blocking tasks are incomplete, unless explicitly told to. Respect the "Blocked by" notes.
4. **Prioritize Expo-compatible libraries.** Prefer official `expo-*` modules. Before adding any native dependency, confirm it works with Expo SDK 51 + EAS dev build (not just bare RN). If a library needs custom native code, prefer an Expo Config Plugin and note it.
5. **Do not mock data unless specified.** Wire real Supabase/AI calls. The ONLY sanctioned mock is the **emergency dispatch API** (it must be a clearly-labeled simulation) and any item explicitly marked "(mock)" on the task board. Never fake auth, DB, or storage.
6. **Secrets discipline.** Never hardcode API keys. Never put the AI provider key or service-role key in client code. Use env + Edge Functions. Add new env vars to `.env.example` (with placeholder values) and document them.
7. **TypeScript strict.** No `any` unless justified with a comment. Generate/maintain DB types in `src/types`. Keep `tsc` and `expo lint` clean before marking a task done.
8. **Migrations are the schema source of truth.** All DB changes go through SQL files in `supabase/migrations/`. Never rely on manual dashboard edits without a matching migration file. Keep §3.3 in sync with migrations.
9. **Small, verifiable commits per task.** Each task should result in a runnable state. Don't leave the project broken between tasks.
10. **No secrets/PII in logs.** Don't log ID images, raw PINs, tokens, or full transcripts. Use `src/lib/logger.ts`.
11. **Respect the two-pipeline rule.** Keep the low-fidelity AI stream and the full-fidelity evidence recording/upload separate (see §3.4).
12. **Comments explain *why*, not *what*.** Don't narrate code. No redundant comments.
13. **When blocked or ambiguous,** leave a `// TODO(spec):` note, add a checkbox to the board describing the open question, and pick the most reasonable spec-aligned default rather than stalling.

---

## 6. Implementation Roadmap & Live Task Board

> Legend: `[ ]` Todo · `[x]` Done. Work top-to-bottom. Keep this board accurate — it is how the next subagent knows what to do.

### Phase 0 — Project Setup & Foundations
- [ ] Initialize Expo app (SDK 51, TypeScript, Expo Router): `npx create-expo-app` with the router template; set `package.json` name to `walkbuddyai`.
- [ ] Enable TypeScript strict mode in `tsconfig.json`.
- [ ] Configure `app.config.ts`: app name, slug, scheme `walkbuddy`, iOS/Android permission strings, `UIBackgroundModes` (location, audio), Android background/foreground-service permissions, plugins (`expo-camera`, `expo-location`, `expo-av`, `expo-secure-store`, `expo-image-picker`, `expo-task-manager`).
- [ ] Add `eas.json` with a **development** profile using `expo-dev-client`. Document EAS dev-build requirement in `README.md`.
- [ ] Set up ESLint + Prettier; add `lint`/`typecheck` npm scripts.
- [ ] Create `.env.example` with: `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_ANON_KEY` (client) and server-only placeholders (`SUPABASE_SERVICE_ROLE_KEY`, `GEMINI_API_KEY`, `EMERGENCY_API_URL`).
- [ ] Create `src/lib/env.ts` (typed env access) and `src/lib/supabase.ts` (client singleton).
- [ ] Add base theme (`src/theme`) and common components (`Button`, `Screen`, `Spinner`).
- [ ] Set up Zustand stores skeleton (`useAuthStore`, `useCallStore`, `useSettingsStore`) and TanStack Query provider in root `_layout.tsx`.
- [ ] Create README with setup, env, EAS dev-build, and Supabase init instructions.

### Phase 1 — Supabase Backend & Schema
- [ ] Create Supabase project; record URL + anon key in `.env` (local), placeholders in `.env.example`.
- [ ] Migration: `profiles` table (§3.3) + `updated_at` trigger.
- [ ] Migration: `emergency_contacts` table.
- [ ] Migration: `call_logs` table.
- [ ] Migration: `video_chunks` table (+ unique `(call_id, sequence)`).
- [ ] Migration: `escalation_events` table.
- [ ] Enable **RLS** on all tables + owner-only policies (`user_id = auth.uid()`).
- [ ] Create Storage buckets `id-documents` and `call-media` (private) + path-scoped access policies.
- [ ] Trigger/function: auto-create a `profiles` row on new `auth.users` signup.
- [ ] Generate TypeScript DB types into `src/types/db.ts`.

### Phase 2 — Auth & Strict Onboarding
- [ ] Auth gate in `app/index.tsx` (redirect to `(auth)` or `(app)` based on session + `onboarding_complete`).
- [ ] `sign-up.tsx`: collect real name, email, phone (E.164 validation), password; create auth user + populate `profiles`.
- [ ] `sign-in.tsx`: email/password sign-in; error handling.
- [ ] `onboarding-id.tsx`: capture/pick government ID (`expo-image-picker`), upload to `id-documents` bucket, set `id_document_path`.
- [ ] PIN setup UI (in onboarding or settings): hash with `expo-crypto` + salt in SecureStore, store `pin_hash`.
- [ ] Mark `onboarding_complete = true` only after name/email/phone + ID + PIN are all present; enforce gate in `(app)/_layout.tsx`.
- [ ] `settings.tsx`: manage emergency contacts (CRUD into `emergency_contacts`), change PIN, review permissions.
- [ ] `usePermissions.ts` hook + rationale screens for camera, mic, location (When-In-Use → Always upgrade flow).

### Phase 3 — Media Capture & Streaming Pipeline (no AI yet)
- [ ] `call.tsx` screen scaffold: full-screen camera preview (`expo-camera`) + controls (`CallControls`) + status badge + caption feed (placeholder).
- [ ] `FrameSampler.ts`: sample frames at 1–2 fps, downscale ≤512px, JPEG encode (decoupled from preview fps).
- [ ] `AudioStreamer.ts`: capture mic as small PCM chunks (16 kHz mono, ~20–100 ms).
- [ ] `protocol.ts`: define message envelope types (client→relay, relay→client) per §3.4.
- [ ] `mediaEncoder.ts`: frame/audio → wire format (base64/binary) + seq/ts tagging.
- [ ] `AiSocket.ts`: WebSocket client — connect (with JWT), send with backpressure (`bufferedAmount` drop-old policy), heartbeat, exponential-backoff reconnect.
- [ ] `useAiCall.ts`: orchestrate sampler + audio + socket + `useCallStore`; expose start/stop.
- [ ] Verify end-to-end streaming to a temporary echo relay (no AI yet) without UI lag; confirm frame drop under load works.

### Phase 4 — Recording & Resilient Upload Pipeline
- [ ] `ChunkRecorder.ts`: record full-quality A/V to local chunk files (10–30s each) via native recorder.
- [ ] `storage.ts`: Supabase Storage upload helpers (signed/multipart via `FileSystem.uploadAsync`).
- [ ] `UploadQueue.ts`: persistent queue (survives restart), retry/backoff, ordered drain, delete-local-after-confirmed-upload.
- [ ] Insert `video_chunks` rows on each successful upload (`pending → uploaded`/`failed`), with `chunk_location`.
- [ ] Hook recording+upload into call start/stop; ensure it runs off the UI thread and continues when backgrounded (`expo-background-task`/`TaskManager`).
- [ ] Test: kill network mid-call → chunks persist locally → drain on reconnect; no footage lost.

### Phase 5 — Background Location
- [ ] `BackgroundLocation.ts`: register `expo-task-manager` task; `startLocationUpdatesAsync` (High accuracy) with Android foreground-service notification.
- [ ] `useBackgroundLocation.ts`: start on call begin, stop on call end; keep latest fix in `useCallStore`.
- [ ] Periodically update `call_logs.last_known_location`; set `start_location`/`end_location`.
- [ ] Test background behavior (app minimized) on a real device.

### Phase 6 — AI Relay & Live Conversation
- [ ] `supabase/functions/ai-relay`: WebSocket Edge Function — validate JWT, open upstream WS to **Gemini 2.0 Multimodal Live API**, forward media in / AI events out. (Fallback: standalone Node WS relay — record decision if used.)
- [ ] Relay creates `call_logs` row on connect (`status='active'`, `start_location`), finalizes `ended_at` + `transcript_summary` on close.
- [ ] Wire `AiSocket.ts` to the real relay URL; handle `ai_text`, `ai_audio`, `status`, `alert` events.
- [ ] `CaptionFeed.tsx`: render live AI text; `AiStatusBadge.tsx`: show listening/thinking/ready.
- [ ] Play AI TTS audio (`ai_audio`) via `expo-av`; manage echo/duplex so mic + playback coexist.
- [ ] Tune AI system prompt for a calm, conversational safety companion + threat-flagging behavior (emits `alert` events with reason+confidence).
- [ ] End-to-end test: natural conversation while walking; confirm low latency and stable stream.

### Phase 7 — Emergency Escalation Protocol
- [ ] `EscalationManager.ts`: state machine `monitoring → verifying → (verified_safe | dispatched) → resolved`. Triggered by `alert` event (or a manual "panic" + a dev "simulate threat" button).
- [ ] On trigger: create `escalation_events` row, pause AI conversation, route to `verify.tsx`, start a countdown timer.
- [ ] `verify.tsx` + `PinPad.tsx`: PIN entry → compare against `pin_hash` (hashed). Success → `verified_safe`, resume call.
- [ ] `FaceCheck.tsx`: face-in-frame + verbal "I'm okay" path (face presence via camera + a short audio confirmation). Success → `verified_safe`.
- [ ] On timeout / repeated failure → `verification_result='failed'/'timed_out'`.
- [ ] `supabase/functions/emergency-dispatch`: **simulated** 911 API (clearly labeled mock) — accepts payload, returns mock dispatch confirmation.
- [ ] `emergencyApi.ts`: build `dispatch_payload` (user identity, live `last_known_location`, situation summary, recent chunk references) and call the mock endpoint.
- [ ] On dispatch: update `escalation_events` (`dispatched=true`, store payload+response), set `call_logs.status='dispatched'`, optionally notify `emergency_contacts` (mock/log).
- [ ] Add a **dev-only "Simulate Threat"** control to test the full flow deterministically.
- [ ] Test all branches: PIN success, face/voice success, failure→dispatch, timeout→dispatch.

### Phase 8 — History, Polish & Testing
- [ ] `history.tsx`: list past `call_logs` (status, time, location, escalation flag); detail view with chunk list (signed URLs) + escalation events.
- [ ] Error states, loading states, empty states across screens; offline handling.
- [ ] UI/UX polish: theming, accessibility, large emergency-friendly tap targets, haptics on escalation.
- [ ] Battery/performance pass: confirm frame/location throttling, prompt background-task teardown on call end.
- [ ] Security pass: verify RLS, storage policies, no secrets in client, PIN never stored raw, signed-URL-only media.
- [ ] Manual E2E test script: onboarding → call → conversation → simulated threat → verify/dispatch → review in history.
- [ ] Unit tests for `verification.ts` (PIN hashing/compare), `UploadQueue` (retry/order), `protocol` (serialize/deserialize), `EscalationManager` (state transitions).
- [ ] Build EAS dev builds for iOS + Android; smoke test on real devices.
- [ ] Update README + finalize `.env.example`; confirm §3.3 matches migrations.

---

## 7. Open Questions / Decisions Log

> Record unresolved questions and the defaults chosen. Subagents: append here instead of stalling.

- [ ] **AI provider final choice:** Spec defaults to **Gemini 2.0 Multimodal Live**. If switched to OpenAI Realtime, update §2, §3.1, §3.4, Phase 6.
- [ ] **Edge Function WS viability:** Confirm Supabase Edge Functions sustain long-lived WebSockets in target region; if not, deploy a small Node WS relay and document URL/config.
- [ ] **Audio codec on wire:** PCM16 vs Opus — pick based on AI provider requirements; record choice.
- [ ] **Chunk length & frame fps:** start at 15s chunks / 1.5 fps AI sampling; tune from device testing.

---

## 8. Change Log

> Append an entry (date — subagent/author — summary) whenever you make a notable architectural change, version substitution, or deviation from this spec.

- 2026-06-22 — Initial spec authored. Defined architecture, schema, WS streaming rules, permissions/performance strategy, subagent guidelines, and the full phased task board.
