# m3u8-mcp-server

A Model Context Protocol (MCP) server for parsing, probing, and downloading m3u8/HLS video streams. Works with Claude Desktop and Claude Code.

## Features

- **Parse** m3u8 playlists and inspect their structure
- **Probe** streams for metadata (duration, codecs, bitrate)
- **Download** HLS streams to local files via FFmpeg
- **Extract segments** from playlists
- **Capture UI** for intercepting streams from websites

---

## Recommended Companion: Chrome DevTools MCP

This server processes m3u8 URLs, but to **find** stream URLs on web pages (like Canvas, Kaltura, Vimeo, etc.), you'll want the [Chrome DevTools MCP](https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-devtools) server.

**Workflow:**
1. Use Chrome DevTools MCP to navigate to a page with embedded video
2. Inspect network requests to find the `.m3u8` URL
3. Use this m3u8-mcp-server to parse, probe, or download the stream

### AI Prompt Tip
When using both MCPs together, you can ask:
> "Go to [video page], find the m3u8 stream URL in network requests, then download it"

---

## Installation

### Prerequisites

- **FFmpeg** installed and available in PATH
- **macOS** (pre-built binary)
- (Optional) [Chrome DevTools MCP](https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-devtools) for finding streams on web pages

```bash
# Install FFmpeg if you don't have it
brew install ffmpeg
```

### Download

Download the latest release binary from the [Releases](https://github.com/brookcs3/m3u8-mcp-server/releases) page.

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

### Full Setup with Chrome DevTools MCP

For the complete video capture workflow:

```json
{
  "mcpServers": {
    "m3u8": {
      "command": "/usr/local/bin/m3u8-mcp-server"
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/claude-devtools-mcp"]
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

### Find and download from a webpage (requires Chrome DevTools MCP)
```
Go to this Canvas page, find the m3u8 URL in network requests, and download the video:
https://canvas.example.edu/courses/123/pages/lecture-video
```

---

## Building from Source

```bash
git clone https://github.com/brookcs3/m3u8-mcp-server.git
cd m3u8-mcp-server
cargo build --release
```

The binary will be at `target/release/m3u8-mcp-server`.

---

## License

MIT
