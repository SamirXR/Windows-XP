# Post-Generate Hook: Code Quality & Optimization

## Purpose
This hook runs automatically after Kiro generates code to ensure quality, consistency, and optimization of the Windows XP Resurrection project.

---

## Stage 1: Code Formatting & Style

### JavaScript/TypeScript Formatting
```javascript
// Apply consistent formatting
- Indentation: 2 spaces (no tabs)
- Semicolons: Always use
- Quotes: Single quotes for strings (except JSON)
- Line length: Max 100 characters
- Trailing commas: Use in multi-line objects/arrays
```

### Actions Performed:
1. **Normalize indentation** across all JS/TS files
2. **Add semicolons** where missing
3. **Convert var to const/let** based on reassignment
4. **Sort imports** alphabetically
5. **Remove unused imports** and variables
6. **Add missing JSDoc comments** to public functions

### Example Transformation:
**Before:**
```javascript
function openWindow(id,title,w,h){
var win=document.createElement("div")
win.className="window"
win.style.width=w+"px"
return win
}
```

**After:**
```javascript
/**
 * Creates and opens a new window element
 * @param {string} id - Application identifier
 * @param {string} title - Window title text
 * @param {number} w - Window width in pixels
 * @param {number} h - Window height in pixels
 * @returns {HTMLElement} The created window element
 */
function openWindow(id, title, w, h) {
  const win = document.createElement('div');
  win.className = 'window';
  win.style.width = `${w}px`;
  win.style.height = `${h}px`;
  return win;
}
```

---

## Stage 2: Performance Optimization

### Event Listener Optimization
```javascript
// BEFORE: Individual listeners (memory intensive)
cells.forEach(cell => {
  cell.addEventListener('click', handleClick);
});

// AFTER: Event delegation (efficient)
gridContainer.addEventListener('click', (e) => {
  const cell = e.target.closest('.cell');
  if (cell) handleClick(cell);
});
```

### Actions Performed:
1. **Convert to event delegation** where multiple elements share handlers
2. **Debounce high-frequency events** (resize, scroll, input)
3. **Throttle animation frames** (drag, draw)
4. **Cache DOM queries** that repeat
5. **Lazy load heavy resources** (images, videos, iframes)

### Debounce/Throttle Implementation:
```javascript
// Add utility functions if not present
function debounce(func, wait) {
  let timeout;
  return function executedFunction(...args) {
    const later = () => {
      clearTimeout(timeout);
      func(...args);
    };
    clearTimeout(timeout);
    timeout = setTimeout(later, wait);
  };
}

function throttle(func, limit) {
  let inThrottle;
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}

// Apply to resize handlers
window.addEventListener('resize', debounce(() => {
  adjustCanvasSize();
}, 250));

// Apply to drag handlers
const handleDrag = throttle((e) => {
  updatePosition(e.clientX, e.clientY);
}, 16); // ~60fps
```

---

## Stage 3: CSS Optimization

### Consolidate Repeated Values
```css
/* BEFORE: Repeated gradient definitions */
.title-bar-active {
  background: linear-gradient(to bottom, #0997FF 0%, #0053EE 8%, ...);
}
.another-element {
  background: linear-gradient(to bottom, #0997FF 0%, #0053EE 8%, ...);
}

/* AFTER: CSS variables */
:root {
  --gradient-title-active: linear-gradient(to bottom, 
    #0997FF 0%, #0053EE 8%, #0050EE 40%, #06F 88%, 
    #06F 93%, #003DD7 95%, #0031CE 100%);
  --gradient-title-inactive: linear-gradient(to bottom, 
    #7A96DF 0%, #5A76DF 100%);
  --color-xp-blue: #0054E3;
  --color-taskbar: #1F52C0;
}

.title-bar-active {
  background: var(--gradient-title-active);
}
```

### Actions Performed:
1. **Extract color values** to CSS variables
2. **Remove duplicate selectors** and combine rules
3. **Optimize selector specificity** (avoid !important)
4. **Group related properties** (layout → box model → visual)
5. **Remove unused CSS** rules
6. **Minify vendor prefixes** where unnecessary

---

## Stage 4: Error Handling Enhancement

