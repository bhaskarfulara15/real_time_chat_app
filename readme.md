<div align="center">

💬 Real-Time Chat Application
A real-time chat application built with Node.js, Express.js & Socket.IO

<p> <img src="https://img.shields.io/badge/Node.js-18%2B-green?style=for-the-badge&logo=node.js" alt="Node.js"> <img src="https://img.shields.io/badge/Express.js-Backend-black?style=for-the-badge&logo=express" alt="Express.js"> <img src="https://img.shields.io/badge/Socket.IO-Realtime-white?style=for-the-badge&logo=socket.io" alt="Socket.IO"> <img src="https://img.shields.io/badge/JavaScript-ES6%2B-yellow?style=for-the-badge&logo=javascript" alt="JavaScript"> <img src="https://img.shields.io/badge/HTML5-Markup-orange?style=for-the-badge&logo=html5" alt="HTML5"> <img src="https://img.shields.io/badge/CSS3-Styling-blue?style=for-the-badge&logo=css3" alt="CSS3"> </p>

<p> <b>⚡ Instant messaging • 🔌 Real-time communication • 👥 Multi-user chat</b> </p>

</div>

📖 About The Project

This project is a real-time chat application developed using Node.js, Express.js and Socket.IO.

The application demonstrates how real-time communication works between multiple clients and a server. Messages can be sent and received instantly without requiring users to refresh the page.

I built this project as a hands-on learning experience while learning Express.js and Socket.IO.

The main goal of this project is to understand the fundamentals of real-time web communication, WebSockets, Socket.IO events, client-server communication, and event-driven programming.

✨ Features
💬 Real-Time Messaging
Messages are delivered instantly between connected users.
👥 Multiple Users
Multiple clients can connect to the same chat server.
⚡ Instant Communication
No page refresh is required to send or receive messages.
🔌 Socket.IO Integration
Uses Socket.IO for real-time, bidirectional communication.
📡 Client-Server Communication
Demonstrates communication between browser clients and the Node.js server.
🔄 Real-Time Events
Uses Socket.IO events to handle messages and user interactions.
🌐 Express.js Server
Express.js is used to create and manage the backend server.
🎨 Simple Chat Interface
Clean and easy-to-use frontend for interacting with the chat system.
🛠️ Tech Stack

<table> <tr> <th>Technology</th> <th>Purpose</th> </tr> <tr> <td>🟢 Node.js</td> <td>JavaScript runtime for the backend</td> </tr> <tr> <td>⚫ Express.js</td> <td>Backend web framework</td> </tr> <tr> <td>🔌 Socket.IO</td> <td>Real-time bidirectional communication</td> </tr> <tr> <td>🟨 JavaScript</td> <td>Application logic and client-side functionality</td> </tr> <tr> <td>🟧 HTML5</td> <td>Application structure</td> </tr> <tr> <td>🔵 CSS3</td> <td>Application styling</td> </tr> </table>

🧠 How It Works

The basic communication flow of the application looks like this:

        ┌──────────────────┐
        │     User 1       │
        │     Browser      │
        └────────┬─────────┘
                 │
                 │ Socket.IO
                 ▼
        ┌──────────────────┐
        │                  │
        │   Node.js Server │
        │   Express +      │
        │   Socket.IO      │
        │                  │
        └────────┬─────────┘
                 │
                 │ Socket.IO
                 ▼
        ┌──────────────────┐
        │     User 2       │
        │     Browser      │
        └──────────────────┘

When a user sends a message:

The message is entered in the chat interface.
The client emits a Socket.IO event.
The Node.js server receives the event.
The server broadcasts the message to connected clients.
Other users receive the message instantly.
The UI displays the new message without refreshing the page.
📂 Project Structure
Real-Time-Chat-App/
│
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   │
│   └── js/
│       └── client.js
│
├── server.js
│
├── package.json
├── package-lock.json
│
└── README.md

The structure may change as new features are added to the project.

🚀 Getting Started

Follow these steps to run the project locally.

1️⃣ Clone The Repository
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
2️⃣ Navigate To The Project
cd YOUR-REPOSITORY
3️⃣ Install Dependencies
npm install
4️⃣ Start The Server
node server.js
5️⃣ Open The Application

Open your browser and visit:

http://localhost:3000

Open the application in multiple browser tabs/windows to test real-time messaging between different clients.

📸 Screenshots

<div align="center">

🖥️ Chat Interface

<img src="YOUR-SCREENSHOT-URL" alt="Chat Application Screenshot" width="800">

</div>

Replace YOUR-SCREENSHOT-URL with the URL/path of your actual project screenshot.

🎯 Learning Objectives

This project helped me understand and practice:

✅ Node.js fundamentals
✅ Express.js server setup
✅ Socket.IO fundamentals
✅ WebSocket-based communication
✅ Real-time client-server communication
✅ Socket events
✅ Event emitters and listeners
✅ Broadcasting messages
✅ Handling multiple connected clients
✅ Frontend-backend communication
✅ Building applications using event-driven architecture
🔮 Future Improvements

I plan to improve this project by adding more advanced features such as:

🔐 User authentication
👤 User profiles
🟢 Online/offline status
✍️ Typing indicators
📎 File and image sharing
😀 Emoji support
🗑️ Message deletion
💾 Database integration
🔔 Notifications
📱 Responsive mobile UI
🌓 Dark/Light mode
🔒 Private one-to-one conversations
👥 Group chat functionality
📚 What I Learned

Building this project gave me practical experience with real-time application architecture.

The most important concept I learned is that instead of repeatedly requesting the server for new messages, a real-time application can maintain a connection between the client and server and exchange events instantly.

This project helped me understand why technologies such as Socket.IO and WebSockets are useful when building applications where information needs to be updated in real time.

🙏 Credits

This project was built as a learning project while following a tutorial by CodeWithHarry.

I used the tutorial as a reference to understand the concepts and implemented the project while learning.

👨‍💻 Author

<div align="center">

Bhaskar Fulara

Aspiring Full-Stack Web Developer | Software Engineer | Data Analyst

<p> <a href="https://github.com/YOUR-USERNAME"> <img src="https://img.shields.io/badge/GitHub-Profile-black?style=for-the-badge&logo=github" alt="GitHub"> </a> <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME/"> <img src="https://img.shields.io/badge/LinkedIn-Profile-blue?style=for-the-badge&logo=linkedin" alt="LinkedIn"> </a> </p>

</div>

<div align="center">

⭐ If you found this project useful, consider giving it a star!

Built with ❤️ while learning Full-Stack Development

</div>