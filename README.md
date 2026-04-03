# Python FFmpeg Video Streaming

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Python library for video streaming and manipulation using FFmpeg. It provides an easy-to-use interface for creating HLS (HTTP Live Streaming) and DASH (Dynamic Adaptive Streaming over HTTP) streams, with support for multiple representations, encryption, and cloud storage integration.

## Features

- **HLS Streaming**: Create HTTP Live Streaming playlists and segments
- **DASH Streaming**: Generate Dynamic Adaptive Streaming over HTTP manifests
- **Auto Representations**: Automatically generate multiple bitrate/quality representations
- **Encryption**: Support for AES-128 encryption for secure streaming
- **Cloud Integration**: Upload streams to cloud storage (AWS S3, Google Cloud Storage, Microsoft Azure)
- **FFProbe Integration**: Probe video files for metadata and stream information
- **Flexible Formats**: Support for various video/audio codecs and formats
- **Progress Monitoring**: Built-in progress monitoring and logging

## Installation

```bash
pip install ffmpeg_streaming
```

**Requirements:**

- Python 3.6+
- FFmpeg (must be installed on your system)

## Quick Start

### HLS Streaming

```python
import ffmpeg_streaming
from ffmpeg_streaming import Formats

# Open video file
video = ffmpeg_streaming.input('/path/to/video.mp4')

# Create HLS stream with H.264 format
hls = video.hls(Formats.h264())

# Auto-generate multiple representations (bitrates/resolutions)
hls.auto_generate_representations()

# Output to directory
hls.output('/path/to/output/directory')
```

### DASH Streaming

```python
import ffmpeg_streaming
from ffmpeg_streaming import Formats

video = ffmpeg_streaming.input('/path/to/video.mp4')

dash = video.dash(Formats.h264())
dash.auto_generate_representations()

# Optionally generate HLS playlist alongside DASH
dash.generate_hls_playlist()

dash.output('/path/to/output/directory')
```

### Probing Video Information

```python
from ffmpeg_streaming import FFProbe

ffprobe = FFProbe('/path/to/video.mp4')

# Get format information
format_info = ffprobe.format()

# Get streams
streams = ffprobe.streams()
videos = streams.videos()
audios = streams.audios()

# Save probe data as JSON
ffprobe.save_as_json('/path/to/output.json')
```

## API Overview

### Input

```python
import ffmpeg_streaming

# From file
video = ffmpeg_streaming.input('/path/to/video.mp4')

# From URL
video = ffmpeg_streaming.input('https://example.com/video.mp4')

# Screen capture (Linux)
video = ffmpeg_streaming.input(':0.0', screen=True)
```

### Formats

```python
from ffmpeg_streaming import Formats

# H.264/AAC
format = Formats.h264()

# VP9/Opus
format = Formats.vp9()

# Custom format
from ffmpeg_streaming import Format
format = Format('libx264', 'aac', preset='fast')
```

### Representations

```python
# Auto-generate representations
hls.auto_generate_representations()

# Manual representations
from ffmpeg_streaming import Representation, Size, Bitrate

rep1 = Representation(Size(1920, 1080), Bitrate(video=5000, audio=128))
rep2 = Representation(Size(1280, 720), Bitrate(video=3000, audio=128))

hls.representations(rep1, rep2)
```

### Encryption

```python
# Encrypt HLS segments
hls.encryption('/path/to/key.key', 'https://example.com/keys/enc.key')
```

### Cloud Upload

```python
from ffmpeg_streaming import S3

# AWS S3
cloud = S3(
    aws_access_key_id='your-key',
    aws_secret_access_key='your-secret',
    region_name='us-east-1'
)

hls.cloud(cloud, bucket_name='your-bucket')
```

### Progress Monitoring

```python
def monitor(ffmpeg_command, duration, time_elapsed, time_left, process):
    print(f"Progress: {time_elapsed}/{duration} seconds remaining: {time_left}")
    # You can terminate the process if needed
    # if some_condition:
    #     process.terminate()

hls.output('/output/dir', monitor=monitor)
```

## Supported Formats

- **Video Codecs**: H.264, H.265/HEVC, VP8, VP9, AV1
- **Audio Codecs**: AAC, MP3, Opus, Vorbis
- **Containers**: MP4, WebM, TS, fMP4

## Cloud Storage

The library supports uploading generated streams to various cloud providers:

- **AWS S3**: `from ffmpeg_streaming import S3`
- **Google Cloud Storage**: `from ffmpeg_streaming import GCS`
- **Microsoft Azure**: `from ffmpeg_streaming import MAS`

## Examples

See the `examples/` directory for complete working examples:

- `examples/hls.py` - HLS streaming with encryption
- `examples/dash.py` - DASH streaming
- `examples/probe.py` - Video probing

## Requirements

- Python 3.6 or higher
- FFmpeg (with required codecs)
- Optional: boto3 (for S3), google-cloud-storage (for GCS), azure-storage-blob (for Azure)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Support

For issues and questions, please [open an issue](https://github.com/aminyazdanpanah/python-ffmpeg-video-streaming/issues) on GitHub.

## Author

Amin Yazdanpanah - [https://www.aminyazdanpanah.com](https://www.aminyazdanpanah.com)</content>
<parameter name="filePath">/home/apple/Documents/github/python-ffmpeg-video-streaming/README.md