### Wrap Async Functions
```javascript
// BEFORE: No error handling
async function generateStory() {
  const result = await gemini.generate(prompt);
  textarea.value = result;
}

// AFTER: Comprehensive error handling
async function generateStory() {
  try {
    showLoadingIndicator();
    const result = await gemini.generate(prompt);
    textarea.value = result;
  } catch (error) {
    console.error('Story generation failed:', error);
    
    if (error.message.includes('API key')) {
      showDialog('Configuration Error', 'Please set your Gemini API key.');
    } else if (error.message.includes('quota')) {
      showDialog('Quota Exceeded', 'API quota reached. Try again later.');
    } else {
      showDialog('Error', `Failed to generate story: ${error.message}`);
    }
    
    textarea.value = ''; // Clear loading text
  } finally {
    hideLoadingIndicator();
  }
}
```

### Actions Performed:
1. **Add try-catch** to all async functions
2. **Implement specific error messages** for common failures
3. **Add finally blocks** for cleanup (hide spinners, reset state)
4. **Log errors** to console with context
5. **Prevent silent failures** (always notify user)

---

## Stage 5: Accessibility Improvements

### Add ARIA Labels
```html
<!-- BEFORE -->
<button class="close-btn">×</button>

<!-- AFTER -->
<button class="close-btn" aria-label="Close window" title="Close">×</button>
```

### Actions Performed:
1. **Add aria-label** to icon-only buttons
2. **Add alt text** to all images
3. **Ensure keyboard navigation** (tabindex where needed)
4. **Add focus indicators** to interactive elements
5. **Use semantic HTML** (nav, main, section vs div)
6. **Add role attributes** to custom widgets

### Focus Management:
```javascript
// Ensure focus moves to window when opened
function openWindow(appId) {
  const win = createWindow(appId);
  win.setAttribute('tabindex', '-1');
  win.focus();
  
  // Trap focus within modal windows
  trapFocus(win);
}

function trapFocus(element) {
  const focusableElements = element.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const firstFocusable = focusableElements[0];
  const lastFocusable = focusableElements[focusableElements.length - 1];
  
  element.addEventListener('keydown', (e) => {
    if (e.key === 'Tab') {
      if (e.shiftKey && document.activeElement === firstFocusable) {
        lastFocusable.focus();
        e.preventDefault();
      } else if (!e.shiftKey && document.activeElement === lastFocusable) {
        firstFocusable.focus();
        e.preventDefault();
      }
    }
  });
}
```

---

## Stage 6: Code Organization

### Module Pattern Enforcement
```javascript
// BEFORE: Global variables
let windows = [];
let maxZIndex = 1000;

function createWindow() { ... }
function closeWindow() { ... }

// AFTER: Encapsulated module
const WindowManager = (() => {
  // Private variables
  let windows = [];
  let maxZIndex = 1000;
  
  // Private methods
  function updateZIndex(win) {
    win.style.zIndex = ++maxZIndex;
  }
  
  // Public API
  return {
    create(appId, title, content) {
      const win = buildWindow(appId, title, content);
      windows.push(win);
      return win;
    },
    
    close(appId) {
      const win = windows.find(w => w.dataset.appId === appId);
      if (win) {
        win.remove();
        windows = windows.filter(w => w !== win);
      }
    },
    
    getAll() {
      return [...windows]; // Return copy
    }
  };
})();
```

### Actions Performed:
1. **Wrap globals** in IIFE or modules
2. **Group related functions** into objects/classes
3. **Separate concerns** (UI logic vs data logic)
4. **Extract magic numbers** to named constants
5. **Create utility modules** for shared functions

---

## Stage 7: Security Enhancements

### XSS Prevention
```javascript
// BEFORE: Direct HTML injection
element.innerHTML = userInput;

// AFTER: Sanitized text insertion
element.textContent = userInput;

// OR: Escape HTML if innerHTML needed
function escapeHTML(str) {
  const div = document.createElement('div');
  div.textContent = str;
  return div.innerHTML;
}
element.innerHTML = escapeHTML(userInput);
```

### API Key Protection
```javascript
// BEFORE: Hardcoded key
const API_KEY = 'AIzaSyC...';

// AFTER: Environment variable
const API_KEY = import.meta.env.VITE_GEMINI_API_KEY || '';

if (!API_KEY) {
  console.warn('Gemini API key not configured');
  showDialog('Setup Required', 'Please configure your API key in settings.');
}
```

### Actions Performed:
1. **Replace innerHTML with textContent** for user input
2. **Sanitize URLs** in iframes and links
3. **Move API keys** to environment variables
4. **Add CSP headers** (Content Security Policy)
5. **Validate input** before processing

---

## Stage 8: Documentation Generation

