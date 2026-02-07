# 🌹 Rose Day Website - Setup & Customization Guide

A romantic, fully-responsive single-page website dedicated to celebrating Rose Day with your special someone!

## 🎯 Quick Start

1. **Open the website**: Double-click `index.html` in your browser
2. **Customize** (see sections below)
3. **Share** the link with your special someone!

---

## 📝 CUSTOMIZATION GUIDE

### 1. **Change the Recipient's Name**
Find this section in the `<script>` area:
```javascript
const CONFIG = {
    recipientName: "(NAME)",  // ← CHANGE THIS
    musicFile: "romantic-music.mp3",
    driveLink: "https://drive.google.com/drive/folders/...",
    driveFolderId: "..."
};
```
Replace `(NAME)` with the actual name. For example:
```javascript
recipientName: "Sarah",
```

**Also update the footer manually** - find this line:
```html
<footer>
    Made with ❤️ just for (NAME)
</footer>
```
Change to:
```html
<footer>
    Made with ❤️ just for Sarah
</footer>
```

---

### 2. **Add Background Music** 🎵

#### Option A: Use an Online Music File
1. Find a free romantic instrumental on:
   - 🎶 [YouTube Music](https://music.youtube.com) (download as MP3)
   - 🎶 [Free Music Archive](https://freemusicarchive.org)
   - 🎶 [Pixabay Music](https://pixabay.com/music)

2. Upload the MP3 file to your website folder
3. Update in the `CONFIG`:
```javascript
musicFile: "your-music-file.mp3",
```

4. Also update the HTML `<audio>` tag:
```html
<audio id="bgMusic" loop>
    <source src="your-music-name.mp3" type="audio/mpeg">
</audio>
```

#### Option B: Use Online Music URL
Instead of uploading a file, you can use a direct URL:
```javascript
musicFile: "https://example.com/music.mp3",
```

---

### 3. **Add Photo Collage Background** 📸

The current background uses gradient colors. To add photos:

1. **Prepare your images**: Crop to square (500x500px recommended)
2. **Create a folder** named `images` in your website directory
3. **Save your images** in that folder (e.g., `photo1.jpg`, `photo2.jpg`, etc.)

4. **Update the collage generation** in the JavaScript:

Find this function:
```javascript
function generateCollage() {
    const grid = document.getElementById('collageGrid');
    for (let i = 0; i < 12; i++) {
        const item = document.createElement('div');
        item.className = 'collage-item';
        // EDIT: Replace with actual image URLs
        item.style.backgroundImage = `linear-gradient(135deg, hsl(${300 + i * 5}, 70%, ${60 + i}%), hsl(${350 + i * 5}, 80%, ${50 + i}%))`;
        grid.appendChild(item);
    }
}
```

Replace with:
```javascript
function generateCollage() {
    const grid = document.getElementById('collageGrid');
    const images = [
        'images/photo1.jpg',
        'images/photo2.jpg',
        'images/photo3.jpg',
        'images/photo4.jpg',
        'images/photo5.jpg',
        'images/photo6.jpg',
        'images/photo7.jpg',
        'images/photo8.jpg',
        'images/photo9.jpg',
        'images/photo10.jpg',
        'images/photo11.jpg',
        'images/photo12.jpg'
    ];
    
    for (let i = 0; i < 12; i++) {
        const item = document.createElement('div');
        item.className = 'collage-item';
        item.style.backgroundImage = `url('${images[i % images.length]}')`;
        item.style.backgroundSize = 'cover';
        item.style.backgroundPosition = 'center';
        grid.appendChild(item);
    }
}
```

---

### 4. **Set Up Google Drive Folder** 📁

#### Option A: Create Google Drive Folder & Get Share Link

1. **Create a folder** in your Google Drive
2. **Add your files** (photos, videos, documents, gifts)
3. **Right-click folder** → **Share**
4. **Get the link** from the URL bar, it looks like:
   ```
   https://drive.google.com/drive/folders/1A2B3C4D5E6F7G8H9I0J
   ```
   
5. **Extract the Folder ID** (the part after `folders/`): `1A2B3C4D5E6F7G8H9I0J`

#### Option B: Update the Website

Find this in the JavaScript `CONFIG`:
```javascript
driveLink: "https://drive.google.com/drive/folders/REPLACE_WITH_FOLDER_ID",
driveFolderId: "REPLACE_WITH_FOLDER_ID"
```

Replace `REPLACE_WITH_FOLDER_ID` with your actual folder ID:
```javascript
driveLink: "https://drive.google.com/drive/folders/1A2B3C4D5E6F7G8H9I0J",
driveFolderId: "1A2B3C4D5E6F7G8H9I0J"
```

Also update the iframe `src`:
```html
<iframe 
    class="drive-iframe" 
    src="https://drive.google.com/embeddedfolderview?id=1A2B3C4D5E6F7G8H9I0J#grid" 
    allowfullscreen="" 
    allow="autoplay">
</iframe>
```

---

### 5. **Edit the Love Message** 💌

Find this section in the HTML:
```html
<p class="gift-message">
    Every rose has a thorn,<br>
    But you, my love, are pure perfection.<br>
    ...
</p>
```

Replace with your own romantic message. Use `<br>` for line breaks.

---

## 📋 File Structure

Your website folder should look like:
```
rose_day_web/
├── index.html              (Main website file)
├── romantic-music.mp3      (Your music file - optional)
├── images/                 (Optional folder for photos)
│   ├── photo1.jpg
│   ├── photo2.jpg
│   └── ...
└── README.md              (This file)
```

---

## 🎮 Game Instructions

The "Catch The Rose" mini-game:
- Roses fall from the top
- **Click each rose** before it falls off-screen
- **Catch 5 roses** to win
- Post-win: Unlock the gift section with QR code and Drive folder

---

## 🎨 Color Palette

The website uses romantic colors you can customize in the CSS:

```css
:root {
    --primary-pink: #FFB6C1;      /* Light pink */
    --rose-red: #E91E63;          /* Rose red */
    --dark-rose: #C2185B;         /* Dark rose */
    --soft-gold: #FFD700;         /* Soft gold accents */
    --white: #FFFBFE;             /* Off-white */
    --light-gray: #F8F8F8;        /* Light gray */
}
```

---

## 📱 Responsive Design

✅ Works on:
- Desktop computers
- Tablets
- Mobile phones
- All modern browsers (Chrome, Firefox, Safari, Edge)

---

## 🎵 Music Controls

- **Floating button** (bottom-right) to mute/unmute
- Default volume: 20% (soft and romantic)
- Loops continuously
- Auto-starts with first click

---

## 🔄 QR Code Features

- **Automatically generates** when gift is opened
- **Links to your Google Drive folder**
- Users can **scan with phone** to access the drive
- Styled in an elegant card

---

## 💡 Pro Tips

1. **Test on mobile**: Open on your phone to check responsiveness
2. **High-quality images**: Use sharp, romantic photos for the collage
3. **Music duration**: Choose instrumental music (3-5 minutes works for loops)
4. **Browser compatibility**: Test in Chrome, Firefox, Safari
5. **Share safely**: Keep the Google Drive folder secure or set shared access

---

## 🚀 How to Share

### Option 1: Folder Sharing
Zip the entire `rose_day_web` folder and send via email or cloud storage.

### Option 2: Web Hosting (Free Options)
Upload to:
- **GitHub Pages** (Free, easy)
- **Netlify** (Drag & drop deployment)
- **Vercel** (Zero-config deployment)
- **Firebase Hosting** (Google's platform)

### Option 3: Local File
Just send the `index.html` file directly (works offline too!)

---

## ❓ Troubleshooting

### Music not playing?
- Check file path is correct
- Ensure music file is in the same folder as `index.html`
- Try a different browser
- Some browsers require user interaction first

### Background images not showing?
- Check image file paths in the collage function
- Ensure images are in the `images/` folder
- Use `.jpg` or `.png` files

### QR code not appearing?
- Check the Folder ID is correct
- Make sure the folder is shared
- Try refreshing the page

### Google Drive folder not loading in iframe?
- Verify the folder ID in the iframe `src`
- Ensure the folder is publicly shared
- Check browser console for errors (F12)

---

## 📚 Resources

- **Free Music**: https://pixabay.com/music
- **QR Code**: Uses QRCode.js library (included)
- **Google Drive API**: Built-in iframe embedding
- **CSS Animations**: Pure CSS (no libraries needed)

---

## ✨ Features Included

✅ Responsive design (mobile + desktop)
✅ Full-page photo collage with blur effect
✅ Floating rose petals animation
✅ Hero section with glowing effects
✅ Background music with controls
✅ Interactive rose-catching game
✅ Romantic gift message card
✅ Dynamic QR code generation
✅ Embedded Google Drive folder
✅ Smooth animations & transitions
✅ Fully customizable content
✅ No external dependencies (except QRCode.js)

---

## 🎁 Suggested Contents for Google Drive

Add these to your Drive folder for a complete surprise:
- 📸 Photo gallery (memories together)
- 💌 Love letters or notes
- 🎵 Playlist link
- 🎥 Short video message
- 🎁 Digital gift certificate
- 📅 Future date ideas
- 💝 Coupon book (handmade or digital)

---

## 💕 Final Notes

This website is fully customizable. Feel free to:
- Change colors in the CSS
- Add more animation effects
- Modify hover effects
- Adjust timing of animations
- Add more game options

**Made with ❤️ for your special someone!**

Happy Rose Day! 🌹

---

*Question? Check the comments in the HTML file marked with `<!-- EDIT: -->`*
