[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=base58&theme=gruvbox)](https://github.com/cyclone-github/base58/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/base58.svg)](https://github.com/cyclone-github/base58/issues)
[![License](https://img.shields.io/github/license/cyclone-github/base58.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/base58.svg)](https://github.com/cyclone-github/base58/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/base58.svg)](https://pkg.go.dev/github.com/cyclone-github/base58)
[![CI](https://github.com/cyclone-github/base58/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/base58/actions/workflows/deps-ci.yml)

# base58 - Cyclone's High-Performance Base58 Encoder & Decoder

Base58 is a fast, highly optimized, pure Go implementation of the Bitcoin Base58 encoding and decoding scheme, based on and following a similar API to the official Go stdlib [encoding/base64](https://pkg.go.dev/encoding/base64) package.

This library was developed specifically to address the performance limitations of existing Go Base58 implementations, with an emphasis on significantly faster encoding and decoding, reduced memory allocations and computational efficiency.

## Overview

Unlike other implementations (such as the btcutil version that uses big.Int for arithmetic), this Base58 package uses custom repeated division routines that work on raw byte slices. This approach offers:

- **Speed & Memory Efficiency:** Fewer allocations and less overhead for typical input sizes (e.g. crypto addresses, public key hashes, short strings).
- **Familiar API:** Modeled on Go’s standard `encoding/base64` package for ease of use and consistency.
- **Stream Support:** Provides stream encoder and decoder wrappers via `NewEncoder` and `NewDecoder`.

## Installation

### Option 1: Install the latest stable release using Go

```bash
go get github.com/cyclone-github/base58@latest
```

### Option 2: Install the latest development version using Go

If you want the newest features and improvements before they are officially released:

```bash
go get github.com/cyclone-github/base58@main
```

### Option 3: Install a specific release using Go

```bash
go get github.com/cyclone-github/base58@v1.0.1
```

All releases are available at:

https://github.com/cyclone-github/base58/releases

Import the package into your Go project:

```go
import "github.com/cyclone-github/base58"
```

### Features:

- High-performance Base58 encoding and decoding
- Significantly faster than traditional `math/big` based implementations
- Optimized for speed and memory efficiency
- Reduced memory allocations and computational overhead
- Custom repeated division routines operating directly on raw byte slices
- Pure Go implementation
- No dependency on `math/big`
- No third-party Go module dependencies
- Standard Bitcoin Base58 alphabet
- Custom 58-byte alphabet support
- Byte slice and string encoding and decoding
- Familiar API modeled on Go's standard `encoding/base64` package
- Buffered stream encoder and decoder wrappers
- Preservation of leading zero bytes
- Invalid character detection during decoding
- Unit tests and benchmarks

### Supported Functions:

#### Initialization:

| Function / Variable | Description |
|---|---|
| `NewEncoding(alphabet string) *Encoding` | Returns a new Base58 encoding scheme using the specified 58-byte alphabet. |
| `StdEncoding` | Pre-initialized encoding using the standard Bitcoin alphabet. |
| `BitcoinAlphabet` | Constant containing the standard Bitcoin Base58 alphabet. |

The standard Bitcoin Base58 alphabet:

```
123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz
```

#### Encoding:

| Function | Description |
|---|---|
| `(*Encoding) Encode(dst, src []byte) int` | Encodes src into Base58, copies the result into dst and returns the encoded length. |
| `(*Encoding) EncodeToBytes(src []byte) []byte` | Returns the Base58 encoding of src as a byte slice. |
| `(*Encoding) EncodeToString(src []byte) string` | Returns the Base58 encoding of src as a string. |

#### Decoding:

| Function | Description |
|---|---|
| `(*Encoding) Decode(dst, src []byte) (int, error)` | Decodes src, copies the result into dst and returns the decoded length and any error. |
| `(*Encoding) DecodeToBytes(src []byte) ([]byte, error)` | Returns a byte slice containing the decoded data. |
| `(*Encoding) DecodeString(s string) ([]byte, error)` | Decodes a Base58 string and returns the corresponding byte slice. |

#### Stream Functions:

| Function | Description |
|---|---|
| `NewEncoder(enc *Encoding, w io.Writer) io.WriteCloser` | Returns a new stream encoder that writes Base58-encoded data to w. The data is buffered and encoded when Close() is called. |
| `NewDecoder(enc *Encoding, r io.Reader) io.Reader` | Returns a new stream decoder that reads Base58-encoded data from r and provides the decoded output. |

### Usage Examples:

#### One-Shot Encoding & Decoding:

```go
package main

import (
	"fmt"
	"log"

	"github.com/cyclone-github/base58"
)

func main() {
	data := []byte("hello world")
	encoded := base58.StdEncoding.EncodeToString(data)
	fmt.Println("Encoded:", encoded)

	decoded, err := base58.StdEncoding.DecodeString(encoded)
	if err != nil {
		log.Fatalf("Decode error: %v", err)
	}
	fmt.Println("Decoded:", string(decoded))
}
```

#### Stream-Based Encoding & Decoding:

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"log"

	"github.com/cyclone-github/base58"
)

func main() {
	// Example of streaming encoding:
	var encodedBuffer bytes.Buffer
	encoder := base58.NewEncoder(base58.StdEncoding, &encodedBuffer)

	if _, err := encoder.Write([]byte("streaming data")); err != nil {
		log.Fatalf("Stream write error: %v", err)
	}
	if err := encoder.Close(); err != nil {
		log.Fatalf("Stream encode error: %v", err)
	}
	fmt.Println("Stream Encoded:", encodedBuffer.String())

	// Example of streaming decoding:
	decoder := base58.NewDecoder(base58.StdEncoding, &encodedBuffer)
	decodedBytes, err := io.ReadAll(decoder)
	if err != nil {
		log.Fatalf("Stream decode error: %v", err)
	}
	fmt.Println("Stream Decoded:", string(decodedBytes))
}
```

### Comparison to Go's stdlib "encoding/base64":

This Base58 package closely follows the design of Go’s `encoding/base64` package:

- **API Parity:**  
  Both packages use an `Encoding` type with methods like `EncodeToString` and `DecodeString`, making the Base58 API familiar to Go developers.

- **Stream Processing:**  
  Just like the base64 package, this package provides stream encoder and decoder wrappers through `NewEncoder` and `NewDecoder`.

- **Efficiency:**  
  While the standard library’s base64 handles 6-bit groups for Base64 conversion, this Base58 package uses custom repeated division routines on raw byte slices. Compared to other Base58 implementations that rely on `math/big`, this approach avoids the overhead of arbitrary-precision arithmetic, thus offering improved performance for typical inputs.

- **Extensibility:**  
  The package can easily be extended to support alternate Base58 alphabets or custom variants, similar to how custom encodings can be created with `encoding/base64`.

### Build & Test from Source:

Requirements:

- Git
- Go (see [go.mod](go.mod) for the minimum required Go version)

Clone the repository:

```bash
git clone https://github.com/cyclone-github/base58.git
cd base58
```

Build the package:

```bash
go build ./...
```

Run unit tests:

```bash
go test -v ./...
```

Run unit tests with the race detector:

```bash
go test -race ./...
```

### Benchmarks:

Run the included benchmarks:

```bash
go test -bench=. -benchmem
```

The included benchmarks cover:

- Base58 string encoding
- Base58 string decoding
- Multiple input sizes
- Memory allocations

### Related Projects:

- [hashgen](https://github.com/cyclone-github/hashgen) - High-performance hash generator written in Go
- [md6](https://github.com/cyclone-github/md6) - MD6 hashing implementation in Go

### References:

- Go encoding/base64: https://pkg.go.dev/encoding/base64
- Bitcoin Base58 implementation: https://github.com/bitcoin/bitcoin/blob/master/src/base58.cpp

### License:

BSD 3-Clause License.

- Do not plagiarize, remove copyright notices, claim my work as your own, or redistribute any content in violation of the BSD 3-Clause License.
- See [LICENSE](LICENSE) for licensing information.

If you found this Base58 library to be helpful, please consider giving this repository a star!
