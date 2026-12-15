# Gary Blanchard

**Senior Solutions Architect | Applied AI Engineering | Enterprise Integration**

I’m a software developer and solutions architect with **14+ years of experience** in software development, enterprise integrations, technical leadership, and architecture. I focus on building practical intelligent systems that connect AI, services, APIs, and devices to solve useful problems.

My current work explores agent orchestration, MCP-based service integration, Python automation, multimodal interfaces, and emerging technologies.

For the system map and the policy for keeping this portfolio aligned with its
private service documentation, see [the SudoGary system overview](SYSTEM_OVERVIEW.md).

## SudoGary: An Intelligent Assistant with Connected Services

SudoGary is the user-facing assistant for a growing set of connected services. **ChatBotCentralCore** coordinates conversation and routes requests to services that own specialized data and operations. They return structured results for SudoGary to present, giving different capabilities a consistent assistant experience.

The system brings together assistant orchestration, recipe and document workflows, music discovery and playback, smart-home and device control, and DJ collection data. Integrations use service APIs and MCP adapters where appropriate. Some multimodal processing paths are configuration-gated.

### SudoGary

An authenticated assistant experience with text and voice interaction, animated avatars, and image and document workflows. It provides the user-facing experience for interacting with assistant capabilities and reviewing relevant results.

**Technologies:** Python, Flask, JavaScript, speech-to-text, text-to-speech, OpenAI APIs

**Private — walkthrough available upon request**

### ChatBotCentralCore

The orchestration layer between SudoGary and capability services. It handles conversation flow, request routing, streaming events, and bounded tool execution. Service adapters connect through HTTP APIs and MCP, allowing domain services to retain ownership of their data and operations.

**Technologies:** Python, HTTP, Server-Sent Events, MCP, SQLite, OpenAI Responses API adapter

**Private — walkthrough available upon request**

### Recipe Processor

The recipe service used by SudoGary. It ingests recipe documents into structured records and exposes recipe search, retrieval, meal components, pairing suggestions, and grocery-list workflows through an API and MCP adapter.

**Technologies:** Python, Flask, SQLite, FTS5, REST, MCP

[View the public repository](https://github.com/GaryHal75/recipe-processor)

### Document Service

A document and image service used in assistant workflows. It supports document inspection, image normalization, and staged recipe document creation and revision. Recipe changes can be reviewed before being saved and ingested into Recipe Processor.

**Technologies:** Python, Flask, DOCX, XLSX, PDF, image processing, REST

**Private — walkthrough available upon request**

### Kitchen Control Center

A local service that connects assistant requests to tablet and supported music-control workflows. It uses fresh device state and visible UI evidence to search and select results, with bounded controls for supported playback actions.

**Technologies:** Python, Flask, Android Debug Bridge, Home Assistant, MCP

**Private — walkthrough available upon request**

### HomeAssistantPyCompanion Service

Provides Home Assistant integration used by other services, including the tablet-control workflow. The project includes an earlier companion chat experience; SudoGary through ChatBotCentralCore is the intended assistant interface.

**Technologies:** Python, Flask, Home Assistant, REST APIs, Whisper, Piper

**Private — walkthrough available upon request**

### Music Assistant Integration

ChatBotCentralCore includes an adapter for Music Assistant capabilities such as music search, player and queue lookup, playback, and player controls. I did not identify a separate repository for the Music Assistant deployment in the account inventory.

**Technologies:** Music Assistant API, HTTP, Python adapter in ChatBotCentralCore

### MixcloudAssistant

A read-only service that provides public DJ profile, show, and search metadata for music discovery through SudoGary.

**Technologies:** Python, Flask, Gunicorn, REST, MCP integration

**Private — walkthrough available upon request**

### Third Deck — Mac Collection Producer

The Mac-side component reads music-library and playlist metadata and sends structured collection snapshots to ThirdDeckService. It also coordinates analysis work with the Mac-side worker. The workflow observes source applications rather than writing to them.

**Technologies:** Python, FastAPI, PostgreSQL, XML processing, REST

**Private — walkthrough available upon request**

### ThirdDeckService — Collection API

The service-side component receives and stores Third Deck snapshots, serves collection and playlist data, and exposes analysis jobs to ChatBotCentralCore. Together, Third Deck and ThirdDeckService provide SudoGary with structured DJ collection data.

**Technologies:** Python, REST, MCP, structured collection data

**Private — walkthrough available upon request**

### SudoGary Satellite Service

A supervised satellite API and voice client that extends SudoGary to
Kitchenberry. It uses the central assistant for conversation and tools, with
device-specific audio handling kept at the satellite.

**Technologies:** Python, Flask, Raspberry Pi, REST, Tailscale

**Private — walkthrough available upon request**

### SudoGary Voice Gateway

A local wake-word and voice-session gateway for SudoGary. It captures user
requests, manages short voice sessions, and returns synthesized responses;
ChatBotCentralCore remains the conversational and tool-routing layer.

**Technologies:** Python, Raspberry Pi, speech recognition, text-to-speech, systemd

**Private — walkthrough available upon request**

### Device Fleet Service

A read-only device inventory and operating-system update preview for managed
Raspberry Pi systems. Package installation and device changes are outside its
current first phase.

**Technologies:** Python, Linux, Raspberry Pi, Tailscale SSH, MCP

**Private — walkthrough available upon request**

### House Climate Service

An observation-only home climate service that collects and reports temperature,
humidity, thermostat, and weather history through Home Assistant. It does not
control HVAC or other devices.

**Technologies:** Python, Home Assistant, SQLite, REST, MCP

**Private — walkthrough available upon request**

### Visualizer Service

A local audio-reactive visualizer for the SudoGary booth display, with bounded
scenes and a service-owned control interface. It processes microphone levels
for visuals without saving audio recordings.

**Technologies:** Python, OpenGL, FFT, MQTT, Raspberry Pi

**Private — walkthrough available upon request**

### Wardrobe Service

A local personal wardrobe service for measurement histories, fit preferences,
measuring guidance, and sourced product comparisons. Profile data remains on
the Fiveberry.

**Technologies:** Python, Flask, JSON, REST, MCP

**Private — walkthrough available upon request**

### SudoGary Android Satellite

A native Android client that provides local wake detection and voice interaction
with the existing SudoGary service. Fiveberry retains transcription,
conversation, tool routing, and speech synthesis.

**Technologies:** Kotlin, Android, ONNX, HTTPS, Android Keystore

**Private — walkthrough available upon request**

### SudoGary Awareness — Proposed

A proposed read-only awareness capability for combining bounded sensor and
service observations into useful context. The architecture and sensing policy
are being developed before implementation.

**Status:** Proposed; no deployed service

---

## Other Projects

### Systems Integration & IoT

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

#### Recipe Chatbot — Earlier Prototype

An earlier standalone recipe chatbot that combines a Flask chat interface with PDF extraction, OpenAI embeddings, and FAISS semantic search. Its chatbot experience was left behind as recipe capabilities moved into the service-oriented Recipe Processor used by SudoGary. The repository remains available as a prototype.

**Technologies:** Python, Flask, OpenAI embeddings, FAISS, SQLite

[View the public repository](https://github.com/GaryHal75/recipe-chatbot)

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
