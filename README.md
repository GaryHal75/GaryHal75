# Gary Blanchard

**Senior Solutions Architect | Applied AI Engineering | Enterprise Integration**

I’m a software developer and solutions architect with **14+ years of experience** in software development, enterprise integrations, technical leadership, and architecture. I focus on building practical intelligent systems that connect AI, services, APIs, and devices to solve useful problems.

My current work explores agent orchestration, MCP-based service integration, Python automation, multimodal interfaces, and emerging technologies.

## SudoGary: An Intelligent Assistant with Connected Services

SudoGary is a user-facing assistant designed to work with a growing set of specialized services. **ChatCentralCore** coordinates conversation and routes requests; connected services provide capabilities in their own domains and return structured results for SudoGary to present.

The system separates the assistant experience from service-specific operations. Current connected capabilities span recipe search and document workflows, smart-home and device control, music collection data, and public Mixcloud metadata. Some integrations and multimodal processing paths are configuration-gated.

### SudoGary

An authenticated assistant experience with text and voice interaction, animated avatars, and image and document workflows. SudoGary provides the user-facing experience for interacting with assistant capabilities and reviewing relevant results.

**Technologies:** Python, Flask, JavaScript, speech-to-text, text-to-speech, OpenAI APIs

**Private — walkthrough available upon request**

### ChatCentralCore

The orchestration layer between SudoGary and capability services. It handles conversation flow, request routing, streaming events, and bounded tool execution. Service adapters connect through HTTP APIs and MCP, allowing domain services to retain ownership of their data and operations.

**Technologies:** Python, HTTP, Server-Sent Events, MCP, SQLite, OpenAI Responses API adapter

**Private — walkthrough available upon request**

### Recipe Processor

A recipe data service that ingests documents into structured records and exposes search and recipe workflows through an API and MCP adapter. It supports recipe retrieval, meal components, pairing suggestions, and grocery-list workflows.

**Technologies:** Python, Flask, SQLite, FTS5, REST, MCP

[View the public repository](https://github.com/GaryHal75/recipe-processor)

### Document Service

A document and image service used in assistant workflows. It supports document inspection, image normalization, and staged recipe document creation and revision. Recipe changes can be reviewed before being saved and ingested into the recipe service.

**Technologies:** Python, Flask, DOCX, XLSX, PDF, image processing, REST

**Private — walkthrough available upon request**

### Recipe Chatbot — Earlier Standalone Prototype

An earlier recipe exploration application that combines a Flask chat interface with PDF extraction, OpenAI embeddings, and FAISS semantic search. It demonstrates an initial approach to conversational recipe discovery; Recipe Processor represents a separate, service-oriented design.

**Technologies:** Python, Flask, OpenAI embeddings, FAISS, SQLite

[View the public repository](https://github.com/GaryHal75/recipe-chatbot)

---

## Other Projects

### Systems Integration & IoT

#### Kitchen Control Center

A local service that connects assistant requests to tablet and music-control workflows. It uses fresh device state and visible UI evidence to search and select results, with bounded controls for supported playback actions.

**Technologies:** Python, Flask, Android Debug Bridge, Home Assistant, MCP

**Private — walkthrough available upon request**

#### Home Assistant Python Companion

A local-first smart-home integration project exploring voice workflows and Home Assistant control through Python services.

**Technologies:** Python, Flask, Home Assistant, Whisper, Piper, REST APIs

**Private — walkthrough available upon request**

#### MQTT–CEC Home Assistant Integration

Connects Home Assistant MQTT commands to HDMI-CEC television control through a Raspberry Pi and CEC adapter, with power-state reporting.

**Technologies:** Python, MQTT, HDMI-CEC, Home Assistant, Raspberry Pi

[View the public repository](https://github.com/GaryHal75/mqtt-cec-homeassistant)

#### Prism Pulse

An ESP32 audio-reactive LED visualizer. It samples audio from an I2S microphone, analyzes frequency bands with FFT, and maps them to mirrored LED patterns.

**Technologies:** Arduino C++, ESP32, I2S, FFT, WS2812 LEDs

[View the public repository](https://github.com/GaryHal75/prism-pulse)

#### Audio-Reactive Infinity Mirror Kit

A software and hardware project combining an audio-reactive LED display with Python visualization tools and Arduino firmware.

**Technologies:** Python, Arduino C++, Flask, NumPy, audio input, addressable LEDs

**Private — walkthrough available upon request**

### Software Applications & Developer Tools

#### Third Deck

A two-part DJ collection data system. A Mac-side collector reads music library and playlist metadata and sends structured snapshots to a separate service. That service exposes collection data and analysis jobs to ChatCentralCore. The workflow treats the source music applications as the write surfaces.

**Technologies:** Python, FastAPI, PostgreSQL, XML processing, REST, MCP

**Private — walkthrough available upon request**

#### Mixcloud Metadata Service

A read-only API service for retrieving public DJ profile, show, and search metadata for use by other applications.

**Technologies:** Python, Flask, Gunicorn, REST, MCP integration

**Private — walkthrough available upon request**

#### GarMarThello

A browser-based two-player Othello game with legal-move handling, piece flipping, shared game state, and mobile-friendly controls.

**Technologies:** Python, Flask, JavaScript, HTML, CSS

[View the public repository](https://github.com/GaryHal75/GarMarThello)

## Technical Skills

- **Languages:** Python, JavaScript, SQL, Arduino C++
- **AI and orchestration:** OpenAI APIs, tool routing, MCP, multimodal workflows, streaming interactions
- **Integration:** REST APIs, HTTP, MQTT, Home Assistant, service adapters
- **Data:** SQLite, PostgreSQL, document ingestion, search indexing
- **Systems:** Flask, FastAPI, Linux, Raspberry Pi, ESP32, systemd
