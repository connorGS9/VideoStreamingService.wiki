# Three core data flows within this project

--

## 1. Video Upload Flow

This flow shows what happens when a user uploads a video. The upload completes immediately and processing happens asynchronously in the background.
```mermaid
sequenceDiagram
    actor User
    participant Frontend as Frontend (Browser)
    participant API as API Backend
    participant DB as PostgreSQL
    participant S3 as Object Storage
    
    User->>Frontend: Selects video file & enters metadata
    Frontend->>API: POST /api/videos/upload(multipart: file, title, description)
    
    Note over API: Validate authentication & file type
    
    API->>S3: Upload raw videoPUT /raw-uploads/{videoId}/original.mp4
    S3-->>API: Upload complete (200 OK)
    
    API->>DB: INSERT INTO videos(id, title, userId, status='UPLOADED', uploadDate)
    DB-->>API: Video record created
    
    API->>DB: INSERT INTO processing_jobs(videoId, status='PENDING', createdAt)
    DB-->>API: Job record created
    
    API-->>Frontend: 201 Created{videoId: 123, status: 'processing', message: 'Upload successful'}
    Frontend-->>User: Display: "Upload successful! Video is processing..."
    
    Note over User,S3: User can now navigate away.Processing happens in background.
```

**Key Points:**
- Upload is **synchronous** - user waits for file upload to S3
- Job creation is **asynchronous** - processing happens later
- User receives immediate response with video ID
- Status is 'UPLOADED' but not yet 'READY'

---

## 2. Video Processing Flow (Background Worker)

This flow runs asynchronously after upload. The worker polls for pending jobs and processes them independently.
```mermaid
sequenceDiagram
    participant Worker as Video Processing Worker
    participant DB as PostgreSQL
    participant S3 as Object Storage
    participant FFmpeg as FFmpeg (External)
    
    Note over Worker: @Scheduled task runs every 10 seconds
    
    Worker->>DB: SELECT * FROM processing_jobsWHERE status='PENDING'ORDER BY createdAt LIMIT 1
    DB-->>Worker: Job found (videoId: 123)
    
    Worker->>DB: UPDATE processing_jobsSET status='IN_PROGRESS', startTime=now()WHERE id=jobId
    
    Worker->>S3: Download raw videoGET /raw-uploads/123/original.mp4
    S3-->>Worker: Video file downloaded to /tmp/123/original.mp4
    
    Note over Worker,FFmpeg: Transcode to multiple qualities
    
    Worker->>FFmpeg: Execute: transcode to 1080p HLSffmpeg -i input.mp4 -vf scale=1920:1080-c:v libx264 -hls_time 10 output.m3u8
    FFmpeg-->>Worker: 1080p chunks generated
    
    Worker->>FFmpeg: Execute: transcode to 720p HLS
    FFmpeg-->>Worker: 720p chunks generated
    
    Worker->>FFmpeg: Execute: transcode to 480p HLS
    FFmpeg-->>Worker: 480p chunks generated
    
    Worker->>FFmpeg: Execute: generate thumbnail
    FFmpeg-->>Worker: Thumbnail generated
    
    Note over Worker: Upload all processed files to S3
    
    Worker->>S3: Upload HLS chunksPUT /processed/123/1080p/*.ts
    Worker->>S3: PUT /processed/123/720p/*.ts
    Worker->>S3: PUT /processed/123/480p/*.ts
    Worker->>S3: PUT /processed/123/master.m3u8
    Worker->>S3: PUT /thumbnails/123/thumb.jpg
    S3-->>Worker: All uploads complete
    
    Worker->>S3: Delete raw videoDELETE /raw-uploads/123/original.mp4
    
    Worker->>DB: UPDATE videosSET status='READY', processingCompletedAt=now()
    Worker->>DB: UPDATE processing_jobsSET status='COMPLETED', endTime=now()
    
    Note over Worker: Clean up temporary files from /tmp/123/
```

