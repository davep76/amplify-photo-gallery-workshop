# Data Flow Documentation - Amplify Photo Gallery Workshop

This document provides detailed data flow diagrams and explanations for all major operations in the Amplify Photo Gallery application.

## Table of Contents
1. [User Authentication Flow](#user-authentication-flow)
2. [Album Creation Flow](#album-creation-flow)
3. [Photo Upload and Processing Flow](#photo-upload-and-processing-flow)
4. [Photo Search Flow](#photo-search-flow)
5. [Real-time Subscription Flow](#real-time-subscription-flow)
6. [Data Model Relationships](#data-model-relationships)

---

## User Authentication Flow

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Cognito
    participant AppSync
    
    User->>App: Access Application
    App->>Cognito: Check Authentication
    
    alt Not Authenticated
        Cognito->>App: Redirect to Sign In
        App->>User: Display Sign In Form
        User->>App: Enter Credentials
        App->>Cognito: Authenticate User
        Cognito->>App: Return JWT Tokens
        App->>User: Display Application
    else Already Authenticated
        Cognito->>App: Valid Session
        App->>User: Display Application
    end
    
    User->>App: Perform Action
    App->>AppSync: GraphQL Request with JWT
    AppSync->>Cognito: Validate Token
    Cognito->>AppSync: Token Valid
    AppSync->>App: Return Data
    App->>User: Display Result
```

### Flow Description

**Authentication Details**:
- JWT tokens stored in browser local storage
- Automatic token refresh before expiration
- User identity propagated to all AWS services
- Owner-based access control via Cognito username
- Session timeout configurable in Cognito settings

---

## Album Creation Flow

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant NewAlbum
    participant API
    participant AppSync
    participant DynamoDB
    participant Subscription
    participant AlbumsList
    
    User->>NewAlbum: Enter Album Name
    User->>NewAlbum: Click Create
    NewAlbum->>API: createAlbum Mutation
    API->>AppSync: GraphQL Mutation
    AppSync->>DynamoDB: Put Item
    DynamoDB->>AppSync: Success
    AppSync->>API: Return Album Data
    API->>NewAlbum: Album Created
    NewAlbum->>User: Clear Input Field
    
    AppSync->>Subscription: Trigger onCreateAlbum
    Subscription->>AlbumsList: Receive New Album
    AlbumsList->>AlbumsList: Update State
    AlbumsList->>User: Display New Album
```

### Key Implementation

```javascript
const handleSubmit = async(event) => {
  event.preventDefault();
  await API.graphql(graphqlOperation(mutations.createAlbum, {
    input: { name }
  }))
  setName('')
}
```

**Key Points**:
- Real-time updates via GraphQL subscriptions
- Owner field automatically set via Cognito
- Sorted alphabetically in UI
- No page refresh required

---
## Photo Upload and Processing Flow

### Complete Pipeline

```mermaid
graph TB
    A[User Selects Photos] --> B[Generate UUID per File]
    B --> C[Upload to S3 Vault]
    C --> D[private/user-id/upload/uuid]
    
    D --> E[S3 Event Triggered]
    E --> F[Lambda Function Invoked]
    
    F --> G[Fetch Original Image]
    G --> H[Extract Metadata]
    
    H --> I[Resize to 80x80 Thumbnail]
    H --> J[Detect Labels - Rekognition]
    
    J --> K[Get up to 50 Labels]
    K --> L[Filter by 70% Confidence]
    L --> M[Convert to Lowercase]
    
    I --> N[Store Thumbnail to S3]
    N --> O[private/user-id/resized/uuid]
    
    G --> P[Copy to Fullsize Location]
    P --> Q[private/user-id/fullsize/uuid]
    
    O --> R[Delete Original Upload]
    Q --> R
    M --> R
    
    R --> S[Create Photo GraphQL Record]
    S --> T[Store in DynamoDB]
    T --> U[Index in Elasticsearch]
    U --> V[Trigger Subscription]
    V --> W[Update UI in Real-time]
```

### Processing Timeline

For a single photo upload:
1. **0-2s**: File upload to S3 completes
2. **2s**: Lambda function triggered by S3 event
3. **2-4s**: Image processing (resize + Rekognition in parallel)
4. **4-5s**: S3 operations (store thumbnail, move fullsize, cleanup)
5. **5s**: GraphQL mutation stores metadata
6. **5s**: UI updates via subscription

### S3 Bucket Structure

```
s3://bucket-name/
├── private/
│   └── {user-id}/
│       ├── upload/          # Temporary upload location
│       ├── fullsize/        # Full-resolution images  
│       └── resized/         # 80x80 thumbnail images
```

### Lambda Processing Code

```javascript
async function processRecord(record) {
  const bucketName = record.s3.bucket.name;
  const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));
  
  // Validation
  if (record.eventName !== "ObjectCreated:Put") return;
  if (!key.includes('upload/')) return;
  
  // Fetch original with metadata
  const originalPhoto = await S3.getObject({ 
    Bucket: bucketName, 
    Key: key 
  }).promise()
  
  const metadata = originalPhoto.Metadata
  
  // Parallel processing
  const sizes = await resize(originalPhoto.Body, bucketName, key);
  const labelNames = await getLabelNames(bucketName, sizes.fullsize.key);
  
  // Store photo record
  await storePhotoInfo({
    id: uuidv4(),
    owner: metadata.owner,
    albumId: metadata.albumid,
    bucket: bucketName,
    labels: labelNames,
    thumbnail: sizes.thumbnail,
    fullsize: sizes.fullsize
  });
}
```

---

## Photo Search Flow

### Elasticsearch Search

```mermaid
sequenceDiagram
    participant User
    participant Search
    participant API
    participant AppSync
    participant Elasticsearch
    
    User->>Search: Enter Search Term
    User->>Search: Click Search Button
    Search->>API: searchPhotos Query
    API->>AppSync: GraphQL Query
    AppSync->>Elasticsearch: Match Query on Labels
    Elasticsearch->>AppSync: Return Matching Photos
    AppSync->>API: Filter by Owner
    API->>Search: Photos Array
    
    alt Has Results
        Search->>User: Display Photo Grid
    else No Results
        Search->>User: Display "No photos found"
    end
```

### Search Implementation

```javascript
const getPhotosForLabel = async (e) => {
  setPhotos([])
  const result = await API.graphql(
    graphqlOperation(queries.searchPhotos, { 
      filter: { 
        labels: { 
          match: label 
        } 
      } 
    })
  );
  
  if (result.data.searchPhotos.items.length !== 0) {
    setHasResults(true)
    setPhotos(result.data.searchPhotos.items)
  }
  setSearched(true)
}
```

### Search Features
- Case-insensitive label matching
- Results from all user's albums
- Owner isolation (only user's photos)
- Pagination support
- Real-time indexing

---

## Real-time Subscription Flow

### WebSocket Connection

```mermaid
sequenceDiagram
    participant Component
    participant API
    participant AppSync
    participant WebSocket
    participant OtherClient
    
    Component->>API: Setup Subscription
    API->>AppSync: Subscribe to onCreatePhoto
    AppSync->>WebSocket: Establish Connection
    WebSocket->>Component: Connection Ready
    
    Note over Component: Subscription Active
    
    OtherClient->>AppSync: createPhoto Mutation
    AppSync->>AppSync: Process Mutation
    AppSync->>OtherClient: Return Result
    
    AppSync->>WebSocket: Publish Event
    WebSocket->>Component: Receive Event
    Component->>Component: Update State & Re-render
    
    Note over Component: Cleanup on Unmount
    Component->>API: Unsubscribe
    API->>WebSocket: Close Connection
```

### Subscription Implementation

```javascript
useEffect(() => {
  let subscription
  async function setupSubscription() {
    const user = await Auth.currentAuthenticatedUser()
    subscription = API.graphql(
      graphqlOperation(subscriptions.onCreatePhoto, {
        owner: user.username
      })
    ).subscribe({
      next: (data) => {
        const photo = data.value.data.onCreatePhoto
        if (photo.albumId !== props.id) return
        setPhotos(p => p.concat([photo]))
      }
    })
  }
  setupSubscription()
  
  return () => subscription.unsubscribe();
}, [props.id])
```

### Available Subscriptions
- `onCreateAlbum` - New album created
- `onCreatePhoto` - New photo added
- `onUpdateAlbum` - Album updated
- `onUpdatePhoto` - Photo updated
- `onDeleteAlbum` - Album deleted
- `onDeletePhoto` - Photo deleted

---

## Data Model Relationships

### Entity Relationship Diagram

```mermaid
erDiagram
    ALBUM ||--o{ PHOTO : contains
    USER ||--o{ ALBUM : owns
    USER ||--o{ PHOTO : owns
    
    ALBUM {
        ID id PK
        String name
        String owner FK
        DateTime createdAt
        DateTime updatedAt
    }
    
    PHOTO {
        ID id PK
        ID albumId FK
        String bucket
        String owner FK
        PhotoS3Info fullsize
        PhotoS3Info thumbnail
        StringArray labels
        DateTime createdAt
        DateTime updatedAt
    }
    
    USER {
        String username PK
        String email
    }
    
    PhotoS3Info {
        String key
        Int width
        Int height
    }
```

### Access Patterns

**1. List all albums for a user**:
```javascript
API.graphql(graphqlOperation(queries.listAlbums, {limit: 999}))
// Returns only albums where owner = current user
```

**2. List photos for an album (paginated)**:
```javascript
API.graphql(graphqlOperation(queries.listPhotosByAlbum, {
  albumId: albumId,
  limit: 20,
  nextToken: token
}))
// Uses GSI for efficient query by albumId
```

**3. Search photos by label**:
```javascript
API.graphql(graphqlOperation(queries.searchPhotos, {
  filter: { labels: { match: "beach" } }
}))
// Uses Elasticsearch for full-text search
```

### Data Consistency

**Strong Consistency**:
- DynamoDB provides immediate consistency
- Album/photo creation immediately visible
- Owner isolation enforced at API level

**Eventual Consistency**:
- Elasticsearch indexing (< 1 second typically)
- Search may have slight delay after photo creation

---

## Summary

The data flows demonstrate modern serverless architecture:

- **Authentication**: Token-based secure access control
- **Real-time Updates**: GraphQL subscriptions eliminate polling
- **Event-Driven**: S3 triggers Lambda for automatic processing
- **AI Integration**: Rekognition for intelligent labeling
- **Search**: Elasticsearch for powerful querying
- **Scalability**: DynamoDB and S3 for unlimited scale
