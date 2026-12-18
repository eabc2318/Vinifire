# Design — Vinyfire

## 1. Project Overview

**Vinyfire** is a command-line interface (CLI) application written in **Python** that lets users search for and download music (songs, albums, and artists) directly from the terminal.

---

## 2. High-Level Architecture

The application follows a modular architecture split into 5 components:

```mermaid
flowchart TD
    User([User]) --> CLI["CLI Interface (cli.py)"]
    CLI <--> Main["Orchestrator (main.py)"]
    Main --> Search["Search Engine (search_engine.py)"]
    Main --> Downloader["Downloader (downloader.py)"]
    Main --> Config["Config Handler (config.py)"]
    Search -->|"Search parameters / results"| Downloader
    Config -.->|"Provides config info (path, format, theme)"| Downloader
    Config <-->|"Read / Write"| Storage[(config.json)]
    Downloader --> API[(Download API)]
    Downloader --> FS[(Download Directory)]
```

---

## 3. Module Breakdown

### 3.1. CLI Interface (`cli.py`)
- **Role**: Handles all user interaction in the terminal.
- **Responsibilities**:
  - Parse command-line arguments and options (song, album, artist, config commands, etc.).
  - Pass user parameters to the orchestrator (`main.py`).
  - Display results, progress, and feedback in the terminal.

### 3.2. Orchestrator (`main.py`)
- **Role**: Central coordinator of the application, separate from `cli.py`.
- **Responsibilities**:
  - Orchestrate the whole workflow between `cli.py`, `search_engine.py`, `downloader.py`, and `config.py`.
  - Route commands from the CLI to the appropriate modules and return status/results to the CLI.

### 3.3. Search Engine (`search_engine.py`)
- **Role**: Look up the music requested by the user.
- **Responsibilities**:
  - Take parameters from the CLI interface (via the orchestrator).
  - Search for **songs**, **albums**, or **artists**.
  - Return the metadata / parameters required by the `downloader` module.

### 3.4. Downloader (`downloader.py`)
- **Role**: Download audio files to the user's machine.
- **Responsibilities**:
  - Receive parameters from `search_engine.py`.
  - Call the remote API to download the track(s).
  - Request configuration info (such as the download directory path and file format) from the `Config Handler` to save files to the right location.

### 3.5. Config Handler (`config.py`)
- **Role**: Manage persistent Vinyfire settings in a **JSON** file. It does **not** perform any downloads — it only reads, updates, and provides configuration info to other modules (such as `downloader.py`).
- **MVP Features**:
  - Read and edit the JSON configuration file (`config.json`).
  - `getter` / `setter` methods to access properties.
  - Add and delete properties.
- **Managed Settings**:
  - Download directory path (`download_directory`).
  - Audio file format (`file_format`).
  - CLI theme (`theme` — *to be confirmed*).

---

## 4. Main Execution Flow

```mermaid
sequenceDiagram
    actor User as User
    participant CLI as CLI (cli.py)
    participant Main as Orchestrator (main.py)
    participant Search as Search Engine
    participant Config as Config Handler
    participant DL as Downloader

    User->>CLI: Command (e.g., vinyfire download "artist / song")
    CLI->>Main: Forward parsed parameters
    Main->>Search: Look up song / album / artist
    Search-->>Main: Results (metadata / parameters)
    Main->>DL: Trigger download with search parameters
    DL->>Config: Request download directory path & file format
    Config-->>DL: Configuration values (from config.json)
    DL->>DL: Call API & save audio file
    DL-->>Main: Download status
    Main-->>CLI: Result summary
    CLI-->>User: Terminal confirmation
```

---

## 5. Target Project Structure

```text
vinyfire/
├── .github/
│   └── workflows/
├── docs/
│   └── conception.md
├── src/
│   └── vinyfire/
│       ├── __init__.py
│       ├── cli.py             # CLI interface
│       ├── main.py            # Orchestrator
│       ├── config.py          # Config Handler
│       ├── search_engine.py   # Search Engine
│       └── downloader.py      # Downloader
├── tests/
├── pyproject.toml
└── README.md
```

---

## 6. MVP Backlog

| Module | Status | Core Goal |
| :--- | :--- | :--- |
| Config Handler (`config.py`) | Todo | Manage `config.json` (getter/setter, add/delete properties) and provide settings (download path, file format, theme) to the downloader |
| Downloader (`downloader.py`) | Todo | Call the download API using parameters from `search_engine.py` and config info from `config.py` |
| Search Engine (`search_engine.py`) | Todo | Take parameters from the CLI and look up songs, albums, or artists |
| Orchestrator (`main.py`) | Todo | Orchestrate the whole application outside of `cli.py` |
| CLI Interface (`cli.py`) | Todo | Handle CLI arguments, options, and terminal output |
