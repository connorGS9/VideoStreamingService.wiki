# System Architecture

## Overview

The Video Streaming Service is built on a microservices-inspired architecture with clear separation between user-facing API, background processing, and storage layers.

## Architecture Diagram

![Picture of architecture diagram vss](https://github.com/user-attachments/assets/c0dd5472-1a46-4fce-9c97-da576b1246d3)

## Components

### User/Browser (Frontend - Future)
- React or Vue.js application
- Video player (HLS.js or video.js)
- Communicates with API Backend via REST
- **Directly fetches video chunks from Object Storage** (not through backend)

### API Backend (Spring Boot)
**Technology:** Java 21, Spring Boot 3.2.2

**Responsibilities:**
- Handle user authentication and authorization
- Accept video uploads
- Create processing jobs
- Generate signed URLs for video playback
- Serve video metadata

**Key Endpoints:**
- `POST /api/videos/upload` - Upload video file
- `GET /api/videos/{id}/status` - Check processing status
- `GET /api/videos/{id}/play` - Get playback URL
- `POST /api/auth/login` - User authentication

**Does NOT:**
- Serve video chunks (that's Object Storage's job)
- Process videos synchronously (that's Worker's job)

### PostgreSQL Database
**Stores:**
- User accounts (`users` table)
- Video metadata (`videos` table)
- Processing job status (`processing_jobs` table)
- Watch progress (`watch_progress` table)

**Does NOT store:**
- Actual video files (too large, wrong use case)

### Object Storage (MinIO/S3)
**Technology:** MinIO for local development, AWS S3 for production

**Stores:**
- Raw uploaded videos: `/raw-uploads/{videoId}/original.mp4` (temporary)
- Processed HLS chunks: `/processed/{videoId}/{quality}/segment*.ts`
- HLS playlists: `/processed/{videoId}/master.m3u8`
- Thumbnails: `/thumbnails/{videoId}/thumb.jpg`

**Access Pattern:**
- Backend uploads/downloads via S3 SDK
- Users fetch chunks directly via signed URLs (expires in 1 hour)

### Video Processing Worker
**Technology:** Spring Boot with @Scheduled tasks

**Responsibilities:**
- Poll database for pending processing jobs (every 10 seconds)
- Download raw videos from Object Storage
- Execute FFmpeg transcoding
- Upload processed chunks to Object Storage
- Update job status in database
- Handle failures and retries

**Runs asynchronously** - users don't wait for processing to complete.

### FFmpeg (External Tool)
**Purpose:** Video transcoding and HLS generation

**Operations:**
- Transcode to multiple qualities (1080p, 720p, 480p, 360p)
- Generate HLS format (chunked .ts files + .m3u8 playlists)
- Extract thumbnails
- Get video metadata (duration, resolution, codec)

**Integration:** Called as external process via Java ProcessBuilder

## Data Flow Patterns

### Upload Flow
```
User → API Backend → Object Storage (upload raw)
                  ↓
              PostgreSQL (create video + job records)
                  ↓
              Return immediately to user
```

### Processing Flow (Async)
```
Worker polls PostgreSQL → Find pending job
                       ↓
        Download from Object Storage
                       ↓
              Execute FFmpeg
                       ↓
        Upload chunks to Object Storage
                       ↓
        Update job status in PostgreSQL
```

### Playback Flow
```
User → API Backend (check permissions)
              ↓
    Generate signed S3 URL
              ↓
       Return URL to user
              ↓
User → Object Storage (fetch manifest + chunks directly)
```

## Scalability Considerations

### Current Architecture (MVP)
- Single API Backend instance
- Single Worker instance
- Single PostgreSQL instance
- MinIO for local storage

### Future Scaling (When Needed)
- **API Backend:** Add load balancer + multiple instances
- **Worker:** Add multiple worker instances (process jobs in parallel)
- **Database:** Add read replicas for query scaling
- **Storage:** Move to AWS S3 with CloudFront CDN for global distribution
- **Caching:** Add Redis for session management and metadata caching

## Security

- **Authentication:** JWT tokens
- **Authorization:** User can only access their own videos
- **Video Access:** Time-limited signed URLs (prevents unauthorized sharing)
- **Upload Validation:** File type and size checks before accepting uploads

---

*Last updated: [02/4/2026]*
