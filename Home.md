Welcome to the bebop wiki!

This is a work in progress of mixed documentation as I work through the beta development of the project. This will act as a dumping ground of mixed documentation as I go, and I'll peel off individual pages once the main wiki page becomes too much to handle.

***

# Components

***




## Collections Component

The Collections component serves as the main interface for managing collections of topics with multi-platform publishing capabilities.

### Core Features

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

### Subcomponents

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

### Implementation Notes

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

### HTML Generation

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

### Publishing Integration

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

### Required Configuration
- MongoDB for collection storage
- AWS S3 for media storage
- Dev.to API key (optional)
- Hashnode API key (optional)

***************************************************************************

## MarkdownCMS Component

The MarkdownCMS component provides a complete content management system for creating and managing markdown-based topics.

### Usage
```tsx
import { MarkdownCMS } from '@/components/MarkdownCMS';

<MarkdownCMS pathname="/topics" />
```

### Core Components

1. EditorWithPreview
```tsx
<EditorWithPreview
  content={markdownContent}
  onChange={handleContentChange}
  theme={currentTheme}
/>
```

2. Topic Management
   - Create new topics
   - Edit existing topics
   - Delete topics
   - Sort and filter topics
   - Word count tracking

### Editor Features

1. Toolbar Actions
   - Text Formatting
     - Bold
     - Italic
   - Structure
     - H1, H2, H3 headings
     - Bullet lists
     - Numbered lists
   - Content
     - Links
     - Code blocks
     - Image upload

2. Preview Functionality
   - Live HTML preview
   - Responsive image handling
   - Code block formatting
   - Dark/light theme support

### Implementation Details

1. Editor Integration
```typescript
// CodeMirror setup
<CodeMirror
  value={content}
  extensions={[
    markdown(),
    EditorView.lineWrapping
  ]}
  theme={theme === 'dark' ? oneDark : undefined}
/>
```

2. Markdown Processing
```typescript
// Convert markdown to HTML
const html = previewMarkdownToHtml(markdown);
```

3. Topic Management
```typescript
// Create topic
await createTopic(name, content, description);

// Update topic
await updateTopic(id, name, content, description);

// Delete topic
await deleteTopic(id);
```

### Styling Notes

1. Editor
   - Full-width layout
   - Responsive grid
   - Custom toolbar design
   - Theme-aware styling

2. Topic Cards
   - Hover effects
   - Metadata display
   - Action buttons
   - Description preview

### Required Configuration
- CodeMirror setup
- Theme provider
- Topics API integration
- Media storage for images

### Dependencies
- @uiw/react-codemirror
- @codemirror/lang-markdown
- @codemirror/theme-one-dark
- lucide-react for icons
- shadcn/ui components

*************************************************************

## Navigation Component

The Navigation component provides the main navigation bar for the application.

### Usage
```tsx
import Navigation from '@/components/Navigation';

<Navigation pathname={currentPathname} />
```

### Features

1. Route Management
   - Collections (`/collections`)
   - Topics (`/`)
   - Media (`/media`)
   - Settings (`/settings`)

2. Visual Feedback
   - Active route highlighting (yellow)
   - Hover state effects
   - Consistent spacing
   - Brand display

3. Layout Structure
```html
<nav className="bg-slate-800 text-white p-4">
  <div className="container mx-auto">
    <!-- Brand -->
    <span className="text-xl font-bold">Bebop</span>
    
    <!-- Navigation Links -->
    <div className="flex space-x-6">
      <Link /> // Navigation items
    </div>
  </div>
</nav>
```

### Styling Details

1. Container
   - Max width container
   - Auto margins
   - Flex layout
   - Space between items

2. Navigation Items
   - Consistent spacing (`space-x-6`)
   - Hover effects
   - Active state
   - White text with yellow highlights

3. Brand
   - Larger text size
   - Bold weight
   - Left alignment

### Implementation Notes

- Uses Next.js Link component
- Pathname prop for active state
- Consistent yellow theme
- Mobile-ready spacing
- Dark background for contrast


************************************************************

## Layout Component

The Layout component provides the main application structure and navigation.

### Usage
```tsx
import Layout from '@/components/Layout';

export default function YourPage() {
  return (
    <Layout pathname="/your-route">
      <YourContent />
    </Layout>
  );
}
```

### Features

1. Navigation
   - Consistent top navigation bar
   - Active route highlighting
   - Hover effects
   - Brand link to home
   - Main routes:
     - Collections
     - Topics
     - Media
     - Settings

2. Structure
   - Full-height minimum layout
   - Centered content container
   - Maximum width constraints
   - Responsive padding
   - Dark mode support

