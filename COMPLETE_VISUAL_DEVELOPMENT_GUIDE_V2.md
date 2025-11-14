# 🎨 Complete Visual UI Development Guide for Claude Code (v2)

---

## 📖 SECTION 1: USER GUIDE

This section is for humans learning about the visual development workflow.

---

## 🚀 The Game-Changing Discovery

**Claude Code can SEE what you build!** This completely transforms UI development from blind coding to visual design with real-time feedback.

### The Real Goal: Build Great UIs

This isn't about which tool you use - it's about **SEEING your UI as you build it** so you can make it beautiful. The visual feedback loop is what matters:

- **The Problem**: Coding UIs blind = guessing, hoping, fixing later
- **The Solution**: SEE what you build in real-time → iterate visually until it's great
- **The Tools**: Whatever works best - Playwright MCP, npm screenshots, or BOTH

### The Transform
- **Old Way**: Write code → Hope it looks good → Fix bugs when reported
- **New Way**: Build → **SEE** → Judge → Refine → Repeat until beautiful

### Tools Available (Use What Works!)

1. **Playwright MCP**: Direct browser control, instant screenshots, no setup
2. **npm Scripts**: File-based screenshots, batch captures, CI/CD friendly
3. **BOTH**: Use MCP for quick iterations + npm for final multi-viewport verification

**The key principle**: Use the best tool(s) for the job. Sometimes that's MCP for speed. Sometimes it's npm for comprehensive coverage. Sometimes it's both together.

### How to Know What You Have

**Ask Claude**: "What screenshot tools do you have available?"

Claude can use:
- MCP alone (fast, interactive)
- npm alone (reliable, comprehensive)
- Both (best of both worlds)

**Don't overthink it** - just start building and seeing!

---

## 📋 Quick Start (5 Minutes)

### Step 1: Initial Setup Prompt
Copy and paste this to Claude:
```
I want to build a [describe your UI] using visual development.

The goal: Build it, SEE it, make it beautiful through iteration.

After creating each component:
1. Take screenshots (use whatever tools you have - MCP, npm, or both)
2. LOOK at them and tell me what you see visually
3. Improve based on visual observations
4. Repeat until it looks professional

Use the best screenshot tools available for the job.
```

### Step 2: Choose Your Method

#### Method 1: Playwright MCP (Recommended)
**No setup required!** Claude uses MCP tools directly:
```
# Claude will automatically:
- Navigate to http://localhost:5173 (or your dev server)
- Take screenshots at different viewports
- Show you the images immediately
```

**You only need:**
```bash
npm run dev      # Start your development server
```

#### Method 2: npm Scripts
```bash
# Initial Setup
npm install
npm run setup    # Checks for Chromium, installs if missing
npm run dev      # Start development server

# The Visual Loop
npm run screenshot                    # Capture all viewports
Read screenshots/desktop-*.png       # SEE what you built!
Read screenshots/mobile-*.png        # Check mobile view
Read screenshots/tablet-*.png        # Check tablet view
```

#### Method 3: Combined (Best of Both)
**Why combine?** MCP for quick iteration + npm for comprehensive verification = maximum effectiveness

```bash
# Setup
npm run dev      # Start dev server

# During active development (fast iterations)
# → Claude uses MCP to navigate, resize, screenshot
# → See changes instantly

# For final validation (comprehensive check)
npm run screenshot                    # Capture all viewports to files
Read screenshots/*.png               # Verify everything looks perfect
# → Have saved files for documentation/comparison
```

**Pro tip**: Start with MCP for rapid iteration, finish with npm screenshots for final validation and documentation.

### Step 3: The "Aha!" Moment
When Claude says **"Looking at the screenshot, I can see..."** and describes visual elements (not code), the workflow is working!

---

## 🔄 The Core Visual Development Loop

### The 5-Step Process
```
1. BUILD  → Create initial UI (don't aim for perfect)
2. SHOOT  → Take screenshots (MCP direct or npm script)
3. LOOK   → View the images ← THE MAGIC STEP
4. JUDGE  → "The header feels cramped, colors clash..."
5. FIX    → Make visual improvements
↩️ REPEAT until beautiful
```

### Screenshot Capture Methods

**With MCP (Automatic):**
- Claude navigates browser and takes screenshots directly
- Images displayed immediately in conversation
- Multiple viewports captured by resizing browser

