<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>DualNet Chat — Local Wi-Fi Messaging Sequence Diagram</span></h1><h2><span>Offline Messaging Flow (No Internet Required)</span></h2><pre><code><span>sequenceDiagram
    autonumber

    actor Alice as Alice (Phone Browser)
    participant LServer as Local Server (192.168.1.50)
    actor Bob as Bob (Laptop Browser)

    Note over Alice,Bob: ឧបករណ៍ទាំងពីរភ្ជាប់ Wi-Fi តែមួយ (គ្មាន Internet)

    Alice-&gt;&gt;LServer: បើក Web App (GET http://192.168.1.50:3000)
    LServer--&gt;&gt;Alice: បញ្ជូន HTML/JS/CSS (PWA Assets)

    Alice-&gt;&gt;LServer: ផ្ញើ Socket.IO Handshake (ws://192.168.1.50:4000)
    Bob-&gt;&gt;LServer: ផ្ញើ Socket.IO Handshake (ws://192.168.1.50:4000)

    LServer--&gt;&gt;Alice: Connection Established (LOCAL_CONNECTED)
    LServer--&gt;&gt;Bob: Connection Established (LOCAL_CONNECTED)

    Alice-&gt;&gt;LServer: ផ្ញើសារ "សួស្តី Bob" (Socket Event: send_message)
    LServer-&gt;&gt;LServer: រក្សាទុកសារក្នុង SQLite (status: SENT)

    LServer--&gt;&gt;Alice: Ack ជោគជ័យ (clientMsgId, serverMsgId, timestamp)
    LServer-&gt;&gt;Bob: បញ្ជូនសារបន្ត (Socket Event: new_message)

    Bob--&gt;&gt;LServer: បញ្ជាក់ថាបានទទួល (Socket Event: msg_delivered)
    LServer-&gt;&gt;Alice: Update Status → DELIVERED</span></code></pre><h2><span>Flow Explanation</span></h2><ol start="1"><li><p><strong><span>Load Web App:</span></strong><span> Alice បើក Web App តាមរយៈ Local Server។</span></p></li><li><p><strong><span>Establish Connection:</span></strong><span> Alice និង Bob ភ្ជាប់ Socket.IO ទៅ Local Server។</span></p></li><li><p><strong><span>Send Message:</span></strong><span> Alice ផ្ញើសារទៅ Local Server តាមរយៈ Event </span><code><span>send_message</span></code><span>។</span></p></li><li><p><strong><span>Save Message:</span></strong><span> Local Server រក្សាទុកសារក្នុង SQLite មុនពេលបញ្ជាក់ថាបានទទួលសារ។</span></p></li><li><p><strong><span>Acknowledge Message:</span></strong><span> Server ផ្ញើ </span><code><span>Ack</span></code><span> ត្រឡប់ទៅ Alice ជាមួយ ID និង Timestamp។</span></p></li><li><p><strong><span>Deliver Message:</span></strong><span> Server បញ្ជូនសារទៅ Bob តាម Event </span><code><span>new_message</span></code><span>។</span></p></li><li><p><strong><span>Update Status:</span></strong><span> នៅពេល Bob បញ្ជាក់ថាបានទទួលសារ Server ធ្វើបច្ចុប្បន្នភាពស្ថានភាពសារទៅ </span><code><span>DELIVERED</span></code><span>។</span></p></li></ol><h2><span>Message Status</span></h2>
Status | Description
-- | --
SENT | Server បានទទួល និងរក្សាទុកសាររួចរាល់។
DELIVERED | ឧបករណ៍របស់ Bob បានបញ្ជាក់ថាបានទទួលសារ។
READ | អ្នកទទួលបានបើកមើលសារ ប្រសិនបើប្រព័ន្ធមានមុខងារ Read Receipts។

<h2><span>Important Technical Notes</span></h2><ul><li><p><code><span>ws://</span></code><span> អាចប្រើសម្រាប់ការតភ្ជាប់ WebSocket ក្នុង Local Network ប៉ុន្តែការកំណត់របស់ Socket.IO អាចប្រើ HTTP Long-Polling ជាមុន ឬជំនួស WebSocket បាន។</span></p></li><li><p><code><span>DELIVERED</span></code><span> គួរតែត្រូវបានកំណត់ក្រោយពេល Client របស់ Bob ផ្ញើការបញ្ជាក់មក Server។</span></p></li><li><p><span>Server គួររក្សាទុកសារក្នុង SQLite ជាមុនសិន មុនពេលផ្ញើ Acknowledgment ត្រឡប់ទៅ Alice ដើម្បីកាត់បន្ថយហានិភ័យបាត់បង់សារ។</span></p></li><li><p><span>ប្រសិនបើ Bob Offline ពេល Alice ផ្ញើសារ Server គួររក្សាទុកសារនោះ ហើយបញ្ជូនទៅ Bob នៅពេលគាត់ភ្ជាប់ឡើងវិញ។</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>