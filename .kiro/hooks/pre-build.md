# Pre-Build Hook: Validation & Environment Setup

## Purpose
This hook runs before building Windows XP Resurrection to ensure all dependencies, files, and configurations are correct. Prevents build failures by catching issues early.

---

## Stage 1: Environment Detection

### Check Node.js Environment
```bash
✓ Node.js version: 18.x or higher
✓ npm version: 9.x or higher
✓ Operating system: Windows/Mac/Linux
```

### Check Browser Compatibility
```javascript
// Verify required browser APIs are available
const requiredAPIs = [
  'fetch',
  'Promise',
  'async/await',
  'Canvas API',
  'LocalStorage',
  'ES6 Modules'
];

// Check if running in supported browser
const isChrome = navigator.userAgent.includes('Chrome');
const isFirefox = navigator.userAgent.includes('Firefox');
const isSafari = navigator.userAgent.includes('Safari');

if (!isChrome && !isFirefox && !isSafari) {
  console.warn('Browser may not be fully supported');
}
```

---

## Stage 2: File Structure Validation

### Required Files Checklist
```
✅ Checking project structure...

📁 Root Files:
  ✓ index.html          (Main HTML entry point)
  ✓ index.css           (All styling)
  ✓ index.js            (Main JavaScript)
  ✓ index.tsx           (TypeScript components)
  ✓ metadata.json       (Project metadata)
  ✓ README.md           (Documentation)
  ✓ DEVPOST.md          (Hackathon submission)
  ✓ LICENSE             (MIT License)

📁 .kiro/ Directory:
  ✓ .kiro/specs/windows-xp-ui.md
  ✓ .kiro/hooks/pre-build.md
  ✓ .kiro/hooks/post-generate.md
  ✓ .kiro/steering/ui-design-principles.md
  ✓ .kiro/steering/code-style-guide.md

All required files present ✨
```

### File Content Validation
```javascript
// Check critical file sizes
const fileSizeChecks = {
  'index.html': { min: 1000, max: 500000 },    // 1KB - 500KB
  'index.css': { min: 5000, max: 1000000 },    // 5KB - 1MB
  'index.js': { min: 10000, max: 5000000 }     // 10KB - 5MB
};

// Verify files are not empty or corrupted
for (const [file, limits] of Object.entries(fileSizeChecks)) {
  const size = getFileSize(file);
  if (size < limits.min) {
    throw new Error(`${file} is too small (${size} bytes). May be corrupted.`);
  }
  if (size > limits.max) {
    console.warn(`${file} is large (${size} bytes). Consider optimization.`);
  }
}
```

---

## Stage 3: Dependency Validation

### NPM Package Checks
```json
{
  "dependencies": {
    "@google/generative-ai": "^0.7.0",
    "@tailwindcss/browser": "^4.1.3"
  }
}
```

### Validation Steps:
```bash
✓ Checking package.json exists
✓ Validating @google/generative-ai version (0.7.0)
✓ Validating @tailwindcss/browser version (4.1.3)
✓ Checking for security vulnerabilities (npm audit)
✓ Verifying all packages installed correctly
```

### Import Resolution Check
```javascript
// Verify all imports can be resolved
try {
  await import('@google/generative-ai');
  console.log('✓ Gemini AI package loaded');
} catch (error) {
  throw new Error('Failed to load @google/generative-ai. Run: npm install');
}

try {
  await import('@tailwindcss/browser');
  console.log('✓ Tailwind CSS package loaded');
} catch (error) {
  throw new Error('Failed to load @tailwindcss/browser. Run: npm install');
}
```

---

## Stage 4: External Resource Validation

### CDN & API Availability
```javascript
const externalResources = [
  {
    name: 'YouTube IFrame API',
    url: 'https://www.youtube.com/iframe_api',
    critical: true
  },
  {
    name: 'js-dos Emulator',
    url: 'https://js-dos.com/6.22/current/emulators/dosbox.html',
    critical: false
  },
  {
    name: 'Google Cloud Storage (Icons)',
    url: 'https://storage.googleapis.com/...',
    critical: true
  },
  {
    name: 'Web Archive (1999 Google)',
    url: 'https://web.archive.org/web/19990128222219/http://www.google.com/',
    critical: false
  }
];

// Test each resource
for (const resource of externalResources) {
  try {
    const response = await fetch(resource.url, { method: 'HEAD' });
    if (response.ok) {
      console.log(`✓ ${resource.name} accessible`);
    } else {
      throw new Error(`HTTP ${response.status}`);
    }
  } catch (error) {
    if (resource.critical) {
      throw new Error(`❌ Critical resource unavailable: ${resource.name}`);
    } else {
      console.warn(`⚠️  Optional resource unavailable: ${resource.name}`);
    }
  }
}
```

