# Laravel FFmpeg Scale

A Laravel package for processing video and audio at **massive scale** using FFmpeg, Laravel Queues, and Redis. Built to handle millions of media files with a web-based frontend for configuring FFmpeg options, so users don't need to touch the command line.

> **Status:** Under active development. Currently a Laravel project, will be extracted into a standalone Composer package later.

## Why This Package?

Most FFmpeg wrappers out there focus on single-file processing. This package takes a different approach: **high-throughput, queue-driven media processing**. Submit millions of videos or audio files, pick your FFmpeg settings from a web UI, and let the queue workers handle the rest.

## Core Architecture

- **Laravel Queues + Redis**: Every media job gets queued with the user's selected FFmpeg settings. Redis handles job dispatch, rate limiting, and progress tracking.
- **Laravel Reverb (WebSockets)**: Real-time progress updates, job status changes, and error reporting pushed directly to the frontend.
- **Inertia.js + React**: SPA frontend where users configure FFmpeg options, monitor jobs, and manage their media pipeline.
- **Horizontal Scaling**: Spin up dozens of queue workers across multiple servers to process jobs in parallel.

## Features

### Media Input
- [ ] Accept media via **URL** (YouTube, direct links, S3, etc.)
- [ ] Accept media via **file upload**
- [ ] Accept media via **local/remote file path**
- [ ] Batch input: process hundreds or thousands of files in one go
- [ ] URL validation and pre-flight checks (file size, format detection)

### Video Processing
- [ ] **Format conversion**: MP4, WebM, MKV, AVI, MOV, FLV, OGG, TS, GIF
- [ ] **Resolution scaling**: 240p, 360p, 480p, 720p, 1080p, 1440p, 4K, custom
- [ ] **Codec selection**: H.264, H.265/HEVC, VP8, VP9, AV1
- [ ] **Bitrate control**: CBR, VBR, CRF-based quality targeting
- [ ] **Frame rate adjustment**: 24, 30, 60 fps or custom
- [ ] **Video trimming**: cut by start/end timestamps
- [ ] **Video concatenation**: merge multiple videos into one
- [ ] **Thumbnail/screenshot extraction**: single frame or sprite sheets
- [ ] **Watermark overlay**: image or text watermarks with position/opacity control
- [ ] **Aspect ratio handling**: crop, pad, stretch, or letterbox
- [ ] **HLS/DASH streaming**: generate adaptive bitrate streaming segments
- [ ] **Hardware acceleration**: NVENC, VAAPI, QSV support for faster encoding

### Audio Processing
- [ ] **Format conversion**: MP3, AAC, FLAC, WAV, OGG, OPUS, WMA
- [ ] **Bitrate control**: 64k, 128k, 192k, 256k, 320k, custom
- [ ] **Sample rate adjustment**: 22050, 44100, 48000 Hz
- [ ] **Channel configuration**: mono, stereo, 5.1 surround
- [ ] **Audio extraction from video**: strip audio track to a standalone file
- [ ] **Audio normalization**: loudness normalization (EBU R128, ReplayGain)
- [ ] **Audio trimming**: cut by start/end timestamps
- [ ] **Silence detection and removal**
- [ ] **Audio concatenation**: merge multiple audio files

### Queue & Scale
- [ ] Redis-backed job queue with configurable concurrency
- [ ] Job **priority levels** (urgent, normal, low)
- [ ] Job **retry logic** with exponential backoff
- [ ] Job **chaining**: sequential multi-step processing pipelines
- [ ] Job **batching**: group related jobs, track batch completion
- [ ] **Rate limiting**: per-user and global throughput limits
- [ ] **Dead letter queue**: failed jobs captured for inspection and retry
- [ ] Configurable **timeout per job** based on file size and operation type
- [ ] Queue worker **auto-scaling** hints (CPU/memory thresholds)

### Real-Time Monitoring (Laravel Reverb)
- [ ] Live **progress percentage** per job (FFmpeg progress parsing)
- [ ] Real-time **job status** updates (queued > processing > done/failed)
- [ ] **ETA estimation** based on file size and encoding speed
- [ ] Batch progress: overall completion percentage
- [ ] **Error notifications** pushed instantly to the user
- [ ] Global dashboard: system-wide queue health and throughput metrics

### Frontend (Inertia + React)
- [ ] **Job submission form**: URL/file input with FFmpeg option builder
- [ ] **Preset system**: save and reuse FFmpeg configurations (e.g. "YouTube 1080p", "Podcast MP3")
- [ ] **Job dashboard**: list all jobs with status, progress, and actions
- [ ] **Batch manager**: submit and monitor bulk operations
- [ ] **Output preview**: play or download processed media inline
- [ ] **Settings page**: configure defaults, concurrency limits, storage paths
- [ ] **Usage statistics**: jobs processed, total duration, storage used

### Storage & Output
- [ ] Local filesystem storage
- [ ] **S3-compatible storage** (AWS S3, MinIO, DigitalOcean Spaces)
- [ ] Configurable **output naming conventions**
- [ ] Automatic **cleanup policies**: delete originals or outputs after N days
- [ ] **Signed download URLs** with expiration

### API
- [ ] RESTful API for programmatic job submission
- [ ] API authentication (Sanctum)
- [ ] Webhook callbacks on job completion/failure
- [ ] Bulk job submission endpoint

### System & DevOps
- [ ] FFmpeg binary detection and version validation
- [ ] Health check endpoint (FFmpeg available, Redis connected, queue workers running)
- [ ] Configurable FFmpeg binary path
- [ ] Docker support with FFmpeg pre-installed
- [ ] Horizon integration for queue monitoring
- [ ] Per-job logging of FFmpeg command and output

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 13, PHP 8.3 |
| Queue | Laravel Queues + Redis |
| WebSockets | Laravel Reverb |
| Frontend | React 19, Inertia.js v3, Tailwind CSS v4 |
| Media Processing | FFmpeg (system binary) |
| Testing | Pest 4 |

## Requirements

- PHP 8.3+
- Redis
- FFmpeg 5+ installed on the server
- Node.js 20+ (for frontend build)
- Composer 2+

## Installation (when the package is ready)

```bash
composer require laravel-ffmpeg-scale/laravel-ffmpeg-scale

php artisan ffmpeg-scale:install

php artisan migrate
```

## Development Setup

```bash
git clone https://github.com/your-username/laravel-ffmpeg-scale.git
cd laravel-ffmpeg-scale

composer install
npm install

cp .env.example .env
php artisan key:generate

# Configure Redis in .env
# QUEUE_CONNECTION=redis
# REDIS_HOST=127.0.0.1

php artisan migrate

# Start all services
composer run dev
```

## Running Queue Workers

```bash
# Single worker
php artisan queue:work redis --queue=ffmpeg-high,ffmpeg-default,ffmpeg-low

# Multiple workers (production)
php artisan horizon
```

## License

MIT
