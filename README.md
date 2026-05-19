## Experiment 2.1
![Experiment 2.1](picture/2.1.png)

Explanation:
The chat server uses an asynchronous background loop to accept multiple incoming client connections and broadcast received messages to all active users via a shared broadcast channel. Each client uses `tokio::select!` to constantly monitor both standard keyboard input and incoming server messages at the same time without blocking. This allows real-time, multi-user communication across completely separate terminal sessions instantly.