# TezCode Design System v1.0

> **Platform:** TezCode — One-on-one live coding education  
> **Version:** 1.0 (MVP)  
> **Last Updated:** May 2026  
> **Status:** Active

---

## Table of Contents

1. [Brand Overview](#1-brand-overview)
2. [Color Palette](#2-color-palette)
3. [Typography](#3-typography)
4. [Spacing & Layout](#4-spacing--layout)
5. [Components](#5-components)
6. [Visual Principles](#6-visual-principles)
7. [Usage Across Channels](#7-usage-across-channels)
8. [Accessibility](#8-accessibility)
9. [Do's & Don'ts](#9-dos--donts)
10. [LMS Dashboard Spec](#10-lms-dashboard-spec)

---

## 1. Brand Overview

| Property | Value |
|----------|-------|
| **Brand Name** | TezCode |
| **Vibe** | Dark, Premium, Professional |
| **Primary Use** | Educational platform for one-on-one coding classes |
| **Audience** | Aspiring developers, beginner to intermediate coders |
| **Use Cases** | LMS Dashboard, marketing website, posters, email templates |

### Brand Personality

- **Premium** — feels like a professional tool, not a toy
- **Trustworthy** — students feel safe and confident logging in
- **Focused** — no clutter, just what matters
- **Motivated** — encourages progress and consistency

---

## 2. Color Palette

### 2.1 Primary — Blue

| Name | Hex | Usage |
|------|-----|-------|
| Blue 950 | `#060F2B` | Darkest backgrounds, deep surfaces |
| Blue 900 | `#0F172E` | Primary dark background, sidebar |
| Blue 800 | `#1A2B52` | Card backgrounds, secondary surfaces |
| Blue 700 | `#2B4A8C` | Links, active nav items |
| Blue 600 | `#4A6FB8` | Hover states, borders |
| Blue 500 | `#6B8FD9` | Light accents |
| Blue 400 | `#8BA8E3` | Subtle highlights |
| Blue 100 | `#E3E9F8` | Light backgrounds (use on white) |
| Blue 050 | `#F0F4FD` | Barely-there backgrounds |

### 2.2 Secondary — Purple

| Name | Hex | Usage |
|------|-----|-------|
| Purple 900 | `#3D1F47` | Deep accent backgrounds |
| Purple 800 | `#5D2E70` | Premium accent backgrounds |
| Purple 700 | `#7B3F96` | Strong accents, gradients |
| Purple 600 | `#8B4FA3` | Borders, icons, subtle accents |
| Purple 400 | `#C08FD0` | Hover states |
| Purple 100 | `#F0E8F4` | Very light backgrounds |

### 2.3 Accent — Green (Success / CTA)

| Name | Hex | Usage |
|------|-----|-------|
| Green 700 | `#059669` | Hover state for primary buttons |
| Green 600 | `#10B981` | **Primary CTA, Join Class button, success states** |
| Green 500 | `#34D399` | Active states, highlights |
| Green 100 | `#D1FAE5` | Success backgrounds |

### 2.4 Accent — Orange (Warnings / Alerts)

| Name | Hex | Usage |
|------|-----|-------|
| Orange 700 | `#C2410C` | Hover for warning actions |
| Orange 600 | `#F97316` | Warnings, streak counter, urgent alerts |
| Orange 100 | `#FFEDD5` | Warning backgrounds |

### 2.5 Neutral

| Name | Hex | Usage |
|------|-----|-------|
| White | `#FFFFFF` | Primary backgrounds, card surfaces |
| Gray 900 | `#111827` | Primary body text on white |
| Gray 700 | `#374151` | Secondary body text |
| Gray 500 | `#6B7280` | Disabled states, hints, placeholders |
| Gray 300 | `#D1D5DB` | Subtle borders |
| Gray 200 | `#E5E7EB` | Dividers, input borders |
| Gray 100 | `#F3F4F6` | Alternate light backgrounds |

### 2.6 Semantic Colors

| Name | Hex | Usage |
|------|-----|-------|
| Success | `#10B981` | Completed, joined, submitted |
| Warning | `#F97316` | Due soon, upcoming, reschedule |
| Error | `#EF4444` | Failed, missed, error states |
| Info | `#4A6FB8` | Informational banners, notes |

### 2.7 Color Usage Guide

```
Dark surfaces (sidebar, header):   Blue 900 (#0F172E)
Card backgrounds:                  White (#FFFFFF) or Blue 800 (#1A2B52)
Primary action buttons:            Green 600 (#10B981)
Secondary action buttons:          Blue 700 (#2B4A8C) outline
Premium accents:                   Purple 600 (#8B4FA3)
Streak / energy indicators:        Orange 600 (#F97316)
Body text on white:                Gray 900 (#111827)
Body text on dark:                 White (#FFFFFF)
Muted / secondary text:            Gray 500 (#6B7280)
```

---

## 3. Typography

### 3.1 Font Families

| Role | Font | Fallback |
|------|------|----------|
| **Primary** | Inter | Poppins, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif |
| **Fallback** | Poppins | "Helvetica Neue", Arial, sans-serif |

> **Google Fonts import:**
> ```css
> @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');
> ```

### 3.2 Heading Scale

| Level | Size | Weight | Line Height | Letter Spacing | Usage |
|-------|------|--------|-------------|----------------|-------|
| H1 | 36px / 2.25rem | 800–900 | 1.15 | -0.03em | Page titles, hero headlines |
| H2 | 28px / 1.75rem | 700 | 1.25 | -0.02em | Major section headings |
| H3 | 22px / 1.375rem | 600 | 1.35 | -0.01em | Subsection headings |
| H4 | 18px / 1.125rem | 600 | 1.4 | 0 | Card titles, panel headings |
| H5 | 16px / 1rem | 600 | 1.5 | 0 | Small headings, labels |
| H6 | 14px / 0.875rem | 600 | 1.5 | 0.01em | Captions, overlines |

### 3.3 Body Text

| Type | Size | Weight | Line Height | Usage |
|------|------|--------|-------------|-------|
| Body Large | 18px / 1.125rem | 400 | 1.7 | Long-form text, descriptions |
| Body Regular | 16px / 1rem | 400 | 1.6 | Default paragraph text |
| Body Small | 14px / 0.875rem | 400 | 1.6 | Secondary info, meta text |
| Body XSmall | 12px / 0.75rem | 400 | 1.5 | Captions, timestamps, tags |

### 3.4 UI Text

| Type | Size | Weight | Usage |
|------|------|--------|-------|
| Button | 14px | 600 | All button labels |
| Label | 12px | 600 | Form labels, small headings |
| Nav Item | 14px | 500 | Sidebar navigation links |
| Badge | 12px | 600 | Status badges, pills |
| Overline | 11px | 600 | Section overlines (all caps, +0.08em letter spacing) |

### 3.5 Typography Color Rules

| Context | Color |
|---------|-------|
| H1–H3 on white background | Blue 900 `#0F172E` |
| H1–H3 on dark background | White `#FFFFFF` |
| Body on white | Gray 900 `#111827` |
| Body on dark | White `#FFFFFF` |
| Secondary text | Gray 700 `#374151` |
| Muted / hints | Gray 500 `#6B7280` |
| Links | Blue 700 `#2B4A8C` |
| Link hover | Blue 600 `#4A6FB8` |

---

## 4. Spacing & Layout

### 4.1 Spacing Scale (Base: 16px)

| Token | Size | Usage |
|-------|------|-------|
| `space-1` | 4px | Micro gaps (icon + label) |
| `space-2` | 8px | Compact spacing (nav items, badges) |
| `space-3` | 12px | Button padding vertical |
| `space-4` | 16px | **Base unit** — standard component padding |
| `space-6` | 24px | Card padding, section gaps |
| `space-8` | 32px | Large section breaks |
| `space-12` | 48px | Page-level section spacing |
| `space-16` | 64px | Major layout gaps |

### 4.2 Layout Grid

| Property | Value |
|----------|-------|
| Columns | 12 |
| Gutter | 16px |
| Margin | 24px (desktop) |
| Max Content Width | 1280px |
| Sidebar Width | 260px |
| Right Panel Width | 320px |
| Main Content | Remaining (fluid) |

### 4.3 Border Radius

| Token | Size | Usage |
|-------|------|-------|
| `radius-sm` | 4px | Small tags, tiny elements |
| `radius-md` | 8px | Buttons, inputs, small cards |
| `radius-lg` | 12px | Cards, modals, panels |
| `radius-xl` | 16px | Large cards, hero sections |
| `radius-full` | 9999px | Pills, avatars, badges |

### 4.4 Breakpoints

| Name | Width | Target |
|------|-------|--------|
| Desktop | ≥ 1280px | **Primary focus** |
| Laptop | ≥ 1024px | Supported |
| Tablet | ≥ 768px | Supported (later) |
| Mobile | < 768px | Future scope |

---

## 5. Components

### 5.1 Buttons

#### Primary Button (Green — Main CTA)
```
Background:    Green 600 (#10B981)
Text:          White (#FFFFFF)
Font:          14px, weight 600
Padding:       12px 24px
Border Radius: 8px
Border:        None
Hover:         Green 700 (#059669)
Active:        Scale 0.98
Disabled:      Gray 200 bg, Gray 500 text
```

**Used for:** Join Class, Submit Assignment, Enroll Now

#### Secondary Button (Blue Outline)
```
Background:    Transparent
Text:          Blue 700 (#2B4A8C)
Font:          14px, weight 600
Padding:       12px 24px
Border Radius: 8px
Border:        1.5px solid Blue 600 (#4A6FB8)
Hover:         Blue 100 bg (#E3E9F8)
Active:        Scale 0.98
```

**Used for:** View Progress, Reschedule, Cancel

#### Tertiary / Ghost Button
```
Background:    Transparent
Text:          Gray 700 (#374151)
Font:          14px, weight 600
Padding:       12px 24px
Border Radius: 8px
Border:        None
Hover:         Gray 100 bg (#F3F4F6)
```

**Used for:** Dismiss, Cancel (low priority)

#### Danger Button
```
Background:    #EF4444
Text:          White
Hover:         #DC2626
```

**Used for:** Delete, Remove

### 5.2 Input Fields

```
Height:          44px
Padding:         12px 16px
Border:          1px solid Gray 200 (#E5E7EB)
Border Radius:   8px
Background:      White
Font:            14px, weight 400, Gray 900
Placeholder:     Gray 500

Focus:           Border Blue 700 (#2B4A8C), shadow 0 0 0 3px Blue 100
Error:           Border #EF4444, shadow 0 0 0 3px #FEE2E2
Disabled:        Gray 100 bg, Gray 500 text, cursor not-allowed
```

### 5.3 Cards

#### Standard Card
```
Background:      White (#FFFFFF)
Border:          1px solid Gray 200 (#E5E7EB)
Border Radius:   12px
Padding:         24px
Shadow:          None (flat design)
Hover:           Gray 100 bg (clickable cards only)
```

#### Dark Card (for dark backgrounds)
```
Background:      Blue 800 (#1A2B52)
Border:          1px solid Blue 700 (#2B4A8C) at 30% opacity
Border Radius:   12px
Padding:         24px
```

#### Highlighted / Active Card
```
Background:      White
Border:          2px solid Blue 700 (#2B4A8C)
Border Radius:   12px
Padding:         24px
```

### 5.4 Badges & Pills

#### Status Badges
```
Font:          12px, weight 600
Padding:       4px 12px
Border Radius: 9999px (full)
```

| Status | Background | Text |
|--------|-----------|------|
| Completed | Green 100 `#D1FAE5` | Green 700 `#059669` |
| Upcoming | Orange 100 `#FFEDD5` | Orange 700 `#C2410C` |
| In Progress | Blue 100 `#E3E9F8` | Blue 700 `#2B4A8C` |
| Locked | Gray 100 `#F3F4F6` | Gray 500 `#6B7280` |
| Due Soon | Orange 100 `#FFEDD5` | Orange 700 `#C2410C` |

### 5.5 Navigation Sidebar

```
Width:           260px
Background:      Blue 900 (#0F172E)
Padding:         16px 12px
Position:        Fixed, full height

Logo area:       24px padding, bottom border 1px Blue 800

Nav Items:
  Padding:       10px 14px
  Border Radius: 8px
  Font:          14px, weight 500
  Color:         Gray 300 (#D1D5DB)
  Hover bg:      Blue 800 (#1A2B52)
  Active bg:     Blue 700 (#2B4A8C)
  Active text:   White (#FFFFFF)
  Icon size:     18px

Section labels:
  Font:          11px, weight 600
  Color:         Gray 500
  Text:          Uppercase
  Padding:       16px 14px 6px
```

### 5.6 Notification Bell

```
Icon size:       20px
Badge:           Green 600 (#10B981) circle, white number
Badge size:      18px diameter, 11px font
Badge position:  Top-right of icon
```

### 5.7 Accordion (Lesson History)

```
Item border:     1px solid Gray 200 bottom
Header padding:  16px 20px
Font:            15px, weight 600, Gray 900
Icon:            Chevron right (collapsed) → Chevron down (expanded)
Hover:           Gray 100 background

Content padding: 0 20px 20px
Content font:    14px, weight 400, Gray 700
Content bg:      White

Transition:      200ms ease
```

### 5.8 Progress Bar

```
Track:           Gray 200 (#E5E7EB), 8px height, radius-full
Fill:            Blue 700 → Purple 600 (gradient)
Animated:        Transition 600ms ease on load
Label:           Right-aligned, 13px, weight 600, Blue 700
```

### 5.9 Avatar / User Icon

```
Size:            40px (standard), 32px (compact)
Border Radius:   Full (circle)
Font:            14px, weight 600
Colors:          Blue 800 bg, White text (default)
                 Purple 800 bg, White text (alternate)
```

---

## 6. Visual Principles

### 6.1 Dark & Premium First

- **Sidebar and header always dark** (Blue 900)
- **Content areas white** for contrast and readability
- **Purple accents** used sparingly for premium moments (streak, achievement)
- **No gradients** on backgrounds — flat color only
- **No box shadows** — use border and color contrast instead

### 6.2 Clarity Over Decoration

- Every element on screen must serve a purpose
- Remove anything decorative that doesn't help the student
- If in doubt, take it out

### 6.3 Hierarchy

1. **Size** — bigger = more important
2. **Weight** — bolder = more important
3. **Color** — green for action, blue for information, gray for secondary
4. **Spacing** — more space around = more important

### 6.4 Consistency

- All cards look the same
- All buttons follow the three-tier system (primary / secondary / tertiary)
- All inputs match exactly
- Same border radius for same component type — always

### 6.5 Motion & Transitions

- **Hover:** 150ms ease
- **Accordion expand/collapse:** 200ms ease
- **Page transitions:** 250ms fade
- **No heavy animations** — this is a productivity tool, not a game

---

## 7. Usage Across Channels

### 7.1 LMS Dashboard

```
Primary bg:      Blue 900 (sidebar) + White (content)
Headings:        Blue 900 on white, White on dark
Body text:       Gray 900 on white
CTA buttons:     Green 600 (Join Class, Submit)
Secondary btns:  Blue 700 outline
Accents:         Orange 600 (streak), Purple 600 (milestones)
Cards:           White, Gray 200 border
```

### 7.2 Marketing Website

```
Primary bg:      White
Headings:        Blue 900
Body text:       Gray 700
Hero section:    Blue 900 bg, White text
CTA buttons:     Green 600
Secondary btns:  Blue 700 outline
Accent sections: Purple 800 bg for premium messaging
```

### 7.3 Email Templates

```
Background:      Gray 100 outer, White inner
Headings:        Blue 900
Body:            Gray 700
CTA button:      Green 600
Footer text:     Gray 500
Max width:       600px
```

### 7.4 Posters & Marketing Materials

```
Use bold H1 in Blue 900 or White
Green 600 for standout elements
Purple 800 for premium / certification messaging
Orange 600 for urgency / deadlines
Minimum font size: 16px for body text
```

---

## 8. Accessibility

### 8.1 Color Contrast

| Pairing | Ratio | Standard |
|---------|-------|---------|
| White text on Blue 900 | 18.1:1 | ✅ AAA |
| Gray 900 on White | 16.1:1 | ✅ AAA |
| Blue 700 on White | 7.2:1 | ✅ AAA |
| Green 600 on White | 4.6:1 | ✅ AA |
| Gray 500 on White | 4.5:1 | ✅ AA (minimum) |

> Never use Gray 300 or lighter for text on white.

### 8.2 Focus States

All interactive elements must have visible focus rings:
```
outline: 2px solid Blue 600 (#4A6FB8)
outline-offset: 2px
```

### 8.3 Touch Targets

- All buttons and links minimum 44×44px
- Accordion items minimum 48px height

### 8.4 Keyboard Navigation

- Tab order follows visual layout (top to bottom, left to right)
- All interactive elements reachable via keyboard
- Modals trap focus until closed

---

## 9. Do's & Don'ts

### ✅ Do

- Use the color palette — no custom colors
- Follow the typography hierarchy exactly
- Use Inter as the primary font (Poppins as fallback)
- Leave generous whitespace (16px minimum)
- Use Green 600 for all primary CTAs
- Use Purple accents only for premium / milestone moments
- Keep sidebar Blue 900 on all screens
- Use badges to communicate status (completed, upcoming, locked)

### ❌ Don't

- Invent colors outside the palette
- Mix font families in the same context
- Use shadows or gradients
- Use more than 3 colors in a single component
- Make body text smaller than 12px
- Use weight 600 or 700 for body paragraph text
- Use colored backgrounds behind large text blocks
- Use ALL CAPS except for overlines

---

## 10. LMS Dashboard Spec

### 10.1 Page Structure

```
┌────────────────────────────────────────────────────┐
│  Header (full width, Blue 900, 64px)               │
├──────────┬─────────────────────────┬───────────────┤
│          │                         │               │
│ Sidebar  │   Main Content          │  Right Panel  │
│ 260px    │   (fluid)               │  320px        │
│ Blue 900 │   White bg              │  White bg     │
│          │                         │               │
└──────────┴─────────────────────────┴───────────────┘
```

### 10.2 Sidebar Navigation Links

```
MAIN
- Dashboard
- My Courses
- Schedule

COMMUNITY
- Messages        [unread badge]
- Notifications   [unread badge]
- Community

ACCOUNT
- Settings
- Logout
```

### 10.3 Main Content Area (Dashboard)

**Section 1: Course Progress Banner**
- Course name (H2, White on Blue 900 background)
- Streak counter (Orange 600)
- Progress (Day X of 111)
- "Continue →" button (Green 600)

**Section 2: Active Bootcamp Card**
- Course name (H4)
- Progress bar (Blue → Purple)
- Stats row: Classes Done / Remaining / Assignments / Projects
- "View Full Progress →" button (Blue 700 outline)

**Section 3: Two-column row**
- Left: Weekly Activity (bar chart, days of week)
- Right: Upcoming Classes (list, 2–3 items, Join button)

**Section 4: Recent Class Notes**
- 3 cards in a row
- Each: Day number, topic name, date
- Click → opens note detail

### 10.4 Right Panel

**Calendar Widget**
- Current month
- Class days highlighted (Blue 700 dot)
- Today highlighted (Blue 700 circle)
- Next class label below

**Student Stats Card**
- Avatar + name
- Classes done / Day streak / Projects / Completion %

**Quick Notes**
- Last 3 entries
- Title (Day + topic) + one-line preview
- "All notes" link

### 10.5 Join Class Button States

| State | Style | When |
|-------|-------|------|
| Default (no class today) | Gray, disabled | Non-class day |
| Upcoming (class in 2+ hrs) | Blue 700 outline | Class day, 2+ hours before |
| Ready to join (< 1 hour) | Green 600, pulsing dot | Within 1 hour of class |
| Live now | Green 600, "Live" badge | During class time |
| Completed | Gray, "Done ✓" | After class |

---

## Changelog

| Version | Date | Notes |
|---------|------|-------|
| 1.0 | May 2026 | Initial design system — MVP scope |

---

*TezCode Design System — Built for clarity, speed, and premium educational experience.*