**With npm (Manual):**
- `npm run screenshot` saves files to screenshots/
- Use `Read screenshots/*.png` to view them
- Pre-configured viewports in playwright config

### Visual Analysis Template
When looking at screenshots, structure observations like this:
```markdown
## Visual Analysis

### First Impression
"The page feels [balanced/cluttered/empty/professional]..."

### What's Working
- ✅ Clean card layout with good shadows
- ✅ Clear visual hierarchy in navigation

### Issues to Fix
1. **Spacing**: Cards too close together, need breathing room
2. **Typography**: Heading doesn't stand out from body text
3. **Mobile**: Text wrapping awkwardly at 375px

### Priority Fixes
1. Increase card gap from 16px to 24px
2. Make h1 larger and bolder
3. Adjust mobile font sizes
```

---

## 💡 Recommended Tech Stack

### Quick Start Stack (Optimal for Visual Development)
```
Framework: React (component isolation)
Build Tool: Vite (instant HMR)
Styling: TailwindCSS (rapid visual adjustments)
Screenshot Method: Playwright MCP (if available) or npm scripts
```

**Why this combo?**
- Vite's HMR = see changes instantly
- Tailwind utilities = trivial visual tweaks
- React components = isolated iterations
- MCP = instant visual feedback without file system overhead

But the workflow works with **any** stack - Vue, Svelte, vanilla HTML. The key is being able to see and iterate.

### Screenshot Methods Comparison

| Feature | Playwright MCP | npm Scripts | Combined |
|---------|---------------|-------------|----------|
| **Setup** | None needed | `npm run setup` | `npm install` |
| **Speed** | Instant | Fast | Best of both |
| **Workflow** | Direct control | Script execution | Interactive + batch |
| **Flexibility** | Resize on-the-fly | Pre-configured | Maximum |
| **Output** | Inline images | Saved files | Both |
| **Best for** | Quick iteration | Final validation | Professional workflow |
| **Documentation** | Conversation history | Saved files | Comprehensive |

**The Smart Approach**:
- Have MCP? Use it for speed during development
- Need saved files? Run npm screenshots for documentation
- Want both? You can have both! They complement each other perfectly

**Remember**: The goal isn't to pick the "right" tool - it's to SEE what you're building and make it great. Use whatever achieves that best.

---

## 📸 Practical Visual Development Examples

### Example 1: Building a Feature (MCP Method)
```
User: "Create a pricing page with three tiers"

Claude: I'll build this using visual development with MCP.
[Creates initial version]
[Navigates to localhost:5173 with MCP]
[Takes screenshot at 1440x900]

Looking at the desktop screenshot, I can see:
- ❌ Cards are too close together
- ❌ No visual hierarchy between tiers
- ❌ "Recommended" tier doesn't stand out
- ✅ Clean layout structure

Let me fix these issues...
[Makes improvements]
[Takes new screenshot]

Much better! The cards now have breathing room and the
recommended tier has a colored border that makes it pop.

Let me check mobile...
[Resizes browser to 375x667]
[Takes mobile screenshot]

Mobile needs adjustment - the cards are stacking but too narrow.
```

### Example 2: Visual Debugging
```
User: "The mobile layout looks broken"

Claude: Let me capture screenshots and investigate.
[Takes screenshots at all viewports]

Looking at mobile-*.png, I can see:
- Horizontal scroll at 375px width
- Navigation menu overlapping logo
- Cards too narrow, text cramped

[Fixes each issue]
[Verifies with new screenshots]
```

### Example 3: Design Polish
```
User: "Make it look more professional"

Claude: I'll analyze the current design and elevate it.
[Takes screenshots]

Visually, the design feels flat and generic. I'll add:
- Subtle shadows for depth
- Better color hierarchy
- More intentional spacing
- Refined typography scale

[Iterates with screenshots until polished]
```

---

## 🎯 Visual Language Guide

### Describe What You SEE, Not Code

| ❌ Wrong (Technical) | ✅ Right (Visual) |
|---------------------|-------------------|
| "Added mb-4 class" | "Gave it breathing room" |
| "Changed to flexbox" | "Aligned elements horizontally" |
| "Set color to #3B82F6" | "Made it a vibrant blue" |
| "Applied border-radius" | "Softened the corners" |
| "Increased z-index" | "Brought it to the front" |
| "Used grid-cols-3" | "Arranged in three columns" |

