# DualNet Chat — End-User & Host Setup Guide

Welcome to **DualNet Chat**, a real-time messaging platform that works both over the **Internet (Online Mode)** and over a **Local Wi-Fi/LAN Network without Internet (Local Wi-Fi Mode)**.

---

## 1. Understanding the Two Modes

| Feature | Online Mode | Local Wi-Fi Mode |
| :--- | :--- | :--- |
| **Internet Required?** | Yes (Wi-Fi or Mobile Data) | **No** (Works with zero internet) |
| **How Devices Connect** | Connects to the cloud server URL | Connects to a host laptop/PC on the same Wi-Fi |
| **Who Can You Message?** | Anyone registered on the online server | Anyone connected to the same local Wi-Fi network |
| **Badge Color** | **Green** (`ONLINE_CONNECTED`) | **Blue/Teal** (`LOCAL_CONNECTED`) |

---

## 2. Quick Start for Users (Phone, Tablet, or Laptop)

### Step 1: Connect to the Network
* **For Online Mode:** Connect your device to any internet-enabled Wi-Fi or mobile data network.
* **For Local Wi-Fi Mode:** Connect your phone/laptop to the **exact same Wi-Fi router or hotspot** as the host computer running the Local Chat Server.

### Step 2: Open the Application
* **Online Mode:** Open your browser (Chrome, Safari, Edge) and go to your deployed Online Web URL.
* **Local Wi-Fi Mode:**
  * Scan the **QR Code** displayed on the host laptop's screen, **OR**
  * Type the host laptop's IP address and port into your mobile browser (for example: `http://192.168.1.50:3000`).
  * > **Important:** Do **not** type `localhost` on your phone—`localhost` always refers to your own phone, not the host laptop.

### Step 3: Verify Server Connection
1. Look at the **Connection Badge** at the top of the screen:
   * `ONLINE_CONNECTED` — Connected to the internet server.
   * `LOCAL_CONNECTED` — Connected to the local Wi-Fi server.
   * `CONNECTING` / `RECONNECTING` — Attempting to reach the server.
   * `DISCONNECTED` — Server is unreachable (messages will queue locally).
2. To change server addresses manually, open **Settings (⚙️) → Network & Server**:
   * Enter your **Local Server URL** (e.g., `http://192.168.1.50:4000`) or **Online Server URL**.
   * Click **Test & Switch**—the app will verify the server is reachable before switching.

---

## 3. Creating an Account & Profile

1. On the welcome screen, click **Create Account (Register)**.
2. Enter:
   * **Username:** Unique login handle (e.g., `dara_kh`).
   * **Display Name:** The name others see in chats (e.g., `Sok Dara`).
   * **Password:** At least 8 characters.
3. Click **Register**.
   * *Note:* In Local Wi-Fi Mode, your account is stored directly on the local server so you can sign up and log in without internet.
4. **Customize Profile:** Click your avatar in the top-left corner (or **Settings → Profile**) to update your display name or upload a profile picture.

---

## 4. Messaging & Group Chats

### 4.1 Starting a 1-to-1 Chat
1. Click the **Search** bar or **New Chat (+)** button in the sidebar.
2. Type a colleague's username or display name.
3. Select their name to open the conversation and start typing.

### 4.2 Creating a Group Chat
1. Click **New Chat (+) → New Group**.
2. Enter a **Group Name** (e.g., `Project Team`) and select the members you want to add.
3. Click **Create Group**.
4. **Managing Groups (Admins only):** Open the group header menu (`⋮`) to rename the group, add new members, or remove existing members.

### 4.3 Reading Message Status Icons
Every message you send displays a status icon next to its timestamp:
* **🕒 (Pending):** Saved safely on your device; waiting to send once the connection is restored.
* **✓ (Sent):** Accepted and saved by the server.
* **✓✓ (Delivered):** Received by the recipient's device.
* **❗ (Failed):** Could not be sent; tap the icon to retry.

---

## 5. Sharing Images & Files

1. Inside any chat, click the **Paperclip (📎)** icon next to the message input box.
2. Choose an image (`JPG`, `PNG`, `GIF`, `WEBP`) or document (`PDF`, `TXT`, `DOCX`, `XLSX`) up to **15 MB**.
3. Watch the upload progress bar complete, then press **Send**.
4. **Downloading Files:** Click the **Download (⬇️)** button on any received file card to save it to your device.
   * *Note:* In Local Wi-Fi Mode, shared files are stored on the host computer and remain downloadable as long as the local server is running.

---

## 6. Installing as an App (PWA) & Offline Usage

You can install DualNet Chat onto your home screen so it opens like a native mobile or desktop app:
* **Android (Chrome):** Tap the menu (`⋮`) → **Add to Home screen** or **Install app**.
* **iPhone/iPad (Safari):** Tap the **Share** button (`↑`) → **Add to Home Screen**.
* **Windows/Mac (Chrome/Edge):** Click the **Install** icon in the browser's address bar.

**What happens if Wi-Fi drops while typing?**
Keep typing and press **Send**. Your messages are saved in your device's local outbox (`🕒 Pending`) and will automatically send in order as soon as your device reconnects to the server.

---

## 7. Host Guide: Running the Local Server on Windows

If you are hosting a **Local Wi-Fi Mode** session on a Windows laptop:

1. **Connect to Wi-Fi:** Connect your laptop to a Wi-Fi router, or turn on **Windows Mobile Hotspot** (*Settings → Network & internet → Mobile hotspot*) and have participants connect to your laptop's hotspot.
2. **Find Your Laptop's Local IP Address:**
   Open PowerShell and run:
   ```powershell
   ipconfig