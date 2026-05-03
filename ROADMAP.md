# JARVIS Local AI Assistant Roadmap

Date: 2026-05-02

## 0. Audience And Purpose
This roadmap explains the full vision, design, and delivery plan for a local AI assistant inspired by JARVIS. It is written for contributors and users who may not be familiar with AI assistants or voice pipelines. It prioritizes a clear MVP and a practical, staged plan to reach a stable Windows-first product.

## 1. Executive Summary
JARVIS is a local-only, Windows-first AI assistant that listens to voice prompts, reasons with a single local model, and responds in speech while executing tasks on the system. The MVP focuses on a fast voice loop (STT -> LLM -> TTS) and a safe tool execution layer with voice confirmations for any privileged or irreversible action. The UI is minimal but functional: live waveforms, task dashboard, resource usage, and a real-time transcript with edit-and-reprompt.

## 2. Vision, Goals, And Non-Goals
### Vision
Deliver a fast, reliable, and privacy-preserving assistant that feels conversational and useful in daily workflows without relying on cloud services.

### Core Goals
- Local-only operation, no external AI subscriptions.
- Low-latency, streaming voice loop.
- Natural conversation, plus practical system actions.
- Safe operations with explicit voice confirmations.
- Configurable personality that adapts to user preferences.
- Clean, minimal desktop UI that adds value without clutter.

### Non-Goals For MVP
- Cross-platform support (Linux/macOS).
- Plugin marketplace or third-party SDK.
- User-defined scripts/automation (planned post-MVP).

## 3. Glossary (Quick Definitions)
- STT: Speech-to-Text, converts audio to text.
- LLM: Large Language Model, the reasoning engine.
- TTS: Text-to-Speech, converts text to audio.
- Tool: A structured action the assistant can perform (open app, delete file).
- Permission Gate: Safety layer that blocks risky actions without confirmation.
- Event Bus: A message pipeline for status, transcripts, and task updates.

## 4. Product Requirements And User Experience
### Primary User Flows
1. Voice conversation: user speaks, assistant replies in voice with minimal delay.
2. Action execution: user requests a task, assistant confirms when needed, then executes.
3. Context attachments: assistant provides related info relevant to the request (ex: open Twitch and show trending games).
4. Review and correction: user can view transcript, edit it, and re-prompt.

### UI Requirements
- Clear input/output waveforms to show listening and speaking state.
- Task dashboard (running actions and progress).
- Resource dashboard (CPU, RAM, GPU, disk, network).
- Real-time conversation log with edit-and-reprompt.
- Configuration menu: agent, permissions, devices, tasks.

### Logging Requirements
- Every prompt and response logged with actor label (USER or ASSISTANT).
- Logs written to a local directory on app close and periodically during runtime.
- Log format must be readable and machine-parseable (JSONL + readable text export).

### Wake Word Policy
- Wake word uses the assistant name configured by the user.
- Push-to-talk is always available as a fallback.
- Wake word detection is local-only, with sensitivity controls in settings.
- A short cooldown prevents repeated triggers (ex: 1-2 seconds).

### Wake Word Engine Options
- Default: openwakeword (local, lightweight, customizable).
- Alternative: Porcupine (offline, tuned keyword detection).
- Engine choice is configurable and can be changed per device.

## 5. MVP Scope And Priority Order
### P0: Core Voice Loop (Must Work First)
- Audio capture (push-to-talk and local wake word using the assistant name).
- Streaming STT -> LLM -> TTS pipeline.
- Streaming playback for natural conversation timing.
- Basic prompt routing and system-level conversation memory.

### P1: Tools And Actions
- Open/close applications.
- File operations: create, delete, copy, move, search.
- System controls: volume, brightness, shutdown, media play/pause.
- Web search and information lookup.
- Email and messaging (local clients and API integrations where possible).
- Context attachments based on request intent.

### P2: Desktop GUI
- Waveforms for input and output audio.
- Task dashboard with real-time status.
- Resource monitoring dashboard.
- Transcript log with edit-and-reprompt.
- Settings screens: agent config, permissions, device setup.

## 6. Recommended Local-Only Stack (With Rationale)
### LLM
- Ollama for local model hosting and streaming output.
- Default models: qwen2.5:7b or llama3.1:8b.
- Optional tier: 14b model for higher quality on strong hardware.

Rationale: These models are a good balance of latency, capability, and resource usage for local Windows machines.

### STT
- faster-whisper for offline transcription (GPU optional).
- Silero VAD for robust speech segmentation.

Rationale: faster-whisper is reliable, efficient, and has good quality for local usage. VAD reduces unnecessary processing and improves latency.

### TTS
- Piper for local, fast, high-quality speech.
- Chunked audio streaming for minimal response delay.

