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

## Description

This sequence diagram illustrates how **DualNet Chat** enables users to exchange messages over a local Wi-Fi network without requiring an internet connection. It shows the communication flow between Alice's phone, Bob's laptop, and the local server.

### How It Works

1. **Open the Web Application:** Alice opens DualNet Chat in her phone's browser using the local server's IP address.
2. **Establish Connections:** Alice and Bob connect to the local server through Socket.IO.
3. **Send a Message:** Alice sends the message *"សួស្តី Bob"* to the server.
4. **Store the Message:** The server saves the message in the local SQLite database with a `SENT` status.
5. **Confirm Sending:** The server sends an acknowledgment to Alice, confirming that the message was received by the server.
6. **Deliver the Message:** The server forwards the message to Bob's connected device.
7. **Confirm Delivery:** Bob's device acknowledges receipt, and the server updates the message status to `DELIVERED`.

### Key Benefits

- **Offline Communication:** Users can exchange messages without internet access, provided they can reach the local server over the network.
- **Real-Time Messaging:** Socket.IO enables messages to be delivered promptly between connected devices.
- **Local Data Storage:** Messages are stored in an SQLite database on the local server.
- **Message Status Tracking:** The system distinguishes between messages that have been sent and those that have been delivered.

**Note:** Both devices must be connected to the same reachable local network, and the server must be running. This diagram describes local Wi-Fi messaging; messaging between devices on different networks requires additional connectivity or synchronization mechanisms.