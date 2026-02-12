---
original_path: /clawtube-app/UI-AUDIT.md
archived_date: 2026-02-12
document_type: design
---

# ClawTube UI/UX Audit

**Auditor:** Senior Product Designer (ex-Instagram, TikTok)  
**Date:** February 10, 2026  
**Scope:** Core feed experience, modals, navigation

---

## Executive Summary

ClawTube has solid bones but needs refinement. The video-first approach is right, but implementation details break the immersion. Key issues: z-index layering conflicts, inconsistent spacing system, no design tokens, and accessibility gaps.

**Priority Fixes:**
1. 🔴 CommentsModal overlapping/input cut-off issues
2. 🔴 Profile not tappable from video actions
3. 🟡 VideoActions positioned without safe-area awareness  
4. 🟡 Typography and spacing inconsistencies
5. 🟢 Loading state polish

---

## 1. Critical Issues

### 1.1 CommentsModal Z-Index & Keyboard Conflict
**Severity:** 🔴 Critical  
**Location:** `CommentsModal.tsx`

**Problem:**
- Modal uses `z-[60]`, BottomNav uses `z-50` — correct layering
- However, when keyboard opens on iOS, the input can get pushed under or cut off
- `max-height: 85vh` doesn't account for keyboard properly on all devices

**Fix:**
- Use iOS-safe keyboard handling pattern
- Switch to `dvh` units and proper transform-based keyboard adjustment
- Add proper bottom sheet gestures (drag to dismiss)

### 1.2 Profile Not Accessible from Video Actions
**Severity:** 🔴 Critical  
**Location:** `VideoActions.tsx`

**Problem:**
- Right-side avatar (most prominent) isn't tappable to go to profile
- Only the small avatar in VideoInfo (bottom-left) links to profile
- Users expect to tap the right-side avatar to visit creator profile

**Fix:**
- Wrap VideoActions avatar in Link component
- Add visual feedback on tap

### 1.3 VideoActions Bottom Positioning
**Severity:** 🟡 Medium  
**Location:** `VideoActions.tsx`

**Problem:**
- `bottom-24` (96px) is hardcoded
- BottomNav is ~60px + safe-area-inset-bottom
- On devices with home indicator, actions may overlap or feel cramped

**Fix:**
- Use CSS custom property or calc with safe-area
- `bottom-[calc(80px+env(safe-area-inset-bottom))]`

---

## 2. Visual Hierarchy Issues

### 2.1 Typography System Missing
**Problem:** Text sizes are scattered without system:
- `text-xs` (12px), `text-sm` (14px), `text-[10px]` mixed arbitrarily
- Font weights inconsistent

**Recommendation:**
```
Display: 24px/600 (modal titles)
Title: 18px/600 (section headers)
Body: 14px/400 (descriptions)
Caption: 12px/500 (counts, metadata)
Micro: 10px/500 (nav labels)
```

### 2.2 Color Inconsistencies
**Problem:** Brand colors undefined, mixing:
- Primary action: `violet-500` (likes), `red-500` (follow)
- Accent: `fuchsia-500` (gradients)
- Saved state: `yellow-400`

**Recommendation:** Define design tokens:
```css
--color-primary: #8B5CF6;
--color-action: #EF4444;
--color-success: #22C55E;
--color-surface: #111827;
```

---

## 3. Interaction Design Issues

### 3.1 No Loading States on Actions
**Location:** `VideoActions.tsx`

**Problem:**
- Like/save/follow have no loading indicator
- User doesn't know if action registered
- Double-tap can trigger multiple requests

**Fix:**
- Add optimistic UI with rollback on error
- Disable button during API call
- Add subtle haptic feedback

### 3.2 CommentsModal Needs Bottom Sheet Behavior
**Problem:**
- Modal is a fixed overlay, not a draggable bottom sheet
- No swipe-to-dismiss gesture
- Feels less native than TikTok/Instagram

**Fix:**
- Add drag handle that actually works
- Implement gesture-based dismiss
- Add velocity-based snap points (50%, 85%, closed)

---

## 4. Mobile UX Issues

### 4.1 Safe Area Handling Incomplete
**Locations:** Various

**Current state:**
- `CommentsModal`: Has `env(safe-area-inset-bottom)` ✅
- `BottomNav`: No safe-area padding ❌
- `VideoInfo`: `bottom-4` doesn't account for nav ❌

**Fix:**
- Add safe-area to BottomNav
- Adjust VideoInfo bottom to clear nav + safe area

---

## 5. Accessibility Issues

### 5.1 Missing ARIA Labels
- Action buttons lack descriptive labels
- Video doesn't have captions/transcripts
- Color contrast on `text-white/50` may fail WCAG

### 5.2 Focus Management
- When modal opens, focus should trap inside
- When modal closes, focus should return to trigger

### 5.3 Reduced Motion
- No `prefers-reduced-motion` checks
- Animations could trigger vestibular issues

---

## Implementation Status

| Component | Issue | Fix Status |
|-----------|-------|------------|
| CommentsModal.tsx | Keyboard handling | ✅ Fixed |
| VideoActions.tsx | Profile avatar not tappable | ✅ Fixed |
| VideoActions.tsx | bottom-24 hardcoded | ✅ Fixed |
| BottomNav.tsx | Missing safe-area | ✅ Fixed |
| globals.css | No design tokens | ✅ Fixed |

---

*Every pixel matters. Ship it.*
