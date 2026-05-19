## Experiment 2.1
![Experiment 2.1](picture/2.1.png)

Explanation:
The chat server uses an asynchronous background loop to accept multiple incoming client connections and broadcast received messages to all active users via a shared broadcast channel. Each client uses `tokio::select!` to constantly monitor both standard keyboard input and incoming server messages at the same time without blocking. This allows real-time, multi-user communication across completely separate terminal sessions instantly.

## Experiment 2.2
Explanation:
Changing the network configuration requires updating the listening address in the server and the connection target in the client so they point to the exact same port endpoint. Both applications continue to communicate using the identical unencrypted WebSocket protocol layer (`ws://`).

## Experiment 2.3
![Experiment 2.3](picture/2.3.png)

Explanation:
The client string output is updated to prepend "Radith's Computer From server:" to all incoming messages received from the WebSocket channel. The server logs are modified to dynamically attach this custom signature directly next to the incoming network socket connection metadata whenever a new client terminal connects to the stream.