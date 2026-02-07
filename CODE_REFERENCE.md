# 🌹 Rose Day Website - Quick Code Reference

Copy-paste snippets for common customizations. Use Ctrl+F (Find) to locate these in your HTML file.

---

## 🔍 FIND & REPLACE GUIDE

Use your text editor's Find & Replace feature (Ctrl+H):

### 1. Update Recipient Name (3 places)
**Find:** `(NAME)`  
**Replace with:** `Sarah` (or actual name)

---

### 2. Update Music File Path
**Find:** `romantic-music.mp3`  
**Replace with:** `your-music-filename.mp3`

**Also find:** `"romantic-music.mp3"`  
**Replace with:** `"your-music-filename.mp3"`

---

### 3. Update Google Drive Folder ID
**Find:** `REPLACE_WITH_FOLDER_ID`  
**Replace with:** Your actual folder ID (example: `1A2B3C4D5E6F7G8H`)

---

## 📝 COMPLETE CUSTOMIZATION SNIPPETS

### A. UPDATE CONFIGURATION OBJECT
Find this section and update:
```javascript
const CONFIG = {
    recipientName: "(NAME)",  // ← CHANGE THIS
    musicFile: "romantic-music.mp3",  // ← CHANGE THIS
    driveLink: "https://drive.google.com/drive/folders/REPLACE_WITH_FOLDER_ID",  // ← CHANGE THIS
    driveFolderId: "REPLACE_WITH_FOLDER_ID"  // ← CHANGE THIS
};
```

**Complete example:**
```javascript
const CONFIG = {
    recipientName: "Sarah",
    musicFile: "eternal-love.mp3",
    driveLink: "https://drive.google.com/drive/folders/1QwErTyUiOpAsdfGhJkLzxcVbNmQwEr",
    driveFolderId: "1QwErTyUiOpAsdfGhJkLzxcVbNmQwEr"
};
```

---

### B. UPDATE HERO HEADING
**Find:**
```html
<h1 class="glowing-text">Happy Rose Day, (NAME) 🌹</h1>
```

**Replace with:**
```html
<h1 class="glowing-text">Happy Rose Day, Sarah 🌹</h1>
```

---

### C. UPDATE FOOTER
**Find:**
```html
<footer>
    Made with ❤️ just for (NAME)
</footer>
```

**Replace with:**
```html
<footer>
    Made with ❤️ just for Sarah
</footer>
```

---

### D. UPDATE AUDIO SOURCE
**Find:**
```html
<audio id="bgMusic" loop>
    <source src="romantic-music.mp3" type="audio/mpeg">
</audio>
```

**Replace with:**
```html
<audio id="bgMusic" loop>
    <source src="your-music-filename.mp3" type="audio/mpeg">
</audio>
```

---

### E. UPDATE GOOGLE DRIVE IFRAME
**Find:**
```html
<iframe 
    class="drive-iframe" 
    src="https://drive.google.com/embeddedfolderview?id=REPLACE_WITH_FOLDER_ID#grid" 
    allowfullscreen="" 
    allow="autoplay">
</iframe>
```

**Replace with:**
```html
<iframe 
    class="drive-iframe" 
    src="https://drive.google.com/embeddedfolderview?id=1QwErTyUiOpAsdfGhJkLzxcVbNmQwEr#grid" 
    allowfullscreen="" 
    allow="autoplay">
</iframe>
```

---

### F. UPDATE GIFT MESSAGE
**Find:**
```html
<p class="gift-message">
    Every rose has a thorn,<br>
    But you, my love, are pure perfection.<br>
    This Rose Day, I want to celebrate<br>
    the beauty, grace, and love you bring to my life.<br>
    <br>
    Thank you for being my rose among thorns. 🌹
</p>
```

**Replace with your custom message (use `<br>` for line breaks):**
```html
<p class="gift-message">
    My dearest, on this Rose Day,<br>
    I want to tell you how much you mean to me.<br>
    <br>
    You are my sunshine, my comfort, my home.<br>
    Forever and always, I choose you.<br>
    <br>
    With all my love, always. 🌹
</p>
```

---

### G. ADD PHOTO COLLAGE (Instead of Gradients)
**Find:**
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

**Replace with:**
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

## 🎨 COLOR CUSTOMIZATION SNIPPETS

### Change Primary Colors
**Find the `:root` section at the very top of the CSS:**
```css
:root {
    --primary-pink: #FFB6C1;
    --rose-red: #E91E63;
    --dark-rose: #C2185B;
    --soft-gold: #FFD700;
    --white: #FFFBFE;
    --light-gray: #F8F8F8;
    --overlay-dark: rgba(0, 0, 0, 0.4);
}
```

**Example: Change to purple tones:**
```css
:root {
    --primary-pink: #E6D7F0;      /* Light purple */
    --rose-red: #8B2D8D;          /* Dark purple */
    --dark-rose: #5A1A5C;         /* Deeper purple */
    --soft-gold: #D4AF37;         /* Gold */
    --white: #FFFBFE;
    --light-gray: #F8F8F8;
    --overlay-dark: rgba(0, 0, 0, 0.4);
}
```

---

## 🎵 ADVANCED MUSIC SETTINGS

### Change Background Music Volume
**Find:**
```javascript
bgMusic.volume = 0.2;
```

**Change the number:**
- `0.1` = Very quiet
- `0.2` = Quiet (default)
- `0.5` = Medium
- `0.8` = Loud
- `1.0` = Maximum

