<div align="center">

# 💬 Real-Time Chat Application

### A real-time chat application built using Node.js, Express.js and Socket.IO

<p>
  <img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express.js-Backend-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  <img src="https://img.shields.io/badge/Socket.IO-Realtime-010101?style=for-the-badge&logo=socket.io&logoColor=white" alt="Socket.IO">
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>

<p>
  <a href="https://github.com/bhaskarfulara15/real_time_chat_app">
    <img src="https://img.shields.io/github/stars/bhaskarfulara15/real_time_chat_app?style=for-the-badge" alt="GitHub Stars">
  </a>
  <a href="https://github.com/bhaskarfulara15/real_time_chat_app/fork">
    <img src="https://img.shields.io/github/forks/bhaskarfulara15/real_time_chat_app?style=for-the-badge" alt="GitHub Forks">
  </a>
  <a href="https://github.com/bhaskarfulara15/real_time_chat_app">
    <img src="https://img.shields.io/github/last-commit/bhaskarfulara15/real_time_chat_app?style=for-the-badge" alt="Last Commit">
  </a>
</p>

<p>
  <b>⚡ Real-Time Communication &nbsp;•&nbsp; 💬 Instant Messaging &nbsp;•&nbsp; 🔌 Socket.IO</b>
</p>

</div>

---

## 📌 About The Project

**Real-Time Chat App** is a web-based chat application built with **Node.js, Express.js and Socket.IO**.

The purpose of this project is to understand how **real-time communication** works between multiple users and a server.

Unlike traditional applications where the browser repeatedly requests the server for new information, this application uses **Socket.IO** to establish real-time, bidirectional communication between the client and server.

Messages can be transmitted instantly between connected users without requiring a page refresh.

This project was developed as a **hands-on learning project while following a CodeWithHarry tutorial**, with the goal of understanding the underlying concepts and implementing them practically.

---

## 🚀 Features

* 💬 **Real-Time Messaging**

  * Send and receive messages instantly.

* ⚡ **Instant Message Delivery**

  * Messages appear without refreshing the browser.

* 👥 **Multiple Client Connections**

  * Multiple users can connect to the same server.

* 🔌 **Socket.IO Communication**

  * Uses Socket.IO for real-time, bidirectional communication.

* 📡 **Event-Based Communication**

  * Uses Socket.IO events to send and receive information.

* 🌐 **Node.js Backend**

  * Runs the application server using Node.js.

* 🚏 **Express.js**

  * Handles the web server and application routing.

* 🎨 **Simple Chat Interface**

  * Provides a straightforward interface for sending and receiving messages.

---

## 🛠️ Technologies Used

<table>
  <thead>
    <tr>
      <th>Technology</th>
      <th>Role</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🟢 <b>Node.js</b></td>
      <td>JavaScript runtime used for the backend server</td>
    </tr>
    <tr>
      <td>⚫ <b>Express.js</b></td>
      <td>Web framework used to create the server</td>
    </tr>
    <tr>
      <td>🔌 <b>Socket.IO</b></td>
      <td>Real-time, bidirectional client-server communication</td>
    </tr>
    <tr>
      <td>🟨 <b>JavaScript</b></td>
      <td>Application logic and client-side functionality</td>
    </tr>
    <tr>
      <td>🟧 <b>HTML5</b></td>
      <td>Structure of the web application</td>
    </tr>
    <tr>
      <td>🔵 <b>CSS3</b></td>
      <td>Styling and layout of the chat interface</td>
    </tr>
    <tr>
      <td>📦 <b>npm</b></td>
      <td>Package and dependency management</td>
    </tr>
  </tbody>
</table>

---

## 🧠 How Socket.IO Works In This Project

The basic communication architecture looks like this:

```text
┌─────────────────────┐
│      User 1         │
│      Browser        │
└──────────┬──────────┘
           │
           │ Socket.IO Connection
           ▼
┌────────────────────────────┐
│                            │
│       Node.js Server       │
│                            │
│       Express.js +         │
│        Socket.IO           │
│                            │
└─────────────┬──────────────┘
              │
              │ Socket.IO Events
              ▼
┌─────────────────────┐
│      User 2         │
│      Browser        │
└─────────────────────┘
```

### 🔄 Message Flow

When a user sends a message:

**1.** User enters a message in the chat interface.

**2.** The client sends/emits an event using Socket.IO.

**3.** The Node.js server receives the event.

**4.** The server processes/broadcasts the message.

**5.** Connected clients receive the event.

**6.** The message is displayed instantly in the chat interface.

```text
User
  │
  │ Send Message
  ▼
Client
  │
  │ Socket.IO Event
  ▼
Server
  │
  │ Broadcast
  ▼
Connected Clients
  │
  ▼
Message Displayed
```

---

## 📂 Project Structure

```text
real_time_chat_app/
│
├── public/
│   ├── index.html
│   ├── style.css
│   └── client.js
│
├── server.js
│
├── package.json
├── package-lock.json
│
└── README.md
```

> The project structure may evolve as additional functionality is added.

