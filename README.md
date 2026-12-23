# github-core-clone-01 — In-Memory HTTP/2 & Git Smart-HTTP Forge

Zero-dependency in-memory Git forge built on Node.js standard libraries (`node:http2`, `node:http`, `node:net`, `node:crypto`, `node:zlib`).

## Core Features & Protocol Coverage
- **Git Smart HTTP**: Full Upload-Pack protocol v2 and Receive-Pack protocol v0.
- **REST API v3**: Repositories, issues, comments, labels, pull requests, commits, Git refs, and tree diffs.
- **GraphQL v4**: Cursor-paginated queries, viewer context, issue/PR mutations, and schema introspection.
- **MCP Server**: JSON-RPC 2.0 endpoints under `/mcp`.
- **Zero External Dependencies**: Pure Node.js built-ins with zero-copy stream parsing and object memoization.
