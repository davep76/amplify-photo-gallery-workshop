# Amplify Photo Gallery Workshop - Architecture Documentation

## Table of Contents
1. [Overview](#overview)
2. [Architecture Components](#architecture-components)
3. [System Architecture](#system-architecture)
4. [AWS Services Integration](#aws-services-integration)

---

## Overview

The Amplify Photo Gallery Workshop is a comprehensive educational project that demonstrates building a modern, serverless photo-sharing application using AWS Amplify, React, and various AWS services. The project consists of two main parts:

1. **Workshop Content**: A Hugo-based static website that provides step-by-step instructions
2. **Photo Albums Application**: A React-based web application for managing photo galleries

### Key Technologies

- **Frontend**: React 16.12+ with React Router, Semantic UI React
- **Backend**: AWS Amplify Framework
- **API**: AWS AppSync (GraphQL)
- **Authentication**: Amazon Cognito
- **Storage**: Amazon S3
- **Image Processing**: AWS Lambda with Sharp library
- **AI/ML**: Amazon Rekognition for image labeling
- **Search**: AWS AppSync with Elasticsearch
- **Hosting**: AWS Amplify Hosting

---

## Architecture Components

### 1. Workshop Content Structure

The workshop is built using Hugo static site generator with a custom theme:

```mermaid
graph TB
    A[Hugo Static Site] --> B[Source Content]
    A --> C[Build Scripts]
    A --> D[Themes]
    B --> E[Markdown Files]
    B --> F[Workshop Modules]
    C --> G[Content Processing]
    C --> H[Copy-to-Clipboard Features]
    D --> I[Learn Theme]
    F --> J[10_prerequisites]
    F --> K[20_getting_started]
    F --> L[30_adding_auth]
    F --> M[40_graphql]
    F --> N[50_working_with_albums]
    F --> O[60_managing_photos]
    F --> P[70_generating_thumbnails]
    F --> Q[110_ai]
    F --> R[111_analytics]
    F --> S[120_deploying]
```

**Workshop Modules:**
- Prerequisites and setup
- Getting started with React and Amplify
- Adding authentication with Cognito
- Building GraphQL APIs with AppSync
- Managing albums and photos
- Generating thumbnails with Lambda
- AI-powered image labeling and search
- Analytics integration with Pinpoint
- Deployment strategies

---

### 2. Photo Albums Application Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[React Application]
        B[AWS Amplify SDK]
        C[React Router]
        D[Semantic UI]
    end
    
    subgraph "Authentication Layer"
        E[Amazon Cognito]
        F[User Pools]
        G[Identity Pools]
    end
    
    subgraph "API Layer"
        H[AWS AppSync]
        I[GraphQL API]
        J[Resolvers]
    end
    
    subgraph "Data Layer"
        K[Amazon DynamoDB]
        L[Album Table]
        M[Photo Table]
    end
    
    subgraph "Storage Layer"
        N[Amazon S3]
        O[Upload Bucket]
        P[Fullsize Images]
        Q[Thumbnails]
    end
    
    subgraph "Processing Layer"
        R[AWS Lambda]
        S[S3 Trigger Function]
        T[Image Resizing - Sharp]
        U[Amazon Rekognition]
    end
    
    subgraph "Search Layer"
        V[Elasticsearch]
        W[Photo Search Index]
    end
    
    A --> B
    A --> C
    A --> D
    B --> E
    B --> H
    B --> N
    E --> F
    E --> G
    H --> I
    I --> J
    J --> K
    J --> V
    K --> L
    K --> M
    N --> O
    N --> P
    N --> Q
    O --> R
    R --> S
    S --> T
    S --> U
    S --> H
    V --> W
```

---

## System Architecture

### High-Level System Design

```mermaid
graph TB
    User[User] --> WebApp[Photo Gallery Web App]
    
    WebApp --> Cognito[Amazon Cognito]
    WebApp --> AppSync[AWS AppSync]
    WebApp --> S3[Amazon S3]
    
    AppSync --> DynamoDB[Amazon DynamoDB]
    AppSync --> ES[Elasticsearch]
    
    S3 --> Lambda[AWS Lambda]
    Lambda --> Rekognition[Amazon Rekognition]
    Lambda --> AppSync
    Lambda --> S3
    
    style User fill:#e1f5ff
    style WebApp fill:#fff4e6
    style Cognito fill:#ffe6e6
    style AppSync fill:#e6ffe6
    style S3 fill:#ffe6f5
    style Lambda fill:#f5e6ff
    style Rekognition fill:#e6f5ff
    style DynamoDB fill:#ffffe6
    style ES fill:#f0f0f0
```

### Component-Level Architecture

```mermaid
graph LR
    subgraph "React Application Components"
        A[App.js - Main Container]
        B[NewAlbum - Album Creation]
        C[AlbumsList - Album Listing]
        D[AlbumDetails - Photo Management]
        E[S3ImageUpload - File Upload]
        F[PhotosList - Photo Display]
        G[Search - Photo Search]
    end
    
    subgraph "GraphQL Operations"
        H[Queries]
        I[Mutations]
        J[Subscriptions]
    end
    
    subgraph "AWS Amplify Modules"
        K[Auth Module]
        L[API Module]
        M[Storage Module]
    end
    
    A --> B
    A --> C
    A --> D
    A --> G
    D --> E
    D --> F
    
    B --> I
    C --> H
    C --> J
    D --> H
    D --> J
    E --> M
    F --> M
    G --> H
    
    H --> L
    I --> L
    J --> L
    
    B --> K
    C --> K
    D --> K
```

---

## AWS Services Integration

### 1. Amazon Cognito Integration

**Purpose**: User authentication and authorization

**Configuration**:
- User Pool for user management
- Identity Pool for AWS credentials
- Custom sign-up configuration (email-based, no phone number required)

**Implementation**:
```javascript
// Wrapped with Amplify's withAuthenticator HOC
export default withAuthenticator(App, {
  includeGreetings: true,
  signUpConfig: {
    hiddenDefaults: ['phone_number']
  }
})
```

**Features**:
- Sign-up and sign-in flows
- Password management
- User session management
- Greeting component with user info

---

### 2. AWS AppSync (GraphQL API)

**Purpose**: Managed GraphQL API for data operations

**Schema Design**:

```graphql
type Album 
@model 
@auth(rules: [
  {allow: owner},
  {allow: private, provider: iam}
]) {
    id: ID!
    name: String!
    photos: [Photo] @connection(keyName: "byAlbum", fields: ["id"])
}

type Photo 
@model 
@key(name: "byAlbum", fields: ["albumId"], queryField: "listPhotosByAlbum")
@auth(rules: [
  {allow: owner},
  {allow: private, provider: iam}
])
@searchable {
    id: ID!
    albumId: ID!
    album: Album @connection(fields: ["albumId"])
    bucket: String!
    fullsize: PhotoS3Info!
    thumbnail: PhotoS3Info!
    labels: [String]
}
```

**Key Features**:
- Owner-based authorization
- IAM-based access for Lambda functions
- Relationships via @connection directive
- Global secondary indexes via @key directive
- Elasticsearch integration via @searchable directive

**Operations**:
- **Queries**: listAlbums, getAlbum, listPhotos, getPhoto, listPhotosByAlbum, searchPhotos
- **Mutations**: createAlbum, updateAlbum, deleteAlbum, createPhoto, updatePhoto, deletePhoto
- **Subscriptions**: onCreateAlbum, onUpdateAlbum, onDeleteAlbum, onCreatePhoto, onUpdatePhoto, onDeletePhoto

---

### 3. Amazon S3 Integration

**Purpose**: Secure storage for photo uploads

**Bucket Structure**:
```
s3://bucket-name/
├── private/
│   └── {user-id}/
│       ├── upload/          # Temporary upload location
│       ├── fullsize/        # Full-resolution images
│       └── resized/         # Thumbnail images
```

**Access Patterns**:
- **Upload**: Users upload to `private/{userId}/upload/` via Amplify Storage
- **Processing**: Lambda moves files to `fullsize/` and creates thumbnails in `resized/`
- **Retrieval**: S3Image component fetches from `resized/` for display

**Security**:
- Private access level (user can only access their own photos)
- Vault mode for enhanced security
- Metadata attached to uploads (albumId, owner)

---

### 4. AWS Lambda Integration

**Purpose**: Automatic image processing and metadata extraction

**Function**: S3Triggerb18990d7

**Trigger**: S3 ObjectCreated:Put events on upload/ prefix

**Key Operations**:
1. **Image Resizing**: Creates 80x80 thumbnails using Sharp library
2. **Label Detection**: Uses Rekognition to detect up to 50 labels with 70% confidence
3. **Storage Management**: Moves files from upload/ to organized structure
4. **GraphQL Mutation**: Creates Photo record with metadata via AppSync
5. **Real-time Updates**: Triggers subscriptions to update UI

**Dependencies**:
- Sharp (native image processing)
- AWS SDK (S3, Rekognition operations)
- AWS AppSync Client (GraphQL mutations)
- UUID (generating unique IDs)

**Environment Variables**:
- `API_PHOTOALBUMS_GRAPHQLAPIIDOUTPUT`
- `API_PHOTOALBUMS_GRAPHQLAPIENDPOINTOUTPUT`
- `REGION`
- `ENV`
- `THUMBNAIL_WIDTH` (default: 80)
- `THUMBNAIL_HEIGHT` (default: 80)

---

### 5. Amazon Rekognition Integration

**Purpose**: AI-powered image labeling for search functionality

**Configuration**:
- Max Labels: 50
- Min Confidence: 70%

**Process**:
```javascript
async function getLabelNames(bucketName, key) {
  let params = {
    Image: {
      S3Object: {
        Bucket: bucketName, 
        Name: key
      }
    }, 
    MaxLabels: 50, 
    MinConfidence: 70
  };
  const detectionResult = await Rekognition.detectLabels(params).promise();
  const labelNames = detectionResult.Labels.map((l) => l.Name.toLowerCase()); 
  return labelNames;
}
```

**Label Processing**:
- Labels converted to lowercase for consistent searching
- Stored in Photo records as string array
- Indexed in Elasticsearch for full-text search

---

### 6. Elasticsearch Integration

**Purpose**: Full-text search across photo labels

**Configuration**:
- Automatically provisioned via @searchable directive
- Indexes Photo type with labels field

**Search Implementation**:
```javascript
const result = await API.graphql(
  graphqlOperation(queries.searchPhotos, { 
    filter: { 
      labels: { 
        match: label 
      } 
    } 
  })
);
```

**Features**:
- Match queries on labels
- Real-time indexing of new photos
- Pagination support

---

## Security Architecture

### Authorization Model

**Security Principles**:
1. **Owner Authorization**: Users can only access their own albums and photos
2. **IAM Authorization**: Lambda functions use IAM roles for backend operations
3. **Private S3 Access**: Photos stored in user-specific prefixes
4. **Cognito Integration**: User identity verified for all operations
5. **No Cross-User Access**: Schema enforces data isolation

---

## Performance Considerations

### 1. Image Loading Optimization
- Thumbnails loaded instead of full-size images
- Lazy loading via pagination (20 photos at a time)
- S3Image component handles caching

### 2. Query Optimization
- Global secondary index on albumId for fast photo lookups
- Pagination with nextToken for large datasets
- Limit queries to 999 albums (configurable)

### 3. Real-time Updates
- Subscriptions for immediate UI updates
- No polling required
- Efficient WebSocket connections

### 4. Lambda Performance
- Sharp library for fast image processing
- Native extensions compiled for Lambda environment
- Parallel processing (resize + Rekognition)
- Automatic cleanup of temporary files