---

## ⚙️ Installation & Setup

Follow the steps below to run this project locally.

### 📋 Prerequisites

Make sure you have the following installed:

* **Node.js**
* **npm**
* A modern web browser
* A code editor such as VS Code

You can verify Node.js and npm installation using:

```bash
node --version
```

```bash
npm --version
```

---

## 📥 1. Clone The Repository

```bash
git clone https://github.com/bhaskarfulara15/real_time_chat_app.git
```

---

## 📁 2. Navigate Into The Project

```bash
cd real_time_chat_app
```

---

## 📦 3. Install Dependencies

```bash
npm install
```

This installs all dependencies listed in `package.json`.

---

## ▶️ 4. Start The Server

Run:

```bash
node server.js
```

If your project uses an npm start script, you can also run:

```bash
npm start
```

---

## 🌐 5. Open The Application

After starting the server, open:

```text
http://localhost:3000
```

> If your server is configured to use a different port, open that port instead.

---

## 🧪 Testing The Real-Time Chat

To test the real-time functionality:

1. Start the Node.js server.
2. Open the application in your browser.
3. Open another browser tab/window.
4. Connect both clients to the application.
5. Send a message from one client.
6. Check the other client.
7. The message should appear in real time.

This makes it easy to understand how **Socket.IO maintains communication between multiple connected clients**.

---

## 📸 Screenshots

<div align="center">

### 💬 Chat Application

<!-- Add your actual screenshot here -->

<img src="docs/screenshots/chat-interface.png" alt="Real-Time Chat Application" width="850">

</div>

> To add screenshots, create a folder such as `docs/screenshots/`, place your screenshot inside it, and keep the path above updated if your filename is different.

---

## 🧠 Concepts Learned

Through this project, I practiced and explored:

* Node.js server creation
* Express.js fundamentals
* Socket.IO setup
* Real-time communication
* WebSocket concepts
* Client-server architecture
* Socket connections
* Socket events
* Event emitters and listeners
* Broadcasting messages
* Handling multiple clients
* Frontend-backend communication
* Event-driven programming
* npm package management

---

## 🎯 Learning Objectives

The primary objective of this project was to understand how applications such as chat systems can communicate **in real time**.

### Key Takeaways

<table>
  <tr>
    <td>🔌</td>
    <td><b>Socket Connections</b></td>
    <td>Understanding persistent communication between clients and servers.</td>
  </tr>
  <tr>
    <td>📡</td>
    <td><b>Socket Events</b></td>
    <td>Learning how events can be emitted and listened to.</td>
  </tr>
  <tr>
    <td>⚡</td>
    <td><b>Real-Time Updates</b></td>
    <td>Understanding how information can be delivered without page refreshes.</td>
  </tr>
  <tr>
    <td>👥</td>
    <td><b>Multiple Clients</b></td>
    <td>Understanding communication between multiple connected users.</td>
  </tr>
  <tr>
    <td>🖥️</td>
    <td><b>Client-Server Architecture</b></td>
    <td>Understanding how the frontend communicates with the backend.</td>
  </tr>
</table>

---

## 🔮 Future Improvements

This project can be extended with several advanced features.

### Planned Features

* 🔐 User authentication
* 👤 User profiles
* 🟢 Online/offline user status
* ✍️ Typing indicators
* 💾 Database integration
* 📎 File and image sharing
* 😀 Emoji support
* 🔔 Notifications
* 🗑️ Message deletion
* ✏️ Message editing
* 🔒 Private one-to-one conversations
* 👥 Group conversations
* 🌓 Dark and light themes
* 📱 Fully responsive mobile interface
* 🔍 Message search
* 🕒 Message timestamps
* 📜 Chat history
* 🔑 Secure authentication and authorization

---

## 📚 Project Purpose

This repository is primarily a **learning project** created to gain practical experience with backend development and real-time web technologies.

The project helped me move beyond basic HTTP request-response applications and understand how **persistent, event-driven communication** can be implemented using Socket.IO.

---

## 🙏 Credits

This project was developed as a learning implementation while following the **CodeWithHarry** tutorial on building a real-time chat application using Node.js and Socket.IO.

The tutorial was used as a learning reference for understanding the concepts and implementation approach.

---

## 📜 License

This project is intended primarily for **educational and learning purposes**.

You are welcome to explore the code and use it as a reference for learning about Node.js, Express.js and Socket.IO.

---

## 👨‍💻 Author

<div align="center">

# Bhaskar Fulara

### Aspiring Full-Stack Web Developer • Software Engineer • Data Analyst

<p>
  <a href="https://github.com/bhaskarfulara15">
    <img src="https://img.shields.io/badge/GitHub-bhaskarfulara15-181717?style=for-the-badge&logo=github" alt="GitHub">
  </a>
</p>

<p>
  <a href="https://github.com/bhaskarfulara15/real_time_chat_app">
    ⭐ View Repository
  </a>
</p>

</div>

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

<br>

**Built with ❤️ by Bhaskar Fulara**

</div>
