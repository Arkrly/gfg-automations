# 📘 Auto Next Video — Setup Guide

## 🧩 Overview
This user script automatically clicks the **“Next”** button when a video finishes playing on [GeeksforGeeks.org](https://www.geeksforgeeks.org) or similar course platforms.  
It detects when the `<video>` element ends and triggers the correct “Next” button (identified by the double-right icon).

---

## ⚙️ Features
✅ Automatically moves to the next video after completion  
✅ Prevents accidental clicks on the **Previous** button  
✅ Works with dynamically loaded pages (no refresh needed)  
✅ Lightweight and 100% client-side  

---

## 📦 Requirements
- **Browser:** Chrome, Edge, Firefox, Brave, or any Chromium-based browser  
- **Extension:** [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/)

---

## 🪜 Installation Steps

### 1. Install Tampermonkey
- Go to [tampermonkey.net](https://www.tampermonkey.net/)  
- Choose your browser → click **Add to Browser**  
- Confirm the installation

### 2. Create a New Script
- Click the Tampermonkey icon in your browser toolbar  
- Select **Create a new script…**

### 3. Paste the Script Code
Replace everything in the editor with the following:

```js
// ==UserScript==
// @name         Auto Next Video (GeeksforGeeks)
// @match        https://www.geeksforgeeks.org/*
// @grant        none
// ==/UserScript==

(function() {
  'use strict';

  function getNextButton() {
    const buttons = document.querySelectorAll('button.ui.button.track_btns__nMf_g');
    for (const btn of buttons) {
      const icon = btn.querySelector('i.icon');
      if (icon && icon.classList.contains('angle') && icon.classList.contains('double') && icon.classList.contains('right')) {
        return btn;
      }
    }
    return null;
  }

  function attachAutoNext(video) {
    if (video.dataset._autoNext) return;
    video.dataset._autoNext = 'true';
    video.addEventListener('ended', () => {
      const nextButton = getNextButton();
      if (nextButton) {
        console.log('🎬 Video finished — clicking Next...');
        nextButton.click();
      } else {
        console.warn('⚠️ Next button not found.');
      }
    });
    console.log('✅ Auto-next listener attached to video.');
  }

  function observeVideos() {
    const videos = document.querySelectorAll('video.vjs-tech, #vjs_video_3_html5_api');
    videos.forEach(attachAutoNext);
  }

  observeVideos();

  const observer = new MutationObserver(() => observeVideos());
  observer.observe(document.body, { childList: true, subtree: true });

  console.log('🚀 Auto Next Video script initialized for GeeksforGeeks.');
})();
```

### 4. Save the Script
- Click **File → Save** or press `Ctrl + S`
- Ensure it’s **enabled** in Tampermonkey

### 5. Open a GeeksforGeeks Video Page
- Visit a course or video page  
- Start a video — once it ends, the script will automatically click “Next”  

---

## 🧠 How It Works
- Watches the page for `<video>` elements with classes `vjs-tech` or `vjs_video_3_html5_api`
- Adds an event listener for the `ended` event
- When the video finishes, searches for the **Next** button and simulates a click

---

## 🔧 Customization

| Option | Description | Example |
|--------|--------------|----------|
| `@match` | Change this to target other sites | `@match https://yourdomain.com/*` |
| Button selector | If your site uses a different class, edit `track_btns__nMf_g` | `.next-button` |
| Delay before click | Add a delay inside the `ended` event | `setTimeout(() => nextButton.click(), 2000)` |

---

## 🧩 Troubleshooting
| Problem | Cause | Fix |
|----------|--------|------|
| Script not running | Tampermonkey disabled | Enable the script in Tampermonkey |
| Doesn’t click “Next” | Wrong button selector | Update selector in `getNextButton()` |
| Logs show multiple events | Video replaced dynamically | The MutationObserver handles this — no action needed |

---

## 🧾 License
This script is provided for **personal automation and educational use**.  
You may modify and distribute it freely with credit to the original author.
