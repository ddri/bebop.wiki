Welcome to the bebop wiki!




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