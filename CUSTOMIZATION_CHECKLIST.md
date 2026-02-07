# 🌹 Rose Day Website - Quick Customization Checklist

Use this file to track what you've customized! Just mark off each item as you complete it.

---

## ✅ ESSENTIAL CUSTOMIZATIONS

### 1. Recipient's Name
- [ ] Open `index.html` in your text editor
- [ ] Find: `const CONFIG = { recipientName: "(NAME)",`
- [ ] Replace `(NAME)` with the actual name
- [ ] Find: `<h1 class="glowing-text">Happy Rose Day, (NAME) 🌹</h1>`
- [ ] Replace `(NAME)` with the name
- [ ] Find: `<footer>Made with ❤️ just for (NAME)</footer>`
- [ ] Replace `(NAME)` with the name
- [ ] **Save the file** (Ctrl+S)

### 2. Background Music
- [ ] Find/download a romantic instrumental MP3 (search "royalty free romantic music")
- [ ] Place the MP3 file in the same folder as `index.html`
- [ ] Find: `musicFile: "romantic-music.mp3",`
- [ ] Replace with your actual filename
- [ ] Find: `<source src="romantic-music.mp3" type="audio/mpeg">`
- [ ] Replace with your filename
- [ ] **Save the file**
- [ ] **Test**: Open in browser, click music button to verify

### 3. Google Drive Link
- [ ] CreateGPA new folder in Google Drive
- [ ] Add photos, videos, or gifts to the folder
- [ ] Right-click folder → Share (make it shareable)
- [ ] Copy the folder URL
- [ ] Extract folder ID from URL (the long alphanumeric string)
- [ ] Find in code: `driveLink: "https://drive.google.com/drive/folders/REPLACE_WITH_FOLDER_ID",`
- [ ] Replace `REPLACE_WITH_FOLDER_ID` with your actual ID
- [ ] Find: `driveFolderId: "REPLACE_WITH_FOLDER_ID"`
- [ ] Replace `REPLACE_WITH_FOLDER_ID` with your actual ID
- [ ] Find: `src="https://drive.google.com/embeddedfolderview?id=REPLACE_WITH_FOLDER_ID#grid"`
- [ ] Replace `REPLACE_WITH_FOLDER_ID` with your actual ID
- [ ] **Save the file**
- [ ] **Test**: Click gift, open gift button, verify QR and folder appear

---

## ⭐ OPTIONAL ENHANCEMENTS

### 4. Add Photo Collage Background
- [ ] Create an `images` folder in your website directory
- [ ] Add 12+ high-quality photos (square format recommended)
- [ ] Name them: `photo1.jpg`, `photo2.jpg`, etc.
- [ ] Find the `generateCollage()` function in the code
- [ ] Replace the gradient code with image URLs
- [ ] **Save and test**

### 5. Customize Love Message
- [ ] Find: `<p class="gift-message">`
- [ ] Replace the text with your personal message
- [ ] Use `<br>` tags for line breaks
- [ ] **Save and test**

### 6. Customize Music Volume (Optional)
- [ ] Find: `bgMusic.volume = 0.2;`
- [ ] Adjust `0.2` to any value between 0 (silent) and 1 (max)
- [ ] Example: `0.3` = 30% volume

### 7. Customize Colors (Optional)
- [ ] Find: `:root { --primary-pink: #FFB6C1;` (at top of CSS)
- [ ] Modify hex colors to your preference:
  - `--primary-pink`: Light pink shade
  - `--rose-red`: Main red color
  - `--dark-rose`: Darker rose
  - `--soft-gold`: Gold accents
- [ ] **Save and test**

---

## 🧪 TESTING CHECKLIST

Once you've made your changes, test:

- [ ] **Desktop**: Open on a computer (Chrome, Firefox, Safari)
- [ ] **Mobile**: Open on a phone/tablet
- [ ] **Music**: Click music button, verify sound plays
- [ ] **Game**: Click "Start Surprise", play the rose catching game
- [ ] **QR Code**: Win the game, click "Open Your Special Gift", verify QR appears
- [ ] **Drive Folder**: Verify Google Drive folder displays below QR code
- [ ] **Animations**: Verify rose petals float down smoothly
- [ ] **Navigation**: Click header links to scroll to sections
- [ ] **Responsive**: Resize browser window, verify layouts adjust