---

### Use Online Music URL Instead of File
**Find:**
```javascript
musicFile: "romantic-music.mp3",
```

**Replace with absolute URL:**
```javascript
musicFile: "https://example.com/path/to/music.mp3",
```

Then **also find:**
```html
<source src="romantic-music.mp3" type="audio/mpeg">
```

**Replace with:**
```html
<source src="https://example.com/path/to/music.mp3" type="audio/mpeg">
```

---

## 🎮 GAME CUSTOMIZATION SNIPPETS

### Change Number of Roses to Catch
**Find:**
```javascript
const rosesNeeded = 5;
```

**Change to any number:**
```javascript
const rosesNeeded = 10;  // Win by catching 10 roses
```

### Change Rose Fall Speed
**Find:**
```javascript
const randomDuration = 3 + Math.random() * 2;
```

**Modify the numbers:**
```javascript
const randomDuration = 2 + Math.random() * 1;  // Faster (2-3 seconds)
// OR
const randomDuration = 5 + Math.random() * 3;  // Slower (5-8 seconds)
```

### Change Rose Spawn Frequency
**Find:**
```javascript
setTimeout(spawnRoses, 800);
```

**Modify the milliseconds:**
```javascript
setTimeout(spawnRoses, 500);  // Spawn more often (faster)
// OR
setTimeout(spawnRoses, 1200);  // Spawn less often (slower)
```

---

## 😊 WINNING MESSAGE CUSTOMIZATION

### Change Game Win Message
**Find:**
```javascript
winMessage.innerHTML = `
    <h2>🎉 You Won! 🎉</h2>
    <p style="font-size: 4rem; margin: 20px 0;">🌹 💝 🌹</p>
    <p style="font-size: 1.2rem; color: var(--rose-red); margin-bottom: 30px;">
        You unlocked your Rose Day Gift! 💝
    </p>
    <button class="btn btn-primary" onclick="proceedToGift()">Proceed to Gift</button>
`;
```

**Customize the message:**
```javascript
winMessage.innerHTML = `
    <h2>🎉 Amazing! You Won! 🎉</h2>
    <p style="font-size: 4rem; margin: 20px 0;">🌹 💝 🌹</p>
    <p style="font-size: 1.2rem; color: var(--rose-red); margin-bottom: 30px;">
        You're as special as these roses! Your surprise awaits... 💝
    </p>
    <button class="btn btn-primary" onclick="proceedToGift()">See Your Surprise</button>
`;
```

---

## 📐 RESPONSIVE DESIGN BREAKPOINTS

If you want to customize mobile appearance, find these media queries:

```css
@media (max-width: 768px) {
    /* Tablet and smaller devices */
}

@media (max-width: 480px) {
    /* Mobile phones */
}
```

---

## 🚀 ANIMATION SPEED ADJUSTMENTS

### Slow Down Floating Rose Animation
**Find:**
```css
@keyframes floatRose {
    0%, 100% {
        transform: translateY(0px);
    }
    50% {
        transform: translateY(-30px);
    }
}
```

**Then find:**
```css
.rose-image {
    animation: floatRose 3s ease-in-out infinite;
}
```

**Change `3s` to a longer duration:**
```css
animation: floatRose 5s ease-in-out infinite;  /* Slower */
```

---

## 💡 HELPFUL CODE SNIPPETS

### Check if an element exists
```javascript
if (document.getElementById('elementId')) {
    console.log('Element found!');
}
```

### Change element text
```javascript
document.getElementById('elementId').textContent = 'New text';
```

### Hide/show element
```javascript
// Hide
document.getElementById('elementId').classList.add('hidden');

// Show
document.getElementById('elementId').classList.remove('hidden');
```

---

## ⚙️ DEBUGGING TIPS

### View Errors (Open Developer Tools)
1. Press `F12` in your browser
2. Go to **Console** tab
3. Look for red error messages

### Test Configuration
Add this to your browser console (F12 > Console):
```javascript
console.log(CONFIG);
```

This will show your current configuration values.

---

## 🔗 USEFUL RESOURCES

- **Font Awesome Icons**: https://fontawesome.com
- **CSS Gradients**: https://cssgradient.io
- **Animation Timing**: https://cubic-bezier.com
- **RGB to Hex Converter**: https://rgbtohex.net

---

## 📞 COMMON ISSUES & FIXES

### Music not playing?
Check if file path matches exactly (case-sensitive on some systems):
```javascript
console.log(CONFIG.musicFile);  // Should show exact filename
```

### QR Code not generating?
Verify folder ID format (should be alphanumeric string):
```javascript
console.log(CONFIG.driveFolderId);
```

### Game appearing as blank?
Make sure `--rose-red` color is defined:
```css
console.log(getComputedStyle(document.documentElement).getPropertyValue('--rose-red'));
```

---

## ✨ PRO TIPS

1. **Use Find & Replace** (Ctrl+H) for global changes
2. **Always save** (Ctrl+S) after making changes
3. **Test in browser** immediately after changes
4. **Keep a backup** of original HTML before major edits
5. **Use Comments** for custom code you add

---

## 🎁 FINAL REMINDER

Every customization adds personal touch and love to your surprise. Take your time, test thoroughly, and remember—it's the thought that counts!

**Happy Rose Day! 🌹💝✨**

---

*Having trouble? Check the index.html file for inline comments marked with `<!-- EDIT: -->`*
