# Multi-Client TCP Chat Server

A real-time TCP chat server in C using select-based I/O multiplexing — single-threaded, event-driven, handling multiple concurrent clients without threads.

## Build & Run

Server:
```c
gcc server.c -o server
./server
```

Client:
```c
gcc client.c -o client
./client
```

## Features

- **Single-threaded concurrency** via `select()` — same model used by nginx and Redis
- **Stateful sessions** — each client tracked as a struct (`fd`, `nickname`, `has_nickname`)
- **Message broadcasting** — messages formatted as `[name]: message` and sent to all other clients
- **Private messaging** — `/msg <name> <message>` parsed with `sscanf()` and routed to target client
- **Join/leave notifications** — broadcasts `[name] has joined/left` on connect and disconnect
- **Buffer overflow protection** — `snprintf()` used throughout to enforce size limits

## How it works

The server maintains an array of `Client` structs and a single `fd_set`. Each iteration of the main loop:
select() blocks until activity

→ server_fd ready? Accept new client, add to array

→ client fd ready?

→ recv() > 0: process message

→ no nickname yet? Save it, broadcast join

→ /msg command? Route to target client

→ otherwise? Broadcast to everyone else

→ recv() = 0: client disconnected, remove from array
The key insight: `select()` monitors all file descriptors simultaneously. No threads needed — the kernel tells you exactly which fd has data ready, and you handle it sequentially.

## Session state machine
CONNECTED (has_nickname = 0)

→ first message received → save as nickname

→ broadcast "[name] has joined"

→ transition to IDENTIFIED
IDENTIFIED (has_nickname = 1)

→ /msg target message → private message to target

→ anything else → broadcast to all other clients
DISCONNECTED (recv returns 0)

→ close fd, remove from array

→ broadcast "[name] has left"
## Common interview questions this project covers

**Why select() instead of threads?**
Threads add synchronization complexity — mutexes, race conditions, deadlocks. select() handles all clients in a single thread by letting the kernel do the waiting. It's simpler, more predictable, and scales well for I/O-bound workloads. The tradeoff is that a slow client can block the loop — production servers use epoll() or io_uring for this reason.

**What does select() actually do?**
It takes a set of file descriptors and blocks until at least one is ready for reading. The kernel monitors all of them simultaneously — you don't poll in a loop. When select() returns, you check each fd with FD_ISSET() to see which one has data.

**Why SO_REUSEADDR?**
Without it, if the server crashes and you try to restart immediately, bind() fails because the port is still in TIME_WAIT state from the previous connection. SO_REUSEADDR lets you reuse the port immediately.

**Why track max_fd?**
select() needs to know how many file descriptors to check — it scans from 0 to max_fd. If you pass too small a value, it misses some fds. max_fd is updated every iteration as clients connect and disconnect.

**What happens when recv() returns 0?**
It means the client closed the connection gracefully (sent FIN). A return of -1 means an error. Distinguishing these two cases is essential — 0 means clean disconnect, not an error.

**Why snprintf() instead of sprintf()?**
sprintf() has no size limit — if a nickname is longer than expected, it writes past the buffer boundary. snprintf() enforces a maximum, preventing buffer overflows which are a common C security vulnerability.
