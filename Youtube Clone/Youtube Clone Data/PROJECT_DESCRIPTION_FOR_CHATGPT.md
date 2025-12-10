# YouTube Clone Project - Comprehensive Description for ChatGPT

## Project Overview
This is a **full-stack YouTube Clone application** built with modern web technologies and AWS cloud services. It's a complete video streaming platform that allows users to upload, store, and watch videos with a YouTube-like interface.

## Technology Stack

### Backend
- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Database**: PostgreSQL (AWS RDS)
- **Storage**: Amazon S3
- **Security**: Helmet.js, CORS, input validation
- **Monitoring**: Morgan logging, health checks
- **Dependencies**: 
  - `@aws-sdk/client-s3` - S3 integration
  - `@aws-sdk/s3-request-presigner` - Presigned URLs
  - `pg` - PostgreSQL client
  - `compression` - Response compression
  - `uuid` - Unique ID generation

### Frontend
- **HTML5**: Semantic markup with video elements
- **CSS3**: Modern styling with Flexbox/Grid, dark theme
- **JavaScript**: Vanilla JS with async/await, ES6+ features
- **UI Components**: YouTube-style interface with responsive design
- **Features**: Video grid, upload modal, search functionality

### AWS Services
- **RDS PostgreSQL**: Database for video metadata
- **S3**: Object storage for videos and thumbnails
- **IAM**: Access control and security
- **VPC**: Network isolation

## Project Structure

```
YT-Clone/
├── backend/
│   ├── index.js              # Main server file with Express routes
│   ├── db.js                 # Database connection and configuration
│   ├── s3.js                 # S3 operations and presigned URLs
│   ├── setup-schema.js       # Database schema creation
│   ├── package.json          # Dependencies and scripts
│   └── aws-setup-instructions.md
├── frontend/
│   ├── index.html            # Main homepage
│   ├── video.html            # Video player page
│   ├── css/
│   │   ├── style.css         # Main stylesheet
│   │   └── video.css         # Video player styles
│   └── js/
│       ├── api.js            # API communication functions
│       ├── script.js         # Homepage functionality
│       ├── upload.js         # Video upload handling
│       └── video.js          # Video player functionality
```

## Core Features

### 1. Video Upload System
- **Direct S3 Upload**: Uses presigned URLs for secure, direct client-to-S3 uploads
- **File Validation**: MP4 video files, JPG/PNG thumbnails
- **Progress Tracking**: Real-time upload status and progress indicators
- **Metadata Storage**: Title, description, S3 keys stored in PostgreSQL

### 2. Video Streaming
- **HTML5 Video Player**: Native browser video playback
- **S3 Integration**: Direct streaming from S3 URLs
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Video Controls**: Play, pause, volume, fullscreen, seek

### 3. User Interface
- **YouTube-Style Layout**: Header, sidebar, main content area
- **Video Grid**: Responsive grid layout for video thumbnails
- **Search Functionality**: Search input with placeholder functionality
- **Category Filters**: Filter buttons for different content types
- **Upload Modal**: Popup form for video uploads

### 4. Database Schema
```sql
CREATE TABLE videos (
  id SERIAL PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  s3_key VARCHAR(255) UNIQUE NOT NULL,
  thumbnail_s3_key VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 5. API Endpoints
- `GET /videos` - Retrieve all videos
- `GET /videos/:key` - Get specific video metadata
- `POST /videos` - Add new video to database
- `GET /generate-upload-url` - Generate S3 presigned URL for video upload
- `GET /generate-thumbnail-upload-url` - Generate S3 presigned URL for thumbnail
- `GET /health` - Health check endpoint
- `GET /ready` - Readiness check
- `GET /live` - Liveness check

## Key Implementation Details

### Security Features
- **CORS Configuration**: Proper cross-origin resource sharing
- **Helmet.js**: Security headers and XSS protection
- **Input Validation**: Server-side validation for all inputs
- **Presigned URLs**: Secure, time-limited S3 access
- **Environment Variables**: Secure credential management

### Performance Optimizations
- **Connection Pooling**: PostgreSQL connection management
- **Compression**: Response compression middleware
- **Indexing**: Database indexes on frequently queried columns
- **Direct S3 Access**: No server bottleneck for file uploads
- **Caching Headers**: Proper cache control for static assets

### Monitoring & Logging
- **Health Checks**: Comprehensive health monitoring endpoints
- **Request Logging**: Morgan.js for HTTP request logging
- **Error Handling**: Centralized error handling middleware
- **Graceful Shutdown**: Proper SIGTERM/SIGINT handling

## AWS Architecture

### Service Integration
```
Frontend (Browser) → Backend (Express) → RDS (PostgreSQL)
                  ↓
                 S3 (Storage)
