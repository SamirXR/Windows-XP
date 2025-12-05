# Windows XP Resurrection - Complete Project Specification

## Project Vision
Build a pixel-perfect Windows XP desktop environment in the browser that combines authentic retro aesthetics with modern AI capabilities. This is a web-based recreation of the iconic Windows XP operating system featuring the Luna theme, classic applications (Notepad, Paint, Minesweeper), AI chat integrations (Gemini, ChatGPT, Kiro), web browser, media player, and DOS game emulation.

---

## Core Architecture

### Technology Stack
- **Frontend**: HTML5, CSS3, vanilla JavaScript, TypeScript
- **AI Integration**: Google Gemini API (@google/genai v0.7.0)
- **Styling**: Tailwind CSS Browser (@tailwindcss/browser v4.1.3)
- **Media**: YouTube IFrame Player API
- **Emulation**: js-dos for Doom II
- **Assets**: Google Cloud Storage CDN

### File Structure
```
/
├── index.html          # Main HTML structure
├── index.css           # All styling (XP theme, components)
├── index.js            # Main application logic
├── index.tsx           # TypeScript components
├── metadata.json       # Project metadata
├── README.md           # Documentation
├── DEVPOST.md         # Hackathon submission
├── LICENSE            # MIT License
└── .kiro/             # Kiro configuration
    ├── specs/         # Project specifications
    ├── hooks/         # Build automation
    └── steering/      # AI guidance docs
```

---

## Visual Design System

### Windows XP Luna Theme Colors
```css
/* Active Title Bar Gradient */
background: linear-gradient(to bottom,
  #0997FF 0%,
  #0053EE 8%,
  #0050EE 40%,
  #0066FF 88%,
  #0066FF 93%,
  #003DD7 95%,
  #0031CE 100%
);

/* Inactive Title Bar */
background: linear-gradient(to bottom,
  #7A96DF 0%,
  #5A76DF 100%
);

/* Taskbar */
background: linear-gradient(to bottom,
  #245EDC 0%,
  #1941A5 100%
);

/* Start Button Hover */
background: linear-gradient(to bottom,
  #5eaf09 0%,
  #3e8001 100%
);

/* Window Background */
background: #ECE9D8;

/* 3D Button (Raised) */
border-top: 1px solid #FFFFFF;
border-left: 1px solid #DFDFDF;
border-right: 1px solid #404040;
border-bottom: 1px solid #000000;
```

