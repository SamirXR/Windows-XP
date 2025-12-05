# Code Style Guide for Windows XP Resurrection

## JavaScript/TypeScript Conventions

### Naming
- **Variables**: camelCase (`windowElement`, `isMaximized`)
- **Functions**: camelCase (`openWindow`, `handleDragStart`)
- **Classes**: PascalCase (`WindowManager`, `MinesweeperGame`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_Z_INDEX`, `DEFAULT_WINDOW_WIDTH`)
- **DOM IDs**: kebab-case (`start-menu`, `taskbar-container`)

### Function Structure
```javascript
/**
 * Opens a new window with the specified application
 * @param {string} appId - The application identifier
 * @param {Object} options - Window configuration options
 * @returns {HTMLElement} The created window element
 */
function openWindow(appId, options = {}) {
  // Implementation
}
```

### Event Handlers
- Prefix with `handle`: `handleClick`, `handleDragMove`
- Use arrow functions for inline handlers
- Debounce/throttle high-frequency events
- Always clean up listeners on window close

### Async Operations
```javascript
async function generateAIResponse(prompt) {
  try {
    const response = await geminiAPI.generate(prompt);
    return response;
  } catch (error) {
    console.error('AI generation failed:', error);
    showErrorDialog('Failed to generate response');
  }
}
```

## CSS Conventions

### Organization
1. Layout properties (display, position, width, height)
2. Box model (margin, padding, border)
3. Visual properties (background, color, shadow)
4. Typography (font, text-align, line-height)
5. Transforms and animations

### Class Naming (BEM-inspired)
```css
.window { }
.window__title-bar { }
.window__content { }
.window--maximized { }
.window__button--close { }
```

### XP-Specific Patterns
```css
/* Authentic XP gradients */
.title-bar-active {
  background: linear-gradient(to bottom,
    #0997FF 0%,
    #0053EE 8%,
    #0050EE 40%,
    #06F 88%,
    #06F 93%,
    #003DD7 95%,
    #0031CE 100%
  );
}

/* 3D button effect */
.button-3d {
  border-top: 1px solid #FFFFFF;
  border-left: 1px solid #DFDFDF;
  border-right: 1px solid #404040;
  border-bottom: 1px solid #000000;
}
```

## HTML Structure

### Semantic Elements
- Use `<section>` for major app areas
- Use `<article>` for window content
- Use `<button>` for clickable controls
- Use proper heading hierarchy

### Window Template
```html
<div class="window" data-app-id="notepad">
  <div class="window__title-bar">
    <span class="window__title">Untitled - Notepad</span>
    <div class="window__controls">
      <button class="window__button window__button--minimize">_</button>
      <button class="window__button window__button--maximize">□</button>
      <button class="window__button window__button--close">×</button>
    </div>
  </div>
  <div class="window__content">
    <!-- App content -->
  </div>
</div>
```

## Project Architecture

### File Organization
- `index.html` - Main page structure
- `index.css` - All styles
- `index.js` - Main application logic
- `index.tsx` - TypeScript components

### Module Pattern
```javascript
const WindowManager = (() => {
  let windows = [];
  let maxZIndex = 1;
  
  return {
    create: (appId) => { },
    focus: (windowId) => { },
    close: (windowId) => { }
  };
})();
```

## Best Practices

### Performance
- Cache DOM queries in variables
- Use event delegation where possible
- Debounce resize/scroll handlers
- Lazy load heavy resources

### Error Handling
- Wrap API calls in try-catch
- Provide user-friendly error messages
- Log errors for debugging
- Gracefully degrade features

### Comments
- Explain WHY, not WHAT
- Document complex algorithms
- Add TODO for future improvements
- Include browser compatibility notes

### Testing Considerations
- Keep functions pure when possible
- Avoid tight coupling
- Use dependency injection
- Test edge cases (empty state, max windows, etc.)