**Key Points:**
- Worker runs independently of API requests
- Processes one job at a time (can be parallelized later)
- Handles multiple quality levels (adaptive bitrate streaming)
- Deletes raw video after processing (saves storage costs)
- Updates database status so frontend can show "Ready to watch"

---

## 3. Video Playback Flow

This flow shows how a user watches a processed video. The backend only provides authorization and a URL - actual video streaming is direct from S3.
```mermaid
sequenceDiagram
    actor User
    participant Frontend as Frontend (Browser)
    participant API as API Backend
    participant DB as PostgreSQL
    participant S3 as Object Storage
    
    User->>Frontend: Clicks "Watch Video"
    Frontend->>API: GET /api/videos/123/play
    
    API->>DB: SELECT * FROM videos WHERE id=123
    DB-->>API: Video record (status='READY', userId=456)
    
    Note over API: Check authorization:Does requesting user own this video?
    
    alt User authorized
        API->>API: Generate signed S3 URL(expires in 1 hour)
        API-->>Frontend: 200 OK{manifestUrl: 'https://s3.../processed/123/master.m3u8?signature=xyz&expires=...'}
        
        Note over Frontend: Video player (HLS.js) initialized
        
        Frontend->>S3: GET /processed/123/master.m3u8
        S3-->>Frontend: Master playlist (lists quality options)
        
        Note over Frontend: Player selects 720p based on bandwidth
        
        Frontend->>S3: GET /processed/123/720p/playlist.m3u8
        S3-->>Frontend: 720p playlist (lists chunk files)
        
        Frontend->>S3: GET /processed/123/720p/segment000.ts
        S3-->>Frontend: First video chunk
        
        Note over Frontend,User: Video starts playing
        
        loop Every few seconds
            Frontend->>S3: GET /processed/123/720p/segment001.tsGET segment002.ts, segment003.ts...
            S3-->>Frontend: Video chunks
        end
        
        Note over Frontend: Player monitors bandwidth,switches to 1080p if connection improves
        
        Frontend->>S3: GET /processed/123/1080p/playlist.m3u8
        Frontend->>S3: GET /processed/123/1080p/segment010.ts
        
        Note over User: Seamless quality switch
        
        Frontend->>API: POST /api/videos/123/progress{currentTime: 145}
        API->>DB: UPSERT INTO watch_progress(userId, videoId, currentTime, lastWatched)
        Note over API,DB: Save watch position for resume later
        
    else User not authorized
        API-->>Frontend: 403 Forbidden{error: 'Not authorized'}
        Frontend-->>User: Show error message
    end
```

**Key Points:**
- API Backend does NOT serve video chunks (only authorization + URL)
- User's browser fetches video **directly from S3** (reduces backend load)
- Signed URLs expire (prevents unauthorized sharing)
- HLS player automatically adapts quality based on network speed
- Watch progress saved periodically for "resume watching" feature

---

## Flow Summary

| Flow | Type | Duration | Blocks User? |
|------|------|----------|--------------|
| **Upload** | Synchronous | ~30 seconds | Yes - user waits for upload |
| **Processing** | Asynchronous | 5-15 minutes | No - happens in background |
| **Playback** | On-demand | Continuous | No - streams in real-time |

---

## Technology Details

**HLS (HTTP Live Streaming):**
- Video broken into small chunks (typically 10 seconds each)
- Multiple quality levels generated (1080p, 720p, 480p)
- Player downloads chunks progressively
- Adapts quality based on available bandwidth

**Signed URLs:**
- Temporary access tokens for S3 objects
- Include expiration timestamp
- Prevent unauthorized video access
- Generated by backend, used by frontend

**Adaptive Bitrate Streaming:**
- Player measures download speed
- Switches between qualities automatically
- Prevents buffering on slow connections
- Provides best quality on fast connections

---

*Last updated: [02/4/2026]*