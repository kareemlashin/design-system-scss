# Enterprise Design System

A scalable, themeable SCSS architecture using design tokens, following the 7-1 pattern and best practices from major design systems.

## Features

- ✅ **Token-driven architecture** - Consistent design language
- 🎨 **Themeable** - Light/dark mode support
- 📱 **Responsive** - Mobile-first approach
- ⚡ **Framework agnostic** - Works with React, Angular, Vue
- 🏗️ **Modular** - Easy to customize and extend
- ♿ **Accessible** - Built with accessibility in mind

## Quick Setup

### Install Dependencies

```bash
# If using a build system
npm install sass
```

### Import the Design System

```scss
// In your main SCSS file
@import 'path/to/design-system/scss/main.scss';
```

### Enable Theming

Add the theme attribute to your HTML tag:

```html
<!-- For light theme -->
<html data-theme="light">

<!-- For dark theme -->
<html data-theme="dark">

<!-- For automatic (follows system preference) -->
<html data-theme="auto">
```

## Usage Examples

### Buttons

```html
<button class="btn btn-primary">Primary Button</button>
<button class="btn btn-secondary btn-lg">Large Secondary Button</button>
<button class="btn btn-success btn-sm">Small Success Button</button>
```

### Cards

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p class="card-text">Content goes here...</p>
  </div>
  <div class="card-footer">
    Footer content
  </div>
</div>
```

### Forms

```html
<div class="mb-3">
  <label for="email" class="form-label">Email</label>
  <input type="email" class="form-control" id="email">
</div>

<select class="form-select">
  <option>Choose...</option>
  <option>Option 1</option>
  <option>Option 2</option>
</select>
```

### Utility Classes

```html
<div class="p-4 bg-primary text-inverse rounded-lg shadow-md">
  A themed, padded, and elevated container
</div>
```

## Building

Compile the SCSS to CSS:

```bash
# Compile once
sass scss/main.scss css/main.css

# Watch for changes
sass --watch scss/main.scss css/main.css

# Minified version
sass scss/main.scss css/main.css --style compressed
```

## Architecture

The design system follows the 7-1 pattern:

- `abstracts/` - Variables, mixins, functions, and design tokens
- `base/` - Reset, typography, and base styles
- `components/` - Individual component styles
- `layout/` - Grid, spacing, and layout utilities
- `pages/` - Page-specific styles
- `themes/` - Theme definitions and mode switching
- `utilities/` - Helper classes and overrides
- `main.scss` - Main entry point that imports everything

## Theming

The system supports dynamic theming through CSS custom properties. Themes are defined in the `themes/` directory and can be extended with additional brand themes.

## Customization

To customize the design system:

1. Modify the design tokens in `abstracts/tokens.scss`
2. Adjust theme values in `themes/` directory
3. Extend components in the `components/` directory
4. Add custom utilities in `utilities/` directory

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes following the 7-1 architecture
4. Submit a pull request

## License

MIT