Rationale: Piper runs locally with low latency and supports multiple voices.

### Backend
- FastAPI (Python) for API and real-time services.
- WebSockets for streaming transcripts and event updates.
- Async task runner using asyncio.

### Desktop UI
- Tauri + React + TypeScript.
- Web Audio API for waveform rendering and playback.
- Zustand or Redux for state management.

### Windows Automation
- PowerShell for reliable system-level tasks.
- pywin32 / WinRT for native APIs.
- AutoHotkey optional for legacy app automation.

## 6.1 Latency Targets (Initial)
- STT partials: first partial within 300-700 ms after speech begins.
- LLM first token: within 400-1200 ms after prompt end (model-dependent).
- TTS first audio: within 300-800 ms after first tokens.
- End-to-end perceived response: under 2-3 seconds for short prompts.

## 6.2 Hardware Baseline Tiers
- Minimum (CPU-only): 6-core CPU, 16 GB RAM, SSD, no discrete GPU.
- Recommended: 8-core CPU, 32 GB RAM, SSD, 8 GB VRAM GPU.

Fallback behavior:
- Auto-select smaller models on low-resource machines.
- Reduce sampling temperature and context size to maintain latency.

## 7. High-Level Architecture
### Data Flow
Audio input -> VAD -> STT -> LLM router -> Tool decision -> Permission gate -> Tool execution -> TTS -> Audio output

### Component Responsibilities
- Audio Capture Service: microphone input and push-to-talk or wake word triggers.
- STT Service: streaming transcription with word-level timestamps when possible.
- LLM Router: interprets intent, chooses response or tool action.
- Tool Runner: executes actions using structured tool definitions.
- Permission Gate: enforces confirmations for risky operations.
- TTS Service: streams audio output.
- Event Bus: publishes transcript and task updates to UI.
- UI App: visualizes state and allows user edits and confirmations.

### Interfaces And Protocols
- WebSocket channels for transcripts, tasks, and resource updates.
- REST endpoints for configuration and device management.
- Shared schemas for tool inputs and outputs (JSON).

## 8. Permissions And Safety Model
### Confirmation Rules
- Any privileged or irreversible action requires voice confirmation.
- Confirmation prompts are explicit and time-bound (10-15 seconds).
- Default deny if no confirmation or unclear response.

### Examples Of Privileged Or Irreversible Actions
- System shutdown, restart, or sleep.
- File delete or overwrite.
- Sending emails or messages.
- Installing or uninstalling software.
- Editing registry or system configuration.

### Audit And Recovery
- Every privileged action is logged with timestamp, actor, tool, and parameters.
- Provide a safe dry-run mode for file operations.
- Optional undo actions where feasible (ex: move to recycle bin instead of delete).

## 8.1 Model Governance
- Prompt templates are versioned and tracked.
- Model configuration changes are logged.
- Provide a safe default system prompt that limits unsafe tool use.
- Allow a user to reset model configuration to defaults.

## 9. Configuration Model
### Configuration Sources
- Local config files (YAML or JSON).
- GUI settings panel for all major settings.
- Environment variables for developer overrides.

### Key Configuration Domains
- Assistant name (used for wake word and UI labeling).
- Model selection and performance limits.
- Microphone and speaker devices.
- Personality settings (sarcasm, humor, verbosity).
- Permissions and confirmation rules.
- Tool availability and allowed directories.
- Logging and retention policies.
- Wake word sensitivity and cooldown.
- Email and messaging provider settings.

## 10. Data And Config File Formats
The project will use simple, readable, versioned file formats for local data storage. These formats avoid the need for a database in the MVP.

### Configuration Files
- Main config: YAML (.yaml) for readability; JSON (.json) as a strict alternative.
- Per-user settings: JSON stored in the user profile directory.
- Schema version: every config includes a version field for future migrations.

### Logs And History
- Event logs: JSONL (.jsonl), one event per line for easy parsing.
- Conversation transcripts: JSONL plus optional text export (.txt).
- Tool audit logs: JSONL with timestamps and parameters.

### Audio And Media
- Raw microphone captures: WAV (.wav) for lossless debugging.
- Archived audio: FLAC (.flac) for size-efficient storage when needed.
- TTS cache: WAV or OGG (.wav/.ogg) depending on playback needs.

### Models And Assets
- Model manifests: JSON (.json) with checksums and version metadata.
- Voice metadata: JSON (.json) or YAML (.yaml).

## 10.1 Email And Messaging Provider Strategy
- Start with local clients where possible (ex: default mail apps).
- Add provider adapters for common APIs (ex: Gmail, Outlook, Slack, Discord).
- All adapters use explicit permission prompts before sending.
- Store tokens locally with OS keychain integration where available.

