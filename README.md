# Role & Objective
Act as a Principal Design Engineer and Staff Frontend Architect. Build an ultra-clean, formal, interactive portfolio website for **[Your Name]**, a **[Your Role, e.g., Senior Product Engineer / Solutions Architect]**. The interface must embody Apple's Human Interface Guidelines (macOS Sequoia / iOS 18)—defined by tactile depth, frosted glass translucency, crisp hairline borders, effortless physics, and executive professionalism.

# Tech Stack
- **Framework:** Next.js (App Router) or React (Vite) with TypeScript
- **Styling:** Tailwind CSS
- **Animations:** Framer Motion (strictly use spring physics: `stiffness: 300, damping: 30` for tactile, native-feeling interactions)
- **Icons:** Lucide React (thin/regular stroke weights `1.5px`)

# Visual Identity & Apple-Inspired Design System
- **Theme:** Seamless Light Mode (default, crisp off-white `#F5F5F7` canvas with pure `#FFFFFF` elevated cards) and Dark Mode (deep `#000000` / `#1C1C1E` Apple dark surfaces).
- **Materials & Depth:** Use macOS-style frosted glass (`backdrop-blur-xl bg-white/75 dark:bg-zinc-900/75`), subtle inner highlights, and ultra-fine `1px` borders (`border-black/5 dark:border-white/10`).
- **Typography:** System-native SF Pro / Inter typography with tight tracking (`-0.02em`) on headings, generous line-height on body text, and tabular numbers (`tabular-nums`) for all metrics, dates, and benchmarks.
- **Accent Color:** Single refined system tint (**[Choose Tint, e.g., Classic Apple Blue `#0071E3` or Slate Graphite `#475569`]**) reserved strictly for active states and primary actions.

# Interactive Webpage Flow & Architecture
1. **macOS Dynamic Floating Dock / Top Pill Bar:**
   - Minimalist top navigation bar featuring a live status indicator, section jump-links with a sliding segmented-control background (`layoutId` pill animation), and a clean theme switcher.
2. **Executive Hero & Key Impact Benchmarks:**
   - Formal introduction with a clear, authoritative headline and concise summary.
   - **Interactive Benchmark Strip:** A 3-to-4 column horizontal metric bar (e.g., `99.98% Uptime`, `$4.2M Revenue Impact`, `40ms Latency Reduction`, `12+ Enterprise Launches`) with animated number counters on scroll and hover tooltips explaining the context behind each metric.
3. **Interactive Career & Milestone Timeline (Core Feature):**
   - **Scroll-Linked Progress Spine:** A vertical hairline track that fills smoothly as the user scrolls down the page.
   - **Chronological Milestone Nodes:** Each node displays the year/quarter, company/organization, role title, and key benchmark badge.
   - **Interactive iOS-Style Accordion / Sheet Expansion:** Clicking any milestone smoothly expands a detailed breakdown containing:
     - *Context & Challenge*
     - *Key Deliverables & Architecture*
     - *Quantified Benchmarks* (visualized with clean progress bars or before/after comparison pills).
   - **Filter Pills:** Segmented control at the top of the timeline to filter milestones by `[All Milestones | Leadership | Engineering | Key Releases]`.
4. **Curated Case Studies (iOS App-Store Card Style):**
   - Clean 2-column grid of high-contrast cards with subtle scale-on-hover (`scale: 1.015`).
   - Clicking a card triggers a macOS-style centered modal sheet with a dimmed, blurred backdrop, displaying full case study metrics, live links, and system diagrams.
5. **Formal Contact & Credentials Footer:**
   - Clean, distraction-free footer with one-click email copy (with native-style checkmark feedback), downloadable CV/Resume trigger, and LinkedIn/GitHub links.

# Technical & Quality Constraints
- **Data Architecture:** Centralize all bio details, timeline milestones, benchmark numbers, and case studies into a single strongly-typed `data/portfolio.ts` file.
- **Accessibility & Polish:** Support `prefers-reduced-motion`, full keyboard escape/tab navigation for modals and timeline items, and flawless mobile responsiveness (timeline spine shifts cleanly to the left edge on mobile).

# Execution Steps
1. Scaffold the project structure, Tailwind theme tokens (glassmorphism utilities & typography), and `data/portfolio.ts` with realistic, formal executive/engineering placeholder data.
2. Build the `BenchmarkStrip` and `InteractiveTimeline` components first, ensuring the scroll-linked spine and Framer Motion `layoutId` segmented controls feel fluid and responsive.
3. Assemble the Hero, Case Study modal sheets, and Footer into a cohesive single-page flow.
