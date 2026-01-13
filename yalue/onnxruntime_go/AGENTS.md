# AGENTS.md

This file provides guidance for agentic coding assistants working on this repository.

## Commands

### Testing
- Run all tests: `go test -v`
- Run tests with benchmarks: `go test -v -bench=.`
- Run single test: `go test -v -run TestFunctionName`
- Run tests with custom onnxruntime library: `ONNXRUNTIME_SHARED_LIBRARY_PATH=path/to/lib go test -v`

### Build/Format
- Format Go code: `gofmt -w .`
- Build: `go build .`

### No Linting
This project does not use a linter. Follow the code style guidelines below.

## Code Style Guidelines

### Go Code

**Formatting**
- Always format with `gofmt` before committing
- Prefer line lengths of 80 characters when possible (not strictly enforced)
- Mimic existing code style in the file you're editing

**Imports**
- Use standard library imports only (no third-party Go dependencies)
- Group imports: standard library first, then blank line, then CGo import
  ```go
  import (
      "fmt"
      "unsafe"
      
      "C"
  )
  ```

**Naming Conventions**
- Public functions: PascalCase (e.g., `NewTensor`)
- Private functions: camelCase (e.g., `statusToError`)
- Constants: PascalCase for exported, camelCase for internal
- Types: PascalCase (e.g., `BadShapeDimensionError`)
- Interfaces: PascalCase with -er suffix if appropriate

**Error Handling**
- All functions that can fail should return `(result, error)`
- Wrap errors with context: `fmt.Errorf("context: %w", err)`
- Never let tests panic - use `t.Fatalf()` or `t.Errorf()` instead
- Check errors immediately, don't ignore them

**Types and Generics**
- Use generics for Tensor types: `type Tensor[T TensorData] struct{}`
- Use type constraints from `tensor_type_constraints.go`
- Prefer typed constants over magic numbers

**Documentation**
- All public types and functions require godoc comments
- Comment on intended usage, not implementation details
- Examples should show error handling even when omitted in README

**Memory Management**
- Minimize Go management of C-allocated memory
- Copy C-allocated strings to Go strings immediately (see `convertORTString`)
- Use `defer` for cleanup when appropriate
- C strings created with `C.CString()` must be freed with `C.free()`
- For ORTCHAR_T* paths on Windows, use `createOrtCharString()` instead of `C.CString()`

**Cgo Integration**
- All CGo includes in header: `#include "onnxruntime_wrapper.h"`
- Cgo directives at top: `// #cgo CFLAGS: -O2 -g`
- Import C package after all other imports: `import "C"`

### C Code

**Style**
- Follow Google C++ Style Guide (applicable portions to C)
- Function names: PascalCase for wrapper functions (e.g., `ReleaseOrtStatus`)
- Types: PascalCase with _t suffix (e.g., `OrtStatus`)
- 2-space indentation
- Pointer asterisk adjacent to type: `OrtStatus *status`

**Comments**
- Document functions in header files with comments describing purpose and parameters
- Document complex logic in implementation files
- Use `//` for single-line comments

**Memory Management**
- Always use default allocator: `ort_api->GetAllocatorWithDefaultOptions()`
- Release ORT resources via wrapper functions (e.g., `ReleaseOrtStatus()`)
- Never allocate memory that Go must manually free

### Testing

**Test Structure**
- All tests in `onnxruntime_test.go`
- Initialize with `InitializeRuntime(t)` at start
- Cleanup with `defer CleanupRuntime(t)`
- Use `testing.TB` interface for helper functions

**Test Writing**
- Every new feature/bugfix must include a test
- No panics allowed in tests - check errors
- Platform/execution-provider dependent tests must skip on unsupported systems
- Always include failure messages: `t.Errorf("reason: %s", err)`
- Use descriptive test names: `TestCreateTensor`, `TestCUDAProvider`

**Test Data**
- Place `.onnx` files and generation scripts in `test_data/`
- Keep `.onnx` files as small as possible
- Do not add new shared libraries to `test_data/`

### File Organization

**Adding Code**
- Prefer adding to `onnxruntime_go.go` instead of creating new files
- Platform-specific code in `setup_env_<platform>.go` using build constraints
- C wrapper functions in `onnxruntime_wrapper.c` and `.h`

**No New Dependencies**
- Go: No third-party modules
- C: Only `onnxruntime_c_api.h` from upstream
- No C++ code allowed

**Exceptions**
- Only add new files for entirely new features (e.g., training API, new execution provider class)
- Document reasoning in commit message if creating new file
