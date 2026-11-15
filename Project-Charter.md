# DualNet Chat — Project Wiki

**DualNet Chat** is a full-stack, real-time messaging web application engineered to operate across two distinct network topologies: **Online Mode** (via an internet-accessible cloud server) and **Local Wi-Fi Mode** (via a local host server over a LAN/Wi-Fi network without internet access).

---

## 1. Team Roster & Responsibilities

| Member Name | Role | Core Responsibilities |
| :--- | :--- | :--- |
| **Ham Pitou** | Project Manager | Sprint planning, Kanban board management, SRS & technical documentation, cross-team coordination, and defense presentation. |
| **Hoeung Chongyean** | Backend & AI Engineer | Express server architecture, user authentication (JWT/Argon2), SQLite database initialization, LAN binding, and future AI modules. |
| **Leng Sovathanak** | Backend & AI Engineer | Socket.IO real-time messaging engine, UUID idempotency/deduplication, disk-streamed file sharing, and cross-server synchronization. |
| **Chan Niteh** | Frontend Developer | React + Vite + Tailwind UI/UX (desktop & mobile), Zustand state management, IndexedDB outbox queue, and PWA service workers. |
| **Lork Chhanon** | QA & DevOps Specialist | Monorepo setup (`npm workspaces`), Windows Firewall & LAN troubleshooting, automated testing (Vitest/Supertest), and CI/CD pipelines. |

---

## 2. System Overview & Dual-Mode Architecture

Unlike standard offline-first web applications that only cache static views, DualNet Chat enables live multi-device communication without internet by routing traffic through a local Node.js hub on the same Wi-Fi/LAN subnet.

```text
+-----------------------------------------------------------------------+
|                        Client Application (PWA)                       |
|   - React / TypeScript / Tailwind UI                                  |
|   - IndexedDB Outbox Engine (Client-Generated UUID v4)                |
|   - Unified Transport Manager (REST + Socket.IO Client)               |
+-----------------------------------------------------------------------+
                     |                                   |
         (Local Wi-Fi Mode)                       (Online Mode)
      Private LAN / Zero Internet               Public Internet / HTTPS
                     |                                   |
                     v                                   v
+-----------------------------------------+   +-------------------------+
|        Local Chat Server Node           |   |   Online Cloud Server   |
| - Express.js + Socket.IO (0.0.0.0)      |   | - Express.js + Socket.IO|
| - Embedded SQLite (WAL Mode)            |   | - PostgreSQL Database   |
| - Local Filesystem (/uploads)           |   | - Persistent Cloud Disk |
+-----------------------------------------+   +-------------------------+
                     |                                     ^
                     +---- Optional Batch Sync Service ----+