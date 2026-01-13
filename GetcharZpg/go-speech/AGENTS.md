# AGENTS.md

This document provides guidelines for AI agents working on the go-speech project.

## Project Overview

go-speech is a Go-based speech processing library using ONNX runtime. It provides:
- **TTS (Text-to-Speech)**: MeloTTS integration
- **ASR (Automatic Speech Recognition)**: Paraformer and Whisper models

## Build Commands

```bash
# Build the project
go build ./...

# Run all tests
go test ./...

# Run a single test
go test -v ./examples -run TestWhisper
go test -v ./examples -run TestMeloTTS
go test -v ./examples -run TestParaformer

# Run tests with timeout
go test -timeout 5m ./...

# Run tests with race detector
go test -race ./...

# Static analysis
go vet ./...

# Format code
gofmt -w .

# Tidy dependencies
go mod tidy

# Download dependencies
go mod download
```

## Code Style Guidelines

### Imports

Group imports in this order:
1. Standard library
2. Third-party packages
3. Local packages (github.com/getcharzp/go-speech/...)
4. Aliased imports (ort "github.com/...")

```go
import (
    "fmt"
    "os"
    "strings"
    
    "github.com/goforj/godump"
    ort "github.com/yalue/onnxruntime_go"
    
    "github.com/getcharzp/go-speech"
)
```

### Naming Conventions

- **Structs**: PascalCase for exported types (e.g., `Engine`, `Config`)
- **Functions**: PascalCase for exported functions (e.g., `NewEngine`, `DefaultConfig`)
- **Variables**: camelCase for unexported, PascalCase for exported
- **Constants**: PascalCase for exported const groups (e.g., `LangZh`, `TaskTranscribe`)
- **Interfaces**: Name after the capability (e.g., not needed here, but prefer -er suffix)

### Engine Pattern

Follow the Engine pattern used throughout the codebase:

```go
type Engine struct {
    session *ort.DynamicAdvancedSession
    config  Config
}

func NewEngine(cfg Config) (*Engine, error) {
    // Setup
}

func (e *Engine) Destroy() error {
    if e.session != nil {
        return e.session.Destroy()
    }
    return nil
}
```

### Error Handling

- Use `fmt.Errorf` with Chinese error messages and `%w` for wrapping
- Always check errors and return early
- Clean up resources on error paths
- Use `defer` for cleanup when possible

```go
func NewEngine(cfg Config) (*Engine, error) {
    onnxConfig := new(speech.OnnxConfig)
    if err := convertutil.CopyProperties(cfg, onnxConfig); err != nil {
        return nil, fmt.Errorf("复制参数失败: %w", err)
    }
    if err := onnxConfig.New(); err != nil {
        return nil, err
    }
    // ...
}
```

### Optional Parameters

Use variadic arguments for optional parameters:

```go
func (e *Engine) TranscribeFile(wavPath string, opt ...TranscribeOption) (string, error)
func (e *Engine) Synthesize(text string, speed float32) ([]float32, error)
```

### Documentation

- Use Chinese comments for exported functions and types
- Include `// # Params:` section for function documentation
- Document each parameter

```go
// TranscribeFile 读取并转录 WAV 文件
//
// # Params:
//
//	wavPath: 音频文件路径
//	opt: 转录可选参数
func (e *Engine) TranscribeFile(wavPath string, opt ...TranscribeOption) (string, error)
```

### Configuration

Use struct with optional fields and DefaultConfig() function:

```go
type Config struct {
    OnnxRuntimeLibPath string
    EncoderModelPath   string
    DecoderModelPath   string
    TokensPath         string
    AddedTokensPath    string
    ModelLayers        int
    MaxTokens          int
    UseCuda            bool
    NumThreads         int
    EnableCpuMemArena  bool
}

func DefaultConfig() Config {
    return Config{
        OnnxRuntimeLibPath: speech.DefaultLibraryPath(),
        EncoderModelPath:   "./whisper_weights/small_encoder_model.onnx",
        DecoderModelPath:   "./whisper_weights/small_decoder_model_merged.onnx",
        ModelLayers:        12,
        MaxTokens:          200,
    }
}
```

### Resource Management

- Always provide a `Destroy()` method for cleanup
- Use `sync.Once` for one-time initialization (see `onnx.go`)
- Destroy resources in reverse order of creation
- Check for nil before destroying

### ONNX Integration

- Use `ort.DynamicAdvancedSession` for model sessions
- Follow the pattern in `onnx.go` for configuration
- Use `ort.NewTensor` with proper shape management
- Always destroy tensors when done

### Testing

- Place tests in `_test.go` files
- Tests can be in `examples/` package for integration tests
- Use `t.Fatalf` for fatal test failures
- Use `defer` for cleanup in tests

```go
func TestWhisper(t *testing.T) {
    cfg := whisper.DefaultConfig()
    cfg.OnnxRuntimeLibPath = "../lib/onnxruntime.dll"
    // ...
    asrEngine, err := whisper.NewEngine(cfg)
    if err != nil {
        t.Fatalf("创建引擎失败: %v", err)
    }
    defer asrEngine.Destroy()
    // ...
}
```

### Directory Structure

```
go-speech/
├── asr/              # Automatic Speech Recognition
│   ├── paraformer/   # Paraformer engine
│   └── whisper/      # Whisper engine
├── tts/              # Text-to-Speech
│   └── melotts/      # MeloTTS engine
├── examples/         # Examples and integration tests
├── lib/              # ONNX runtime libraries
├── onnx.go           # ONNX configuration
└── go.mod            # Module definition
```

## Key Libraries

- `github.com/yalue/onnxruntime_go`: ONNX runtime binding
- `github.com/up-zero/gotool`: Utility functions (convertutil, mediautil, fileutil)
- `go.uber.org/zap`: Logging (via yyle88/zaplog)

## Notes

- This project uses Go 1.24+
- ONNX runtime libraries must be downloaded separately from HuggingFace
- The project is MIT licensed
