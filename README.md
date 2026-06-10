# Advanced Image Gallery

A feature-rich, responsive image gallery web application with modern UI, advanced image editing, and smart filtering capabilities.

## ✨ Features

- **Responsive Grid Layout** - Auto-fit gallery with beautiful hover effects
- **Lightbox Viewer** - Full-screen image viewing with smooth animations
- **Image Editing**
  - Zoom in/out functionality
  - Image rotation
  - Fullscreen mode
  - Download images
- **Smart Filtering** - Filter by category (Nature, Urban, Abstract, People, Uploaded)
- **Search Functionality** - Real-time search across titles, categories, and descriptions
- **Favorites System** - Mark and view favorite images (localStorage)
- **Slideshow Mode** - Auto-play gallery with 3-second intervals
- **Image Upload** - Drag-and-drop or file selection upload
- **Keyboard Navigation**
  - Arrow keys to navigate
  - ESC to close
  - +/- to zoom
  - 0 to reset zoom
- **Share Options** - Copy links to images
- **Dark Theme** - Modern gradient background with elegant typography

## 🚀 Quick Start

1. **Open the project:**
   - Clone or download this repository
   - Open `index.html` in your web browser

2. **No installation required!** - This is a standalone HTML file with embedded CSS and JavaScript

## 📁 Project Structure

```
image-gallery/
├── index.html           # Main application file
├── README.md            # This file
├── LICENSE              # MIT License
├── .gitignore           # Git ignore rules
└── CONTRIBUTING.md      # Contribution guidelines
```

## 🎨 Theme Customization

Modify CSS variables in the `<style>` section to customize colors:

```css
:root {
    --primary: #0a0e27;           /* Main background */
    --secondary: #1a1f3a;         /* Secondary background */
    --accent: #f4a261;            /* Accent color */
    --accent-light: #e8d5c4;      /* Light accent */
    --text: #e8e9f3;              /* Main text */
}
```

## 🛠 Technology Stack

- **HTML5** - Semantic structure
- **CSS3** - Modern styling with CSS variables and gradients
- **Vanilla JavaScript** - No dependencies required
- **localStorage API** - Client-side data persistence

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🎯 Usage Tips

### Uploading Images
- Click "Upload Images" or drag-and-drop files
- Supported formats: JPEG, PNG, GIF, WebP
- Images persist in current session

### Keyboard Shortcuts (in lightbox)
| Key | Action |
|-----|--------|
| `→` | Next image |
| `←` | Previous image |
| `+` | Zoom in |
| `-` | Zoom out |
| `0` | Reset zoom |
| `ESC` | Close lightbox |

### Favorites
- Click the heart icon to favorite images
- Favorites are saved to browser localStorage
- Click "Favorites" button to view all favorites

## 📝 Sample Data

The gallery comes pre-loaded with sample images in categories:
- Nature (5 images)
- Urban (4 images)
- Abstract (4 images)
- People (3 images)

## 🔐 Privacy

All image data is stored locally in your browser. No data is sent to external servers.

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## 💡 Future Enhancements

- [ ] Backend image storage
- [ ] User authentication
- [ ] Image tagging system
- [ ] Social sharing features
- [ ] Advanced filters (date, size)
- [ ] Image compression before upload
- [ ] PWA capabilities

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

---

**Made with ❤️ for web developers**
