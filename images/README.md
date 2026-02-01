# Images Folder

This folder is for storing website images including:

- Company logo
- Product images
- Team photos
- Partner logos
- Background images
- Icons

## Recommended Image Sizes

- **Logo**: 200x80px (PNG with transparent background)
- **Hero Background**: 1920x1080px
- **Product Images**: 800x600px
- **Team Photos**: 400x400px
- **Icons**: 64x64px or SVG

## Image Optimization Tips

1. Use WebP format for better compression
2. Optimize images before upload (use tools like TinyPNG)
3. Use appropriate image sizes (don't upload oversized images)
4. Consider lazy loading for better performance

## Adding Your Logo

Replace the text-based logo in the HTML files by:
1. Upload your logo to this folder (e.g., `logo.png`)
2. Update the logo section in all HTML files:

```html
<div class="logo">
    <img src="images/logo.png" alt="Reach Impex Logo">
</div>
```

3. Adjust CSS as needed in `css/styles.css`
