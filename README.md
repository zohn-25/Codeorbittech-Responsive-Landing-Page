# ⚡ PulseFlow AI — Responsive SaaS Landing Page

A responsive, high-converting, modern SaaS landing page designed for **PulseFlow AI** — a next-generation autonomous AI workflow orchestration and data intelligence engine. 

Built with modern semantic **HTML5**, **Vanilla CSS (Flexbox & CSS Grid)**, and lightweight **Vanilla JavaScript**. Features an ultra-sleek dark/light theme, interactive workflow sandbox, animated pricing toggles, real-time counters, mobile navigation drawer, and seamless responsiveness across all screen sizes.

---

## 🌟 Live Preview & Screenshots

- **Desktop Experience**: 3D glassmorphic cards, glowing ambient backgrounds, multi-column CSS Grid layouts, interactive sandbox simulator, and responsive navbar.
- **Tablet Experience**: Adaptive 2-column grids, optimized touch targets, and balanced spacing.
- **Mobile Experience**: Responsive 1-column layouts, slide-out hamburger navigation drawer, and fluid typography.

---

## 🛠️ Technologies Used

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Semantic layout structure, accessibility attributes (`aria-*`), SEO meta tags, and open graph markup |
| **CSS3 (Vanilla)** | CSS Grid & Flexbox layouts, CSS Custom Properties (Design Tokens), Glassmorphism, animations, keyframes, and media queries |
| **JavaScript (ES6+)** | Theme switcher (Dark/Light), mobile slide-out drawer, scroll spy, interactive sandbox tabs, pricing calculation, number counters, and toast notifications |
| **Google Fonts** | `Plus Jakarta Sans` (body copy) & `Outfit` (high-impact headlines) |
| **SVG Icons** | Scalable, lightweight vector graphics and custom gradients |

---

## ✨ Key Features & Sections

1. **Header & Navigation (Flexbox)**:
   - Sticky glassmorphic navbar with backdrop blur.
   - Dynamic Dark / Light theme switcher with `localStorage` persistence.
   - Mobile hamburger menu triggering a slide-out drawer.
   - Smooth-scrolling navigation with active link tracking (ScrollSpy).

2. **Hero Section (CSS Grid & Flexbox)**:
   - Announcement sparkle pill badge.
   - High-contrast typography with shimmering gradient text.
   - Dual Call-to-Action buttons + "Watch Demo" interactive modal trigger.
   - Live social proof customer avatar stack.
   - Glassmorphic live pipeline simulator card with glowing node connectors and real-time terminal output.

3. **Infinite Client Logo Marquee**:
   - Continuous seamless CSS marquee animation showcasing partner brands.

4. **Features Section (CSS Grid Layout)**:
   - 6 detailed cards showcasing autonomous multi-agent pipelines, drag-and-drop canvas, stream processing, 500+ connectors, SOC-2 security, and telemetry.
   - Featured multi-column span card styling.

5. **Interactive Workflow Sandbox**:
   - Real-time tab switcher between Data Ingestion, Agent Reasoning, Action Dispatch, and Analytics Sync.
   - Interactive live simulation trigger and "Copy Code" clipboard integration.

6. **Stats & Metrics (CSS Grid)**:
   - 4-column performance metrics with smooth animated number counters triggered on scroll via `IntersectionObserver`.

7. **Pricing Section (CSS Grid + Flexbox)**:
   - Monthly vs Annual billing toggle switch with dynamic -20% discount calculation.
   - 3 tiered pricing cards (Starter, Pro [Featured Glow], Enterprise) with detailed feature checklists.

8. **Testimonials & Social Proof**:
   - Customer feedback cards with 5-star ratings, author avatars, and company roles.

9. **Interactive FAQ Accordion**:
   - Smooth animated expandable accordion items with accessible keyboard/click controls.

10. **High-Impact CTA Banner**:
    - Radiant gradient card with email subscription form and instant animated toast feedback.

11. **Comprehensive Footer (Multi-Column Grid)**:
    - 5-column link architecture, live system uptime status indicator, social media links, and back-to-top button.

---

## 📱 Responsive Design & Breakpoint Testing

The stylesheet has been crafted and tested across all major device viewports:

| Device Category | Viewport Width | Layout Behavior |
| :--- | :--- | :--- |
| **Large Desktop / 4K** | `1440px+` | Full 3-column CSS Grid, 5-column footer, maximum container width (1240px) |
| **Laptops & Desktops** | `1024px – 1280px` | 3-column feature grid, balanced hero grid layout |
| **Tablets** | `768px – 1024px` | 2-column feature grid, 2-column stats, adapted sandbox |
| **Mobile Large / Landscape** | `480px – 768px` | 1-column layouts, hamburger navigation drawer, stacked footer |
| **Mobile Small / Portrait** | `320px – 480px` | Fluid clamp typography, full-width CTA buttons, 1-column cards |

---

## 🚀 Setup & Local Execution Instructions

### Prerequisites
You only need a modern web browser (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari) and optionally a lightweight local HTTP server.

### Option 1: Quick Launch (Direct File)
Simply double click or open the `index.html` file in any modern web browser:
```bash
# In Windows PowerShell:
start index.html
```

### Option 2: Run with Python HTTP Server (Recommended)
```bash
# Navigate to the project folder
cd "Responsive Landing Page"

# Start a local web server on port 8000
python -m http.server 8000
```
Then navigate to: **[http://localhost:8000](http://localhost:8000)** in your browser.

### Option 3: Run with Node.js / `npx serve`
```bash
npx -y serve . -p 8000
```

---

## 🧪 Testing with Browser Developer Tools

To test responsiveness and interactions using Chrome/Firefox/Edge DevTools:
1. Open [http://localhost:8000](http://localhost:8000) in your browser.
2. Press `F12` or `Ctrl + Shift + I` (`Cmd + Option + I` on macOS) to open Developer Tools.
3. Click the **Toggle Device Toolbar** icon (`Ctrl + Shift + M`).
4. Select preset devices or test custom viewports:
   - **iPhone 14 / 15 Pro** (`393 x 852`)
   - **Samsung Galaxy S20** (`360 x 800`)
   - **iPad Air / Pro** (`820 x 1180` / `1024 x 1366`)
   - **Desktop HD** (`1920 x 1080`)
5. Test interactive components:
   - Click the theme toggle icon in the header (Moon / Sun) to test Dark and Light modes.
   - Click the hamburger menu on mobile viewports to inspect the slide-out navigation.
   - Switch billing between Monthly and Yearly in the pricing section.
   - Click through the tabs in the Interactive Sandbox.
   - Expand questions in the FAQ accordion.

---

## 🔗 GitHub Repository Link

- **Repository**:[https://github.com/zohn-25/Codeorbittech-Responsive-Landing-Page.git]


---

## 📄 License
Distributed under the **MIT License**. Free for personal and commercial use.