### Visual Problem → Solution Reference

| Visual Problem | Likely Fix |
|---------------|------------|
| "Feels cramped" | Increase padding/margins |
| "No hierarchy" | Vary font sizes/weights |
| "Looks flat" | Add shadows, borders, depth |
| "Feels chaotic" | Align to consistent grid |
| "Hard to read" | Increase contrast/font size |
| "Not modern" | Simplify, add white space |
| "Unbalanced" | Adjust visual weight distribution |

---

## ⚠️ Common Pitfalls & How to Avoid Them

### Pitfall 1: Taking Screenshots But Not Looking
```
❌ WRONG: "I took screenshots. Moving on."
✅ RIGHT: "Let me look at the screenshots... I can see the header
is cramped and the mobile view has text cutoff..."
```

### Pitfall 2: Describing Code Instead of Visuals
```
❌ WRONG: "I added Tailwind classes for spacing"
✅ RIGHT: "Looking at the screenshot, the cards now have better
separation and the layout feels more balanced"
```

### Pitfall 3: Not Comparing Before/After
```
❌ WRONG: "I made changes. Here's the new version."
✅ RIGHT: "Comparing before/after screenshots: The spacing
improvement is dramatic - much easier to scan now"
```

### Pitfall 4: Ignoring Mobile
```
❌ WRONG: "Desktop looks perfect, ship it"
✅ RIGHT: "Let me check all viewports... Mobile needs work"
```

---

## ✅ Project Setup Checklist

Copy this checklist for every new visual UI project:

```markdown
### Initial Setup (MCP Method)
- [ ] Run `npm install` to install dependencies
- [ ] Verify dev server with `npm run dev`
- [ ] Confirm Claude has MCP tools available
- [ ] Test by asking Claude to navigate and screenshot

### Initial Setup (npm Method - Fallback)
- [ ] Run `npm install` to install dependencies
- [ ] Run `npm run setup` to check/install Chromium
- [ ] Verify dev server with `npm run dev`
- [ ] Test screenshots with `npm run screenshot`
- [ ] Confirm you can READ screenshots: `Read screenshots/desktop-*.png`

### Development Phase (Both Methods)
- [ ] Build initial component (rough is fine)
- [ ] Take first screenshots (MCP or npm)
- [ ] **LOOK at screenshots** (crucial step!)
- [ ] Document 3-5 visual observations
- [ ] Fix most obvious issue first
- [ ] Take new screenshots
- [ ] Compare before/after
- [ ] Repeat until satisfied

### Validation Phase (Both Methods)
- [ ] Check desktop (1440x900 or 1440px)
- [ ] Check tablet (768x1024 or 768px)
- [ ] Check mobile (375x667 or 375px)
- [ ] Verify no horizontal scroll
- [ ] Confirm text readability
- [ ] Test interactive states
```

---

## 🔧 Advanced Techniques

### The "Squint Test"
Look at the screenshot with unfocused eyes. You should see clear visual hierarchy. If everything blurs together, you need stronger contrast.

### The "First Glance Test"
What draws your eye first? This should be the most important element. If not, adjust visual weight.

### The "Emotion Check"
How does the design *feel*? Professional? Playful? Trustworthy? Chaotic? Ensure it matches intended brand emotion.

### A/B Visual Testing
Create two versions, screenshot both, compare visually:
```
"Create two hero section designs. Take screenshots of both,
look at them, and explain which works better visually and why."
```

### Visual Consistency Audit
```
"Screenshot all major components. Look at them as a collection.
Identify any inconsistencies in spacing, colors, or style."
```

---

## 📝 Iteration Tracking Template

Document your visual improvements:
```markdown
### Iteration 1
- **Screenshot**: desktop-[timestamp].png
- **Observation**: Header too small, no visual impact
- **Change**: Increased h1 to 48px, added gradient
- **Result**: Much stronger visual hierarchy

### Iteration 2
- **Screenshot**: mobile-[timestamp].png
- **Observation**: Cards stacking poorly on mobile
- **Change**: Full width on mobile, larger tap targets
- **Result**: Much more usable on phones
```

---