## 10.2 Future Plugins And Custom Scripts (Post-MVP)
- Plugins: planned extension points for adding tools and UI panels.
- Custom scripts: user-defined automation executed with explicit permissions.
- Sandboxing: isolate script execution and restrict file system access.
- Approval flow: require voice confirmation before scripts modify data.

## 10.3 Data Retention And Privacy
- All data remains local by default.
- Users can set retention windows for logs and transcripts.
- Provide a one-click purge for all logs and cached audio.
- Sensitive data (tokens) stored with OS keychain integration when available.
- Optional redaction for logs (ex: strip emails or phone numbers).

## 11. Project Structure (Monorepo)
```
Jarvis/
  backend/
    app/
      api/
      core/
      tools/
      services/
      models/
    tests/
    .gitignore
    pyproject.toml
  desktop/
    src/
    src-tauri/
    .gitignore
    package.json
  shared/
    schemas/
    protocol/
  assets/
    voices/
    models/
  scripts/
  docs/
  logs/
  .github/
    workflows/
      ci.yml
  .editorconfig
  .gitattributes
  .gitignore
  CHANGELOG.md
  CONTRIBUTING.md
  ROADMAP.md
  README.md
  SECURITY.md
```

### Directory Purpose And Contents
- backend/
  - Python FastAPI service and all local runtime logic.
  - app/api/: REST and WebSocket routes for UI and tooling.
  - app/core/: configuration loading, logging, permissions, and routing.
  - app/tools/: tool definitions, adapters, and validation schemas.
  - app/services/: STT, LLM, TTS, device management, event bus.
  - app/models/: model adapters, prompt templates, and LLM configs.
  - tests/: unit and integration tests for backend services.
  - .gitignore: backend-only ignore rules (venv, cache, build).
  - pyproject.toml: backend dependencies, linting, and tooling config.
- desktop/
  - Tauri + React UI.
  - src/: React app, UI state, waveform rendering, dashboards.
  - src-tauri/: Tauri config and native bindings.
  - .gitignore: frontend-only ignore rules (node_modules, dist).
  - package.json: UI dependencies, build scripts, linting.
- shared/
  - Shared schemas and protocol definitions for backend <-> UI.
  - schemas/: JSON schema or Pydantic-compatible specs.
  - protocol/: event names, payload contracts, and versioning.
- assets/
  - Local runtime assets required for offline operation.
  - voices/: TTS voice models and metadata.
  - models/: downloaded LLM model manifests or config.
- scripts/
  - Developer scripts for setup, linting, and environment checks.
- docs/
  - Technical documentation, architecture notes, and onboarding guides.
- logs/
  - Runtime logs and conversation transcripts.
- .github/workflows/
  - CI workflows for linting and tests.
- .editorconfig
  - Editor consistency rules.
- .gitattributes
  - Line-ending and diff configuration.
- .gitignore
  - Root ignore rules for the whole monorepo.
- CHANGELOG.md
  - Release notes and notable changes.
- CONTRIBUTING.md
  - Contribution workflow and git practices.
- SECURITY.md
  - Vulnerability reporting and security policy.

## 12. Initialization And Local Setup (Developer Mode)
These steps are for contributors. End users will not need them in the packaged build.

1. Initialize the git repository and set the default branch to main.
2. Create the monorepo folders (backend, desktop, shared, assets, scripts, docs, logs).
3. Add a root .gitignore plus backend/ and desktop/ .gitignore files for language-specific outputs.
4. Install Python 3.11+ and create a virtual environment for backend work.
5. Install backend dependencies and verify FastAPI starts locally.
6. Install Node.js 20+ and Rust (for Tauri builds).
7. Initialize the Tauri + React app and verify the UI starts.
8. Install Ollama and pull a default model (qwen2.5:7b or llama3.1:8b).
9. Define shared schemas for tool input/output and event payloads.
10. Configure basic logging and local config files.
11. Add linting, formatting, and test tools for both backend and UI.
12. Run a first local integration test: audio -> STT -> LLM -> TTS.

## 13. Distribution And Installation (End Users)
Goal: provide a single, ready-to-run installer that bundles all required components so non-technical users do not need to install Python, Node.js, Rust, or Ollama.

### Packaging Strategy
- Build the backend into a standalone executable (Python frozen binary).
- Build the Tauri desktop app into a native Windows executable.
- Launch the backend as a bundled sidecar when the UI starts.
- Ship local models and voices as optional downloadable packs.
- Provide a first-run wizard that checks hardware and downloads assets.

### Backend Build (Python -> Binary)
Recommended options:
- PyInstaller: simplest and widely used, good for single-folder or single-file builds.
- Nuitka: faster binaries with better performance, longer build times.

