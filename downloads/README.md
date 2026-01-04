# Downloads Folder

This folder will contain your SmartRent APK file for download.

## Setup Instructions

After building your Android APK (see [DEPLOYMENT.md](../../DEPLOYMENT.md)), copy it here:

```powershell
# Build the APK
flutter build apk --release

# Copy to downloads folder
Copy-Item "build\app\outputs\flutter-apk\app-release.apk" "website\downloads\smartrent.apk"
```

## File Requirements

- **File name:** `smartrent.apk`
- **Expected size:** 20-50 MB (depending on your app)
- **Location:** `website/downloads/smartrent.apk`

The download button in `index.html` links to: `downloads/smartrent.apk`

## Important Notes

⚠️ **Do not commit large APK files to GitHub** if your repository has size limits. Instead:

1. Use GitHub Releases to host the APK
2. Or use a file hosting service (Google Drive, Dropbox, etc.)
3. Update the download link in `index.html` accordingly

## For GitHub Releases

If using GitHub Releases to host your APK:

1. Build your APK
2. Go to your GitHub repository
3. Click "Releases" → "Create a new release"
4. Upload your APK file
5. Update the download link in `index.html` to point to the release URL

Example:
```html
<a href="https://github.com/YOUR_USERNAME/smartrent/releases/latest/download/smartrent.apk" 
   class="download-btn android" download>
```
