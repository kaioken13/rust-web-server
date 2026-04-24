# 🦀 Oxidized-Worker: Multithreaded Web Server

A high-performance, low-level HTTP server implementation developed as the capstone project of *The Rust Programming Language* book. This project explores the core pillars of systems engineering: concurrency, memory safety, and networking.

## 🚀 Key Features

* **Custom Thread Pool:** Efficiently manages a fixed number of threads to handle concurrent requests without depleting system resources.
* **TCP Listener:** Low-level implementation of a socket server listening for incoming HTTP connections.
* **Graceful Shutdown:** Implements the `Drop` trait to clean up threads and resources safely when the server is interrupted.
* **Zero-Dependency Core:** Built using only the Rust standard library (`std`), focusing on understanding the "under the hood" mechanics.

## 🛠️ Architecture

The server operates using a **Worker/Executor** model:
1. The main thread listens for TCP connections.
2. Incoming requests are sent through a **Channel** (`mpsc`).
3. A **Thread Pool** of workers receives jobs via the channel and executes them across available threads.



## 🏗️ Getting Started

### Prerequisites
* Rust (latest stable version)
* Cargo

### Running the server
```bash
cargo run
