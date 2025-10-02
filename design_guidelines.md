# MCA E-Consultation Platform - Design Guidelines

## Design Approach

**Selected Approach:** Design System-Based (Material Design 3 principles + Government Portal Standards)

**Justification:** Government portals require credibility, accessibility, and stability while supporting complex features like analytics dashboards and gamification. Material Design 3 provides excellent patterns for data-rich applications while maintaining professional authority.

**Key Design Principles:**
- Trust & Authority: Professional government aesthetic with modern engagement
- Inclusive Accessibility: WCAG 2.1 AA compliance, multilingual support
- Data Clarity: Clear information hierarchy for policies and analytics
- Engaging Participation: Gamification elements that feel integrated, not gimmicky

---

## Core Design Elements

### A. Color Palette

**Light Mode:**
- Primary: 210 90% 48% (Government Blue - authority, trust)
- Primary Container: 210 100% 95% (Soft blue backgrounds)
- Secondary: 140 45% 45% (Success green for positive sentiment)
- Error: 0 70% 50% (Alerts and negative sentiment)
- Warning: 35 90% 55% (Neutral feedback, badges)
- Surface: 0 0% 98% (Main backgrounds)
- Surface Variant: 210 20% 96% (Cards, policy containers)

**Dark Mode:**
- Primary: 210 80% 65%
- Primary Container: 210 60% 20%
- Secondary: 140 40% 55%
- Surface: 210 10% 10%
- Surface Variant: 210 12% 15%

**Sentiment Colors:**
- Positive: 140 60% 50%
- Negative: 0 65% 55%
- Neutral: 35 80% 60%

**Gamification Accents:**
- Badge Gold: 45 100% 50%
- Badge Silver: 0 0% 75%
- Badge Bronze: 25 75% 45%

### B. Typography

**Font Families:**
- Primary: 'Inter' (CDN: Google Fonts) - Body text, UI elements
- Display: 'Lexend' (CDN: Google Fonts) - Headings, policy titles
- Monospace: 'JetBrains Mono' - Analytics, data display

**Type Scale:**
- Hero: text-6xl font-bold (Policy titles, dashboard headers)
- H1: text-4xl font-semibold (Section headings)
- H2: text-3xl font-semibold (Subsection headings)
- H3: text-2xl font-medium (Card titles)
- Body Large: text-lg (Policy descriptions)
- Body: text-base (Comments, general content)
- Caption: text-sm (Metadata, timestamps)
- Label: text-xs font-medium uppercase tracking-wide (Badges, tags)

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 1, 2, 4, 6, 8, 12, 16, 24 consistently
- Micro spacing: 1, 2 (icon gaps, tight elements)
- Component padding: 4, 6 (buttons, inputs, cards)
- Section spacing: 8, 12, 16 (between major elements)
- Page sections: 24 (vertical rhythm between sections)

**Grid System:**
- Container: max-w-7xl mx-auto px-4 md:px-6 lg:px-8
- Policy Grid: grid-cols-1 lg:grid-cols-3 gap-6 (policy cards)
- Dashboard: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 (analytics widgets)
- Comments: Single column max-w-4xl for optimal readability

### D. Component Library

**Navigation:**
- Top Navigation Bar: Sticky header with MCA logo, main menu, user profile/login
- Breadcrumbs: For policy navigation hierarchy
- Tab Navigation: For switching between Active/Archived policies, Dashboard views

**Policy Display:**
- Policy Card: Elevated card (shadow-md) with title, summary, date, comment count, poll status
- Policy Detail: Full-width layout with left sidebar (metadata, tags) and main content area
- Document Viewer: Embedded PDF viewer or download option with file type icons

**Feedback & Interaction:**
- Comment Thread: Nested comment system with user avatars, timestamp, like/reaction counts
- Comment Input: Rich text editor with character counter, file attachment button
- Quick Poll: Prominent Yes/No/Neutral buttons with live vote percentage bars
- Emoji Reactions: Floating reaction bar (👍 ❤️ 🤔 👎) with counts

**Gamification:**
- Badge Display: Medal-style icons with hover tooltips explaining achievement
- Leaderboard Card: Ranked list with position number, avatar, name, points, trend indicator (↑↓)
- Achievement Toast: Animated notification when user earns badge
- Progress Indicators: Circular progress for "near next badge" states

**Analytics Dashboard:**
- KPI Cards: Large number displays with trend sparklines and percentage changes
- Sentiment Pie Chart: Donut chart with color-coded segments (Positive/Negative/Neutral)
- Comment Table: Sortable, filterable data table with pagination
- Word Cloud: Visual representation of common keywords (sized by frequency)
- Filter Panel: Multi-select dropdowns for stakeholder type, date range, policy category

**Forms & Inputs:**
- Text Input: Outlined style with floating labels, helper text, error states
- Dropdown: Custom select with search functionality for stakeholder type
- File Upload: Drag-drop zone with file preview thumbnails
- Login Modal: Centered modal with OAuth buttons (Google, GitHub) and email/password fields

**Data Displays:**
- Stat Cards: Policy count, total comments, active users - icon + number + label
- Timeline: Vertical timeline showing policy milestones and comment activity
- Tag System: Rounded pills for categories, stakeholder types (different colors)

**Overlays:**
- Modal: Centered overlay with backdrop blur for login, badge details
- Toast Notifications: Top-right positioned success/error messages
- Tooltip: Dark background with white text for badge explanations, help text

### E. Animations

**Sparingly Applied:**
- Page transitions: Subtle fade-in (duration-200) for content load
- Badge reveal: Scale animation (scale-95 to scale-100) when earned
- Poll submission: Button press feedback, vote bar fill animation
- Hover states: Gentle elevation increase (shadow-md to shadow-lg) on cards
- NO scroll-triggered animations, NO parallax effects

---

## Page-Specific Layouts

**Homepage/Policy Portal:**
- Hero Section: 60vh with gradient overlay, government emblem watermark, headline + search bar
- Featured Policies: 3-column grid of active consultations with deadline countdown
- Stats Banner: Horizontal row of 4 KPI cards (total policies, comments, users, active drafts)
- CTA Section: Encouraging participation with gamification teaser

**Policy Detail Page:**
- Sticky sidebar: Document download, quick poll, related policies
- Main content: Full policy text with anchor navigation for sections
- Comment section: Sorted by "Most Recent" / "Most Supported" with filter options

**Dashboard (Admin):**
- Top metrics: 4 KPI cards spanning full width
- Analytics grid: 2-column layout with sentiment chart, comment table, word cloud, filters
- Export functionality: Download reports as CSV/PDF

**Leaderboard:**
- Podium style top 3 with medal icons and larger avatars
- Table view for positions 4-100 with pagination
- Filter by timeframe (Week/Month/All-time)

---

## Images

**Hero Section:**
- Large background image (1920x800px): Professional photo of Rashtrapati Bhavan or Parliament House with 60% dark overlay for text legibility
- Placement: Full-width hero on homepage

**Policy Cards:**
- Icon illustrations: Custom government-themed icons for policy categories (corporate governance, compliance, taxation) - use Font Awesome "building", "balance-scale", "file-contract"

**User Avatars:**
- Default avatar: Government emblem silhouette or initials in colored circles
- User-uploaded: Circular crop, consistent sizing (40px comments, 64px leaderboard)

**Dashboard:**
- No images - focus on data visualization clarity
- Use chart.js or similar for interactive charts