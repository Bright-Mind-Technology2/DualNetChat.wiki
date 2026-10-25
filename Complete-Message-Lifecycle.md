# DualNet Chat — Online Messaging Sequence Diagram

## Cross-Network Messaging (With Internet)

This sequence diagram illustrates how **DualNet Chat** enables users in different locations and on different networks to exchange messages through an online server. For example, Alice may use mobile data or home Wi-Fi, while Bob connects through office Wi-Fi. Both users communicate securely through the DualNet online server over the internet.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Alice (Mobile Data / Home Wi-Fi)
    participant OServer as Online Server (api.dualnet.com)
    actor Bob as Bob (Office Wi-Fi)

    Note over Alice,Bob: ស្ថិតនៅទីតាំងផ្សេងគ្នា ភ្ជាប់តាម Internet

    Alice->>OServer: Socket.IO Connect with JWT
    Bob->>OServer: Socket.IO Connect with JWT

    OServer-->>Alice: Authenticated (ONLINE_CONNECTED)
    OServer-->>Bob: Authenticated (ONLINE_CONNECTED)

    Alice->>OServer: ផ្ញើសារ (send_message)
    OServer->>OServer: រក្សាទុកសារក្នុង PostgreSQL

    OServer-->>Alice: Ack (status: SENT)
    OServer->>Bob: បញ្ជូនសារ (new_message)

    Bob-->>OServer: Ack receipt (msg_delivered)
    OServer->>Alice: Update Status (DELIVERED)
```

## Description

The diagram demonstrates the message delivery process between two users connected to different networks through the DualNet online server. Unlike local Wi-Fi messaging, this approach allows users to communicate from different locations as long as they have internet access.

### How It Works

1. **Connect to the Online Server:** Alice and Bob connect to `api.dualnet.com` through Socket.IO using their respective internet connections.
2. **Authenticate Users:** The server validates each user's JSON Web Token (JWT) to verify their identity and authorization.
3. **Send a Message:** Alice sends a message to the server using the `send_message` Socket.IO event.
4. **Store the Message:** The server saves the message in the PostgreSQL database for persistent storage.
5. **Confirm Sending:** The server acknowledges Alice's message and updates its status to `SENT`.
6. **Forward the Message:** The server sends the message to Bob using the `new_message` event.
7. **Confirm Delivery:** Bob's client acknowledges receipt using the `msg_delivered` event.
8. **Update Message Status:** The server updates the message status to `DELIVERED` and notifies Alice.

## Key Benefits

- **Cross-Network Communication:** Users can communicate from different locations and networks.
- **Secure Authentication:** JWT-based authentication helps ensure that only authorized users can access the messaging service.
- **Persistent Message Storage:** PostgreSQL stores messages so they can be retrieved later.
- **Real-Time Delivery:** Socket.IO supports real-time communication between connected clients and the server.
- **Delivery Status Tracking:** Message statuses help users understand whether a message has been sent to the server or delivered to the recipient.

## Important Notes

- Both users must have internet access to communicate through the online server.
- The server must be publicly reachable over a secure connection.
- Use **HTTPS/WSS with a valid TLS certificate** in production. Socket.IO typically connects through an HTTPS endpoint, with the underlying transport negotiated as needed.
- `SENT` means the server has accepted the message; `DELIVERED` should mean the recipient's client has received and acknowledged it.
- If Bob is offline, the server should retain the message in PostgreSQL and deliver it when Bob reconnects.

**Conclusion:** The online messaging architecture allows DualNet Chat users to exchange messages securely across different networks using a central server and PostgreSQL database.