### Auto-Generate Comments
```javascript
/**
 * Manages the Windows XP desktop environment
 * @class WindowManager
 */
const WindowManager = {
  /**
   * Creates a new window instance
   * @param {string} appId - Unique application identifier
   * @param {string} title - Window title bar text
   * @param {HTMLElement|string} content - Window body content
   * @param {Object} options - Configuration options
   * @param {number} options.width - Window width in pixels (default: 600)
   * @param {number} options.height - Window height in pixels (default: 400)
   * @param {boolean} options.resizable - Whether window can be resized (default: true)
   * @returns {HTMLElement} The created window element
   * @throws {Error} If appId is not provided
   * @example
   * const win = WindowManager.create('notepad', 'Notepad', '<textarea></textarea>', {
   *   width: 800,
   *   height: 600
   * });
   */
  create(appId, title, content, options = {}) {
    // Implementation
  }
};
```

### Actions Performed:
1. **Add JSDoc** to all public functions
2. **Document parameters** with types
3. **Add usage examples** for complex functions
4. **Note side effects** and mutations
5. **Document return values** and exceptions

---

## Stage 9: Testing Preparation

### Add Test Hooks
```javascript
// Add data attributes for testing
function createWindow(appId) {
  const win = document.createElement('div');
  win.dataset.testid = `window-${appId}`;
  win.dataset.appId = appId;
  return win;
}

// Export for testing
if (typeof module !== 'undefined' && module.exports) {
  module.exports = { WindowManager, GeminiService };
}
```

### Actions Performed:
1. **Add data-testid** attributes to key elements
2. **Export functions** for unit testing
3. **Make functions pure** where possible (easier to test)
4. **Add assertion comments** for expected behavior
5. **Create test fixtures** (mock data)

---

## Stage 10: Final Validation

### Syntax Checks
- ✅ All JavaScript/TypeScript parses without errors
- ✅ All CSS is valid (no typos, correct values)
- ✅ All HTML is well-formed (closed tags, valid attributes)

### Dependency Checks
- ✅ All imports resolve correctly
- ✅ External CDN URLs are accessible
- ✅ API endpoints are valid

### Best Practice Checks
- ✅ No console.log in production code (use console.error/warn only)
- ✅ No alert() calls (use custom dialog)
- ✅ No synchronous XHR (use fetch/async)
- ✅ Event listeners have cleanup on window close

### Performance Checks
- ✅ No memory leaks (listeners removed, intervals cleared)
- ✅ Images optimized (<500KB each)
- ✅ Code bundle size <1MB total
- ✅ Lighthouse performance score >80

---

## Output Summary

After running this hook, you'll see a report like:

```
✅ Post-Generate Hook Completed Successfully

📋 Summary:
  - 45 code style issues fixed
  - 12 performance optimizations applied
  - 8 CSS variables extracted
  - 23 error handlers added
  - 15 accessibility improvements
  - 34 JSDoc comments generated
  - 0 syntax errors found

⚡ Performance Improvements:
  - Reduced event listeners: 127 → 18 (85% reduction)
  - Code size: 124KB → 98KB (21% reduction)
  - CSS size: 45KB → 32KB (28% reduction)

♿ Accessibility:
  - Added 15 ARIA labels
  - Added 8 keyboard shortcuts
  - Improved focus management in 6 components

🔒 Security:
  - Fixed 3 XSS vulnerabilities
  - Moved 2 API keys to env variables
  - Sanitized 12 user input points

📝 Documentation:
  - 34 new JSDoc comments
  - 12 inline code explanations
  - 5 complex algorithm descriptions

✨ Ready for production deployment!
```

---

## Manual Review Checklist

After auto-optimization, manually verify:

- [ ] Visual appearance matches Windows XP screenshots
- [ ] All AI features work with real API keys
- [ ] Window dragging feels smooth (60fps)
- [ ] Mobile layout degrades gracefully
- [ ] Error messages are user-friendly
- [ ] Loading states show appropriate feedback
- [ ] Keyboard navigation works throughout
- [ ] No browser console errors on load

---

## Rollback Procedure

If post-generation optimizations cause issues:

```bash
# Revert to pre-hook state
git checkout HEAD~1 .

# Or restore specific file
git checkout HEAD~1 index.js
```

The hook creates automatic backups in `.kiro/backups/` before making changes.

---

**Hook execution time: ~2-5 seconds**
**Last updated: 2025-12-06**
