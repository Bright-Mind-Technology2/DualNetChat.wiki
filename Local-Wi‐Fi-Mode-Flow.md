# DualNet Chat — Offline Messaging Sequence Diagram

## Local Wi-Fi Messaging (Without Internet)

```mermaid
sequenceDiagram
    autonumber

    actor Alice as Alice (Phone Browser)
    participant LServer as Local Server (192.168.1.50)
    actor Bob as Bob (Laptop Browser)

    Note over Alice,Bob: ឧបករណ៍ទាំងពីរភ្ជាប់ Wi-Fi តែមួយ (គ្មាន Internet)

    Alice->>LServer: បើក Web App (GET http://192.168.1.50:3000)
    LServer-->>Alice: បញ្ជូន HTML/JS/CSS (PWA Assets)

    Alice->>LServer: Socket.IO Connection (http://192.168.1.50:4000)
    Bob->>LServer: Socket.IO Connection (http://192.168.1.50:4000)

    LServer-->>Alice: Connection Established (LOCAL_CONNECTED)
    LServer-->>Bob: Connection Established (LOCAL_CONNECTED)

    Alice->>LServer: ផ្ញើសារ "សួស្តី Bob" (send_message)
    LServer->>LServer: រក្សាទុកសារក្នុង SQLite (status: SENT)

    LServer-->>Alice: Ack ជោគជ័យ (clientMsgId, serverMsgId, timestamp)
    LServer->>Bob: បញ្ជូនសារថ្មី (new_message)

    Bob-->>LServer: បញ្ជាក់ការទទួលសារ (msg_delivered)
    LServer->>Alice: Update Message Status (DELIVERED)
```