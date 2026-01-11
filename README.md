# Real-Time Multiplayer Word Search Game

A production-grade **real-time multiplayer word search game** built with **Java WebSockets** and **vanilla JavaScript**.  
Supports concurrent **4-player sessions** with real-time state synchronization and **sub-50ms latency** on a local network.

This project demonstrates **full-stack engineering ownership**, including concurrent session management, event-driven architecture, and server-authoritative state reconciliation.

## Engineering Focus

This project addresses core challenges in real-time multiplayer systems.

### Concurrent Session Management
Automatic player matchmaking with dynamic game instance creation. The server maintains multiple **isolated game sessions** using connection-scoped state, ensuring clean separation between concurrent games without shared-memory contention.

### State Synchronization Protocol
Event-driven architecture using a JSON-based message protocol for bidirectional communication. The server acts as the **single source of truth**, broadcasting state deltas after each action. Client-side reconciliation maintains consistent, color-coded word selections across distributed UIs.

### Scalability Considerations
A connection attachment pattern (`conn.setAttachment(GameScreen)`) enables **O(1)** game lookup on message receipt.  
Current broadcast logic is **O(n)** across all connections; production scaling would replace this with **per-game connection pools**.

## Tech Stack

**Backend**
- Java 11
- WebSocket (`javax.websocket`)
- Gson (JSON serialization)
- Maven

**Frontend**
- Vanilla JavaScript
- HTML5 / CSS3
- Browser WebSocket API

**Architecture**
- Event-driven
- Client–server
- Real-time bidirectional communication

## Key Engineering Highlights

### Automatic Matchmaking Algorithm
Linear scan of active games to locate open slots, creating new game instances on demand. Players are assigned deterministically (`PLAYER1 → PLAYER4`). Game references are attached directly to WebSocket connections, enabling stateless message handling.

### Real-Time Grid Synchronization
Two-click word selection state machine (`start → end`) with optimistic UI updates.  
The server validates word geometry (horizontal, vertical, diagonal, reverse), verifies dictionary membership, updates scores, and broadcasts authoritative state to all players. Player-specific color coding ensures consistent visual feedback.

### Word Validation Logic
Directional string extraction from grid coordinates supporting bidirectional and diagonal traversal. Dictionary validation uses an **O(1) HashSet lookup** for efficient word checks.

### Graceful Disconnect Handling
Connection cleanup on `onClose()` with active player list propagation. Game instances reset automatically when all players disconnect. Lobby disconnects are handled cleanly; mid-game reconnect support could be added via session tokens.

### Chat System Implementation
Real-time chat with player attribution, input sanitization, and auto-scroll behavior. Messages are isolated per game using `gameId` filtering to prevent cross-session leakage.

## System Architecture
<p align="center">
  <img src="docs/System Architecture.png" alt="System Architecture Diagram" width="800">
</p>

**Message Flow**
<p align="center">
  <img src="docs/Message Flow.png" alt="Message Flow Diagram" width="800">
</p>

1. Client action → JSON event sent via WebSocket  
2. Server validates and mutates authoritative game state  
3. State delta broadcast to all players in the session  
4. Clients reconcile UI state based on server response

## What This Demonstrates

### Full-Stack Development
End-to-end ownership of WebSocket server logic, protocol design, client-side state management, and UI updates without frontend frameworks.

### Concurrent Programming
Managing multiple isolated game sessions on a single server, coordinating real-time interactions, and avoiding shared-state conflicts.

### Network Protocol Design
Custom JSON-based message protocol with event routing, connection lifecycle management, and bidirectional communication patterns.

### State Management
Server-authoritative architecture with optimistic client updates, serialized game state, and connection-scoped data storage.

### Production Readiness
Edge case handling (empty games, duplicate nicknames, null states), modular class design (`GameScreen`, `WordBank`, `Scoreboard`), and clear separation of responsibilities.

## Running Locally

```bash
# Backend
cd server
mvn clean install
mvn exec:java -Dexec.mainClass="App"

# Frontend
cd client
# Open index.html in a browser or serve with:
python3 -m http.server 8000

# WebSocket endpoint
ws://localhost:9107
```
Requirements: Java 11+, Maven 3.6+, Modern browser with WebSocket support
---
## **PART 8 — Project Stats & Final Note**

```md
## Project Statistics

| Metric              | Value                         |
|---------------------|-------------------------------|
| Backend LOC         | ~800 (Java)                   |
| Frontend LOC        | ~600 (JavaScript)             |
| Concurrent Games    | Unlimited (memory-bound)      |
| Players per Game    | 4                             |
| Grid Size           | 15 × 15 (225 cells)           |
| Latency             | < 50ms (local network)        |
> **Note**  
This project prioritizes architectural clarity and real-time correctness. Production deployment would require thread-safe word claiming, per-game connection pools to avoid O(n) broadcasts, and reconnection handling via session tokens.