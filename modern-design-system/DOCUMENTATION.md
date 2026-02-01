# Modern Enterprise Design System

## Overview

This design system implements a modern SCSS architecture using the latest 2025 best practices with `@use`/`@forward`, hybrid token system (SCSS + CSS variables), and advanced theming capabilities. It's designed for scalability, maintainability, and compatibility with modern frameworks like Angular, React, and Vue.

## Architecture

### Directory Structure

```
modern-design-system/
├── tokens/
│   ├── foundations.scss     # Foundation tokens (raw values)
│   ├── semantic.scss       # Semantic tokens (contextual meanings)
│   └── component-tokens.scss # Component-specific tokens
├── themes/
│   ├── light-theme.scss    # Light theme definitions
│   ├── dark-theme.scss     # Dark theme definitions
│   └── theme-utilities.scss # Theme utilities
├── core/
│   ├── functions.scss      # Token and utility functions
│   ├── mixins.scss         # Reusable mixins
│   └── variables.scss      # CSS custom properties
├── components/
│   ├── button.scss         # Button component
│   ├── card.scss           # Card component
│   ├── input.scss          # Input component
│   └── modal.scss          # Modal component
├── utilities/              # Utility classes (coming soon)
├── frameworks/
│   ├── angular.scss        # Angular-specific styles
│   ├── react.scss          # React-specific styles
│   └── vue.scss            # Vue-specific styles
└── index.scss              # Main entry point
```

### Modern SCSS Patterns

This design system uses modern SCSS patterns:

- **`@use` and `@forward`**: Replaces deprecated `@import` for better namespace management
- **Namespaced imports**: All imports are namespaced to prevent conflicts
- **Module exports**: Components and utilities are exported via `@forward`

## Token System

### Hybrid Token Architecture

The system implements a hybrid token system combining SCSS maps and CSS custom properties:

1. **Foundation Tokens**: Raw values stored in SCSS maps
2. **Semantic Tokens**: Contextual meanings mapped to foundation tokens
3. **Component Tokens**: Component-specific values with CSS variable mapping
4. **CSS Custom Properties**: Runtime themable values

### Using Tokens

```scss
@use 'tokens/foundations' as *;
@use 'core/functions' as *;

.my-component {
  // Using SCSS tokens
  color: token('colors', 'primary-600');
  
  // Using CSS custom properties for runtime theming
  background-color: var(--surface-default);
  
  // Using component tokens
  padding: var(--button-padding-y-md) var(--button-padding-x-md);
}
```

## Theming

### Theme Switching

The system supports three theme modes:

1. **Light Theme** (default):
```html
<html data-theme="light">
```

2. **Dark Theme**:
```html
<html data-theme="dark">
```

3. **Auto Theme** (follows system preference):
```html
<html data-theme="auto">
```

### Custom Themes

To create custom themes, extend the theme files:

```scss
// custom-theme.scss
@use 'tokens/foundations' as *;

[data-theme="custom"] {
  --brand-primary: #ff6b35;
  --brand-primary-hover: #e55a2b;
  --surface-default: #f8f9fa;
  --text-default: #212529;
}
```

## Components

### Button Component

```html
<button class="btn btn-primary">Primary Button</button>
<button class="btn btn-secondary btn-lg">Large Secondary</button>
<button class="btn btn-success btn-sm">Small Success</button>
```

### Card Component

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p class="card-text">Card content</p>
  </div>
  <div class="card-footer">Footer</div>
</div>
```

### Form Components

```html
<input type="text" class="form-control" placeholder="Text input">
<select class="form-select">
  <option>Select option</option>
</select>
<div class="form-check">
  <input type="checkbox" class="form-check-input">
  <label class="form-check-label">Checkbox</label>
</div>
```

## Framework Integration

### Angular

Import in your `styles.scss`:

```scss
@use '@design-system/index' as design;

// Use Angular-specific classes
.angular-button {
  @extend .btn;
}
```

### React

Import in your component or global styles:

```scss
@use 'path/to/design-system/index' as design;

// Use with CSS Modules, styled-components, or vanilla CSS
```

### Vue

Import in your main SCSS file:

```scss
@use 'path/to/design-system/index' as design;

// Use with scoped styles or global styles
```

## Utilities

The system provides extensive utility classes:

### Spacing
- `m-*`, `p-*` with values from the spacing scale
- Responsive variants: `md:m-4`, `lg:p-6`

### Colors
- `text-*`, `bg-*`, `border-*` with semantic color names

### Layout
- Flexbox: `flex`, `items-center`, `justify-between`
- Grid: `grid`, `grid-cols-3`, `gap-4`
- Display: `block`, `hidden`, `inline-flex`

## Customization

### Extending Tokens

To add custom tokens:

```scss
// custom-tokens.scss
@use 'tokens/foundations' as *;

$custom-colors: (
  'brand-accent': #ff6b35,
  'brand-accent-hover': #e55a2b
);

$foundation-tokens: map-merge($foundation-tokens, (
  'colors': map-merge(map-get($foundation-tokens, 'colors'), $custom-colors)
));
```

### Component Customization

Components can be customized using CSS custom properties:

```scss
.my-custom-button {
  --button-primary-bg: #ff6b35;
  --button-primary-hover-bg: #e55a2b;
  --button-border-radius: 8px;
}
```

## Build Process

### Compiling SCSS

```bash
# Single compilation
sass modern-design-system/index.scss dist/main.css

# Watch mode
sass --watch modern-design-system/index.scss dist/main.css

# Production (compressed)
sass modern-design-system/index.scss dist/main.css --style compressed
```

### Module Bundling

The design system can be bundled with your application using any modern bundler (Webpack, Vite, Rollup, etc.).

## Best Practices

1. **Use tokens consistently**: Always reference tokens instead of hardcoded values
2. **Theme awareness**: Ensure components work in both light and dark modes
3. **Accessibility**: Include focus states and semantic HTML
4. **Performance**: Use utility classes judiciously to avoid bloated CSS
5. **Consistency**: Follow the established patterns for new components

## Migration Guide

### From Legacy Systems

To migrate from older design systems:

1. Replace `@import` statements with `@use`
2. Update token references to use the new function names
3. Convert hardcoded values to use tokens
4. Update theme switching to use the new `data-theme` attributes

### Version Updates

The system follows semantic versioning. Breaking changes will increment the major version.

## Contributing

1. Follow the 7-1 architecture pattern
2. Use `@use`/`@forward` instead of `@import`
3. Maintain token consistency
4. Ensure theme compatibility
5. Write accessible components
6. Document new features

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13.1+
- Edge 80+
- Opera 67+

## License

MIT