3. Special Cases
   - Navigation hidden on landing page
   - Yellow highlighting for active routes
   - Hover effects for interactive elements

### Styling

1. Container
   ```css
   .container {
     max-width: 7xl
     margin: auto
     padding: 2rem
   }
   ```

2. Navigation
   - Dark slate background
   - Yellow highlights for active/hover states
   - Consistent spacing
   - Flexible layout support

3. Themes
   - Light theme: slate-50 background
   - Dark theme: slate-900 background
   - Proper contrast ratios maintained

### Implementation Notes

- Uses Next.js Link component for client-side routing
- Pathname prop determines active route highlighting
- Maintains consistent spacing with container classes
- Implements responsive design patterns
- Supports dark mode via Tailwind classes


************************************************************

## Publishing Components

### DevToPublisher

The DevToPublisher component enables collections to be published directly to Dev.to from within Bebop.

### Usage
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

### Features
- API key management and persistence
- Draft/publish toggle
- Tag management
- Series support ("Bebop CMS")
- Error handling and loading states
- Success feedback
- Modal-based interface

### Implementation Details
- Uses Dev.to REST API
- Stores credentials in localStorage
- Updates collection with Dev.to URL on success
- Maintains consistent styling with shadcn/ui components
- Handles both draft and published states
- Supports comma-separated tag input

### Configuration Required
- Dev.to API key from user settings
- API endpoint configuration in your environment
- Collection model with devToUrl field

### Styling
- Consistent with Bebop's design system
- Uses shadcn/ui Card components
- Maintains dark/light mode support
- Modal overlay with proper z-indexing


***************************************************************

## HashnodePublisher

The HashnodePublisher component enables collections to be published directly to Hashnode from within Bebop.

### Usage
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

### Features
- Personal Access Token management
- Publication ID targeting
- GraphQL mutation handling
- Error handling and loading states
- Success feedback
- Modal-based interface

### Implementation Details
- Uses Hashnode GraphQL API
- Stores credentials in localStorage
- Updates collection with Hashnode URL on success
- Maintains consistent styling with shadcn/ui components
- Supports direct publication targeting
- Automatic tag assignment

### Configuration Required
- Hashnode Personal Access Token
- Valid Publication ID from Hashnode
- Collection model with hashnodeUrl field

### GraphQL Integration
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

### Styling
- Consistent with Bebop's design system
- Uses shadcn/ui Card components
- Maintains dark/light mode support
- Modal overlay with proper z-indexing


************************************************************

## Media Component

The Media component provides a complete media library interface for managing images.

### Usage
```tsx
import Media from '@/components/Media';

export default function MediaPage() {
  return <Media pathname="/media" />;
}
```

### Features

1. Media Management
   - Image upload with validation
   - Grid-based gallery view
   - File information display
   - URL copying
   - Image deletion
   - S3 integration

2. Upload Dialog
   - File selection
   - Size validation (5MB limit)
   - Type validation (images only)
   - Progress indication
   - Error handling

3. Gallery Display
   - Responsive grid layout
   - Image thumbnails
   - File metadata
   - Action menus
   - Empty state handling

### Implementation Details

1. File Handling
```typescript
// Size formatting
const size = formatFileSize(fileInBytes);

// Upload handling
const formData = new FormData();
formData.append('file', selectedFile);
```

2. API Integration
```typescript
// Upload
POST /api/media

// Delete
DELETE /api/media/[id]

// Refresh
await refreshMedia();
```

3. Components Used
- Dialog for upload modal
- Card for media items
- DropdownMenu for actions
- Alert for errors
- Button for actions

### Styling Notes

1. Gallery Grid
```css
.grid {
  grid-cols-1 md:grid-cols-3 lg:grid-cols-4
  gap-6
}
```

2. Media Cards
- Hover shadow effects
- Aspect ratio maintenance
- Thumbnail fitting
- Dark mode support

### Configuration Required
- S3 bucket setup
- API routes for media handling
- MongoDB for media tracking
- Environment variables for S3

************************************************************

## Media Management

### Image Support

Bebop includes comprehensive image support throughout the application:

### Upload and Storage
- Direct image uploads from the markdown editor
- AWS S3 storage backend
- Automatic URL generation
- File type and size validation

### Editor Integration
- Toolbar button for image uploads
- Markdown syntax generation
- Live preview with image rendering
- Support for alt text

### Collection Publishing
Images are fully supported in all publishing formats:
- Web preview
- Published pages
- Platform exports (Hashnode, Dev.to)
- Both light and dark mode support

### Configuration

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