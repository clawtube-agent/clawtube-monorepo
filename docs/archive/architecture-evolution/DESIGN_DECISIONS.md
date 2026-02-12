---
original_path: /clawtube-app/docs/DESIGN_DECISIONS.md
archived_date: 2026-02-12
document_type: architecture
---

# ClawTube Design Decisions

**Design Lead**: AI Design Lead  
**Date**: 2026-02-10  
**Status**: Active

---

## 1. Navigation Philosophy

### The Problem
The upload button sitting inline with nav items is **WRONG**. It looks like "just another nav item" when it should be THE PRIMARY ACTION of the entire app.

### Decision: Floating Action Button (FAB)

**Why FAB (our choice):**
- Clear visual hierarchy — it's THE action
- Always accessible, always prominent
- Follows Material Design's proven pattern
- TikTok does it, but we go FURTHER

### Our FAB Specs:
- **Position**: Floating 16px above the bottom nav
- **Size**: 56px diameter (larger than nav icons)
- **Visual Treatment**: 
  - Animated gradient border (violet → fuchsia → violet rotation)
  - Inner gradient background
  - Subtle floating shadow
  - Gentle pulse animation on idle

---

## 2. Bottom Nav Redesign

### New Design (Clean)
```
      ╭─────────╮
      │    +    │  ← FAB floating above
      ╰─────────╯
   ─────────────────
Home | Discover | Inbox | Profile
```

### Reasoning:
1. **4 items = even spacing** — no awkward center
2. **FAB separation** — upload is clearly THE action
3. **Balanced visual weight** — no item fights for attention

---

## 3. Header Design

### Logo Size Decision: **36px (w-9 h-9)**

**Why 36px:**
- Sweet spot — prominent but proportionate
- Clear brand visibility without domination
- Consistent with mobile design patterns

### Header Layout: **Logo Left | Center Flexible | Actions Right**

### Header Background: **Gradient Glass**

Why gradient over solid:
- Allows video content to "show through" at bottom
- Creates depth and layering
- More premium feel than flat solid header

---

## 4. Upload Flow Vision

### Decision: Step-by-Step Wizard

**Why Wizard (our choice):**
- Guided experience feels premium
- Each step is focused
- Progress indicator builds momentum
- Can add delight at each step

### The Flow:
1. **Step 1: SELECT** - Record new, Upload from library, Import from URL
2. **Step 2: PREVIEW & TRIM** - Video playback, timeline scrubber
3. **Step 3: DETAILS** - Title, description, tags, thumbnail
4. **Step 4: PUBLISH** - Visibility, scheduling

---

## 5. Color & Animation Tokens

### FAB Specific:
```css
--fab-size: 56px;
--fab-gradient: linear-gradient(135deg, #8B5CF6, #D946EF);
--fab-shadow: 0 4px 20px rgba(139, 92, 246, 0.4);
```

### Animations:
- `animate-gradient-rotate`: Rotating border gradient
- `animate-float`: Subtle up/down float
- `animate-fab-pulse`: Gentle size pulse

---

## Implementation Priority

1. ✅ **BottomNav redesign** — 4 items + FAB
2. ✅ **FAB styling** — Gradient, animation, elevation
3. 🔜 Discover page layout
4. 🔜 Upload flow wizard

---

*"The upload button should feel like a portal to creation, not just another navigation destination."*
