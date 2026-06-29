# WebSocket Notes

## What is WebSocket?

In HTTP, the browser sends a request, server responds — connection closes. Done.

In WebSocket, the connection **stays open**. Both sides (browser + server) can send messages anytime without making a new request. Real-time apps (chat, live scores, games) are built on this.

---

## Connection Flow

```
Browser → HTTP Handshake → Server
Server → "Upgrade: websocket" → Browser
✅ Persistent two-way channel open
```

---

## Core Concepts

### `wsServer.on("connection", (websocket) => {...})`
Fires every time a new browser tab connects. `websocket` is the handle for that specific client.

### `websocket.on("message", (data) => {...})`
Fires when that client sends a message.

### `wsServer.clients`
A Set of **all** currently connected clients. Use `.forEach()` to broadcast.

### `client.send(data)`
Send a message to one specific client.

---

## Message Flow (this project)

```
Client A types "Hello" → clicks Submit
  → connection.send(JSON.stringify({ message: "Hello" }))
  → Server receives it
  → wsServer.clients.forEach → client.send(data) to everyone
  → All browsers receive → JSON.parse → display in <ul>
```

Server is just a **middleman** — receive from one, broadcast to all.

---

## Client Side (Browser)

WebSocket is **built-in** in the browser — no package needed.

```js
const connection = new WebSocket(`ws://localhost:${port}`);

connection.onopen = () => { /* connection ready */ };
connection.onmessage = (msg) => { /* message received */ };
connection.send("data");  // send to server
connection.close();       // disconnect
```

`onmessage` must be defined inside `onopen` — otherwise it might fire before the connection is ready.

---

## Server Side (Node.js)

WebSocket is not built-in in Node → `npm install ws`

```js
const wsServer = new WebSocketServer({ server: httpServer });
// HTTP and WS both run on the same port
```

---

## Why JSON?

WebSocket can only send **strings**, not objects.

- Sending: `JSON.stringify({ message: value })` → converts to string
- Receiving: `JSON.parse(rawData)` → converts back to object

---

## `ws://` vs `wss://`

- `ws://` → unsecured (fine for localhost)
- `wss://` → secured (always use in production, like `https://`)
