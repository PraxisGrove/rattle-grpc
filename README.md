# rattle-grpc

Sans-I/O **gRPC over HTTP/2** and **gRPC-Web** (`application/grpc`, `application/grpc-web+proto`, `application/grpc-web-text`) wire protocol framer, `identity`/`gzip` message compressor, status/timeout/metadata codecs, and unary/streaming `/package.Service/Method` service router written in pure Rattle.

## Highlights
- **5-Byte Length-Prefixed Framing (`GrpcFramer`)**: Supports `identity` (`0x00`), `gzip` (`0x01`), and `gRPC-Web` trailer frames (`0x80`) with strict `max_message_bytes` decompression & framing limits.
- **HTTP/2 & Metadata Codecs**: Builds `rattle-http2` `HeaderField` request/response/trailer blocks, percent-encoded `grpc-message` strings, `-bin` binary metadata Base64 headers, and `grpc-timeout` durations (`H`/`M`/`S`/`m`/`u`/`n`).
- **Unified HTTP/2 & HTTP/1.1 gRPC-Web Dispatch (`GrpcServiceRouter`)**: Dispatches `/pkg.Service/Method` RPCs seamlessly across both native HTTP/2 gRPC and browser/HTTP1.1 gRPC-Web.

## License
Apache-2.0