---

## 📋 GOOGLE DRIVE FOLDER ID EXTRACTION

**Your Folder ID** is the long string in your Google Drive URL:

```
https://drive.google.com/drive/folders/1ABC2DEF3GHI4JKL5MNO6PQR7STU8VWX
                                      ↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑↑
                                      This entire string = Folder ID
```

Copy everything after `folders/`

---

## 🎵 MUSIC FILE SETUP

### If music file is NOT playing:
1. Ensure file is in same folder as `index.html`
2. Check file name matches exactly (case-sensitive)
3. Try a different browser
4. Try converting file to MP3 if using other format
5. Check browser console (F12 for errors)

### Recommended free music sources:
- https://pixabay.com/music
- https://freemusicarchive.org
- https://www.youtube.com (download as MP3)
- Search: "royalty free romantic instrumental music"

---

## 📸 PHOTO REQUIREMENTS

For best results:
- **Size**: 500x500px (square)
- **Format**: JPG or PNG
- **Quality**: High resolution (1080x1080 or larger)
- **Content**: Romantic, clear photos
- **Count**: 12-20 images ideal

---

## 🔐 PRIVACY & SHARING TIPS

Before sharing:
- [ ] Ensure your Google Drive folder sharing settings are correct
- [ ] Decide who can access the folder (link-only, public, etc.)
- [ ] Test the shareable link works from different browser/account
- [ ] Consider using a temporary link expiration if sensitive

---

## 📤 DEPLOYMENT OPTIONS

### Option 1: Direct File
- [ ] Keep `index.html` and music file together
- [ ] Send the file via email or messaging app
- [ ] Recipient opens in browser (no internet needed if music is included)

### Option 2: GitHub Pages (Free)
- [ ] Create GitHub account
- [ ] Create repository for your website
- [ ] Upload `index.html` and music file
- [ ] Enable GitHub Pages in settings
- [ ] Share the github.io link

### Option 3: Netlify (Free & Easy)
- [ ] Go to netlify.com
- [ ] Drag & drop your website folder
- [ ] Get instant live link
- [ ] Share with recipient

---

## 🎯 FINAL CHECKLIST

Before presenting to your special someone:
- [ ] All names are correct
- [ ] Music plays when page loads
- [ ] Rose petals animate smoothly
- [ ] Game works and can be won
- [ ] Gift section shows after game
- [ ] QR code generates and displays
- [ ] Google Drive folder displays
- [ ] Mobile view looks good
- [ ] No broken images or missing files
- [ ] Tested in at least 2 browsers
- [ ] Tested on desktop AND mobile

---

## 💕 PERSONALIZATION IDEAS

Make it extra special by adding:
- ❤️ Your favorite shared memories in photos
- 💌 A heartfelt, handwritten message (photo of it)
- 🎵 Your song together in the background
- 📸 Couple photos in the collage
- 📝 Future date ideas in the Drive folder
- 🎁 Digital gift certificates or vouchers
- 📽️ Short video message recorded for them

---

## ❓ QUICK TROUBLESHOOTING

| Issue | Solution |
|-------|----------|
| Music not playing | Check file name & path in config |
| Folder not showing | Verify folder ID matches in code |
| QR code invalid | Check drive link is correct |
| Page looks different on mobile | This is normal! Design is responsive |
| Game won't start | Ensure JavaScript is enabled |
| Music autoplay blocked | Click anywhere on page first |

---

## 🚀 YOU'RE READY!

Once everything checks out:
1. Test one final time
2. Make the recipient laugh or cry (happy tears!)
3. Enjoy their reaction!

**Happy Rose Day! 🌹💝✨**

---

**Still need help?** Check the [README.md](README.md) file for detailed instructions!