```

### S3 Bucket Structure
- `videos/` - Video files (.mp4)
- `thumbnails/` - Thumbnail images (.jpg, .png)

### Database Configuration
- **Engine**: PostgreSQL 17
- **Instance**: db.t3.micro (Free Tier)
- **Storage**: 20GB General Purpose SSD
- **Region**: us-east-1

## Frontend Components

### Homepage (index.html)
- **Header**: YouTube-style navigation with search bar
- **Sidebar**: Navigation menu (Home, Trending, History, Liked Videos)
- **Video Grid**: Responsive grid of video cards
- **Category Filters**: Filter buttons for content types
- **Upload Button**: Triggers upload modal

### Video Player (video.html)
- **Video Element**: HTML5 video player
- **Metadata Display**: Title, description, upload date
- **Navigation**: Back to homepage functionality

### Upload Modal
- **File Inputs**: Video file and thumbnail selection
- **Form Fields**: Title and description inputs
- **Preview**: Thumbnail preview functionality
- **Progress**: Upload status and progress tracking

## JavaScript Functions

### API Communication (api.js)
- `getAllVideos()` - Fetch all videos from server
- `getVideoById(key)` - Get specific video metadata
- `getUploadUrl()` - Get S3 presigned URL for video upload
- `getThumbnailUploadUrl(fileType)` - Get S3 presigned URL for thumbnail
- `saveVideoMetadata()` - Save video data to database
- `getVideoDuration(key)` - Calculate video duration

### Homepage Functionality (script.js)
- `fetchAndRenderVideos()` - Load and display video grid
- `createVideoCard(video)` - Create individual video card elements
- Event listeners for video card clicks and navigation

### Upload Handling (upload.js)
- File validation and preview
- S3 upload with progress tracking
- Form submission and error handling
- Modal management and user feedback

## CSS Styling

### Design System
- **Color Scheme**: Dark theme with YouTube-inspired colors
- **Typography**: Roboto font family
- **Layout**: Flexbox and CSS Grid
- **Responsive**: Mobile-first responsive design
- **Animations**: Smooth transitions and hover effects

### Key Styles
- **Header**: Fixed navigation bar with search functionality
- **Sidebar**: Collapsible navigation menu
- **Video Grid**: Responsive grid layout
- **Video Cards**: Hover effects and thumbnail styling
- **Modal**: Centered popup with backdrop
- **Forms**: Styled input fields and buttons

## Deployment & Configuration

### Environment Variables
```env
DB_USER=postgres
DB_PASSWORD=your_rds_password
DB_HOST=your-rds-endpoint.amazonaws.com
DB_PORT=5432
DB_DATABASE=youtube_clone
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
S3_BUCKET_NAME=youtube-clone-uploads-aws
```

### Production Considerations
- **Security**: Environment variable management
- **Monitoring**: Health check endpoints
- **Scaling**: Stateless backend design
- **Cost**: Free tier optimization
- **Backup**: Database backup strategies

## Use Cases for ChatGPT Generation

This project description can be used to generate:

1. **Code Documentation**: API documentation, function descriptions
2. **Tutorial Content**: Step-by-step implementation guides
3. **Architecture Diagrams**: System design and data flow diagrams
4. **Troubleshooting Guides**: Common issues and solutions
5. **Feature Extensions**: New functionality suggestions
6. **Security Analysis**: Vulnerability assessments and recommendations
7. **Performance Optimization**: Code improvements and best practices
8. **Deployment Guides**: AWS setup and configuration instructions
9. **Testing Strategies**: Unit tests, integration tests, end-to-end tests
10. **Monitoring Setup**: Logging, metrics, and alerting configurations

## Project Status
- **Phase**: Complete MVP implementation
- **Features**: Core video upload, storage, and playback
- **Testing**: Manual testing completed
- **Deployment**: AWS cloud deployment ready
- **Documentation**: Comprehensive documentation available

This project demonstrates modern full-stack development practices, cloud-native architecture, and production-ready implementation patterns suitable for learning, portfolio demonstration, or as a foundation for more complex video streaming applications.
