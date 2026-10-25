# DualNet Chat — System Architecture

```mermaid
graph TB
    subgraph Clients["Clients Layer"]
        C1["Phone A (Browser / PWA)"]
        C2["Laptop B (Browser / PWA)"]
        C3["Phone C (Remote Network)"]
    end

    subgraph LocalEnv["Local LAN Environment (No Internet Needed)"]
        Router["Local Wi-Fi Router / Hotspot"]
        subgraph LocalServer["Local Chat Server (e.g., 192.168.1.50)"]
            LS_API["Express REST API + Socket.IO"]
            LS_DB[(SQLite Database)]
            LS_Storage["Local File System (/uploads)"]
        end
    end

    subgraph CloudEnv["Online Cloud Environment"]
        subgraph CloudServer["Online Chat Server"]
            CS_API["Express REST API + Socket.IO"]
            CS_DB[(PostgreSQL Database)]
            CS_Storage["Cloud / Persistent Storage"]
        end
        SyncEngine["Optional Sync Service"]
    end

    C1 <-->|Wi-Fi / LAN| Router
    C2 <-->|Wi-Fi / LAN| Router
    Router <-->|HTTP / WebSocket| LS_API
    LS_API <--> LS_DB
    LS_API <--> LS_Storage

    C3 <-->|Internet / HTTPS / WSS| CS_API
    CS_API <--> CS_DB
    CS_API <--> CS_Storage

    LS_API -.->|Batch Sync when Internet Returns| SyncEngine
    SyncEngine -.-> CS_API
```

## Architecture Overview

### 1. Clients Layer
- **Phone A:** Accesses DualNet Chat through a mobile browser or Progressive Web App (PWA).
- **Laptop B:** Connects through a browser or PWA on the local network.
- **Phone C:** Connects remotely through the Internet.

### 2. Local LAN Environment
- **Wi-Fi Router / Hotspot:** Connects devices on the same local network. Internet access is not required.
- **Express REST API + Socket.IO:** Handles messages and real-time communication.
- **SQLite Database:** Stores local messages and other application data.
- **Local File System:** Stores uploaded images and files in the `/uploads` directory.

### 3. Online Cloud Environment
- **Express REST API + Socket.IO:** Handles remote connections and real-time messaging.
- **PostgreSQL Database:** Stores online application data.
- **Cloud Storage:** Stores uploaded images and files persistently.
- **Optional Sync Service:** Synchronizes eligible local data with the cloud when Internet access becomes available.

## Communication Flow

1. **Local communication:** Devices connect to the same Wi-Fi network and communicate with the local server without external Internet access.
2. **Online communication:** Remote devices connect to the cloud server through HTTPS and secure WebSockets (WSS).
3. **Local data storage:** The local server saves messages in SQLite and files in local storage.
4. **Cloud data storage:** The cloud server saves messages in PostgreSQL and files in persistent cloud storage.
5. **Optional synchronization:** When Internet access returns, a synchronization service can transfer eligible local data to the cloud.

## Important Notes

- The local server must be running and reachable by devices on the LAN.
- A Wi-Fi router or hotspot can provide local connectivity without Internet access.
- Local devices should use the local server's LAN IP address, such as `192.168.1.50`.
- Synchronization between SQLite and PostgreSQL requires additional logic to resolve duplicate messages, conflicting updates, and failed transfers.
- A PWA must have its frontend assets cached if it needs to open while offline. Real-time messaging still requires a reachable local server.
- Devices on separate networks cannot communicate directly with the local server unless an appropriate network connection or relay is available.
