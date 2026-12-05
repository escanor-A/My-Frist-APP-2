# My First App 2

A small Python practice project from my first networking course.

It is a socket demo: a server listens on port 7000, a client connects to it, sends a message, and prints the reply.

## What it does

- `src/Abdelrahman/server.py` starts a TCP server on `localhost:7000`, accepts one connection, prints what the client sent, and answers `Message received!`.
- `src/Abdelrahman/client.py` connects to that server, sends a short text message, and prints the server's answer.

## How to run

You need Python 3. Open two terminals.

Terminal 1:

```
cd src/Abdelrahman
python server.py
```

Terminal 2:

```
cd src/Abdelrahman
python client.py
```

The server prints the client's message, and the client prints `Server replied: Message received!`.

## What I was learning

How TCP sockets work in Python: binding a port, listening for a connection, accepting it, and sending and receiving bytes between two programs.

This is a course exercise, not a finished application. The `.vscode/` folder, the `bin/` folder and the original README came with the editor's project template and are leftovers.