### Asset Path Verification
```javascript
// Check all image/icon paths resolve
const assetPaths = [
  'assets/icons/notepad.png',
  'assets/icons/paint.png',
  'assets/icons/minesweeper.png',
  'assets/icons/chrome.png',
  'assets/icons/mediaplayer.png',
  'assets/wallpapers/bliss.jpg',
  'assets/icons/start-button.svg'
];

for (const path of assetPaths) {
  if (!fileExists(path)) {
    console.warn(`⚠️  Asset not found: ${path}`);
  }
}
```

---

## Stage 5: Code Quality Checks

### JavaScript/TypeScript Syntax Validation
```bash
✓ Running ESLint...
  - 0 errors
  - 3 warnings (unused variables)
  
✓ Running TypeScript compiler check...
  - No type errors found
  
✓ Checking for console.log statements...
  - 5 found (will be removed in production build)
```

### CSS Syntax Validation
```bash
✓ Parsing index.css...
  - No syntax errors
  - 234 rules
  - 45 unique colors
  - 12 gradient definitions
  
✓ Checking for unused selectors...
  - 3 unused rules found (safe to remove)
```

### HTML Validation
```bash
✓ Validating index.html...
  - Well-formed HTML5
  - All tags properly closed
  - Valid DOCTYPE
  - No deprecated attributes
```

---

## Stage 6: Security Checks

### API Key Detection
```javascript
// Scan for hardcoded API keys (security risk)
const securityPatterns = [
  /AIza[0-9A-Za-z-_]{35}/,           // Google API keys
  /sk-[a-zA-Z0-9]{48}/,              // OpenAI keys
  /xox[baprs]-[0-9a-zA-Z-]+/         // Slack tokens
];

const files = ['index.js', 'index.tsx'];

for (const file of files) {
  const content = readFile(file);
  
  for (const pattern of securityPatterns) {
    if (pattern.test(content)) {
      throw new Error(`
        ❌ SECURITY ISSUE: Hardcoded API key detected in ${file}
        
        Fix: Move API keys to environment variables
        
        Example:
        // BAD
        const API_KEY = 'AIzaSyC...';
        
        // GOOD
        const API_KEY = import.meta.env.VITE_GEMINI_API_KEY;
      `);
    }
  }
}

console.log('✓ No hardcoded API keys found');
```

### XSS Vulnerability Scan
```javascript
// Check for dangerous innerHTML usage
const dangerousPatterns = [
  /\.innerHTML\s*=\s*[^'"]/,         // Direct innerHTML assignment
  /eval\(/,                          // eval() usage
  /document\.write\(/                // document.write()
];

for (const pattern of dangerousPatterns) {
  if (pattern.test(codeContent)) {
    console.warn(`⚠️  Potential XSS risk detected. Review code carefully.`);
  }
}
```

---

## Stage 7: Performance Baseline

### Bundle Size Analysis
```bash
📦 Analyzing bundle sizes...

JavaScript:
  index.js:      98 KB (gzipped: 32 KB)
  index.tsx:     45 KB (gzipped: 15 KB)
  Total JS:     143 KB (gzipped: 47 KB) ✓ Under 200KB

CSS:
  index.css:     67 KB (gzipped: 12 KB) ✓ Under 100KB

HTML:
  index.html:    12 KB (gzipped: 4 KB)

Total Bundle:  222 KB (gzipped: 63 KB) ✓ PASS
Recommended:   < 500 KB total
```

### Image Optimization Check
```bash
🖼️ Checking image assets...

  bliss.jpg:          245 KB ✓
  notepad-icon.png:   3 KB ✓
  paint-icon.png:     4 KB ✓
  
  Total images:       252 KB ✓ Under 500KB
  
⚠️  Recommendation: Consider WebP format for 30% size reduction
```

---

## Stage 8: Configuration Validation

### Environment Variables
```bash
🔧 Checking environment configuration...

Required:
  ✓ GEMINI_API_KEY          (set in .env)
  
Optional:
  ⚠️  YOUTUBE_API_KEY        (not set, using default)
  ⚠️  CHATGPT_API_KEY        (not set, feature disabled)
  
Note: Create .env file with:
  GEMINI_API_KEY=your_key_here
  YOUTUBE_API_KEY=your_key_here
```

### Build Configuration
```javascript
// Verify build config exists
const buildConfig = {
  target: 'es2020',
  outDir: 'dist',
  minify: process.env.NODE_ENV === 'production',
  sourcemap: process.env.NODE_ENV === 'development'
};

console.log('✓ Build configuration valid');
```