Typical packaging steps:
1. Create a clean virtual environment with only runtime dependencies.
2. Add an entrypoint (ex: backend/app/main.py) that starts FastAPI with Uvicorn.
3. Build a one-folder binary for easier debugging, then a one-file binary for release.
4. Bundle static assets and config defaults as data files in the build.
5. Sign the executable if publishing public releases.

### Frontend Build (React + Tauri -> Binary)
Tauri builds a native Windows executable that bundles the web UI:
1. Build the React UI (Vite build output).
2. Run the Tauri build pipeline to produce a signed .exe and installer assets.
3. Configure Tauri to include the backend binary as a sidecar asset.

### Running Both Together (UI + Backend)
The recommended approach is a Tauri sidecar:
- The Tauri app launches the backend binary on startup.
- The backend listens on a local loopback port.
- The UI connects via WebSocket and REST.
- On app exit, the UI terminates the backend process.

Optional enhancements:
- Health check endpoint for readiness before UI connects.
- Automatic port selection if the default port is occupied.
- Crash monitoring with auto-restart and a user-visible warning.

### Installer Features
- One-click Windows installer (MSI or NSIS).
- Option to install model packs (7B default, 14B optional).
- Device check for microphone and speaker.
- Automatic configuration setup and log directory creation.
- Built-in updater for future releases.

### User Experience For Installation
1. Download installer from official release page.
2. Run installer and choose model pack size.
3. First-run setup configures devices and defaults.
4. Assistant starts in tray with push-to-talk enabled.

## 14. Tooling And Dependencies
### Python
- fastapi, uvicorn, pydantic, httpx
- faster-whisper, silero-vad, numpy, sounddevice
- ollama client (or raw HTTP)
- pywin32, winrt
- watchdog (file monitoring)
- pytest, ruff, mypy

### TypeScript
- react, vite
- @tauri-apps/api
- zustand or redux
- eslint, prettier, vitest

### Windows Tools
- PowerShell 5.1+ / 7+
- AutoHotkey (optional)
- Windows Media Session APIs

## 15. Testing And Quality Strategy
- Unit tests for tool adapters and permission logic.
- Integration tests for STT/LLM/TTS pipeline.
- Manual E2E voice scenarios.
- Simulated failures (missing devices, model errors, tool errors).
- Performance testing for latency targets.

### Latency Measurement Method
- STT: timestamp first partial and compare to speech start (VAD start time).
- LLM: timestamp first token relative to final transcript end.
- TTS: timestamp first audio chunk relative to first tokens.
- End-to-end: measure time from speech end to first audible response.

## 16. Git And Release Guidelines
- Branching: main + feature/* (short-lived branches preferred).
- Merging: squash or rebase merges to keep history clean.
- Pull requests: required for all non-trivial changes after MVP.
- Commit messages: Conventional Commits (feat, fix, chore, docs).
- Keep commits small and focused for easier reviews.
- Semantic versioning (v0.x pre-MVP, v1.0 at stable release).
- Release notes for each tagged version.

## 17. Milestones And Timeline (6 Working Months)
### Month 1: Foundation
- Repo scaffolding and dev tooling.
- Local STT pipeline with faster-whisper.
- Local TTS pipeline with Piper.
- Basic audio capture and playback.

### Month 2: Core Voice Loop
- Ollama integration with streaming output.
- STT -> LLM -> TTS end-to-end.
- Low-latency streaming and chunked playback.
- Basic transcript logging.

### Month 3: Tool Router + Permissions
- Tool registry and routing.
- Permission gate with voice confirmations.
- First tool actions: open/close apps, file search.
- Safety logs and audit trail.

### Month 4: Expanded Actions
- File create/delete/copy/move.
- System controls (volume, brightness, media).
- Web search integration.
- Context attachments (ex: open Twitch + trending games).

### Month 5: UI And Config
- Tauri app with waveforms and transcript log.
- Task dashboard and resource view.
- Settings screens (agent/personality, permissions, devices).
- Editable transcript and re-prompt.

### Month 6: Hardening And Beta
- Stability and latency improvements.
- Add messaging and email integrations.
- End-to-end testing scenarios.
- Packaging and installer for Windows.

## 18. Risks And Mitigations
- Latency: use streaming, smaller models, GPU acceleration.
- Accuracy: add prompt templates and tool constraints.
- Permissions: strict confirmation policy and audit logs.
- Windows API variability: fallback to PowerShell/AutoHotkey.
- Hardware variance: provide model tiers and configuration presets.

## 19. Deliverables Checklist
- Working local voice loop.
- Tool execution with confirmations.
- Minimal UI with logs and dashboards.
- Configurable assistant personality and permissions.
- Local-only runtime with no external dependencies.