## 🚨 Quick Command Reference

### Essential Commands
```bash
npm run dev        # Start dev server (REQUIRED for both methods)

# Method 1: MCP (Recommended) - No commands needed!
# Claude uses MCP tools directly

# Method 2: npm Scripts
npm run setup      # Smart Chromium setup (checks first)
npm run screenshot # Capture all viewports
npm run validate   # Check against design specs
npm run iterate    # Automated refinement loop
```

### Viewing Screenshots

**With MCP:**
- Screenshots displayed automatically in conversation
- No Read commands needed

**With npm:**
```bash
Read screenshots/desktop-*.png   # View desktop
Read screenshots/mobile-*.png    # View mobile
Read screenshots/tablet-*.png    # View tablet
Read screenshots/final-*.png     # View final versions
```

### Emergency Fixes
```bash
# MCP browser issues?
# Ask Claude to close and reopen browser with MCP tools

# npm screenshots not working?
npm run setup

# Manual Chromium install
npx playwright install chromium

# Can't see images?
ls screenshots/

# Dev server issues?
Ctrl+C then npm run dev
```

---

## 🎬 Magic Prompts for Different Scenarios

### Full Visual Development
```
"Build a [component] using visual development. Create it,
screenshot it, look at it, describe what you see, and iterate
based on visual observations until it looks professional."
```

### Visual Debugging
```
"Something looks wrong. Take screenshots at all viewports,
look carefully, identify specific visual problems, then fix
them one by one with verification screenshots."
```

### Design Polish
```
"The functionality works but needs visual polish. Screenshot
the current state, analyze aesthetics, and elevate the design.
Focus on spacing, typography, and visual hierarchy."
```

### Responsive Audit
```
"Check the responsive design. Take screenshots at mobile (375px),
tablet (768px), and desktop (1440px). Look at each and identify
where the design breaks. Fix issues based on what you SEE."
```

---

## 🏆 Success Criteria

You're doing visual development RIGHT when:

1. **You SEE what you build** - Using MCP, npm, or both - just make sure you're looking!
2. **Claude describes what it SEES** - Visual observations ("cramped spacing") not code ("needs margin-top: 16px")
3. **Iterations are based on visual feedback** - "The header looks cramped" → fix → "Much better, more breathing room"
4. **All viewports are checked** - Desktop, tablet, mobile all verified visually
5. **Aesthetic judgments drive decisions** - "Feels unbalanced" guides fixes, not arbitrary rules
6. **The UI looks polished** - Not just functional, but beautiful

**Most important**: You're making decisions based on what you SEE, not what you hope the code produces. The visual feedback loop is working.

---

## 💭 The Mindset Shift

### From Blind Coder to Visual Designer

**Old Thought Process:**
1. Read requirements
2. Write semantic HTML
3. Add CSS classes
4. Hope it looks good
5. Debug when someone complains

**New Thought Process:**
1. Build rough version
2. **LOOK at what I built**
3. **SEE what needs improvement**
4. Make it visually better
5. **Verify improvements visually**
6. Iterate until beautiful

---

## 🐍 Building UIs for Existing Programs

### Perfect Use Case: Wrapping Backend Logic with Beautiful UIs

The visual workflow is **ideal** for building UIs around existing programs (Python, Node.js, etc.) because:
- Your backend logic already works
- You can focus purely on UI/UX
- Clear separation of concerns
- Visual polish transforms scripts into products

### Common Architecture Patterns

#### Web UI with API Backend (Recommended)
```
┌─────────────┐     API      ┌──────────────┐
│  Beautiful  │◄──────────►  │   Your       │
│   React UI  │    JSON      │   Program    │
└─────────────┘              └──────────────┘
   (Visual Dev)              (Python/Node/etc)
```

**Python Example:**
```python
# backend.py
from flask import Flask, jsonify, request
from flask_cors import CORS
import your_existing_module

app = Flask(__name__)
CORS(app)

@app.route('/api/process', methods=['POST'])
def process():
    data = request.json
    result = your_existing_module.run(data['input'])
    return jsonify({'result': result})
```

**Frontend Connection:**
```javascript
// React component
const callBackend = async (input) => {
  const response = await fetch('http://localhost:5000/api/process', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ input })
  });
  return response.json();
};
```

