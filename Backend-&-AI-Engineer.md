# DualNet Chat — Backend & AI Engineer Wiki

**Assigned Engineers:** Hoeung Chongyean & Leng Sovathanak  
**Target Workspace:** `apps/server` & `packages/shared`

This guide provides the technical specifications, architecture boundaries, database setup, API/Socket contracts, and GitHub workflow for the Backend & AI Engineering team.

---

## 1. Division of Responsibilities

| Engineer | Primary Focus Areas | Core Modules |
| :--- | :--- | :--- |
| **Hoeung Chongyean** | Core Server, Auth & Security, Database Layer, Local LAN Binding, AI Architecture | Configuration, SQLite/PostgreSQL connectors, Auth middleware, User & Conversation modules |
| **Leng Sovathanak** | Real-Time Messaging (Socket.IO), Idempotency Engine, File Streaming, Sync Service | Socket.IO event handlers, Message deduplication, File upload/download streaming, Offline-to-Online Sync worker |

---

## 2. Environment Setup & Local Run

1. **Create `apps/server/.env`:**
   ```env
   NODE_ENV=development
   PORT=4000
   HOST=0.0.0.0
   SERVER_MODE=local
   DATABASE_DIALECT=sqlite
   SQLITE_STORAGE_PATH=./data/dualnet_local.db
   JWT_ACCESS_SECRET=replace_with_strong_random_secret_min_32_chars
   JWT_REFRESH_SECRET=replace_with_another_strong_secret_min_32_chars
   JWT_ACCESS_EXPIRES_IN=15m
   JWT_REFRESH_EXPIRES_IN=7d
   CORS_ORIGIN=*
   UPLOAD_DIR=./uploads
   MAX_FILE_SIZE_BYTES=15728640