---

## Stage 9: Browser Feature Detection

### Required Features
```javascript
const requiredFeatures = {
  'Canvas API': typeof HTMLCanvasElement !== 'undefined',
  'Fetch API': typeof fetch !== 'undefined',
  'LocalStorage': typeof localStorage !== 'undefined',
  'ES6 Modules': typeof Symbol !== 'undefined',
  'Async/Await': (async () => {})().constructor.name === 'Promise',
  'ResizeObserver': typeof ResizeObserver !== 'undefined'
};

for (const [feature, supported] of Object.entries(requiredFeatures)) {
  if (!supported) {
    throw new Error(`❌ Required feature not supported: ${feature}`);
  }
  console.log(`✓ ${feature} supported`);
}
```

---

## Stage 10: Git Repository Checks

### Verify .kiro Directory Not Gitignored
```bash
✓ Checking .gitignore...

# Should NOT contain:
  ❌ .kiro/           # This would disqualify submission!
  ❌ .kiro/**
  
# Should contain:
  ✓ node_modules/
  ✓ .env
  ✓ dist/
  
✅ .kiro directory will be committed (required for hackathon)
```

### Commit Status
```bash
git status

Untracked files:
  .kiro/specs/windows-xp-ui.md
  .kiro/hooks/pre-build.md
  .kiro/hooks/post-generate.md
  .kiro/steering/ui-design-principles.md
  
⚠️  Remember to commit .kiro directory before submission!
  
  git add .kiro
  git commit -m "Add Kiro configuration for Kiroween hackathon"
```

---

## Error Handling & Reporting

### If Checks Fail
```
❌ Pre-Build Validation Failed

Issues Found:
  1. Missing file: index.tsx
     → Solution: Create the file or remove from build config
  
  2. Dependency version mismatch: @google/generative-ai
     → Expected: ^0.7.0
     → Found: 0.6.5
     → Solution: npm install @google/generative-ai@^0.7.0
  
  3. Hardcoded API key in index.js:245
     → Solution: Move to environment variable
  
  4. .kiro/ directory in .gitignore
     → Solution: Remove from .gitignore (required for submission)

❌ Build aborted. Fix the above issues and try again.
```

### Success Output
```
✅ Pre-Build Validation Complete

🎉 All checks passed!

Summary:
  ✓ 8 files validated
  ✓ 2 dependencies installed
  ✓ 4 external resources accessible
  ✓ 0 syntax errors
  ✓ 0 security issues
  ✓ Bundle size: 222 KB (under limit)
  ✓ .kiro directory ready for submission

🚀 Ready to build!

Next steps:
  1. Review any warnings above
  2. Test application locally: npm run dev
  3. Commit .kiro directory: git add .kiro && git commit
  4. Build for production: npm run build
  
Estimated build time: 15-30 seconds
```

---

## Automatic Fixes

### Auto-Fixable Issues
```javascript
// The hook can automatically fix these issues:
const autoFixes = [
  'Remove trailing whitespace',
  'Add missing semicolons',
  'Format code indentation',
  'Sort imports alphabetically',
  'Remove unused variables (with confirmation)',
  'Update dependency versions (with confirmation)'
];

// Prompt user for auto-fix
if (fixableIssuesFound) {
  const shouldAutoFix = confirm('Auto-fix 5 issues? (Y/n)');
  if (shouldAutoFix) {
    applyAutoFixes();
    console.log('✓ Auto-fixes applied successfully');
  }
}
```

---

## Performance Metrics

### Hook Execution Time
```
⏱️  Pre-Build Hook Performance:

  Stage 1 (Environment):       0.1s
  Stage 2 (Files):             0.3s
  Stage 3 (Dependencies):      1.2s
  Stage 4 (External):          2.5s
  Stage 5 (Code Quality):      1.8s
  Stage 6 (Security):          0.5s
  Stage 7 (Performance):       0.4s
  Stage 8 (Configuration):     0.2s
  Stage 9 (Browser):           0.1s
  Stage 10 (Git):              0.3s
  
  Total:                       7.4s ✓
```

---

## Bypass for Development

### Skip Hook (Not Recommended)
```bash
# Skip pre-build validation (development only)
npm run build --skip-prebuild

⚠️  WARNING: Skipping pre-build checks may cause build failures
```

### Minimal Checks Mode
```bash
# Run only critical checks
npm run build --minimal-checks

✓ File structure
✓ Syntax validation
✓ Security checks
⊘ Skipped performance analysis
⊘ Skipped external resource checks
```

---

**Hook execution time: ~7-10 seconds**  
**Last updated: 2025-12-06**

**Critical failures will abort build. Warnings allow build to continue.**
