# Enterprise Design System Documentation

## Overview

This design system provides a comprehensive, token-driven SCSS architecture that is fully scalable, themeable, and maintainable for large teams. It follows industry best practices used in major design systems like Material, IBM Carbon, and Salesforce Lightning.

## Architecture

### 7-1 Pattern Structure

```
scss/
├── abstracts/     # Variables, mixins, functions, tokens
├── base/          # Reset, typography, base styles
├── components/    # Reusable UI components
├── layout/        # Grid, spacing, structural elements
├── pages/         # Page-specific styles
├── themes/        # Light/dark mode definitions
├── utilities/     # Helper classes, overrides
└── main.scss      # Main entry point
```

### Design Tokens

Our design system uses a three-layer token architecture:

1. **Base Tokens**: Foundation values (colors, spacing units, typography scales)
2. **Semantic Tokens**: Contextual meanings (primary, secondary, success, danger)
3. **Component Tokens**: Component-specific values (button padding, card radius)

## Usage

### Installation

Include the main stylesheet in your project:

```scss
@import 'path/to/design-system/scss/main.scss';
```

### Theming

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

### Using Components

#### Buttons

```html
<button class="btn btn-primary">Primary Button</button>
<button class="btn btn-secondary">Secondary Button</button>
<button class="btn btn-success">Success Button</button>
<button class="btn btn-danger">Danger Button</button>
```

Button sizes:
```html
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Medium (default)</button>
<button class="btn btn-primary btn-lg">Large</button>
```

#### Cards

```html
<div class="card">
  <div class="card-header">
    <h3 class="card-title">Card Title</h3>
  </div>
  <div class="card-body">
    <p class="card-text">Card content goes here.</p>
  </div>
  <div class="card-footer">
    Card footer
  </div>
</div>
```

#### Forms

```html
<div class="mb-3">
  <label for="email" class="form-label">Email address</label>
  <input type="email" class="form-control" id="email" placeholder="name@example.com">
</div>

<div class="mb-3">
  <label for="password" class="form-label">Password</label>
  <input type="password" class="form-control" id="password" placeholder="Password">
</div>

<div class="mb-3">
  <select class="form-select">
    <option selected>Open this select menu</option>
    <option value="1">One</option>
    <option value="2">Two</option>
    <option value="3">Three</option>
  </select>
</div>
```

### Utility Classes

The system provides extensive utility classes:

#### Spacing
- `m-*`, `mt-*`, `mr-*`, `mb-*`, `ml-*`, `mx-*`, `my-*` (margin)
- `p-*`, `pt-*`, `pr-*`, `pb-*`, `pl-*`, `px-*`, `py-*` (padding)
- Values: 0, 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 56, 64

#### Colors
- `text-*` for text colors
- `bg-*` for background colors
- `border-*` for border colors
- Available colors: primary, secondary, success, warning, danger, neutral, and more

#### Sizing
- `w-*` and `h-*` for width and height
- `w-screen`, `h-screen` for full viewport dimensions

#### Flexbox
- `d-flex`, `d-inline-flex` for display
- `flex-row`, `flex-col` for direction
- `items-center`, `justify-center` for alignment

### Responsive Utilities

All utility classes have responsive variants:

```html
<div class="p-4 md:p-6 lg:p-8">
  Responsive padding
</div>

<div class="flex-col md:flex-row">
  Responsive flex direction
</div>
```

## Customization

### Extending Tokens

To add custom tokens, extend the `$tokens` map in `abstracts/tokens.scss`:

```scss
$custom-colors: (
  'brand-accent': #ff6b35,
  'brand-accent-hover': #e55a2b
);

$tokens: map-merge($tokens, (
  'colors': map-merge(map-get($tokens, 'colors'), $custom-colors)
));
```

### Creating New Components

Follow the component structure in the `components/` directory:

1. Create a new SCSS file in `components/`
2. Use design tokens for consistent styling
3. Implement theme awareness with CSS custom properties
4. Add responsive behavior with mixins

## Best Practices

1. **Always use tokens**: Reference design tokens instead of hardcoded values
2. **Theme awareness**: Ensure components work in both light and dark modes
3. **Accessibility**: Include focus states and semantic HTML
4. **Performance**: Use utility classes judiciously to avoid bloated CSS
5. **Consistency**: Follow the established patterns for new components

## Framework Compatibility

This design system works with all major frontend frameworks:

### React
```jsx
import '../path/to/design-system/css/main.css';

function MyComponent() {
  return <button className="btn btn-primary">Click me</button>;
}
```

### Angular
```typescript
// In angular.json or component
styles: ['../path/to/design-system/css/main.css']

// In template
<button class="btn btn-primary">Click me</button>
```

### Vue
```vue
<style src="../path/to/design-system/css/main.css"></style>

<template>
  <button class="btn btn-primary">Click me</button>
</template>
```

## Build Process

To compile the SCSS to CSS:

```bash
sass scss/main.scss css/main.css
```

For development with watching:

```bash
sass --watch scss/main.scss css/main.css
```

## Contributing

1. Follow the 7-1 architecture pattern
2. Use design tokens consistently
3. Maintain theme compatibility
4. Write accessible components
5. Document new components and utilities