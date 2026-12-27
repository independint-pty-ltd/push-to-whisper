# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Build Commands
```bash
# Build with CUDA support (default)
cargo build --release

# Build without CUDA support (CPU-only)
cargo build --release --no-default-features

# Run tests
cargo test

# Lint code (Rust default)
cargo clippy

# Format code
cargo fmt
```

### CUDA Build Configuration
Environment variables for GPU builds:
- `CUDA_ARCH`: Target specific GPU architecture (e.g., "89" for RTX 4000 series)
- `CUDA_MULTI_ARCH=1`: Build for multiple GPU architectures
- `CUDA_PATH`: Path to CUDA installation

### Release Process
```bash
# Windows: Build releases for multiple GPU architectures
powershell -ExecutionPolicy Bypass -File tools/build_releases.ps1

# The release script creates separate packages for different GPU series
```

## Architecture Overview

Push-to-Whisper is a Windows desktop application that provides push-to-speak transcription using OpenAI's Whisper model. The architecture follows an event-driven, multi-threaded design:

### Core Components

1. **Audio Pipeline** (`src/audio/`)
   - Real-time audio capture using `cpal`
   - In-memory audio processing (no file storage)
   - Automatic silence detection and audio trimming

2. **Transcription Engine** (`src/whisper/`)
   - Integration with `whisper-rs` for speech-to-text
   - GPU acceleration with automatic CPU fallback
   - Asynchronous transcription to maintain system responsiveness
   - Configurable transcription priority (high/normal/low)

3. **Input Handling** (`src/input/`)
   - Global keyboard event monitoring using `rdev`
   - Configurable hotkey support
   - Text output via clipboard or keyboard simulation

4. **User Interface** (`src/ui/`)
   - System tray icon with context menu
   - Overlay notifications for visual feedback
   - Settings window using `egui`

5. **State Management** (`src/state.rs`)
   - Global application state using `Arc<Mutex<>>`
   - Cross-thread communication via channels
   - Thread-safe configuration updates

### Key Design Patterns

- **Event-Driven Architecture**: Keyboard events trigger recording/transcription cycles
- **Producer-Consumer Pattern**: Audio recording → processing → transcription pipeline
- **Async/Await**: Non-blocking transcription operations
- **Resource Management**: Automatic model downloading and caching

### Configuration System

Runtime configuration via `push-to-whisper.config`:
- Model selection (tiny, base, small, medium, large)
- Audio feedback settings
- Keyboard shortcuts
- UI preferences
- Transcription priority for system responsiveness

### Performance Considerations

- The transcription process runs on a separate thread with configurable priority
- Audio is processed in memory to avoid disk I/O
- GPU acceleration significantly improves transcription speed
- Recent optimizations ensure UI remains responsive during transcription

## Development Notes

- The project uses Rust 2021 edition
- Windows-only currently (Linux/macOS support planned)
- Requires Visual Studio C++ build tools for Windows compilation
- CUDA support is optional but recommended for performance
- The `build.rs` script handles complex CUDA configuration automatically
- Documentation follows kebab-case naming convention
- Specifications in `/spec/` are the single source of truth for requirements