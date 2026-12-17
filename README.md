# Distributed Cloud Storage System (Google Drive Clone)

A multi-tier cloud file storage and collaboration platform featuring a **multithreaded C++ TCP storage server**, a **Node.js/Express + MongoDB REST API gateway** with JWT authentication, and dual clients (**React Web** + **React Native Expo mobile app**), orchestrated via **Docker Compose**.

> **Note:** Personal portfolio repository forked/cloned from our team course project ([`Advanced-programming-project`](https://github.com/BennyBitran/Advanced-programming-project)) for ongoing maintenance and architectural documentation.

## System Architecture

```mermaid
flowchart LR
    Web["React Web Client"] -->|"HTTP / JWT"| Gateway
    Mobile["React Native (Expo) App"] -->|"HTTP / JWT"| Gateway
    CLI["C++ / Python CLI Clients"] -->|"Raw TCP Sockets"| Core

    subgraph Gateway ["API & Auth Tier (Docker)"]
        Express["Node.js / Express MVC"] --> Mongo[("MongoDB (Mongoose)")]
    end

    Express -->|"TCP Socket Protocol"| Core

    subgraph Core ["Storage Engine (C++17)"]
        Server["TCP Server & SocketIO"] --> Pool["Custom ThreadPool"]
        Pool --> Cmds["Add / Get / Search / Delete"]
        Cmds --> RLE["RLE Compression & FileManager"]
    end
```

## Key Engineering Highlights

- **Multithreaded C++ Storage Core (`src/`):** Custom `ThreadPool` + `Client_Thread_Executor`, non-blocking/framed `SocketIO`, interface-driven command dispatch (`ICommand`, `IFileSystem`, `ICompress`), and Run-Length Encoding (`RLE`) compression.
- **MVC Web Tier (`WebServer/`):** Node.js & Express REST API with JWT authentication (`tokens`), user management, file/folder hierarchy, trash/restore, starred items, content search, and granular sharing permissions backed by MongoDB.
- **Cross-Platform Clients (`frontend/`, `drive-mobile/`):** Responsive React web dashboard and React Native (Expo) mobile app with real-time file editing, search, and sharing flows.
- **Containerized Infrastructure (`docker-compose.yml`, `Dockerfile`):** One-command multi-service startup with isolated C++, Python, and GoogleTest-style test runner services.

## Quick Start (Docker Compose)

1. **Set host IP** in `docker-compose.yml` (`MY_IP`) to your local network IP (for mobile Expo access).
2. **Build all services:**
   ```bash
   docker compose build
   ```
3. **Start the full stack (C++ Server, MongoDB, Express API, React Web, Expo Mobile):**
   ```bash
   docker compose up -d server mongodb webserver frontend drive_mobile
   ```
4. **Mobile Access (Expo):**
   ```bash
   docker compose logs -f drive_mobile
   ```

### Optional CLI Clients & Test Suite
- **C++ CLI Client:** `docker compose run client_cpp`
- **Python CLI Client:** `docker compose run client_py`
- **C++ Unit & Integration Tests:** `docker compose run tests`

## Interface Showcase

| Web Workspace | File Editor |
|:---:|:---:|
| ![Web Dashboard](wiki/imagesProof/create_on_browser.png) | ![Web File Editor](wiki/imagesProof/web_editing_file.png) |

| Sharing & Permissions | Mobile App (React Native) |
|:---:|:---:|
| ![Sharing Modal](wiki/imagesProof/sharing_a_file.png) | ![Mobile Client](wiki/imagesProof/mobile_new_items.png) |

Additional validation flows and setup guides are documented in [`wiki/`](wiki/).

## Contributors
- **Benny Bitran** (Scrum Master & Core Systems / Integration)
- **Gilad Tenenbaum**
- **Ilya Vladimirskiy**