### Typography
- **Font Family**: Tahoma, "Microsoft Sans Serif", Arial, sans-serif
- **Title Bar**: 11px bold, white text with 1px black text-shadow
- **Menu Bar**: 11px regular
- **Desktop Icons**: 11px regular with white text-shadow (0 0 3px #000)
- **Dialog Text**: 8pt Tahoma

### Spacing & Layout
- **Desktop Grid**: 16px spacing between icons
- **Window Padding**: 2px border, 3-4px title bar height
- **Button Padding**: 3px horizontal, 2px vertical
- **Menu Item Height**: 22px with 4px vertical padding
- **Taskbar Height**: 30px
- **Start Menu Width**: 350px (two-column: 200px + 150px)

---

## Component Specifications

### 1. Desktop Environment

#### Background
- **Image**: Bliss wallpaper (Windows XP default)
- **URL**: Google Cloud Storage hosted
- **Properties**: `background-size: cover`, `background-position: center`

#### Desktop Icons
- **Layout**: Vertical grid, top-left alignment
- **Icons**: My Computer, Recycle Bin, Internet Explorer, My Documents
- **Size**: 32x32px icons, 70px width container
- **Hover**: Light blue background (#D1E3FF)
- **Selected**: Darker blue background (#3169C6) with white text
- **Double-click**: Opens corresponding application window

### 2. Taskbar

#### Structure
```html
<div id="taskbar">
  <button id="start-button">
    <img src="windows-logo.svg" />
    <span>start</span>
  </button>
  <div id="taskbar-apps">
    <!-- Dynamic window buttons -->
  </div>
  <div id="system-tray">
    <div id="clock">12:00 PM</div>
  </div>
</div>
```

#### Behavior
- **Position**: Fixed bottom, z-index 9999
- **Start Button**: Opens/closes start menu on click
- **Window Buttons**: One per open window, 160px max-width
- **Active State**: Inset button style with darker background
- **System Tray**: Shows current time, updates every minute

### 3. Start Menu

#### Layout
```
┌─────────────────────────────────────┐
│  [User Icon] │  All Programs       │
│   User       │  My Documents       │
├──────────────│  My Recent Docs     │
│  Internet    │  My Pictures        │
│  Email       │  My Music           │
│  [Pinned Apps]│  My Computer       │
│              │  Control Panel      │
│              │  Help & Support     │
├──────────────┼─────────────────────┤
│        Log Off | Turn Off Computer │
└─────────────────────────────────────┘
```

#### Menu Items
**Left Column** (200px):
- Gemini (AI chat)
- ChatGPT (AI chat)
- Kiro (AI chat)
- Notepad
- Paint
- Minesweeper
- Chrome
- Media Player
- Doom II

**Right Column** (150px):
- My Computer
- My Documents (disabled)
- My Pictures (disabled)
- My Music (disabled)
- Control Panel (disabled)

#### Behavior
- Click outside to close
- Hover shows light blue background
- Click item opens application window
- Icons: 24x24px with 8px left margin

### 4. Window System

#### Window Template
```html
<div class="window" data-app-id="[app-name]" style="z-index: [dynamic]">
  <div class="title-bar">
    <img class="title-icon" src="[app-icon]" />
    <span class="title-text">[App Title]</span>
    <div class="window-controls">
      <button class="minimize-btn">_</button>
      <button class="maximize-btn">□</button>
      <button class="close-btn">×</button>
    </div>
  </div>
  <div class="menu-bar"><!-- Optional --></div>
  <div class="window-content">
    <!-- Application-specific content -->
  </div>
  <div class="status-bar"><!-- Optional --></div>
</div>
```

#### Window Behavior
- **Dragging**: mousedown on title-bar → mousemove updates position → mouseup releases
- **Boundaries**: Constrain to viewport, minimum 50px from edges
- **Z-Index Management**: Increment global counter on focus, apply to clicked window
- **Resizing**: CSS `resize: both` with min-width/min-height constraints
- **Minimize**: Hide window, keep taskbar button, restore on button click
- **Maximize**: Set to viewport dimensions minus taskbar
- **Close**: Remove from DOM, remove taskbar button

#### Default Dimensions
- **Notepad**: 600x400px
- **Paint**: 800x600px
- **Minesweeper**: 400x500px
- **Chrome**: 900x700px
- **Media Player**: 700x500px
- **AI Chats**: 500x650px

---

## Application Specifications

### 5. Notepad

#### UI Elements
- **Menu Bar**: File, Edit, Format, View, Help
- **Textarea**: Full-width, monospace font (Consolas, "Courier New")
- **Status Bar**: "Ln 1, Col 1" position indicator
- **AI Button**: "Generate Story" in Edit menu

#### Features
- **Text Editing**: Standard textarea with word wrap
- **AI Story Generation**: 
  - Click "Generate Story" button
  - Show loading spinner in textarea
  - Call Gemini API with prompt: "Write a creative short story"
  - Stream response into textarea
  - Error handling with dialog box

#### Implementation
```javascript
async function generateStory() {
  const textarea = document.querySelector('#notepad-textarea');
  textarea.value = 'Generating story...';
  
  try {
    const result = await geminiModel.generateContent('Write a creative short story about [topic]');
    const response = await result.response;
    textarea.value = response.text();
  } catch (error) {
    showDialog('Error', 'Failed to generate story: ' + error.message);
  }
}
```

### 6. Paint

#### UI Layout
```
┌─────────────────────────────────────┐
│ File Edit View Image Colors Help    │
├────┬────────────────────────────────┤
│Tool│                                │
│Box │      Canvas Area               │
│    │                                │
│Col-│                                │
│ors │                                │
└────┴────────────────────────────────┘
```

#### Toolbox
- **Drawing Tools**: Pencil (default), Brush, Eraser
- **Brush Sizes**: Small (2px), Medium (5px), Large (10px), Extra Large (15px)
- **Color Palette**: 28 standard colors in grid
- **Selected Tool**: Blue border highlight

#### Canvas
- **Element**: `<canvas id="paint-canvas">`
- **Size**: 640x480px (resizable container)
- **Background**: White (#FFFFFF)
- **Context**: 2D rendering context

#### Drawing Logic
```javascript
let isDrawing = false;
let currentTool = 'pencil';
let currentColor = '#000000';
let brushSize = 2;

canvas.addEventListener('mousedown', (e) => {
  isDrawing = true;
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;
  
  ctx.beginPath();
  ctx.moveTo(x, y);
});

canvas.addEventListener('mousemove', (e) => {
  if (!isDrawing) return;
  
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;
  
  ctx.strokeStyle = currentColor;
  ctx.lineWidth = brushSize;
  ctx.lineCap = 'round';
  ctx.lineTo(x, y);
  ctx.stroke();
});

canvas.addEventListener('mouseup', () => {
  isDrawing = false;
});
```

#### AI Critique Feature
- **Button**: "Ask AI" in toolbar
- **Behavior**: 
  - Convert canvas to base64 image
  - Send to Gemini Vision API with prompt: "Critique this drawing"
  - Display response in dialog box
  - Handle errors gracefully

### 7. Minesweeper

#### Game Grid
- **Difficulty**: Beginner (9x9, 10 mines)
- **Cell Size**: 24x24px
- **States**: Hidden, Revealed, Flagged, Mine, Number (1-8)

#### UI Components
```
┌─────────────────────────┐
│ Game  Help              │
├─────────────────────────┤
│ 010    😊    ⏱️ 000    │
├─────────────────────────┤
│ [9x9 Grid of cells]     │
│                         │
└─────────────────────────┘
```

#### Game Logic
```javascript
// Initialize board
function initMinesweeper() {
  const grid = Array(9).fill().map(() => Array(9).fill({
    isMine: false,
    isRevealed: false,
    isFlagged: false,
    adjacentMines: 0
  }));
  
  // Place mines (avoid first click)
  let minesPlaced = 0;
  while (minesPlaced < 10) {
    const row = Math.floor(Math.random() * 9);
    const col = Math.floor(Math.random() * 9);
    if (!grid[row][col].isMine) {
      grid[row][col].isMine = true;
      minesPlaced++;
    }
  }
  
  // Calculate adjacent mines
  for (let row = 0; row < 9; row++) {
    for (let col = 0; col < 9; col++) {
      if (!grid[row][col].isMine) {
        grid[row][col].adjacentMines = countAdjacentMines(grid, row, col);
      }
    }
  }
}

// Reveal cell (with flood fill for empty cells)
function revealCell(row, col) {
  if (grid[row][col].isRevealed || grid[row][col].isFlagged) return;
  
  grid[row][col].isRevealed = true;
  
  if (grid[row][col].isMine) {
    gameOver();
    return;
  }
  
  if (grid[row][col].adjacentMines === 0) {
    // Flood fill
    for (let dr = -1; dr <= 1; dr++) {
      for (let dc = -1; dc <= 1; dc++) {
        const newRow = row + dr;
        const newCol = col + dc;
        if (newRow >= 0 && newRow < 9 && newCol >= 0 && newCol < 9) {
          revealCell(newRow, newCol);
        }
      }
    }
  }
  
  checkWinCondition();
}
```

#### AI Hint System
- **Button**: "Get Hint" (💡 icon)
- **Prompt**: "Analyze this Minesweeper board state and suggest the safest next move: [board JSON]"
- **Response**: Highlight suggested cell with green border
- **Cooldown**: 5 seconds between hints

### 8. Chrome Browser

#### UI Structure
```html
<div id="chrome-window">
  <div class="chrome-toolbar">
    <button class="nav-btn">←</button>
    <button class="nav-btn">→</button>
    <button class="nav-btn">↻</button>
    <input type="text" class="address-bar" value="https://google.com" />
    <button class="go-btn">Go</button>
  </div>
  <iframe id="browser-frame" src="https://web.archive.org/web/19990128222219/http://www.google.com/"></iframe>
</div>
```

#### Features
- **Address Bar**: Editable URL input
- **Navigation**: Back/Forward/Refresh (limited by iframe restrictions)
- **Default Page**: 1999 Google homepage via Web Archive
- **Security**: CORS limitations apply

### 9. Media Player

#### YouTube Integration
```javascript
let player;

function onYouTubeIframeAPIReady() {
  player = new YT.Player('youtube-player', {
    height: '360',
    width: '640',
    videoId: 'dQw4w9WgXcQ', // Example video
    events: {
      'onReady': onPlayerReady,
      'onStateChange': onPlayerStateChange
    }
  });
}

function playVideo() {
  player.playVideo();
}

function pauseVideo() {
  player.pauseVideo();
}
```

#### UI Controls
- **Video Display**: YouTube iframe embed
- **Play/Pause**: Toggle button
- **Progress Bar**: YouTube's built-in controls
- **Volume**: YouTube's built-in slider

### 10. AI Chat Applications

#### Gemini Chat
```javascript
import { GoogleGenerativeAI } from "@google/generative-ai";

const genAI = new GoogleGenerativeAI(API_KEY);
const model = genAI.getGenerativeModel({ model: "gemini-pro" });

async function sendGeminiMessage(userMessage) {
  const chatBox = document.querySelector('#gemini-chat-box');
  
  // Add user message
  appendMessage('user', userMessage);
  
  // Show typing indicator
  const typingDiv = appendMessage('ai', '...');
  
  try {
    const result = await model.generateContent(userMessage);
    const response = await result.response;
    const text = response.text();
    
    typingDiv.remove();
    appendMessage('ai', text);
  } catch (error) {
    typingDiv.remove();
    appendMessage('error', 'Failed to get response: ' + error.message);
  }
}

function appendMessage(role, text) {
  const messageDiv = document.createElement('div');
  messageDiv.className = `message message-${role}`;
  messageDiv.textContent = text;
  chatBox.appendChild(messageDiv);
  chatBox.scrollTop = chatBox.scrollHeight;
  return messageDiv;
}
```

#### ChatGPT Chat
- **Styling**: OpenAI green/teal theme
- **API**: Placeholder (requires user API key)
- **UI**: Same structure as Gemini with different colors

#### Kiro Chat
- **Styling**: Purple/blue gradient theme
- **API**: Placeholder integration
- **Features**: Code syntax highlighting (future enhancement)

### 11. My Computer

#### File Explorer
```
My Computer
├── (C:) Local Disk
│   ├── Documents and Settings
│   ├── Program Files
│   ├── Windows
│   └── [Hidden Files]
├── (D:) CD Drive
└── Shared Documents
```

#### Features
- **Tree View**: Expandable folder structure
- **Icons**: Folder, drive, file type icons
- **Navigation**: Click to expand/collapse
- **Details**: Shows file count, total size (simulated)

### 12. Doom II (js-dos)

#### Integration
```html
<div id="doom-container">
  <iframe 
    src="https://js-dos.com/6.22/current/emulators/dosbox.html?bundleUrl=doom2.jsdos"
    width="640"
    height="400">
  </iframe>
</div>
```

#### Features
- **Emulation**: Full DOS environment via js-dos
- **Controls**: Keyboard (Arrow keys, Ctrl, Alt, Space)
- **Save/Load**: js-dos built-in functionality
- **Fullscreen**: Option to expand game window

---

## Technical Implementation Details

### Window Management System

```javascript
const WindowManager = {
  windows: [],
  maxZIndex: 1000,
  
  createWindow(appId, title, content, width, height) {
    const windowEl = document.createElement('div');
    windowEl.className = 'window';
    windowEl.dataset.appId = appId;
    windowEl.style.width = width + 'px';
    windowEl.style.height = height + 'px';
    windowEl.style.left = (window.innerWidth / 2 - width / 2) + 'px';
    windowEl.style.top = (window.innerHeight / 2 - height / 2) + 'px';
    windowEl.style.zIndex = ++this.maxZIndex;
    
    windowEl.innerHTML = `
      <div class="title-bar">
        <span class="title">${title}</span>
        <div class="controls">
          <button class="minimize">_</button>
          <button class="maximize">□</button>
          <button class="close">×</button>
        </div>
      </div>
      <div class="content">${content}</div>
    `;
    
    this.setupDragging(windowEl);
    this.setupControls(windowEl);
    
    document.body.appendChild(windowEl);
    this.windows.push(windowEl);
    this.createTaskbarButton(appId, title);
    
    return windowEl;
  },
  
  setupDragging(windowEl) {
    const titleBar = windowEl.querySelector('.title-bar');
    let isDragging = false;
    let startX, startY, initialX, initialY;
    
    titleBar.addEventListener('mousedown', (e) => {
      if (e.target.closest('.controls')) return;
      
      isDragging = true;
      this.focusWindow(windowEl);
      
      startX = e.clientX;
      startY = e.clientY;
      initialX = windowEl.offsetLeft;
      initialY = windowEl.offsetTop;
      
      e.preventDefault();
    });
    
    document.addEventListener('mousemove', (e) => {
      if (!isDragging) return;
      
      const deltaX = e.clientX - startX;
      const deltaY = e.clientY - startY;
      
      let newX = initialX + deltaX;
      let newY = initialY + deltaY;
      
      // Boundary constraints
      newX = Math.max(0, Math.min(newX, window.innerWidth - windowEl.offsetWidth));
      newY = Math.max(0, Math.min(newY, window.innerHeight - windowEl.offsetHeight - 30));
      
      windowEl.style.left = newX + 'px';
      windowEl.style.top = newY + 'px';
    });
    
    document.addEventListener('mouseup', () => {
      isDragging = false;
    });
  },
  
  focusWindow(windowEl) {
    windowEl.style.zIndex = ++this.maxZIndex;
    document.querySelectorAll('.window').forEach(w => {
      w.querySelector('.title-bar').classList.remove('active');
    });
    windowEl.querySelector('.title-bar').classList.add('active');
  },
  
  setupControls(windowEl) {
    windowEl.querySelector('.minimize').addEventListener('click', () => {
      windowEl.style.display = 'none';
    });
    
    windowEl.querySelector('.maximize').addEventListener('click', () => {
      if (windowEl.classList.contains('maximized')) {
        windowEl.classList.remove('maximized');
        windowEl.style.width = windowEl.dataset.originalWidth;
        windowEl.style.height = windowEl.dataset.originalHeight;
        windowEl.style.left = windowEl.dataset.originalLeft;
        windowEl.style.top = windowEl.dataset.originalTop;
      } else {
        windowEl.dataset.originalWidth = windowEl.style.width;
        windowEl.dataset.originalHeight = windowEl.style.height;
        windowEl.dataset.originalLeft = windowEl.style.left;
        windowEl.dataset.originalTop = windowEl.style.top;
        
        windowEl.classList.add('maximized');
        windowEl.style.width = '100%';
        windowEl.style.height = 'calc(100% - 30px)';
        windowEl.style.left = '0';
        windowEl.style.top = '0';
      }
    });
    
    windowEl.querySelector('.close').addEventListener('click', () => {
      windowEl.remove();
      this.windows = this.windows.filter(w => w !== windowEl);
      this.removeTaskbarButton(windowEl.dataset.appId);
    });
  },
  
  createTaskbarButton(appId, title) {
    const button = document.createElement('button');
    button.className = 'taskbar-button';
    button.dataset.appId = appId;
    button.textContent = title;
    
    button.addEventListener('click', () => {
      const window = document.querySelector(`.window[data-app-id="${appId}"]`);
      if (window.style.display === 'none') {
        window.style.display = 'block';
        this.focusWindow(window);
      } else {
        this.focusWindow(window);
      }
    });
    
    document.querySelector('#taskbar-apps').appendChild(button);
  },
  
  removeTaskbarButton(appId) {
    const button = document.querySelector(`.taskbar-button[data-app-id="${appId}"]`);
    if (button) button.remove();
  }
};
```

### AI Integration Best Practices

```javascript
// Singleton pattern for Gemini API
class GeminiService {
  constructor(apiKey) {
    this.genAI = new GoogleGenerativeAI(apiKey);
    this.model = this.genAI.getGenerativeModel({ model: "gemini-pro" });
    this.requestQueue = [];
    this.isProcessing = false;
  }
  
  async generate(prompt, onStream = null) {
    return new Promise((resolve, reject) => {
      this.requestQueue.push({ prompt, onStream, resolve, reject });
      this.processQueue();
    });
  }
  
  async processQueue() {
    if (this.isProcessing || this.requestQueue.length === 0) return;
    
    this.isProcessing = true;
    const { prompt, onStream, resolve, reject } = this.requestQueue.shift();
    
    try {
      if (onStream) {
        const result = await this.model.generateContentStream(prompt);
        for await (const chunk of result.stream) {
          const text = chunk.text();
          onStream(text);
        }
        resolve();
      } else {
        const result = await this.model.generateContent(prompt);
        const response = await result.response;
        resolve(response.text());
      }
    } catch (error) {
      reject(error);
    } finally {
      this.isProcessing = false;
      this.processQueue();
    }
  }
}

// Usage
const gemini = new GeminiService('YOUR_API_KEY');

// Streaming response
await gemini.generate('Write a story', (chunk) => {
  textarea.value += chunk;
});

// Single response
const response = await gemini.generate('Critique this drawing');
alert(response);
```

---

## Performance Optimization

### Event Delegation
```javascript
// Instead of individual listeners on each cell
minesweeperGrid.addEventListener('click', (e) => {
  const cell = e.target.closest('.cell');
  if (!cell) return;
  
  const row = parseInt(cell.dataset.row);
  const col = parseInt(cell.dataset.col);
  revealCell(row, col);
});
```

### Debouncing Resize Events
```javascript
let resizeTimeout;
window.addEventListener('resize', () => {
  clearTimeout(resizeTimeout);
  resizeTimeout = setTimeout(() => {
    adjustCanvasSize();
  }, 250);
});
```

### Lazy Loading Applications
```javascript
const appLoaders = {
  notepad: () => import('./apps/notepad.js'),
  paint: () => import('./apps/paint.js'),
  minesweeper: () => import('./apps/minesweeper.js')
};

async function openApp(appId) {
  if (!appLoaders[appId]) return;
  
  const module = await appLoaders[appId]();
  module.init();
}
```

---

## Error Handling

### Global Error Handler
```javascript
window.addEventListener('error', (event) => {
  console.error('Global error:', event.error);
  showDialog('Error', 'An unexpected error occurred. Please try again.');
});

window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled promise rejection:', event.reason);
  showDialog('Error', 'A network error occurred. Please check your connection.');
});
```

### API Error Handling
```javascript
async function callGeminiAPI(prompt) {
  try {
    const result = await gemini.generate(prompt);
    return result;
  } catch (error) {
    if (error.message.includes('API key')) {
      showDialog('Configuration Error', 'Please configure your Gemini API key.');
    } else if (error.message.includes('quota')) {
      showDialog('Quota Exceeded', 'API quota exceeded. Please try again later.');
    } else if (error.message.includes('network')) {
      showDialog('Network Error', 'Unable to connect. Check your internet connection.');
    } else {
      showDialog('Error', 'An error occurred: ' + error.message);
    }
    throw error;
  }
}
```

---

## Testing Checklist

### Visual Testing
- [ ] All gradients match Windows XP Luna theme
- [ ] Buttons have proper 3D raised/pressed effects
- [ ] Windows cast appropriate shadows
- [ ] Icons are crisp at different zoom levels
- [ ] Taskbar displays correctly at bottom
- [ ] Start menu aligns properly with start button

### Functional Testing
- [ ] Windows can be dragged within viewport boundaries
- [ ] Windows can be resized (min/max constraints work)
- [ ] Z-index updates correctly when clicking windows
- [ ] Minimize/Maximize/Close buttons work
- [ ] Taskbar buttons restore minimized windows
- [ ] Start menu opens/closes on click
- [ ] Desktop icons can be selected and opened

### Application Testing
- [ ] Notepad: Text input works, AI story generation succeeds
- [ ] Paint: Drawing with different brush sizes and colors works
- [ ] Paint: Canvas resizes without losing content
- [ ] Paint: AI critique feature works
- [ ] Minesweeper: Game logic (reveal, flag, win/lose) works
- [ ] Minesweeper: AI hints provide valid suggestions
- [ ] Chrome: iframe loads external content
- [ ] Media Player: YouTube videos play/pause
- [ ] AI Chats: Messages send and receive responses
- [ ] Doom II: Game loads and controls work

### Performance Testing
- [ ] Window dragging runs at 60fps
- [ ] Multiple windows open without lag
- [ ] Canvas drawing is responsive
- [ ] AI responses stream smoothly
- [ ] Page loads in <3 seconds

### Browser Compatibility
- [ ] Chrome/Edge (Chromium)
- [ ] Firefox
- [ ] Safari (Mac)
- [ ] Mobile browsers (responsive degradation)

---

## Deployment

### Build Process
1. Concatenate and minify CSS
2. Bundle JavaScript modules
3. Optimize images (compress, WebP conversion)
4. Generate service worker for offline support
5. Create production environment variables

### Hosting Options
- **Static Hosting**: Netlify, Vercel, GitHub Pages
- **CDN**: Cloudflare for global distribution
- **API Keys**: Store in environment variables, never commit

### Environment Variables
```env
GEMINI_API_KEY=your_key_here
YOUTUBE_API_KEY=your_key_here
CHATGPT_API_KEY=your_key_here
```

---

## Future Enhancements

### Phase 2 Features
- [ ] Calculator app with standard/scientific modes
- [ ] Solitaire card game
- [ ] 3D Pinball Space Cadet
- [ ] Windows Media Player with audio playlist
- [ ] Command Prompt with basic commands
- [ ] Control Panel with settings

### Phase 3 Features
- [ ] Virtual file system (LocalStorage/IndexedDB)
- [ ] File operations (create, edit, delete, move)
- [ ] Sound effects (startup, error, minimize, maximize)
- [ ] Theme customization (Luna, Royale, Classic)
- [ ] Multi-user support with login screen
- [ ] Networking simulation (file sharing, chat)

### Phase 4 Features
- [ ] Multiplayer Minesweeper leaderboard
- [ ] Collaborative Paint canvas (WebRTC)
- [ ] Voice input for AI chats
- [ ] Screen recording and screenshots
- [ ] Accessibility improvements (screen reader, high contrast)
- [ ] Mobile touch optimization

---

## Success Metrics

### User Experience
- **Load Time**: <3 seconds on 3G connection
- **Interaction Latency**: <100ms for UI actions
- **AI Response Time**: <5 seconds for Gemini responses
- **Frame Rate**: 60fps during animations

### Code Quality
- **Test Coverage**: >80% for core functionality
- **Lighthouse Score**: >90 for performance, accessibility
- **Bundle Size**: <500KB total (gzipped)
- **Dependencies**: <10 external libraries

### Engagement
- **Session Duration**: >5 minutes average
- **Return Visits**: >30% within 7 days
- **AI Feature Usage**: >50% of users try AI features
- **Sharing**: >10% social media shares

---

## License & Attribution

### MIT License
Free to use, modify, distribute with attribution.

### Credits
- **Windows XP**: Microsoft Corporation (UI inspiration)
- **Gemini API**: Google AI
- **js-dos**: Emulation library
- **Icons**: Windows XP icon set (educational use)
- **Bliss Wallpaper**: Charles O'Rear (Microsoft licensed)

---

## Support & Contribution

### Bug Reports
Submit issues on GitHub with:
- Browser and OS version
- Steps to reproduce
- Expected vs actual behavior
- Screenshots/console errors

### Feature Requests
Open GitHub discussion with:
- Use case description
- Mockups/wireframes
- Priority level
- Willingness to contribute

### Pull Requests
- Follow existing code style
- Add tests for new features
- Update documentation
- Pass all CI checks

---

**End of Specification**

This document serves as the complete blueprint for building Windows XP Resurrection. All implementation should adhere to these specifications for consistency and quality.