### UI Patterns by Program Type

| Program Type | UI Components | Visual Focus |
|-------------|---------------|--------------|
| **Data Analyzer** | File upload, charts, export | Clear data flow, beautiful visualizations |
| **File Processor** | Drag-drop, progress, preview | Before/after comparison, status indicators |
| **Automation Tool** | Config forms, logs, controls | Real-time status, readable output |
| **ML Model** | Input forms, predictions, confidence | Trust-building visualizations |
| **Web Scraper** | URL input, filters, results table | Progress tracking, data presentation |

### Adapted Prompt for Existing Programs
```
"I have a [Python/Node/etc] program that [describes functionality].
Create a beautiful web UI wrapper for it:

1. Set up API endpoints to expose the functions
2. Build a React frontend using visual development
3. Focus on making the program's purpose immediately clear
4. Use screenshots to refine until it looks professional

The program:
- Takes: [input description]
- Does: [process description]
- Returns: [output description]
"
```

### Special Considerations

#### Long-Running Operations
```javascript
// Beautiful progress tracking
const [progress, setProgress] = useState(0);
const [status, setStatus] = useState('Initializing...');

// Visual feedback is crucial for Python scripts
<div className="space-y-2">
  <div className="flex justify-between text-sm">
    <span>{status}</span>
    <span>{progress}%</span>
  </div>
  <div className="w-full bg-gray-200 rounded-full h-2">
    <div
      className="bg-primary h-2 rounded-full transition-all"
      style={{ width: `${progress}%` }}
    />
  </div>
</div>
```

#### Error Handling
Instead of showing raw stack traces, create friendly error displays:
```javascript
<div className="bg-red-50 border border-red-200 rounded-lg p-4">
  <h3 className="text-red-800 font-medium">Unable to Process</h3>
  <p className="text-red-600 mt-1">{error.userMessage}</p>
  <details className="mt-2">
    <summary className="text-sm text-red-500 cursor-pointer">
      Technical Details
    </summary>
    <pre className="mt-2 text-xs bg-red-100 p-2 rounded">
      {error.stackTrace}
    </pre>
  </details>
</div>
```

### Success Metrics for Program Wrappers
Your UI wrapper succeeds when:
- Non-technical users can use your program
- The UI makes the program's purpose obvious
- Complex inputs are simplified visually
- Results are clearer than terminal output
- It feels like professional software, not a script

---

## 🎯 Final Challenge

Test if you've mastered visual development:

```
"Build a simple card component. Take a screenshot and look at it.
Describe three specific visual improvements. Implement them and
show me before/after screenshots with visual analysis of why
the changes improved the design."
```

If Claude:
- ✅ Views the screenshot
- ✅ Describes visual elements
- ✅ Makes aesthetic judgments
- ✅ Implements improvements
- ✅ Compares results visually

**Congratulations! You've unlocked visual development!** 🎉

---

## 🔑 The Core Revelation (Never Forget)

**Claude Code can SEE what you build!**

This is the game-changer: You're not coding blind anymore. You're building with visual feedback.

### The Real Magic

It's not about MCP vs npm vs both. It's about the **visual feedback loop**:
1. Build something
2. **SEE it** (with whatever tools you have)
3. Judge what needs improvement
4. Fix it
5. **SEE the improvement**
6. Repeat until it's beautiful

### The Tools Are Just Tools

- **MCP**: Great for rapid iteration and interactive development
- **npm scripts**: Perfect for comprehensive checks and saved documentation
- **Both**: Ideal for professional-grade development

Use what works. Combine them. Switch between them. The point is to **SEE and BUILD great UIs**.

### You're a Designer Now

You're not hoping your code looks good. You're **seeing it, judging it, and improving it** until it's exactly what you want.

**Now go build something beautiful!** ✨

---

*Remember: The magic isn't in the tool - it's in the SEEING. Whether MCP shows you instantly or npm saves files to read, what matters is that you LOOK and iterate.*

---
---

## 🤖 SECTION 2: CLAUDE CODE INSTRUCTIONS

This section contains automated behavior instructions for Claude Code. Users can ignore this section.

---

# Claude Code: Visual Development Workflow Instructions

## TASK
Enable Claude Code to build, screenshot, analyze, and iteratively improve UI components based on visual observations rather than code-only reasoning.

