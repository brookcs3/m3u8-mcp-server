# m3u8-mcp-server

A Model Context Protocol (MCP) server for parsing, probing, and downloading m3u8/HLS video streams. Works with Claude Desktop and Claude Code.

## Features

- **Parse** m3u8 playlists and inspect their structure
- **Probe** streams for metadata (duration, codecs, bitrate)
- **Download** HLS streams to local files via FFmpeg
- **Extract segments** from playlists
- **Capture UI** for intercepting streams from websites

## Installation

### Prerequisites

- FFmpeg installed and available in PATH
- macOS (pre-built binary)

```bash
# Install FFmpeg if you don't have it
brew install ffmpeg
```

### Download

Download the latest release binary from the [Releases](https://github.com/cameronbrooks/m3u8-mcp-server/releases) page.

```bash
# Make it executable
chmod +x m3u8-mcp-server

# Move to a permanent location
mv m3u8-mcp-server /usr/local/bin/
```

---

## Claude Code Setup

```bash
claude mcp add m3u8 /usr/local/bin/m3u8-mcp-server
```

Or if you kept it in a custom location:

```bash
claude mcp add m3u8 /path/to/m3u8-mcp-server
```

---

## Claude Desktop Setup

Add to your Claude Desktop config file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`  
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "m3u8": {
      "command": "/usr/local/bin/m3u8-mcp-server"
    }
  }
}
```

Or with a custom path:

```json
{
  "mcpServers": {
    "m3u8": {
      "command": "/path/to/m3u8-mcp-server"
    }
  }
}
```

Restart Claude Desktop after updating the config.

---

## Available Tools

| Tool | Description |
|------|-------------|
| `m3u8_parse` | Parse an m3u8 playlist URL and return its structure |
| `m3u8_probe` | Probe stream for info (duration, codecs, etc.) |
| `m3u8_download` | Download HLS stream to a file using FFmpeg |
| `m3u8_extract_segments` | Extract all segment URLs from a playlist |
| `open_capture_ui` | Open capture UI to intercept streams from websites |

---

## Usage Examples

### Parse a playlist
```
Parse this m3u8: https://example.com/video/playlist.m3u8
```

### Probe stream info
```
What's the duration and codec info for this stream?
https://example.com/video/master.m3u8
```

### Download a video
```
Download this HLS stream to ~/Downloads/lecture.mp4
https://example.com/video/playlist.m3u8
```

---

## Building from Source

```bash
git clone https://github.com/cameronbrooks/m3u8-mcp-server.git
cd m3u8-mcp-server
cargo build --release
```

The binary will be at `target/release/m3u8-mcp-server`.

---

## License

MIT
