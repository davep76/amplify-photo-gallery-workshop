# Technical Documentation - Amplify Photo Gallery Workshop

## Table of Contents
1. [Application Components](#application-components)
2. [AWS Amplify Configuration](#aws-amplify-configuration)
3. [React Application Structure](#react-application-structure)
4. [Lambda Function Implementation](#lambda-function-implementation)
5. [GraphQL Schema and Operations](#graphql-schema-and-operations)
6. [Dependencies and Integrations](#dependencies-and-integrations)
7. [Workshop Content Organization](#workshop-content-organization)

---

## Application Components

### Component Hierarchy

```
App (withAuthenticator HOC)
├── Router
│   ├── Route "/" (Home)
│   │   ├── NewAlbum
│   │   ├── AlbumsList
│   │   └── Search
│   └── Route "/albums/:albumId"
│       ├── Back Link
│       └── AlbumDetails
│           ├── S3ImageUpload
│           ├── PhotosList
│           └── Load More Button
```

### Component Details

#### 1. App Component
**File**: `photoalbums/src/App.js`

**Purpose**: Main application container with routing and authentication

**Key Features**:
- Wrapped with `withAuthenticator` HOC for authentication
- Configures Amplify with `aws-exports.js`
- Sets up React Router for navigation
- Semantic UI Grid layout

**Configuration**:
```javascript
Amplify.configure(aws_exports);

export default withAuthenticator(App, {
  includeGreetings: true,
  signUpConfig: {
    hiddenDefaults: ['phone_number']
  }
})
```

---

#### 2. NewAlbum Component
**Purpose**: Album creation form

**State Management**:
- `name`: Album name input value

**GraphQL Operations**:
- Mutation: `createAlbum`

**Implementation**:
```javascript
const NewAlbum = () => {
  const [name, setName] = useState('')

  const handleSubmit = async(event) => {
    event.preventDefault();
    await API.graphql(graphqlOperation(mutations.createAlbum, {
      input: { name }
    }))
    setName('')
  }

  return (
    <Segment>
      <Header as='h3'>Add a new album</Header>
      <Input
        type='text'
        placeholder='New Album Name'
        icon='plus'
        iconPosition='left'
        action={{ content: 'Create', onClick: handleSubmit }}
        name='name'
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
    </Segment>
  )
}
```

**Features**:
- Input validation (implicit via required fields)
- Automatic input clearing after submission
- Semantic UI styling

---

#### 3. AlbumsList Component
**Purpose**: Display list of user's albums

**State Management**:
- `albums`: Array of album objects

**GraphQL Operations**:
- Query: `listAlbums` (limit: 999)
- Subscription: `onCreateAlbum`

**Implementation**:
```javascript
const AlbumsList = () => {
  const [albums, setAlbums] = useState([])

  // Initial load
  useEffect(() => {
    async function fetchData() {
      const result = await API.graphql(
        graphqlOperation(queries.listAlbums, {limit: 999})
      )
      setAlbums(result.data.listAlbums.items)
    }
    fetchData()
  }, [])

  // Real-time updates
  useEffect(() => {
    let subscription
    async function setupSubscription() {
      const user = await Auth.currentAuthenticatedUser()
      subscription = API.graphql(
        graphqlOperation(subscriptions.onCreateAlbum, {
          owner: user.username
        })
      ).subscribe({
        next: (data) => {
          const album = data.value.data.onCreateAlbum
          setAlbums(a => a.concat([album].sort(makeComparator('name'))))
        }
      })
    }
    setupSubscription()

    return () => subscription.unsubscribe();
  }, [])

  const albumItems = () => {
    return albums
      .sort(makeComparator('name'))
      .map(album => 
        <List.Item key={album.id}>
          <NavLink to={`/albums/${album.id}`}>{album.name}</NavLink>
        </List.Item>
      );
  }

  return (
    <Segment>
      <Header as='h3'>My Albums</Header>
      <List divided relaxed>
        {albumItems()}
      </List>
    </Segment>
  );
}
```

**Features**:
- Alphabetical sorting using custom comparator
- Real-time updates via GraphQL subscriptions
- React Router navigation links
- Owner filtering on subscriptions

---

#### 4. AlbumDetails Component
**Purpose**: Display album photos with upload and pagination

**State Management**:
- `album`: Album metadata
- `photos`: Array of photo objects
- `hasMorePhotos`: Boolean for pagination
- `fetchingPhotos`: Loading state
- `nextPhotosToken`: Pagination cursor

**GraphQL Operations**:
- Query: `getAlbum`
- Query: `listPhotosByAlbum` (paginated, limit: 20)
- Subscription: `onCreatePhoto`

**Implementation**:
```javascript
const AlbumDetails = (props) => {
  const [album, setAlbum] = useState({name: 'Loading...', photos: []})
  const [photos, setPhotos] = useState([])
  const [hasMorePhotos, setHasMorePhotos] = useState(true)
  const [fetchingPhotos, setFetchingPhotos] = useState(false)
  const [nextPhotosToken, setNextPhotosToken] = useState(null)

  // Load album info
  useEffect(() => {
    const loadAlbumInfo = async() => {
      const results = await API.graphql(
        graphqlOperation(queries.getAlbum, {id: props.id})
      )
      setAlbum(results.data.getAlbum)
    }
    loadAlbumInfo()
  }, [props.id])

  // Load photos with pagination
  const fetchNextPhotos = async () => {
    const FETCH_LIMIT = 20
    setFetchingPhotos(true)
    
    let queryArgs = {
      albumId: props.id,
      limit: FETCH_LIMIT, 
      nextToken: nextPhotosToken
    }
    if (!queryArgs.nextToken) delete queryArgs.nextToken
    
    const results = await API.graphql(
      graphqlOperation(queries.listPhotosByAlbum, queryArgs)
    )
    
    setPhotos(p => p.concat(results.data.listPhotosByAlbum.items))
    setNextPhotosToken(results.data.listPhotosByAlbum.nextToken)
    setHasMorePhotos(
      results.data.listPhotosByAlbum.items.length === FETCH_LIMIT
    )
    setFetchingPhotos(false)
  }

  // Real-time photo updates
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

  return (
    <Segment>
      <Header as='h3'>{album.name}</Header>
      <S3ImageUpload albumId={album.id} />
      <PhotosList photos={photos} />
      {hasMorePhotos && 
        <Form.Button
          onClick={() => fetchNextPhotos()}
          icon='refresh'
          disabled={fetchingPhotos}
          content={fetchingPhotos ? 'Loading...' : 'Load more photos'}
        />
      }
    </Segment>
  )
}
```

**Features**:
- Pagination with cursor-based navigation
- Real-time photo additions
- Album-specific photo filtering
- Loading states for better UX

---

#### 5. S3ImageUpload Component
**Purpose**: Handle photo file uploads to S3

**State Management**:
- `uploading`: Boolean upload state

**AWS Services**:
- Amplify Storage (S3 operations)
- Auth (get current user)

**Implementation**:
```javascript
const S3ImageUpload = (props) => {
  const [uploading, setUploading] = useState(false)
  
  const uploadFile = async (file) => {
    const fileName = 'upload/'+uuid();
    const user = await Auth.currentAuthenticatedUser();

    const result = await Storage.vault.put(
      fileName, 
      file, 
      {
        metadata: { 
          albumid: props.albumId, 
          owner: user.username,
        }
      }
    );

    console.log('Uploaded file: ', result);
  }

  const onChange = async (e) => {
    setUploading(true)
    
    let files = [];
    for (var i=0; i<e.target.files.length; i++) {
      files.push(e.target.files.item(i));
    }
    await Promise.all(files.map(f => uploadFile(f)));

    setUploading(false)
  }

  return (
    <div>
      <Form.Button
        onClick={() => document.getElementById('add-image-file-input').click()}
        disabled={uploading}
        icon='file image outline'
        content={ uploading ? 'Uploading...' : 'Add Images' }
      />
      <input
        id='add-image-file-input'
        type="file"
        accept='image/*'
        multiple
        onChange={onChange}
        style={{ display: 'none' }}
      />
    </div>
  );
}
```

**Features**:
- Multiple file selection
- Parallel upload processing
- UUID-based filenames for uniqueness
- Metadata attachment (albumId, owner)
- Vault-level security (private access)
- Upload state feedback

---

#### 6. PhotosList Component
**Purpose**: Display grid of photo thumbnails

**Optimization**:
- React.memo for performance
- Only re-renders when photos prop changes

**Implementation**:
```javascript
const PhotosList = React.memo((props) => {
  const PhotoItems = (props) => {
    return props.photos.map(photo =>
      <S3Image 
        key={photo.thumbnail.key} 
        imgKey={'resized/' + photo.thumbnail.key.replace(/.+resized\//, '')}
        level="private"
        style={{display: 'inline-block', 'paddingRight': '5px'}}
      />
    );
  }

  return (
    <div>
      <Divider hidden />
      <PhotoItems photos={props.photos} />
    </div>
  );
})
```

**Features**:
- S3Image component for authenticated S3 access
- Automatic image caching
- Private access level
- Grid layout with inline-block styling
- Performance optimization with memo

---

#### 7. Search Component
**Purpose**: Search photos by labels

**State Management**:
- `photos`: Search results array
- `label`: Search query string
- `hasResults`: Boolean for results status
- `searched`: Boolean for search execution status

**GraphQL Operations**:
- Query: `searchPhotos` (Elasticsearch)

**Implementation**:
```javascript
const Search = () => {
  const [photos, setPhotos] = useState([])
  const [label, setLabel] = useState('')
  const [hasResults, setHasResults] = useState(false)
  const [searched, setSearched] = useState(false)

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
      setHasResults(result.data.searchPhotos.items.length > 0)
      setPhotos(p => p.concat(result.data.searchPhotos.items))
    }
    setSearched(true)
  }

  const NoResults = () => {
    return !searched
      ? ''
      : <Header as='h4' color='grey'>
          No photos found matching '{label}'
        </Header>
  }

  return (
    <Segment>
      <Input
        type='text'
        placeholder='Search for photos'
        icon='search'
        iconPosition='left'
        action={{ content: 'Search', onClick: getPhotosForLabel }}
        name='label'
        value={label}
        onChange={(e) => { 
          setLabel(e.target.value); 
          setSearched(false);
        }}
      />
      {hasResults ? <PhotosList photos={photos} /> : <NoResults />}
    </Segment>
  );
}
```

**Features**:
- Elasticsearch-powered search
- Label matching (case-insensitive)
- Clear feedback for no results
- Search across all user's photos
- Owner isolation enforced by AppSync

---

### Utility Functions

#### makeComparator
**Purpose**: Create sorting comparator for arrays

```javascript
function makeComparator(key, order = 'asc') {
  return (a, b) => {
    if (!a.hasOwnProperty(key) || !b.hasOwnProperty(key)) 
      return 0;
    
    const aVal = (typeof a[key] === 'string')
      ? a[key].toUpperCase()
      : a[key];
    const bVal = (typeof b[key] === 'string')
      ? b[key].toUpperCase()
      : b[key];

    let comparison = 0;
    if (aVal > bVal) comparison = 1;
    if (aVal < bVal) comparison = -1;
    
    return order === 'desc' ? (comparison * -1) : comparison
  };
}
```

**Usage**:
```javascript
albums.sort(makeComparator('name'))  // Alphabetical by name
albums.sort(makeComparator('createdAt', 'desc'))  // Newest first
```

---
## AWS Amplify Configuration

### Backend Configuration
**File**: `photoalbums/amplify/backend/backend-config.json`

```json
{
  "auth": {
    "photoalbums82bf3f7d": {
      "service": "Cognito",
      "providerPlugin": "awscloudformation",
      "dependsOn": [],
      "customAuth": false
    }
  },
  "api": {
    "photoalbums": {
      "service": "AppSync",
      "providerPlugin": "awscloudformation",
      "output": {
        "authConfig": {
          "additionalAuthenticationProviders": [{
            "authenticationType": "AWS_IAM"
          }],
          "defaultAuthentication": {
            "authenticationType": "AMAZON_COGNITO_USER_POOLS",
            "userPoolConfig": {
              "userPoolId": "authphotoalbums82bf3f7d"
            }
          }
        }
      }
    }
  },
  "function": {
    "S3Triggerb18990d7": {
      "service": "Lambda",
      "providerPlugin": "awscloudformation",
      "build": true,
      "dependsOn": [{
        "category": "api",
        "resourceName": "photoalbums",
        "attributes": [
          "GraphQLAPIIdOutput",
          "GraphQLAPIEndpointOutput"
        ]
      }]
    }
  },
  "storage": {
    "s374ea815c": {
      "service": "S3",
      "providerPlugin": "awscloudformation",
      "dependsOn": [{
        "category": "function",
        "resourceName": "S3Triggerb18990d7",
        "attributes": ["Name", "Arn", "LambdaExecutionRole"]
      }]
    }
  }
}
```

### Resource Dependencies

```
S3 Storage
    ↓ (depends on)
Lambda Function (S3Triggerb18990d7)
    ↓ (depends on)
AppSync API (photoalbums)
    ↓ (uses)
Cognito User Pool (photoalbums82bf3f7d)
```

### Authentication Configuration

**Primary Authentication**: Cognito User Pools
- Used by React application
- JWT-based authentication
- Owner-based authorization

**Secondary Authentication**: AWS IAM
- Used by Lambda functions
- Service-to-service communication
- Allows backend to create records on behalf of users

---

## React Application Structure

### Directory Layout

```
photoalbums/
├── amplify/                  # Amplify backend configuration
│   └── backend/
│       ├── api/             # AppSync API configuration
│       ├── auth/            # Cognito configuration
│       ├── function/        # Lambda function code
│       └── storage/         # S3 configuration
├── public/                  # Static assets
│   ├── index.html
│   └── favicon.ico
├── src/                     # Application source code
│   ├── graphql/            # GraphQL operations
│   │   ├── mutations.js
│   │   ├── queries.js
│   │   ├── subscriptions.js
│   │   └── schema.json
│   ├── App.js              # Main application component
│   ├── App.css             # Application styles
│   ├── index.js            # React entry point
│   ├── index.css           # Global styles
│   ├── aws-exports.js      # Auto-generated Amplify config
│   └── serviceWorker.js    # PWA service worker
├── package.json            # Dependencies
└── README.md
```

### Dependencies

**File**: `photoalbums/package.json`

```json
{
  "dependencies": {
    "@aws-amplify/api": "^2.1.3",
    "@aws-amplify/storage": "^2.1.3",
    "aws-amplify": "^2.2.2",
    "aws-amplify-react": "^3.1.3",
    "react": "^16.12.0",
    "react-dom": "^16.12.0",
    "react-router-dom": "^5.1.2",
    "react-scripts": "3.3.1",
    "semantic-ui-react": "^0.88.2",
    "uuid": "^3.4.0"
  }
}
```

**Key Dependencies**:
- **@aws-amplify/api**: GraphQL API operations
- **@aws-amplify/storage**: S3 file operations
- **aws-amplify**: Core Amplify library
- **aws-amplify-react**: React UI components (S3Image, withAuthenticator)
- **react-router-dom**: Client-side routing
- **semantic-ui-react**: UI component library
- **uuid**: Unique identifier generation

---

## Lambda Function Implementation

### Function Overview
**Name**: S3Triggerb18990d7  
**Runtime**: Node.js  
**Trigger**: S3 ObjectCreated:Put events  
**Memory**: 512-1024 MB (configurable)  
**Timeout**: 30 seconds (default)

### Code Structure

**File**: `photoalbums/amplify/backend/function/S3Triggerb18990d7/src/index.js`

### Key Functions

#### 1. Main Handler

```javascript
exports.handler = async (event, context, callback) => {
  console.log('Received S3 event:', JSON.stringify(event, null, 2));

  // Initialize AppSync client
  client = new AWSAppSyncClient({
    url: process.env.API_PHOTOALBUMS_GRAPHQLAPIENDPOINTOUTPUT,
    region: process.env.REGION,
    auth: {
      type: AUTH_TYPE.AWS_IAM,
      credentials: AWS.config.credentials
    },
    disableOffline: true
  });
 
  try {
    event.Records.forEach(processRecord);
    callback(null, { status: 'Photo Processed' });
  }
  catch (err) {
    console.error(err);
    callback(err);
  }
};
```

#### 2. Process Record

```javascript
async function processRecord(record) {
  const bucketName = record.s3.bucket.name;
  const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));

  // Validation
  if (record.eventName !== "ObjectCreated:Put") { 
    console.log('Is not a new file'); 
    return; 
  }
  if (!key.includes('upload/')) { 
    console.log('Does not look like an upload from user'); 
    return; 
  }

  // Fetch original photo
  const originalPhoto = await S3.getObject({ 
    Bucket: bucketName, 
    Key: key 
  }).promise()
  
  const metadata = originalPhoto.Metadata
  
  // Process image
  const sizes = await resize(originalPhoto.Body, bucketName, key);    
  const labelNames = await getLabelNames(bucketName, sizes.fullsize.key);
  
  // Store photo info
  const id = uuidv4();
  const item = {
    id: id,
    owner: metadata.owner,
    albumId: metadata.albumid,
    bucket: bucketName,
    labels: labelNames,
    thumbnail: {
      width: sizes.thumbnail.width,
      height: sizes.thumbnail.height, 
      key: sizes.thumbnail.key,
    },
    fullsize: {
      width: sizes.fullsize.width,
      height: sizes.fullsize.height,
      key: sizes.fullsize.key,
    }
  }

  await storePhotoInfo(item);
}
```

#### 3. Image Resize

```javascript
async function resize(photoBody, bucketName, key) {
  const keyPrefix = key.substr(0, key.indexOf('/upload/'))
  const originalPhotoName = key.substr(key.lastIndexOf('/') + 1)
  const originalPhotoDimensions = await Sharp(photoBody).metadata();
  
  // Create thumbnail
  const thumbnail = await makeThumbnail(photoBody);

  // Save thumbnail and fullsize in parallel
  await Promise.all([
    S3.putObject({
      Body: thumbnail,
      Bucket: bucketName,
      Key: thumbnailKey(keyPrefix, originalPhotoName),
    }).promise(),

    S3.copyObject({
      Bucket: bucketName,
      CopySource: bucketName + '/' + key,
      Key: fullsizeKey(keyPrefix, originalPhotoName),
    }).promise(),
  ]);

  // Clean up upload
  await S3.deleteObject({
    Bucket: bucketName,
    Key: key
  }).promise();

  return {
    photoId: originalPhotoName,
    thumbnail: {
      key: thumbnailKey(keyPrefix, originalPhotoName),
      width: THUMBNAIL_WIDTH,
      height: THUMBNAIL_HEIGHT
    },
    fullsize: {
      key: fullsizeKey(keyPrefix, originalPhotoName),
      width: originalPhotoDimensions.width,
      height: originalPhotoDimensions.height
    }
  };
}

function makeThumbnail(photo) {
  return Sharp(photo).resize(THUMBNAIL_WIDTH, THUMBNAIL_HEIGHT).toBuffer();
}
```

#### 4. Label Detection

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

#### 5. Store Photo Info

```javascript
async function storePhotoInfo(item) {
  const createPhoto = gql`
    mutation CreatePhoto(
      $input: CreatePhotoInput!
      $condition: ModelPhotoConditionInput
    ) {
      createPhoto(input: $input, condition: $condition) {
        id
        albumId
        owner
        bucket
        fullsize { key width height }
        thumbnail { key width height }
        album { id name owner }
      }
    }
  `;

  const result = await client.mutate({ 
    mutation: createPhoto,
    variables: { input: item },
    fetchPolicy: 'no-cache'
  })

  return result
}
```

### Lambda Dependencies

**File**: `photoalbums/amplify/backend/function/S3Triggerb18990d7/src/package.json`

```json
{
  "dependencies": {
    "aws-sdk": "^2.x",
    "aws-appsync": "^3.x",
    "sharp": "^0.25.x",
    "uuid": "^3.x",
    "graphql-tag": "^2.x",
    "isomorphic-fetch": "^2.x",
    "es6-promise": "^4.x"
  }
}
```

**Key Dependencies**:
- **aws-sdk**: AWS service clients (S3, Rekognition)
- **aws-appsync**: GraphQL client for AppSync
- **sharp**: High-performance image processing
- **uuid**: Generate unique identifiers
- **graphql-tag**: Parse GraphQL queries

### Environment Variables

```javascript
process.env.ENV                                    // Environment name
process.env.REGION                                 // AWS region
process.env.API_PHOTOALBUMS_GRAPHQLAPIIDOUTPUT     // AppSync API ID
process.env.API_PHOTOALBUMS_GRAPHQLAPIENDPOINTOUTPUT  // AppSync endpoint
process.env.THUMBNAIL_WIDTH                        // Thumbnail width (default: 80)
process.env.THUMBNAIL_HEIGHT                       // Thumbnail height (default: 80)
```

---

## GraphQL Schema and Operations

### Schema Definition

**File**: `photoalbums/amplify/backend/api/photoalbums/schema.graphql`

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

type PhotoS3Info {
    key: String!
    width: Int!
    height: Int!
}

input CreatePhotoInput {
  id: ID
  owner: String
  albumId: ID!
  bucket: String!
  fullsize: PhotoS3InfoInput!
  thumbnail: PhotoS3InfoInput!
  labels: [String]
}

input PhotoS3InfoInput {
  key: String!
  width: Int!
  height: Int!
}
```

### Amplify Directives

**@model**: Creates DynamoDB table with CRUD operations and subscriptions

**@auth**: Authorization rules
- `allow: owner` - Only owner can access
- `allow: private, provider: iam` - IAM credentials can access

**@connection**: Relationships between types
- `keyName`: GSI name
- `fields`: Fields to use for relationship

**@key**: Secondary indexes
- `name`: Index name
- `fields`: Fields to index
- `queryField`: Custom query name

**@searchable**: Elasticsearch integration
- Automatically creates search domain
- Indexes specified fields
- Generates search queries

### Generated Operations

#### Queries
**File**: `photoalbums/src/graphql/queries.js`

- `listAlbums($filter, $limit, $nextToken)`
- `getAlbum($id)`
- `getPhoto($id)`
- `listPhotos($filter, $limit, $nextToken)`
- `listPhotosByAlbum($albumId, $sortDirection, $filter, $limit, $nextToken)`
- `searchPhotos($filter, $sort, $limit, $nextToken)`

#### Mutations
**File**: `photoalbums/src/graphql/mutations.js`

- `createAlbum($input, $condition)`
- `updateAlbum($input, $condition)`
- `deleteAlbum($input, $condition)`
- `createPhoto($input, $condition)`
- `updatePhoto($input, $condition)`
- `deletePhoto($input, $condition)`

#### Subscriptions
**File**: `photoalbums/src/graphql/subscriptions.js`

- `onCreateAlbum($owner)`
- `onUpdateAlbum($owner)`
- `onDeleteAlbum($owner)`
- `onCreatePhoto($owner)`
- `onUpdatePhoto($owner)`
- `onDeletePhoto($owner)`

---

## Dependencies and Integrations

### Frontend Dependencies

**React Ecosystem**:
- React 16.12 - Core library
- React DOM - DOM rendering
- React Router DOM 5.1 - Client-side routing
- React Scripts 3.3 - Build tooling (CRA)

**AWS Amplify**:
- aws-amplify 2.2 - Core SDK
- aws-amplify-react 3.1 - React components
- @aws-amplify/api 2.1 - API operations
- @aws-amplify/storage 2.1 - Storage operations

**UI Library**:
- semantic-ui-react 0.88 - UI components
- Semantic UI CSS - Styling

**Utilities**:
- uuid 3.4 - Unique ID generation

### Backend Dependencies

**Lambda Function**:
- aws-sdk - AWS service clients
- aws-appsync - GraphQL client
- sharp 0.25 - Image processing
- uuid - ID generation
- graphql-tag - GraphQL parsing
- isomorphic-fetch - HTTP client
- es6-promise - Promise polyfill

### AWS Services Integration

**Direct Integrations**:
- Amazon Cognito - Authentication
- AWS AppSync - GraphQL API
- Amazon S3 - Object storage
- AWS Lambda - Compute
- Amazon DynamoDB - Database
- Amazon Rekognition - AI/ML
- Elasticsearch - Search

**Indirect Services**:
- AWS IAM - Access control
- Amazon CloudWatch - Logging/monitoring
- AWS CloudFormation - Infrastructure
- Amazon CloudFront - (optional) CDN

---

## Workshop Content Organization

### Hugo Site Structure

```
workshop-content/
├── archetypes/              # Content templates
├── content/                 # Workshop modules
│   ├── 10_prerequisites/
│   ├── 20_getting_started/
│   ├── 30_adding_auth/
│   ├── 40_graphql/
│   ├── 50_working_with_albums/
│   ├── 60_managing_photos/
│   ├── 70_generating_thumbnails/
│   ├── 110_ai/
│   ├── 111_analytics/
│   ├── 120_deploying/
│   ├── 130_wrapping_up/
│   └── _index.md
├── layouts/                 # Hugo layouts
├── scripts/                 # Build scripts
├── source_content/          # Markdown source files
├── static/                  # Static assets
├── themes/                  # Hugo theme (learn)
├── config.toml             # Hugo configuration
└── package.json            # Build dependencies
```

### Workshop Modules

1. **Prerequisites** (10_): Environment setup, tools installation
2. **Getting Started** (20_): Create React app, initialize Amplify
3. **Adding Auth** (30_): Configure Cognito authentication
4. **GraphQL** (40_): Define schema, generate API
5. **Working with Albums** (50_): CRUD operations for albums
6. **Managing Photos** (60_): Upload photos to S3
7. **Generating Thumbnails** (70_): Lambda processing pipeline
8. **AI** (110_): Rekognition integration, search functionality
9. **Analytics** (111_): Amazon Pinpoint integration
10. **Deploying** (120_): Production deployment
11. **Wrapping Up** (130_): Cleanup and next steps

### Build Process

**Development**:
```bash
hugo server --disableFastRender
```

**Production**:
```bash
hugo
```

**Content Processing**:
- Source markdown in `source_content/`
- Scripts process for copy-to-clipboard features
- Output to `content/` directory
- Hugo builds static site

### Configuration

**File**: `workshop-content/config.toml`

```toml
baseURL = "https://amplify-workshop.go-aws.com"
languageCode = "en-us"
title = "Amplify / AppSync / React Workshop"
theme = "learn"
```

---

## Deployment

### Backend Deployment

```bash
cd photoalbums
amplify push
```

This deploys:
- Cognito User Pool
- AppSync API
- DynamoDB tables
- S3 bucket
- Lambda function
- Elasticsearch domain

### Frontend Deployment

**Local Development**:
```bash
npm start
```

**Production Build**:
```bash
npm run build
```

**Amplify Hosting**:
```bash
amplify add hosting
amplify publish
```

### Environment Management

**Multiple Environments**:
```bash
amplify env add prod
amplify env checkout prod
amplify push
```

---

## Summary

The Amplify Photo Gallery Workshop demonstrates:

- Modern React development with hooks
- AWS Amplify for backend services
- GraphQL API with AppSync
- Serverless image processing with Lambda
- AI integration with Rekognition
- Real-time updates with subscriptions
- Secure authentication with Cognito
- Full-text search with Elasticsearch

The application is production-ready and showcases best practices for building scalable, serverless web applications on AWS.