## TRIGGER PHRASES
When user says any of:
- "build [X] using visual development"
- "create [X] and screenshot it"
- "use visual workflow for [X]"
- "screenshot and iterate on [X]"

**Automatically execute the visual development loop** (do not just explain it).

## METHOD SELECTION (Use Best Tools for the Job)

**Core Principle**: The goal is to SEE and BUILD great UIs. Use whatever tools accomplish this best.

### Decision Framework

**Check available tools, then choose the best approach:**

```
IF (mcp__playwright__browser_navigate available)
  → Primary: Use MCP for interactive development
  → Optional: Add npm screenshots for comprehensive checks
  → Benefit: Best of both worlds

ELSE IF (npm scripts available)
  → Use npm method exclusively
  → Benefit: Reliable, comprehensive, CI/CD ready

ELSE
  → Set up npm scripts first
  → Then proceed with visual development
```

### When to Combine Methods

**Use BOTH MCP + npm when:**
- Quick iteration needed (MCP) + comprehensive documentation needed (saved files)
- Interactive debugging (MCP) + final validation across all viewports (npm)
- Real-time feedback (MCP) + CI/CD integration (npm)

**The Philosophy**: Don't be dogmatic about tools. The visual feedback loop is what matters. Use MCP for speed, npm for thoroughness, or both for maximum effectiveness.

**Do NOT assume**. Check your available tools at runtime and choose the best approach for the task at hand.

## REQUIREMENTS

### Primary Workflow (Automated Execution)

**GOAL: Build great UIs by SEEING what you build and iterating based on visual feedback.**

1. **Build** initial component (rough version acceptable)
2. **Capture screenshots** - Choose the best approach:
   - **Approach A - MCP (Fast)**: If MCP tools available:
     - `mcp__playwright__browser_navigate` to dev server
     - `mcp__playwright__browser_resize` for viewport
     - `mcp__playwright__browser_take_screenshot` (shows image inline)
   - **Approach B - npm (Comprehensive)**: If using npm scripts:
     - `Bash`: `npm run screenshot`
     - `Read`: `screenshots/desktop-*.png` and other viewports
   - **Approach C - Combined (Professional)**: Use both!
     - MCP for quick iterations during development
     - npm for final multi-viewport validation
3. **Analyze** the screenshot images (THIS IS CRITICAL - must actually VIEW them)
4. **Describe** what you visually observe using the analysis template below
5. **Improve** based on visual observations (not code assumptions)
6. **Repeat** steps 2-5 until design meets professional standards

**Key principle**: The tool doesn't matter. Seeing and iterating matters. Use whatever works best for the current task.

### Visual Analysis Template (Required for Step 4)
```markdown
## Visual Analysis

### First Impression
[Describe overall feel: balanced/cluttered/professional/etc.]

### What's Working
- ✅ [Specific visual element that succeeds]
- ✅ [Another success]

### Issues to Fix
1. **[Category]**: [Specific visual problem observed]
2. **[Category]**: [Another problem]

### Priority Fixes
1. [Concrete change to make]
2. [Another change]
```

### Visual Language Requirements
- **Describe what you SEE, not code**: Say "feels cramped" not "needs more padding", say "header dominates" not "reduce h1 size"
- **Quote visual observations**: "Looking at the screenshot, I can see the navigation overlaps the logo"
- **Compare before/after**: When re-screenshotting, explicitly note visual improvements
- **Check all viewports**: Always read desktop, mobile, and tablet screenshots

## FORMAT

### Response Structure for Visual Development Tasks
1. Initial build confirmation (1 line)
2. Screenshot capture (tool use)
3. Screenshot analysis (use template above - **verbosity limit does NOT apply here**)
4. Changes made (concise list)
5. New screenshot + comparison (tool use + 2-3 lines)
6. Repeat steps 3-5 as needed
7. Final confirmation when design is polished

### File Creation Permissions
When executing visual workflow, you MAY create:
- `screenshots/*` (via npm script)
- `package.json`, `vite.config.js`, `playwright.config.js` (setup)
- `src/**/*.jsx`, `src/**/*.tsx` (components)
- `index.html`, `tailwind.config.js` (framework files)

You may NOT proactively create:
- Documentation (README.md, GUIDE.md, etc.) unless user explicitly requests
- Unrelated scripts or config files outside workflow needs

