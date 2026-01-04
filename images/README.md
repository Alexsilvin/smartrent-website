# Website Images

Place your images in this folder:

## Recommended Images

1. **logo.png** - SmartRent logo (512x512px recommended)
2. **hero-image.png** - Hero section background or phone mockup
3. **screenshots/** folder - App screenshots for the website

## Screenshot Guidelines

- Take screenshots from your app (both owner and tenant views)
- Recommended screenshots:
  - Property listing screen
  - Property details screen
  - Booking dialog
  - Messages screen
  - Owner dashboard
  
- Size: 1080x2340px (standard Android resolution)
- Format: PNG or JPG

## How to Add Images to Website

To add screenshots to your website, edit `index.html` and add a screenshots section:

```html
<section class="screenshots">
    <div class="container">
        <h2>App Preview</h2>
        <div class="screenshots-grid">
            <img src="images/screenshot1.png" alt="Property Listing">
            <img src="images/screenshot2.png" alt="Property Details">
            <img src="images/screenshot3.png" alt="Booking">
        </div>
    </div>
</section>
```

You can take screenshots using:
- Android Emulator: Click the camera icon
- Physical device: Power + Volume Down buttons
