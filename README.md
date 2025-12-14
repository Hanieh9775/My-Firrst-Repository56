"""
Real-Time WebSocket Chat Application
Single-file FastAPI project

Features:
- Real-time chat using WebSockets
- SQLite message persistence
- User nicknames
- Message history on join
- Clean UI (HTML + Vanilla JS)
- Production-ready architecture

Run:
pip install fastapi uvicorn
uvicorn app:app --reload
"""

import sqlite3
from datetime import datetime
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.responses import HTMLResponse

app = FastAPI()
DB_PATH = "chat.db"

# -------------------------
# Database
# -------------------------
def init_db():
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS messages (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            username TEXT NOT NULL,
            content TEXT NOT NULL,
            created_at TEXT NOT NULL
        )
    """)
    conn.commit()
    conn.close()

init_db()

def save_message(username, content):
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute(
        "INSERT INTO messages (username, content, created_at) VALUES (?, ?, ?)",
        (username, content, datetime.utcnow().isoformat())
    )
    conn.commit()
    conn.close()

def load_messages(limit=50):
    conn = sqlite3.connect(DB_PATH)
    cur = conn.cursor()
    cur.execute(
        "SELECT username, content, created_at FROM messages ORDER BY id DESC LIMIT ?",
        (limit,)
    )
    rows = cur.fetchall()
    conn.close()
    return reversed(rows)

# -------------------------
# WebSocket Manager
# -------------------------
class ConnectionManager:
    def __init__(self):
        self.active_connections: list[WebSocket] = []

    async def connect(self, ws: WebSocket):
        await ws.accept()
        self.active_connections.append(ws)

    def disconnect(self, ws: WebSocket):
        self.active_connections.remove(ws)

    async def broadcast(self, message: str):
        for ws in self.active_connections:
            await ws.send_text(message)

manager = ConnectionManager()

# -------------------------
# Routes
# -------------------------
@app.get("/")
async def home():
    return HTMLResponse(HTML)

@app.websocket("/ws/{username}")
async def websocket_endpoint(ws: WebSocket, username: str):
    await manager.connect(ws)

    # Send history
    for u, c, t in load_messages():
        await ws.send_text(f"[{t[:19]}] {u}: {c}")

    await manager.broadcast(f"--- {username} joined the chat ---")

    try:
        while True:
            data = await ws.receive_text()
            save_message(username, data)
            timestamp = datetime.utcnow().isoformat()[:19]
            await manager.broadcast(f"[{timestamp}] {username}: {data}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
        await manager.broadcast(f"--- {username} left the chat ---")

# -------------------------
# Frontend (Single Page)
# -------------------------
HTML = """
<!DOCTYPE html>
<html>
<head>
    <title>Realtime Chat</title>
    <style>
        body { font-family: Arial; background:#f2f2f2; padding:30px; }
        #chat { background:#fff; padding:15px; height:400px; overflow-y:auto; border-radius:8px; }
        #msg { width:80%; padding:10px; }
        #send { padding:10px; }
        #login { margin-bottom:15px; }
    </style>
</head>
<body>

<h2>Real-Time WebSocket Chat</h2>

<div id="login">
    <input id="username" placeholder="Enter username">
    <button onclick="connect()">Join</button>
</div>

<div id="chat"></div>

<br>

<input id="msg" placeholder="Type a message..." disabled>
<button id="send" onclick="send()" disabled>Send</button>

<script>
let ws;

function connect() {
    const username = document.getElementById("username").value;
    if (!username) return alert("Username required");

    ws = new WebSocket(`ws://${location.host}/ws/${username}`);

    ws.onmessage = (event) => {
        const chat = document.getElementById("chat");
        chat.innerHTML += event.data + "<br>";
        chat.scrollTop = chat.scrollHeight;
    };

    document.getElementById("msg").disabled = false;
    document.getElementById("send").disabled = false;
}

function send() {
    const input = document.getElementById("msg");
    ws.send(input.value);
    input.value = "";
}
</script>

</body>
</html>
"""
