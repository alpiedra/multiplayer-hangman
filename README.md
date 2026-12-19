# Multiplayer Hangman

A Java client-server Hangman game with both a Swing graphical client and a console client. Players connect to a shared server and can play in turn-based or concurrent multiplayer modes.

## Features

- TCP client-server communication.
- Turn-based and concurrent multiplayer modes.
- Swing GUI client and console client.
- Multiple clients handled by a server listening on port `5000`.

## Requirements

- JDK 8 or later.
- A terminal for compiling and running the server and clients.

## Build and run

From the repository root, compile the Java sources:

```sh
javac -d out $(find src -name '*.java')
```

Start the server in one terminal:

```sh
java -cp out servidor.Servidor
```

In another terminal, start either client:

```sh
java -cp out cliente.ClienteGUI
```

or the console client:

```sh
java -cp out cliente.Cliente
```

The clients connect to `localhost:5000` by default. To connect from another computer, update the `HOST` value in the client source to the server's address, and ensure port `5000` is reachable.

## Project structure

- `src/servidor/` — server, game state, and client handlers.
- `src/cliente/` — graphical and console clients.
- `src/comun/` — message definitions shared by client and server.