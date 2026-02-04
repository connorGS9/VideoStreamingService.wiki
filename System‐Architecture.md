# System Architecture

## Overview

The Video Streaming Service is built on a microservices-inspired architecture with clear separation between user-facing API, background processing, and storage layers.

## Architecture Diagram

![System Architecture](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=000000&edit=_blank&layers=1&nav=1&title=VideoStreaming%20Architecture%20Diagram.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%2274e2e168-ea6b-b213-b513-2b3c1d86103e%22%3E7Vtbc%2BI2FP41zCSdSccXbOAxkLDZnXaShmwvTx1hK%2BDGWFQWCemvr44kG9sSy9Um2SzMgHx0sXW%2Bz0c6R1LLHcyWnyiaT38lIY5bjhUuW%2B5Vy3HstuPzP5C8Skmn05GCCY1CKbJWglH0H1Y1M%2BkiCnGqZFLECIlZNC8LA5IkOGAlGaKUvJSLPZI4LAnmaII1wShAsS79IwrZVElty1pl3OBoMlW37noqY4yCpwkli0TdL4YyFyGiT2ctx7XEp%2BUMWtB913bgey5rzlB2G9VUOkUheSmI3OuWO6CEMJmaLQc4BrWXNTpck5t3ieKEbVNhNHr07%2F3Pye1jP30mf98s79HNhWrlGcULpaqvKaaiO0P%2BO6QkYde885ngd44jmcfoFQqJXrHXTMlCTRjuZrXc%2Fss0Yng0RwHkvnBacdmUzWJ%2BZfPkYxTHAxITyq%2FLSu358M2VikP4nkMV%2FixDNItiIOEviyAKES8yIElK4BH6qiuYMrxcqyM71zwnOyYzzOgrL6IquK4nqyiedxV2LyvSeBme0wJfekqGFE8necsrQHhCYbIDPo6Gz%2BXdZy7oc15iwMWP%2BSP0w%2BiZJydMaEGKxrQq4Q9gKFcQ%2FSTVySiJY0xTfvXTTnVHmD5HAd694v316IH%2FcaLNSZSwbzZwLNJxavGXuxu6XJ7yLj%2FhQo7jttteeBrOOb5OOrtnIJ1t18U6V2Pdr1ESccnnW%2F5zO%2F4HbDTHmxEKhvfoJLxHL%2Fz36zwmKNydTXeUcBKmGKzWYLpInnZv4mG6mI0TFMVNUXE47Hsdy0TFsNMbW1YzVPT9N0fFtkbFO5KyCcXpv1D3CjE0RmkNHIRxcHfiiPFxb8pGyeQLGe9e%2FQ%2FEgilvA9TysRhbNZ7tzraMdepirKcxVpCihDJgRugTTKKOzdtRMMXhIhbW7wGlexg%2FTkGw8pQ3xLFFLCLJhxqQq1Zwe07VZgV9jVPD4WyOJ8enz80vI%2F77CSd4M%2FLrLSBwj6IkDUgo2d4Ee%2Fr%2Bdbff4fIJRWHEwc7yEpJgE6m6ztj1%2FaZIZZVI5RtcC8dq1FB1NFJpcHAX4xLcb34VxIibrqCMQBmuTWqE%2FNIIAh8TMHmOfCAcat79RrUXPTaDVjMZxTGn%2BXO5eZOm1R3uwD9ZodrOqihU7U4FrJQsaIBVraJzvqGh%2FAGzhhiiE8y0hgTwebf350L3BxcO5ULHa%2F%2FsHYcNelNN86H3gw%2BH24YyhO7%2BtqEyH%2FHdRrlg6z7YgWTAy4j9CWnOcnn1lyoH6atlodjV68kJxDsqkNo05387hse39jU81VlKlbN1U013nrajWsofjO3BQLvAP87GtvdNDsLFHaYR7yamJ%2BflqfjmuWWSuHbv555nrT7efuSrTpHd6sx3Dfk47Oi1UCyLIa97%2FvztqNxn7XPZ3yzPE%2FIJjvsm6C7fR3oT%2FKH%2FDt8Ez8kt8aHkNzRVE%2F1Xd9r2BdBq1PQKHN1BfV%2FzjtPNJ9bEv3Z3Yyoz4G7Dswndq4UlKwxPINa0h5gFU%2FiPYpxq3GJ4ycpsMsWjyjirUFMxMqVEKI4mCdCUgwwmsw%2FhpChA8aXKmEVhKBh1HMdJdf2QmJXnld%2F7fJm7wENTHNS11lPuoIiVrbulvy2weGS5PeHrPEQM8JUx7BFDbPGWgTUB10Awsgps2wCsbQpG1oZs1oeSrZcR43SOkhJ%2B%2Fr8L2DPTD6TyLsHiTcboTG3EqfydC5VZoNWLVGxMggrWfCnlwIULBeGluA2fPhWygAwXMxKqeglR7Fg9xiqW7VV3UHlcAyAVm3zyq0wjntAJl1xBGijsQa89YPKGsnZeNkN9r2acVTNS8XnOJzGnyDKl7vPMjMcggNuV3h8QCh2BXLxiILHFZeF2kr7bdCjPyvuyIrQHlM5Ltld9t14LDRTlkuF5nl%2FIUkQ35nHC5%2FJJ4fZVRYvLXNtFYZkDqpxGlnyRRLJ%2BzSpJOkVzSEZgcRIUZxsxNq6YrLaz3S5YHIH9EnKx088HqyR2%2BPlN7TdwyuNLtpi7aU3ErcY3jmeHnLV2CPSxhR06s11bmp5i4nyNyVBrdZlAvnY5CcaGJTz5GEdZPmse4J4OsG%2FA168NXn1n0%2B7wugpVry0TfDjdEt6%2BsLHfLbyud2p4TZHq3eB1oA8C3m729sKW3q3gvaUomXzPALftUwNsig%2FvBrCaFzpWN4O3sxFeQ6t6%2BU8U4%2BR7Br9zavD1kKj0n96ZIk3TnGYVuVtgTfm5ey%2Fttt54vGvtMLZrvMt2NjRUc7zL2W0Xx0fDNR%2B9DsVVa6huXHfbjfHhcO0cC9dqQzXjmkXTiucsMErEjsm1Q9q6cGWzQ1pVdaYxTcRdGhvU3LVH2USUBAVqN2sqo1RvfMqg6dfgOdtuz6Bfpy796pGRgVxLWR37emdKdb32qZWqxyPgRItQI1fu%2B1OpyUNsWKV6DOB6KcOkXPpAiDjTJZeLFHPfn5YNrljDWjZtT9kz0lJMmF3xm4eHO55%2Fj1NoWZ6APZPHA2XNbKEP0ncxeoU49%2Fm2fvfbWQ6smUbVjaR2r6PTKPOyG1n2c02eaG00uoqoPLiq%2BHQm1v%2FlAZVndWwlEAdGf3Cnyp2OXznp0HN07lgGE1Qfd0zebm3c%2BXLVH%2BTjxpc7aOGM9wOFcriW%2B0n%2BIeMf1NHNTjZYZNMuA3W63SaZY%2FKna2NONk4p0%2FL%2B6JE1FeJHtMi11LC9yceuImmaNDdt3Vk%2FgDR2njCT5nqJgwXD75AttfOictQh2%2BS3IZheHy%2FW71w6gjGp7luyPbVx6dDVquyY7ohRzBETc6DcHbIuaQD0CdhCePhXEZpQNDtkcettEPQIBHQrk%2BgsqFmMfWbBsAMJ2FK7hgpBx9V%2BIff6fw%3D%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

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
