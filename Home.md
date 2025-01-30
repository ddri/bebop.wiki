Welcome to the bebop wiki!

This is a work in progress of mixed documentation as I work through the beta development of the project. This will act as a dumping ground of mixed documentation as I go, and I'll peel off individual pages once the main wiki page becomes too much to handle.

***

# Components

***




### Collections Component

The Collections component serves as the main interface for managing collections of topics with multi-platform publishing capabilities.

#### Core Features

1. Collection Management
   - Create new collections
   - Edit existing collections
   - Add/remove topics
   - Reorder topics via drag-and-drop
   - Preview collections

2. Publishing Options
   - Web publishing with responsive HTML
   - Dev.to integration
   - Hashnode integration
   - URL tracking for all platforms

3. Content Generation
   - Markdown to HTML conversion
   - Responsive image handling
   - Dark/light theme support
   - Code block formatting

#### Subcomponents

1. SortableTopicItem
   ```tsx
   <SortableTopicItem
     id="topic-id"
     topic={topicData}
     isSelected={true}
     onToggle={(id) => handleToggle(id)}
     onRemove={(id) => handleRemove(id)}
   />
   ```

2. TopicSelector
   ```tsx
   <TopicSelector
     topic={topicData}
     isSelected={false}
     onToggle={(id) => handleToggle(id)}
   />
   ```

#### Implementation Notes

1. State Management
   - Uses local state for form handling
   - Uses SWR for collection data
   - Maintains separate states for different publishing modals

2. DnD Implementation
   - Uses dnd-kit for drag-and-drop
   - Maintains order in topicIds array
   - Provides smooth animations

3. Styling
   - Uses shadcn/ui components
   - Responsive grid layout
   - Consistent dark/light theme support

#### HTML Generation

The component includes utilities for generating HTML content:

```typescript
const htmlContent = generateCollectionHTML(collection);
const markdown = markdownToHtml(content);
```

Features:
- Full HTML document generation
- Responsive styling
- Image and link handling
- Code block formatting
- Theme-aware styling

#### Publishing Integration

1. Web Publishing
   ```typescript
   await publishCollection(collection.id, htmlContent);
   ```

2. Platform Integration
   ```typescript
   // Dev.to
   handleDevToPublish(collection);
   
   // Hashnode
   handleHashnodePublish(collection);
   ```

#### Required Configuration
- MongoDB for collection storage
- AWS S3 for media storage
- Dev.to API key (optional)
- Hashnode API key (optional)




## Publishing Components

### DevToPublisher

The DevToPublisher component enables collections to be published directly to Dev.to from within Bebop.

#### Usage
```tsx
import { DevToPublisher } from '@/components/DevToPublisher';

<DevToPublisher
  collection={collectionData}
  content={htmlContent}
  onSuccess={(url) => {
    // Handle successful publish
  }}
  onClose={() => {
    // Handle modal close
  }}
/>
```

#### Features
- API key management and persistence
- Draft/publish toggle
- Tag management
- Series support ("Bebop CMS")
- Error handling and loading states
- Success feedback
- Modal-based interface

#### Implementation Details
- Uses Dev.to REST API
- Stores credentials in localStorage
- Updates collection with Dev.to URL on success
- Maintains consistent styling with shadcn/ui components
- Handles both draft and published states
- Supports comma-separated tag input

#### Configuration Required
- Dev.to API key from user settings
- API endpoint configuration in your environment
- Collection model with devToUrl field

#### Styling
- Consistent with Bebop's design system
- Uses shadcn/ui Card components
- Maintains dark/light mode support
- Modal overlay with proper z-indexing


***

### HashnodePublisher

The HashnodePublisher component enables collections to be published directly to Hashnode from within Bebop.

#### Usage
```tsx
import { HashnodePublisher } from '@/components/HashnodePublisher';

<HashnodePublisher
  collection={collectionData}
  content={markdownContent}
  onSuccess={(url) => {
    // Handle successful publish
  }}
  onClose={() => {
    // Handle modal close
  }}
/>
```

#### Features
- Personal Access Token management
- Publication ID targeting
- GraphQL mutation handling
- Error handling and loading states
- Success feedback
- Modal-based interface

#### Implementation Details
- Uses Hashnode GraphQL API
- Stores credentials in localStorage
- Updates collection with Hashnode URL on success
- Maintains consistent styling with shadcn/ui components
- Supports direct publication targeting
- Automatic tag assignment

#### Configuration Required
- Hashnode Personal Access Token
- Valid Publication ID from Hashnode
- Collection model with hashnodeUrl field

#### GraphQL Integration
```graphql
mutation PublishPost(
  $title: String!
  $contentMarkdown: String!
  $publicationId: ObjectId!
  $tags: [PublishPostTagInput!]!
) {
  publishPost(
    input: {
      title: $title
      contentMarkdown: $contentMarkdown
      publicationId: $publicationId
      tags: $tags
    }
  ) {
    post {
      id
      url
    }
  }
}
```

#### Styling
- Consistent with Bebop's design system
- Uses shadcn/ui Card components
- Maintains dark/light mode support
- Modal overlay with proper z-indexing


***


## Media Management

### Image Support

Bebop includes comprehensive image support throughout the application:

#### Upload and Storage
- Direct image uploads from the markdown editor
- AWS S3 storage backend
- Automatic URL generation
- File type and size validation

#### Editor Integration
- Toolbar button for image uploads
- Markdown syntax generation
- Live preview with image rendering
- Support for alt text

#### Collection Publishing
Images are fully supported in all publishing formats:
- Web preview
- Published pages
- Platform exports (Hashnode, Dev.to)
- Both light and dark mode support

#### Configuration

1. Set up AWS S3:
```env
AWS_REGION=your-region
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_BUCKET_NAME=your-bucket
```

2. Configure S3 CORS:
```json
{
    "CORSRules": [
        {
            "AllowedHeaders": ["*"],
            "AllowedMethods": ["GET", "PUT", "POST"],
            "AllowedOrigins": ["http://localhost:3000", "your-domain.com"],
            "ExposeHeaders": []
        }
    ]
}
```

3. Ensure your bucket has proper public read access for uploaded files.

See the components documentation for more implementation details.