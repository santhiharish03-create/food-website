# 🤝 Contributing to Food Maker

Thank you for your interest in contributing to Food Maker! This document provides guidelines and instructions for contributing to this project.

**Maintainer**: [Kranthi Kiran](https://github.com/kranthikiran885366)

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Guidelines](#development-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Guidelines](#issue-guidelines)
- [Style Guidelines](#style-guidelines)

## 📜 Code of Conduct

This project adheres to a code of conduct. By participating, you are expected to uphold this code:

- Be respectful and inclusive
- Use welcoming and inclusive language
- Be collaborative and constructive
- Focus on what is best for the community
- Show empathy towards other community members

## 🚀 Getting Started

### Prerequisites

- Basic knowledge of HTML, CSS, and JavaScript
- Git installed on your machine
- A modern web browser
- Text editor or IDE (VS Code recommended)

### Setting Up Development Environment

1. **Fork the repository**
   ```bash
   # Click the "Fork" button on GitHub
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/-food-recipe-website-html-css-js.git
   cd -food-recipe-website-html-css-js
   ```

3. **Set up upstream remote**
   ```bash
   git remote add upstream https://github.com/kranthikiran885366/-food-recipe-website-html-css-js.git
   ```

4. **Create a development branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

## 🛠️ How to Contribute

### Types of Contributions

We welcome various types of contributions:

- 🐛 **Bug fixes**
- ✨ **New features**
- 📚 **Documentation improvements**
- 🎨 **UI/UX enhancements**
- ⚡ **Performance optimizations**
- 🧪 **Testing improvements**
- 🔧 **Code refactoring**

### Before You Start

1. Check existing [issues](https://github.com/kranthikiran885366/-food-recipe-website-html-css-js/issues)
2. Look at [pull requests](https://github.com/kranthikiran885366/-food-recipe-website-html-css-js/pulls)
3. Create an issue for major changes
4. Comment on issues you'd like to work on

## 💻 Development Guidelines

### File Structure

```
food-maker/
├── css/           # Stylesheets for specific pages
├── js/            # JavaScript modules
├── images/        # Image assets
├── *.html         # HTML pages
├── styles.css     # Main stylesheet
└── script.js      # Main JavaScript
```

### Coding Standards

#### HTML
- Use semantic HTML5 elements
- Include proper meta tags
- Ensure accessibility (alt attributes, ARIA labels)
- Validate HTML markup

#### CSS
- Use consistent naming conventions (BEM methodology preferred)
- Write mobile-first responsive CSS
- Use CSS custom properties for theming
- Organize CSS logically (layout, components, utilities)

#### JavaScript
- Use ES6+ features
- Write clean, readable code
- Add comments for complex logic
- Handle errors gracefully
- Use consistent naming conventions

### Performance Guidelines

- Optimize images (WebP format preferred)
- Minimize HTTP requests
- Use efficient CSS selectors
- Implement lazy loading where appropriate
- Ensure fast loading times

## 🔄 Pull Request Process

### Before Submitting

1. **Update your branch**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Test your changes**
   - Test on multiple browsers
   - Verify responsive design
   - Check for console errors
   - Validate HTML/CSS

3. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat: add new menu item functionality"
   ```

### Commit Message Format

Use conventional commits format:

```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(menu): add search functionality to menu page
fix(gallery): resolve image loading issue on mobile
docs(readme): update installation instructions
style(css): improve button hover animations
```

### Submitting Pull Request

1. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Create Pull Request**
   - Use descriptive title
   - Fill out PR template
   - Link related issues
   - Add screenshots for UI changes

3. **PR Review Process**
   - Maintainer will review within 48 hours
   - Address feedback promptly
   - Keep PR updated with main branch

## 🐛 Issue Guidelines

### Reporting Bugs

Use the bug report template and include:

- **Description**: Clear description of the bug
- **Steps to Reproduce**: Detailed steps
- **Expected Behavior**: What should happen
- **Actual Behavior**: What actually happens
- **Environment**: Browser, OS, device
- **Screenshots**: If applicable

### Feature Requests

Use the feature request template and include:

- **Problem**: What problem does this solve?
- **Solution**: Proposed solution
- **Alternatives**: Alternative solutions considered
- **Additional Context**: Any other relevant information

## 🎨 Style Guidelines

### Design Principles

- **Consistency**: Maintain visual consistency
- **Accessibility**: Ensure WCAG 2.1 compliance
- **Performance**: Optimize for speed
- **Responsiveness**: Mobile-first approach
- **Usability**: Intuitive user experience

### Color Palette

```css
:root {
  --primary-color: #ff6b35;
  --secondary-color: #f7931e;
  --accent-color: #2c3e50;
  --text-color: #333;
  --background-color: #fff;
}
```

### Typography

- Use web-safe fonts
- Maintain readable font sizes
- Ensure proper contrast ratios
- Use consistent font weights

## 🧪 Testing

### Manual Testing Checklist

- [ ] All pages load correctly
- [ ] Navigation works properly
- [ ] Forms submit successfully
- [ ] Images display correctly
- [ ] Responsive design works
- [ ] Cross-browser compatibility
- [ ] Accessibility features work

### Browser Support

- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)

## 📞 Getting Help

- **GitHub Issues**: For bugs and feature requests
- **GitHub Discussions**: For questions and general discussion
- **Email**: kranthikiran885366@gmail.com

## 🏆 Recognition

Contributors will be recognized in:

- README.md contributors section
- Release notes
- Project documentation

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for contributing to Food Maker! 🍽️**

*Maintained with ❤️ by Kranthi Kiran*