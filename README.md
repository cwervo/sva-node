# 🌡️ Warmth Tracker (Socket.io Demo)

A real-time, collaborative web application that visualizes "warmth" through user interaction. When any connected user taps or clicks the screen, the background color shifts from a cold blue to a hot red across all active sessions.

## 🛠️ Tech Stack

* **Node.js** - Server-side environment
* **Express** - Web framework
* **Socket.io** - Real-time, bi-directional communication
* **HTML5/CSS3** - Frontend styling and transitions

---

## 🚀 Quick Start

### 1. Prerequisites
Ensure you have [Node.js](https://nodejs.org/) installed on your machine.

### 2. Installation
Clone this repository (or copy the files) and install the dependencies:

```bash
# Navigate to the project folder
cd warmth-tracker

# Install dependencies
npm install
```

### 3. Run the local server

Start the development server:

```bash
node server.js
```

The application will now be running on `http://localhost:3000`.

---

## 🌐 Sharing over Local Network

To let friends on the same Wi-Fi network interact with the app, they'll need your local IP address instead of "localhost."

### Step 1: Find your Local IP Address

**On macOS:**
1. Go to **System Settings > Network**.
2. Click on your active Wi-Fi connection.
3. Your IP address is listed under the status (e.g., `192.168.1.15`).

**On Windows:**
1. Open the **Command Prompt** (search for `cmd`).
2. Type `ipconfig` and press Enter.
3. Look for the **IPv4 Address** under "Wireless LAN adapter Wi-Fi" (e.g., `192.168.1.15`).

### Step 2: Share the Link

Have your friend enter your IP address followed by the port into their mobile or desktop browser:

```text
http://<YOUR_IP_ADDRESS>:3000
```

*(For example: `http://192.168.1.15:3000`)*