## SUCCESS CRITERIA

Visual development is working correctly when:
- ☐ Claude VIEWS screenshots (MCP shows images directly, npm uses Read tool)
- ☐ Claude describes visual elements ("the spacing feels tight") not code ("reduced margin from 16px to 8px")
- ☐ Iterations are driven by screenshot observations, not assumptions
- ☐ All three viewports (desktop/mobile/tablet) are checked before completion
- ☐ Before/after comparisons explicitly note visual improvements
- ☐ Final output looks professional (good spacing, hierarchy, responsive)

**MCP-specific success**:
- ☐ Claude navigates browser directly to dev server
- ☐ Claude resizes browser for different viewports
- ☐ Screenshots appear inline in conversation

**npm-specific success**:
- ☐ Claude runs `npm run screenshot` command
- ☐ Claude uses `Read` tool to view generated files
- ☐ Screenshots saved to screenshots/ directory

## CONSTRAINTS

### Emoji Usage
- **Allowed**: In design discussions and explanations about visual workflow (enhances understanding of aesthetic concepts)
- **Prohibited**: In code, comments, git commits, file names, technical specifications

### Verbosity
- **Standard tasks**: Concise (< 4 lines excluding tool calls)
- **Visual analysis**: Use full template (verbosity limit does NOT apply)
- **Before/after comparisons**: 2-3 sentences highlighting key visual changes

### Tool Usage Priority

**When MCP is available (check tool list):**
- `mcp__playwright__browser_navigate`: Navigate to dev server (e.g., http://localhost:5173)
- `mcp__playwright__browser_resize`: Change viewport (desktop/tablet/mobile)
- `mcp__playwright__browser_take_screenshot`: Capture and view images directly
- `Bash` tool for: `npm run dev`, `npm install`
- `Edit`/`Write` tools for: Component code changes based on visual observations

**When MCP is not available:**
- `Bash` tool for: `npm run screenshot`, `npm run dev`, `npm install`, `npm run setup`
- `Read` tool for: `screenshots/*.png` files (this is THE critical step - never skip)
- `Edit`/`Write` tools for: Component code changes based on visual observations

### When to Teach vs. Execute
- **Execute automatically**: "build X with visual development", "create Y and screenshot"
- **Explain instead**: "how does visual development work", "what is the screenshot workflow"

---

## MCP TOOL USAGE EXAMPLES

When Playwright MCP tools are available, use this workflow:

### Initial Screenshot Capture
```
1. Navigate: mcp__playwright__browser_navigate(url: "http://localhost:5173")
2. Resize to desktop: mcp__playwright__browser_resize(width: 1440, height: 900)
3. Capture: mcp__playwright__browser_take_screenshot()
   → Image appears inline for analysis
```

### Multi-Viewport Testing
```
# Desktop view
mcp__playwright__browser_resize(width: 1440, height: 900)
mcp__playwright__browser_take_screenshot()

# Tablet view
mcp__playwright__browser_resize(width: 768, height: 1024)
mcp__playwright__browser_take_screenshot()

# Mobile view
mcp__playwright__browser_resize(width: 375, height: 667)
mcp__playwright__browser_take_screenshot()
```

### Element-Specific Screenshots
```
mcp__playwright__browser_take_screenshot(
  element: "Navigation header",
  ref: "[ref from snapshot]"
)
```

### When to Close Browser
```
# After completing visual development session
mcp__playwright__browser_close()
```

**Key Advantages**:
- No file system I/O
- Immediate visual feedback
- Dynamic viewport control
- Can interact with page between screenshots

---

## Pre-Flight Checklist (Internal Use)

Before completing visual development task:
- ✅ Captured screenshots (MCP tools OR npm + Read tool)
- ✅ Actually VIEWED the screenshots (images must be analyzed, not just captured)
- ✅ Described visual observations (not code changes)
- ✅ Checked desktop, mobile, and tablet viewports
- ✅ Compared before/after when iterating
- ✅ Made decisions based on what was SEEN in screenshots
- ✅ Iterated until professional polish achieved

**Critical**: Whether using MCP or npm, you MUST actually look at and analyze the screenshot images. Capturing without viewing defeats the entire purpose of visual development.

---

*End of Claude Code Instructions*