# go-mcp-server

[![CI](https://github.com/tiagomelo/go-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/tiagomelo/go-mcp-server/actions/workflows/ci.yml) [![Go Reference](https://pkg.go.dev/badge/github.com/tiagomelo/go-mcp-server.svg)](https://pkg.go.dev/github.com/tiagomelo/go-mcp-server)

> A reference implementation of a [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server in [Go](https://go.dev/), built from scratch using only the standard library and the MCP specification.

## About

This project demonstrates how to build a fully functional MCP server that communicates via [JSON-RPC 2.0](https://www.jsonrpc.org/specification) over stdio. It serves as an educational reference for developers looking to understand MCP architecture and implement servers in Go without relying on third-party MCP libraries.

**Key Features:**
- Pure Go implementation using standard library
- Full MCP server protocol support
- Multiple example tools (hello world, health check, latency analysis)
- Comprehensive test coverage
- Production-ready patterns

**Learn more:** [Full article explaining this implementation](https://tiagomelo.info/golang/mcp/2026/04/10/go-mcp-server.html)

## Prerequisites

- [Go](https://go.dev/doc/install) 1.21 or higher
- `make` (for running Make targets)
- Basic understanding of [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)
- Basic understanding of [JSON-RPC 2.0](https://www.jsonrpc.org/specification)

## Installation

```bash
git clone https://github.com/tiagomelo/go-mcp-server.git
cd go-mcp-server
go mod download
```

## Project Structure

```
.
├── cmd/
│   └── main.go              # Server entry point
├── server/
│   ├── server.go            # MCP server implementation
│   └── server_test.go       # Server tests
├── jsonrpc/
│   └── jsonrpc.go           # JSON-RPC 2.0 protocol handler
├── tools/
│   ├── tools.go             # Tool registry and execution
│   ├── hello.go             # Hello world tool implementation
│   ├── hello_test.go        # Hello tool tests
│   ├── health.go            # HTTP health check tool
│   ├── health_test.go       # Health check tests
│   ├── http.go              # HTTP utilities
│   ├── percentiles.go       # Latency percentiles calculation
│   └── percentiles_test.go  # Percentiles tests
├── go.mod                   # Go module definition
├── Makefile                 # Build and test targets
└── README.md                # This file
```

## Available Tools

| Tool | Description | Required Parameters |
|------|-------------|---------------------|
| `hello_world` | Returns a greeting message for the provided name | `name` (string) |
| `health_check` | Performs an HTTP GET against a URL and returns status code and latency | `url` (string), `timeout_ms` (integer) |
| `latency_percentiles` | Computes min, p50, p95, p99, max and average for a list of numeric values | `values` (array of numbers) |

## Quick Start

### Running the Server

```bash
make run
```

This starts the MCP server with stdin listening for JSON-RPC messages. You can then paste JSON-RPC 2.0 commands interactively.

## Usage

The server communicates via JSON-RPC 2.0 messages over stdio. Here's the typical flow:

### 1. Initialize Connection

First, initialize the protocol:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-06-18",
    "capabilities": {},
    "clientInfo": {
      "name": "my-client",
      "version": "1.0.0"
    }
  }
}
```

### 2. Send Initialization Notification

Confirm initialization:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}
```

### 3. List Available Tools

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}
```

### 4. Call Tools

#### Example: hello_world

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "hello_world",
    "arguments": {
      "name": "Tiago"
    }
  }
}
```

#### Example: health_check

Check the health of an HTTP endpoint:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "tools/call",
  "params": {
    "name": "health_check",
    "arguments": {
      "url": "https://httpbin.org/get",
      "timeout_ms": 5000
    }
  }
```

#### Example: latency_percentiles

Analyze latency metrics:

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "tools/call",
  "params": {
    "name": "latency_percentiles",
    "arguments": {
      "values": [12.5, 45.3, 67.8, 23.1, 89.4, 34.6, 56.7, 78.9, 11.2, 99.0]
    }
  }
}
```



## Development

### Running Tests

```bash
make test
```

Runs all unit tests with verbose output.

### Code Coverage

```bash
make coverage
```

Generates coverage reports:
- `coverage.out` - Raw coverage data
- `coverage.html` - HTML visualization of code coverage

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Resources

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [Go Documentation](https://go.dev/doc)
- [MCP Implementation Guide](https://modelcontextprotocol.io/docs/guide)

---

**Built with ❤️ by [Claudio Holanda](https://www.linkedin.com/in/claudio-holanda)
