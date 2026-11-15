# Project Charter: DualNet Chat

---

## 1. Project Overview
* **Project Title:** DualNet Chat — Online and Offline Local Network Messaging Platform
* **Course / Subject:** Software Project Development
* **Project Manager:** Ham Pitou
* **Start Date:** October 4, 2026
* **Version:** 1.0

### 1.1 Background & Problem Statement
Standard real-time messaging applications (such as Telegram and Facebook Messenger) rely exclusively on continuous internet connectivity to cloud servers. When internet access is interrupted—due to ISP outages, rural or remote field locations, disaster scenarios, or isolated campus labs—communication stops completely, even when users are physically in the same building and connected to the same Wi-Fi router.

### 1.2 Project Purpose
**DualNet Chat** solves this limitation by providing a responsive, Progressive Web App (PWA) messaging platform capable of operating in two distinct modes:
1. **Online Mode:** Standard real-time messaging and file sharing over the internet via a cloud server.
2. **Local Wi-Fi Mode:** Full real-time multi-device messaging and file sharing over a local Wi-Fi/LAN network via a lightweight local server—requiring **zero internet connectivity**.

---

## 2. Project Objectives & Success Criteria

| Objective ID | Objective Description | Measurable Success Criteria (KPIs) |
| :--- | :--- | :--- |
| **OBJ-01** | **Zero-Internet Local Messaging** | Two or more devices connected to the same Wi-Fi router/hotspot (with WAN/internet disconnected) exchange messages in `<100ms` via the local Node.js server. |
| **OBJ-02** | **Seamless Mode Switching** | Users can view live connection states (`ONLINE_CONNECTED`, `LOCAL_CONNECTED`, `DISCONNECTED`) and switch servers via URL or QR code scan. |
| **OBJ-03** | **Zero Message Loss (Outbox)** | 100% of messages composed while disconnected are queued in `IndexedDB` and delivered automatically upon reconnection with zero duplicates. |
| **OBJ-04** | **Secure File & Media Sharing** | Users can upload and download images, PDFs, and documents up to `15 MB` with MIME validation and conversation-level access authorization. |
| **OBJ-05** | **Cross-Platform Responsiveness** | The web interface runs smoothly on Windows desktop browsers and Android/iOS mobile browsers in both Light and Dark themes. |

---

## 3. Project Scope

### 3.1 In-Scope (Deliverables)
* **Frontend PWA (`apps/web`):** React, TypeScript, Vite, Tailwind CSS, Zustand state management, IndexedDB offline caching/outbox, and Service Worker.
* **Backend Server (`apps/server`):** Node.js, Express, TypeScript, Socket.IO real-time engine, JWT authentication, and disk-streamed file storage.
* **Dual Database Support:** Embedded SQLite (WAL mode) for Local Wi-Fi Mode and PostgreSQL for Online Mode.
* **Core Features:** User registration/login, 1-to-1 direct chats, group chats with admin controls, delivery receipts (`Pending`, `Sent`, `Delivered`), file sharing, and optional local-to-online batch synchronization.
* **Documentation & QA:** System architecture diagrams, Windows LAN/Firewall setup guide, automated unit/API tests, and multi-device QA test report.

### 3.2 Out-of-Scope (Exclusions for v1.0)
* Server-less peer-to-peer mesh networking without a reachable LAN host or router path.
* End-to-End Encryption (E2EE) using Signal/Double Ratchet protocols (transport encryption via TLS/HTTPS is used instead).
* Real-time WebRTC audio/video calling.
* Native iOS/Android App Store binaries (delivered as a cross-platform PWA).

---

## 4. Team Organization & Roles

| Team Member | Assigned Role | Key Responsibilities |
| :--- | :--- | :--- |
| **Ham Pitou** | Project Manager | Overall project planning, Kanban board management, sprint tracking, SRS/Charter documentation, and final defense coordination. |
| **Hoeung Chongyean** | Backend & AI Engineer | Express core architecture, user authentication (Argon2/JWT), SQLite database schema/migrations, LAN network binding, and future AI modules. |
| **Leng Sovathanak** | Backend & AI Engineer | Socket.IO real-time messaging engine, UUID idempotency/deduplication, secure file upload/download streaming, and cross-server sync service. |
| **Chan Niteh** | Frontend Developer | React + Tailwind responsive UI/UX (desktop & mobile), Zustand stores, IndexedDB outbox queue, QR scanner/config UI, and PWA setup. |
| **Lork Chhanon** | QA & DevOps Specialist | Monorepo setup (`npm workspaces`), Windows Firewall & LAN troubleshooting, automated test suites (Vitest/Supertest), and CI/CD pipelines. |

---

## 5. High-Level Project Milestones

| Phase | Milestone Name | Target Deliverable |
| :--- | :--- | :--- |
| **Phase 1–2** | Inception & Monorepo Setup | Project Charter, Architecture Diagrams, GitHub repo, and working `npm workspaces` skeleton with `/api/v1/health`. |
| **Phase 3–4** | Local Server & Authentication | SQLite initialization, Windows LAN/Firewall access, user registration, login, and JWT protection. |
| **Phase 5–6** | Core Real-Time Messaging | 1-to-1 direct messaging, group conversations, Socket.IO events, and delivery status receipts. |
| **Phase 7–8** | File Sharing & Offline PWA | Secure file upload/download streaming, Service Worker caching, and IndexedDB pending message outbox. |
| **Phase 9–10** | Online Deployment & Sync | PostgreSQL cloud server deployment and optional background sync worker between Local and Online servers. |
| **Phase 11** | Final QA & Project Defense | Execution of all 13 test scenarios (A–M), final user manual, and live multi-device demonstration. |

---

## 6. Key Risks & Mitigation Strategies

| Risk Description | Severity | Mitigation Strategy |
| :--- | :--- | :--- |
| **Windows Defender Firewall blocks inbound LAN requests** | High | Document and script explicit PowerShell inbound firewall rules for ports `3000` and `4000` on Private networks. |
| **Wi-Fi Router AP/Client Isolation blocks device-to-device traffic** | High | Provide setup instructions to disable AP Isolation on routers or host a dedicated Windows Mobile Hotspot on the server laptop. |
| **Browser security restricts Service Workers over plain HTTP LAN IPs** | Medium | Use `mkcert` to generate trusted local SSL certificates for HTTPS testing on mobile devices. |
| **Network drops mid-message causing lost or duplicate messages** | High | Implement client-generated `UUID v4` idempotency keys paired with an `IndexedDB` outbox and automatic retry logic. |

---

## 7. Constraints & Assumptions
* **Hardware Constraint:** Local Wi-Fi Mode requires at least one host machine (Windows laptop/PC) running the Node.js server and a shared Wi-Fi router or mobile hotspot connecting all participating devices.
* **Network Assumption:** Devices in Local Wi-Fi Mode must reside on the same reachable subnet (`192.168.x.x`) and connect via the host's LAN IP address rather than `localhost`.

---

## 8. Approval & Sign-Off

| Role | Name | Signature / Status | Date |
| :--- | :--- | :--- | :--- |
| **Project Manager** | Ham Pitou | Approved | 2026-10-04 |
| **Backend & AI Lead** | Hoeung Chongyean | Approved | 22026-10-04 |
| **Backend & AI Lead** | Leng Sovathanak | Approved | 2026-10-04 |
| **Frontend Lead** | Chan Niteh | Approved | 2026-10-04 |
| **QA & DevOps Lead** | Lork Chhanon | Approved | 2026-10-04 |