# DualNet Chat — Core User Stories Wiki

---

## US-01: Network Mode Switching & Server Connection
* **As a** user,
* **I want to** configure and switch between an Online Server URL and a Local Wi-Fi Server URL (or scan a QR code),
* **So that** I can message others over local Wi-Fi when the internet is unavailable or switch to online mode when connected.
* **Acceptance Criteria:**
  * Settings screen allows entering `Online Server URL` and `Local Server URL` or scanning a host QR code.
  * Client verifies server reachability via `GET /api/v1/health` before switching modes.
  * Top bar displays clear connection badges: `ONLINE_CONNECTED`, `LOCAL_CONNECTED`, `CONNECTING`, `RECONNECTING`, or `DISCONNECTED`.

---

## US-02: User Authentication & Profile Management
* **As a** user,
* **I want to** register an account, log in securely, and customize my display name and avatar,
* **So that** my identity and conversations are protected on both local and online servers.
* **Acceptance Criteria:**
  * Registration validates unique usernames and hashes passwords using Argon2/bcrypt before saving to SQLite or PostgreSQL.
  * Login issues JWT tokens (`accessToken` & `refreshToken`) required for protected API and Socket.IO endpoints.
  * Users can register and log in locally over Wi-Fi even when the online server is unreachable.

---

## US-03: Real-Time 1-to-1 and Group Messaging
* **As a** user,
* **I want to** send and receive text messages in real time within direct chats or group conversations,
* **So that** I can communicate instantaneously with individuals or my entire team.
* **Acceptance Criteria:**
  * Messages deliver in real time via Socket.IO with accurate status icons: `PENDING (🕒)`, `SENT (✓)`, `DELIVERED (✓✓)`, and `FAILED (!)`.
  * Group creators act as `ADMIN`s to manage group titles and members.
  * Non-members are blocked (`403 Forbidden`) from reading or joining private conversations.

---

## US-04: Offline Outbox & Automatic Retry
* **As a** user experiencing a temporary Wi-Fi drop,
* **I want** my unsent messages to save locally and send automatically once reconnected,
* **So that** I never lose messages or send duplicates when the connection fluctuates.
* **Acceptance Criteria:**
  * Outbound messages receive a client-generated `UUID v4` and save immediately to `IndexedDB` as `PENDING (🕒)`.
  * Upon reconnection, the outbox automatically flushes pending messages in order.
  * The server deduplicates retries using the message `UUID` so duplicate messages never appear.

---

## US-05: Secure Image & File Sharing
* **As a** user,
* **I want to** upload and download images, PDFs, and documents within a chat,
* **So that** I can share files securely over local Wi-Fi or the internet.
* **Acceptance Criteria:**
  * Files upload via HTTP `multipart/form-data` with progress feedback and strict file size/MIME validation.
  * Server renames files using safe `UUID` keys on disk to prevent path traversal attacks.
  * Only authenticated members of the conversation can download attached files (`GET /api/v1/files/:id/download`).