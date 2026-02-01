# Quick Start Guide - Modern Design System

## Installation

### NPM/Yarn
```bash
# If published as a package
npm install @your-org/modern-design-system
# or
yarn add @your-org/modern-design-system
```

### Direct Download
Download the source files and include them in your project.

## Basic Setup

### 1. Import the Design System

In your main SCSS file:

```scss
@use '@your-org/modern-design-system' as design;

// Or if using local files:
@use './path/to/modern-design-system/index' as design;
```

### 2. Set Up Theming

Add the theme attribute to your HTML:

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">  <!-- or "dark" or "auto" -->
<head>...</head>
<body>...</body>
</html>
```

### 3. Include in Build Process

Make sure your build process compiles the SCSS:

```bash
sass src/styles/main.scss dist/styles.css
```

## Usage Examples

### Basic Components

```html
<!-- Button -->
<button class="btn btn-primary">Primary Button</button>
<button class="btn btn-secondary btn-lg">Large Secondary</button>

<!-- Card -->
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p class="card-text">Card content goes here.</p>
  </div>
</div>

<!-- Form -->
<form>
  <div class="mb-3">
    <label for="email" class="form-label">Email</label>
    <input type="email" class="form-control" id="email">
  </div>
  <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

### Utility Classes

```html
<div class="p-4 bg-surface-default text-text-default rounded-lg shadow-md">
  Themed container with padding
</div>

<!-- Responsive utilities -->
<div class="p-4 md:p-6 lg:p-8">
  Responsive padding
</div>

<!-- Flex utilities -->
<div class="flex items-center justify-between">
  <span>Left</span>
  <span>Right</span>
</div>
```

### Customization

#### Override Component Tokens

```scss
// In your custom SCSS file
.custom-button {
  --button-primary-bg: #ff6b35;
  --button-primary-hover-bg: #e55a2b;
  --button-border-radius: 8px;
}
```

#### Extend Color Palette

```scss
// In your custom SCSS file
@use '@your-org/modern-design-system/tokens/foundations' as *;

// Add custom colors to the foundation
$extended-colors: map-merge($color-palette, (
  'accent-500': #ff6b35,
  'accent-600': #e55a2b
));

// Then use in your components
.accent-element {
  color: map-get($extended-colors, 'accent-500');
}
```

## Framework Integration

### React

```jsx
import './styles/main.scss'; // Import the compiled CSS

function App() {
  return (
    <div className="card">
      <div className="card-body">
        <button className="btn btn-primary">Click me</button>
      </div>
    </div>
  );
}
```

### Angular

```typescript
// In your component
@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss'] // Import in component or global styles
})
export class AppComponent {}
```

```scss
// In your component or global SCSS
@use '@your-org/modern-design-system' as design;

.my-component {
  @extend .card;
}
```

### Vue

```vue
<template>
  <div class="card">
    <div class="card-body">
      <button class="btn btn-primary">Click me</button>
    </div>
  </div>
</template>

<style lang="scss">
@use '@your-org/modern-design-system' as design;

// Component-specific styles
</style>
```

## Theming

### Switching Themes Dynamically

```javascript
// Change theme programmatically
document.documentElement.setAttribute('data-theme', 'dark');

// Or toggle between themes
function toggleTheme() {
  const currentTheme = document.documentElement.getAttribute('data-theme');
  const newTheme = currentTheme === 'light' ? 'dark' : 'light';
  document.documentElement.setAttribute('data-theme', newTheme);
}
```

### Custom Theme

Create a custom theme file:

```scss
// custom-theme.scss
@use '@your-org/modern-design-system/tokens/foundations' as *;

[data-theme="corporate"] {
  // Brand colors
  --brand-primary: #003366;
  --brand-primary-hover: #002244;
  --brand-secondary: #0066cc;
  
  // Surface colors
  --surface-default: #ffffff;
  --surface-subtle: #f8f9fa;
  
  // Text colors
  --text-default: #212529;
  --text-secondary: #6c757d;
}
```

Then include it after the main import:

```scss
@use '@your-org/modern-design-system' as design;
@use './custom-theme'; // Custom theme override
```

## Advanced Usage

### Using Functions and Mixins

```scss
@use '@your-org/modern-design-system/core/functions' as func;
@use '@your-org/modern-design-system/core/mixins' as mixin;

.custom-component {
  // Use token functions
  color: func.token('colors', 'primary-600');
  padding: func.spacing(4);
  
  // Use responsive mixins
  @include mixin.respond-to(md) {
    padding: func.spacing(6);
  }
  
  // Use utility mixins
  @include mixin.focus-style(func.token('colors', 'primary-500'));
}
```

### Creating New Components

Follow the existing pattern:

```scss
// components/custom-component.scss
@use '../core/mixins' as *;
@use '../core/functions' as *;
@use '../tokens/component-tokens' as tokens;
@use '../tokens/foundations' as *;
@use '../tokens/semantic' as *;

.custom-component {
  // Use component tokens
  padding: var(--custom-component-padding);
  background-color: var(--custom-component-bg);
  border-radius: var(--custom-component-border-radius);
  
  // Use mixins for common patterns
  @include transition(all);
  
  &:hover {
    transform: translateY(-2px);
  }
}
```

## Troubleshooting

### Components Don't Appear Styled

- Ensure you've imported the design system in your main SCSS file
- Check that your HTML has the correct `data-theme` attribute
- Verify your build process is compiling the SCSS correctly

### Theme Switching Not Working

- Make sure you're using the correct attribute: `data-theme="light|dark|auto"`
- Check that you haven't overridden the CSS custom properties elsewhere

### Build Issues

- Ensure you're using a recent version of Sass (1.30+)
- Check that all paths in `@use` statements are correct

## Performance Tips

- Only import what you need: `@use '@your-org/modern-design-system/components/button' as btn;`
- Use the production build with compression
- Leverage tree-shaking by importing individual components when possible
- Use utility classes judiciously to avoid bloated CSS

## Next Steps

1. Explore the component documentation
2. Customize the design tokens for your brand
3. Implement theme switching logic in your app
4. Create custom components using the provided patterns