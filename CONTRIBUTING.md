# Contributing to Advanced Image Gallery

Thank you for your interest in contributing! Here's how you can help.

## 🐛 Bug Reports

Found a bug? Please create an issue with:
- Clear title and description
- Steps to reproduce
- Expected vs. actual behavior
- Browser and OS information

## 💡 Feature Requests

Have an idea? Open an issue with:
- Feature description
- Use case and benefits
- Any relevant examples or mockups

## 🔧 Code Contributions

### Getting Started
1. Fork the repository
2. Clone your fork locally
3. Create a feature branch: `git checkout -b feature/your-feature`
4. Make your changes
5. Test thoroughly
6. Commit with clear messages: `git commit -m "Add feature: description"`
7. Push to your fork
8. Create a Pull Request

### Code Style Guidelines

- **Indentation**: 4 spaces
- **Variable naming**: camelCase for JS, kebab-case for CSS
- **Comments**: Add comments for complex logic
- **Functions**: Keep functions focused and single-purpose
- **CSS**: Use CSS variables from `:root` for consistent theming

### JavaScript Best Practices
```javascript
// ✅ Good: Clear variable names
const galleryItems = document.querySelectorAll('.gallery-item');

// ❌ Avoid: Unclear abbreviations
const gi = document.querySelectorAll('.gallery-item');

// ✅ Good: Add comments for complex logic
// Calculate aspect ratio to maintain image proportions
const aspectRatio = width / height;

// ✅ Good: Use const/let, avoid var
const maxZoom = 3;
let currentZoom = 1;
```

### CSS Best Practices
```css
/* ✅ Good: Use CSS variables */
.button {
    background: var(--accent);
    color: var(--text);
}

/* ✅ Good: Organize by component */
/* Header */
.header { }
.header-title { }

/* Gallery */
.gallery { }
.gallery-item { }

/* ❌ Avoid: Inline styles */
```

## 📋 Testing

Before submitting a PR:
- Test in multiple browsers (Chrome, Firefox, Safari, Edge)
- Test on mobile devices (responsive design)
- Test all interactive features (filters, search, upload, etc.)
- Verify keyboard navigation
- Check that favorites persist across sessions

## 📝 Pull Request Process

1. Update README.md if needed
2. Ensure all features are tested
3. Keep commits focused and logical
4. Write descriptive PR title and description
5. Link any related issues
6. Request review from maintainers

## 🎨 Design Changes

For UI/design changes:
- Include before/after screenshots
- Explain the rationale
- Consider responsive behavior
- Ensure color contrast meets accessibility standards

## 📚 Documentation

- Keep comments concise but clear
- Update README for new features
- Document any new dependencies
- Add JSDoc comments for complex functions

## ✅ PR Checklist

Before submitting your PR:
- [ ] Code follows style guidelines
- [ ] Tests pass and new tests added (if applicable)
- [ ] Comments added for complex logic
- [ ] No console errors or warnings
- [ ] Works on mobile (responsive)
- [ ] README updated (if needed)
- [ ] No breaking changes (or documented)

## 🚀 Major Changes

For substantial changes:
1. First, open an issue to discuss
2. Get feedback before implementing
3. Keep PR scope focused
4. Document breaking changes

## 📞 Questions?

- Check existing issues first
- Look at the README and comments
- Open a discussion issue if needed

## 🙏 Thank You

Your contributions make this project better for everyone!

---

**Happy coding! 🎉**
