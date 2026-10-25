# DualNet Chat — Offline Messaging Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice Phone
    participant Server as Local Chat Server
    actor Bob as Bob Laptop

    Note over Alice,Bob: Both devices use the same Wi-Fi without Internet

    Alice->>Server: Open Web App
    Server-->>Alice: Return HTML CSS and JS

    Alice->>Server: Connect to Socket.IO
    Bob->>Server: Connect to Socket.IO

    Server-->>Alice: LOCAL_CONNECTED
    Server-->>Bob: LOCAL_CONNECTED

    Alice->>Server: send_message
    Server->>Server: Save message to SQLite

    Server-->>Alice: Message acknowledgment
    Server->>Bob: new_message

    Bob-->>Server: msg_delivered
    Server-->>Alice: Update status to DELIVERED
```