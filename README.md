#  AirScroll Dhakaiya | এয়ার-স্ক্রোল ঢাকাইয়া

> Scroll through the legendary Kacchi Biryani recipe from Old Dhaka—with just your hands, no touching required.

![AirScroll Demo](https://img.shields.io/badge/Hand%20Gesture%20Recognition-MediaPipe-blue) ![Status](https://img.shields.io/badge/Status-Active-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

## What Is This?

**AirScroll Dhakaiya** is an interactive, hands-free recipe browser that brings the culinary heritage of Old Dhaka to your screen. Using your webcam and hand gestures, you can scroll through an authentic **Kacchi Biryani** recipe without ever touching your keyboard or mouse.

It's built on cutting-edge AI hand detection (MediaPipe), paired with a beautifully crafted dark UI that celebrates Bangladeshi culture with bilingual support (English & Bengali).

### Why This Project?

- **Gesture-Controlled Interface**: Wave your hand to scroll—truly hands-free
- 🇧🇩 **Bilingual Content**: English & Bengali for accessibility
-  **Cultural Heritage**: Authentic recipe from the historic lanes of Old Dhaka
-  **Modern Design**: Sleek dark UI with warm amber accents inspired by biryani spices
-  **Responsive**: Works smoothly on desktop browsers

##  Quick Start

### Requirements
- Modern browser (Chrome, Firefox, Edge recommended)
- Webcam access (required for hand gesture detection)
- Internet connection (to load MediaPipe libraries)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/grasher_index.git
   cd grasher_index
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser, or
   - Use a local server for best results:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     ```
   - Navigate to `http://localhost:8000`

3. **Allow camera access**
   - When prompted, grant permission to access your webcam
   - The app will initialize and display a live camera feed

##  How to Use

### Hand Gestures

| Gesture | Action |
|---------|--------|
| **Index Finger Up** | Point upward to scroll down through the recipe |
| **Hand Open/Palm** | Neutral position—no scrolling |
| **Pinch Gesture** | (Optional) Activate special interactions |

### Interface Elements

- **Top-Right Camera Feed**: Live camera input with hand skeleton visualization
- **Status Indicator**: Shows "WAITING" or "ACTIVE" based on hand detection
- **Scroll Velocity Meter**: Real-time display of scrolling speed
- **Navigation Bar**: Quick access to recipe sections (extensible)

##  Recipe Included

### Old Dhaka Kacchi Biryani (পুরান ঢাকার কাচ্চি বিরিয়ানি)

This legendary dish features:
- ** Cooking Time**: 3.5 hours
- ** Difficulty**: High (but totally worth it!)
- ** Servings**: 6 people
- ** Cooking Method**: "Dum" style (sealed-pot slow cooking)

The recipe includes detailed ingredients, step-by-step instructions, and authentic Bangladeshi cooking techniques.

##  Technical Stack

- **Frontend Framework**: HTML5, Tailwind CSS
- **AI/ML**: [MediaPipe Hands](https://mediapipe.dev/solutions/hands)
- **Fonts**: 
  - Inter (English UI)
  - Space Grotesk (Headings)
  - Hind Siliguri (Bengali text)
- **Styling**: Custom CSS + Tailwind utilities
- **Browser APIs**: WebRTC for camera access, Canvas for hand rendering

##  Project Structure

```
grasher_index/
├── index.html          # Main application file (complete SPA)
└── README.md          # You are here!
```

**Note**: This is a single-file application—all HTML, CSS, and JavaScript are contained in `index.html` for easy deployment and sharing.

##  Design Philosophy

The UI is carefully crafted to celebrate Bangladeshi culture:

- **Dark Theme**: Reduces eye strain and focuses attention on content
- **Amber/Orange Accents**: Inspired by the golden color of perfectly cooked biryani
- **Bengali Typography**: Uses Hind Siliguri for authentic representation
- **Glassmorphism**: Modern frosted-glass effect for a premium feel
- **Smooth Animations**: Subtle transitions for delightful user experience

## 🔧 Configuration & Customization

### Adjusting Hand Detection Sensitivity

In the JavaScript section of `index.html`, you can modify:

```javascript
// Gesture detection thresholds
const SCROLL_THRESHOLD = 0.05;  // Adjust for sensitivity
const GESTURE_COOLDOWN = 200;   // Milliseconds between gestures
```

### Adding New Recipes

To add more recipes:
1. Create new recipe sections in the HTML
2. Update the navigation bar
3. Extend gesture recognition logic for recipe selection

### Changing Colors

Modify the CSS variables:
```css
/* Biryani theme */
--color-primary: #f59e0b;      /* Amber */
--color-secondary: #78350f;    /* Dark brown */
```

##  Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome |  Full | Best performance |
| Firefox |  Full | Excellent support |
| Safari |  Partial | May require permissions |
| Edge | Full | Chromium-based, full support |
| Opera |  Full | Chromium-based, full support |

**Mobile Browsers**: Not recommended (most don't have reliable webcam APIs)

##  Features & Roadmap

###  Implemented
- [x] Real-time hand gesture recognition
- [x] Smooth scrolling with finger position tracking
- [x] Bilingual UI (English/Bengali)
- [x] Live camera feed with skeleton overlay
- [x] Performance monitoring (velocity meter)
- [x] Responsive design

###  Future Ideas
- [ ] Multiple recipe support (Samosa, Fuchka, etc.)
- [ ] Voice narration in Bengali
- [ ] Gesture customization panel
- [ ] Recipe timer with notifications
- [ ] Share recipe feature
- [ ] Dark/Light theme toggle
- [ ] Offline mode with caching

##  Performance Tips

1. **Hardware Acceleration**: Enable in your browser settings for smoother hand tracking
2. **Lighting**: Use well-lit environments for better hand detection
3. **Camera Quality**: Higher resolution camera = better gesture recognition
4. **Close Other Tabs**: MediaPipe runs in the main thread; fewer tabs = better performance

##  Troubleshooting

**Q: Camera not detected**
- Check browser permissions for camera access
- Ensure no other app is using the camera
- Restart the browser

**Q: Hand gestures not recognized**
- Ensure hands are clearly visible to the camera
- Improve lighting in your environment
- Hold hands 1-2 feet away from the camera
- Keep background clean without clutter

**Q: Scrolling too fast/slow**
- Adjust the gesture sensitivity in the code
- Move hands closer or farther from the camera
- Check your browser's hardware acceleration setting

**Q: Page loads but shows spinner infinitely**
- Check browser console for errors
- Verify all CDN links are accessible
- Try a different browser

##  License

This project is licensed under the MIT License—feel free to use, modify, and distribute!

##  Credits & Inspiration

- **MediaPipe**: Google's incredible hand detection framework
- **Old Dhaka Food Heritage**: For the authentic Kacchi Biryani recipe
- **Tailwind CSS**: For the utility-first CSS framework
- **Bengali Typography**: Hind Siliguri for beautiful Bengali rendering

##  Contributing

Got ideas? Found a bug? Want to add a new recipe?

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-idea`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-idea`)
5. Open a Pull Request

##  Get in Touch

Have questions or just want to chat about biryani? Open an issue on GitHub or reach out!

---

**Crafted with ❤️ for food lovers and tech enthusiasts**

*Remember: The best code, like the best biryani, is made with care and attention to detail.* 

---

### Quick Commands Reference

```bash
# Start local server (Python)
python -m http.server 8000

# Start local server (Node.js)
npx http-server

# Clone and test
git clone https://github.com/yourusername/grasher_index.git
cd grasher_index
open index.html
```

### Keyboard Shortcuts (Planned)
- `?` - Show help
- `ESC` - Exit fullscreen
- `R` - Reset hand tracking
- `C` - Show/hide camera feed

Enjoy exploring the delicious world of Kacchi Biryani—hands-free! 
