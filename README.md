# Virtual_board

# Virtual_Board — Real-Time Collaborative Virtual Whiteboard

A full-stack, real-time collaborative drawing application built with **Python, Flask, Flask-SocketIO, and HTML5 Canvas**. Multiple users can sketch simultaneously across browser sessions with instant stroke synchronization, state persistence, and PNG export.

🔗 **[Live Demo](https://onrender.com)** _(Replace with your Render URL once deployed)_

---

## Features

- **Real-Time Multi-User Sync:** Bidirectional WebSocket communication via `Flask-SocketIO` broadcasts brush strokes (`x0, y0, x1, y1`, color, and stroke width) to all connected clients in milliseconds.
- **Session State Hydration:** Stores active stroke history in server memory so newly connected users immediately receive the current canvas state on join (`load_history`).
- **Interactive HTML5 Canvas Engine:** Supports smooth mouse and touch drawing, dynamic viewport resizing without losing artwork, custom color picking, adjustable brush widths, and an eraser tool.
- **Local Persistence & Export:** Allows users to snapshot and restore drawings via browser `localStorage` or download their board directly as a `.png` file.

---

## Tech Stack

- **Backend:** Python 3, Flask, Flask-SocketIO, Eventlet, Gunicorn
- **Frontend:** HTML5 Canvas API, Vanilla JavaScript (ES6+), CSS3, Socket.IO Client

---

## Project Structure

```text
Virtual_board/
├── app.py                  # Flask server & Socket.IO event handlers
├── static/
│   └── style.css           # Floating glassmorphism toolbar & dark-mode canvas UI
├── templates/
│   └── index.html          # HTML5 Canvas rendering & WebSocket client logic
├── requirements.txt        # Production dependencies
└── README.md               # Project documentation
```

---

## Local Setup & Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com
   cd Virtual_board
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application:**
   ```bash
   python app.py
   ```
   Open `http://127.0.0.1:5000` in two browser windows side by side to test live multi-user synchronization.

---

## Production Deployment (Render)

To deploy with WebSocket support enabled, configure your web service with the following start command:

```bash
gunicorn --worker-class eventlet -w 1 app:app
```
