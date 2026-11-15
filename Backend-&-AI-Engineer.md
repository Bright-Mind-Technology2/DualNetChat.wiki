# DualNet Chat — Backend & AI Engineer Wiki

**Assigned Engineers:** Hoeung Chongyean & Leng Sovathanak  
**Target Workspace:** `apps/server` & `packages/shared`

This guide provides the technical specifications, architecture boundaries, database setup, API/Socket contracts, and GitHub workflow for the Backend & AI Engineering team.

---

## 1. Division of Responsibilities

| Engineer | Primary Focus Areas | Key Modules (`apps/server/src/`) |
| :--- | :--- | :--- |
| **Hoeung Chongyean** | Core Server, Auth & Security, Database Layer, Local LAN Binding, AI Architecture | `config/`, `database/`, `middleware/`, `modules/auth/`, `modules/conversations/` |
| **Leng Sovathanak** | Real-Time Messaging (Socket.IO), Idempotency Engine, File Streaming, Sync Service | `sockets/`, `modules/messages/`, `modules/files/`, `storage/`, `sync/` |

---

## 2. Backend Folder Structure (`apps/server`)

```text
apps/server/
├── data/                         # Local SQLite database storage (gitignored)
├── uploads/                      # Local uploaded attachments (gitignored)
├── src/
│   ├── config/
│   │   └── env.ts                # Zod-validated environment variables
│   ├── database/
│   │   ├── migrations/           # SQL schema creation scripts
│   │   ├── sqlite.ts             # better-sqlite3 connection (WAL mode)
│   │   └── postgres.ts           # PostgreSQL pool (Online Mode)
│   ├── middleware/
│   │   ├── auth.middleware.ts    # JWT Bearer verification
│   │   ├── rateLimiter.ts        # Auth & sensitive endpoint protection
│   │   ├── errorHandler.ts       # Centralized JSON error responses
│   │   └── upload.middleware.ts  # Multer/Busboy disk-streaming config
│   ├── modules/
│   │   ├── auth/                 # Register, login, refresh token, profile
│   │   ├── conversations/        # 1-to-1 & group CRUD, membership checks
│   │   ├── messages/             # History pagination, unread counts
│   │   └── files/                # Upload validation & authorized streaming
│   ├── sockets/
│   │   ├── index.ts              # Socket.IO server & JWT handshake auth
│   │   ├── chat.handler.ts       # send_message, msg_delivered, typing
│   │   └── presence.handler.ts   # Online/offline user tracking
│   ├── sync/
│   │   └── syncWorker.ts         # Modular local-to-online batch sync
│   ├── utils/
│   │   ├── logger.ts             # Safe logging (redacts tokens/passwords)
│   │   └── crypto.ts             # Argon2/bcrypt hashing & JWT helpers
│   └── app.ts                    # Express app initialization
├── server.ts                     # HTTP + Socket.IO server bootstrap (0.0.0.0)
├── .env.example
└── package.json