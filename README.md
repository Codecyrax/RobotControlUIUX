# RobotControlUIUX

A mobile-friendly Node-RED dashboard and UI framework designed to control robots, record data bags (such as ROS bags), and manage robotic tasks directly from your smartphone or local browser.

---

## ✨ Features

* **Mobile-First Control:** Operate and monitor your robot seamlessly from any phone or tablet connected to your local network.
* **Data Bag Recording:** Trigger and manage data/ROS bag recordings directly from the interface.
* **Node-RED Powered:** Built on Node-RED, making it easy to customize flows, add new widgets, and integrate with existing robotics middleware.
* **Plug-and-Play Flows:** Includes pre-configured `flows.json` and `package.json` files for quick deployment.

---

## 📋 Prerequisites

Before setting up the UI, ensure you have the following installed on your robot or host machine:

* [Node.js](https://nodejs.org) (v16 or higher recommended)
* [Node-RED](https://nodered.org)
* *(Optional)* ROS / ROS 2 environment if using bag recording and ROS bridge nodes.

---

## 🚀 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd RobotControlUIUX
   ```

2. **Install dependencies:**
   Install the required Node-RED dashboard and project nodes defined in `package.json`:
   ```bash
   npm install
   ```

3. **Start Node-RED with the project flows:**
   Run Node-RED pointing to the cloned directory (or import `flows.json` directly into your existing Node-RED instance via the menu: **Import > select a file to import**):
   ```bash
   node-red -u .
   ```

---

## 📱 Usage

1. Once Node-RED is running, open your browser on the host machine and navigate to:
   ```text
   http://localhost:1880/ui
   ```
2. **To access from your mobile phone:**
   * Ensure your phone is connected to the **same Wi-Fi/local network** as the robot.
   * Find your robot's local IP address (e.g., `192.168.1.X`).
   * Open your mobile browser and go to:
     ```text
     http://<ROBOT_IP_ADDRESS>:1880/ui
     ```

---

## 📂 Repository Structure

* `flows.json` – Main Node-RED flow configuration containing the UI layout and logic.
* `flows_cred.json` – Encrypted credentials placeholder for Node-RED.
* `package.json` – Project metadata and required Node-RED node dependencies.
* `README.md` – Project documentation.

---

## 🤝 Contributing & Feature Requests

Have an idea for a new control widget or robot function? 
* Open an [Issue](https://github.com) to request features or report bugs.
* Pull requests are always welcome!

---

## 📄 License

This project is open-source. Feel free to modify and adapt it for your robotics projects.
