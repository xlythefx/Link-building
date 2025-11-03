# Hostinger Deployment Guide

## Files to Upload

1. **Upload the entire `dist` folder contents** to your Hostinger public_html directory
2. **Ensure these files are in the root of public_html:**
   - `index.html`
   - `.htaccess` (for Apache servers)
   - `web.config` (for IIS servers)
   - All assets from the `dist` folder

## Server Configuration

### For Apache Servers (Most Hostinger accounts):
- The `.htaccess` file will handle URL rewriting
- Make sure mod_rewrite is enabled on your Hostinger account

### For IIS Servers:
- The `web.config` file will handle URL rewriting
- Ensure URL Rewrite module is installed

## Testing

1. **Build the project:** `npm run build`
2. **Upload the `dist` folder contents** to your Hostinger public_html
3. **Test these URLs:**
   - `https://yourdomain.com/` (should work)
   - `https://yourdomain.com/sheets` (should work)
   - `https://yourdomain.com/content-writing` (should work)
   - `https://yourdomain.com/sheets` (reload should work)

## Troubleshooting

If pages still break on reload:

1. **Check if .htaccess is working:**
   - Try accessing a non-existent page - it should redirect to index.html
   
2. **Check Hostinger settings:**
   - Ensure mod_rewrite is enabled
   - Check if there are any server-level redirects interfering
   
3. **Alternative solution:**
   - Contact Hostinger support to enable SPA (Single Page Application) support
   - Some hosting providers have specific settings for React/Vue/Angular apps

## File Structure on Hostinger

```
public_html/
├── index.html
├── .htaccess
├── web.config
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── ...
└── placeholder.svg
```
