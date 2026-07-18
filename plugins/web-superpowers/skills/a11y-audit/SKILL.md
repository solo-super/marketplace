---
name: a11y-audit
description: Audit web pages and components for WCAG 2.1 AA compliance. Checks semantic HTML, ARIA, color contrast, keyboard navigation, and screen reader compatibility.
use_when: User is preparing a site for launch, fixing accessibility issues, or validating WCAG compliance before delivery.
user-invocable: true
---

<objective>
Ensure web pages meet WCAG 2.1 Level AA accessibility standards. Validates semantic HTML, ARIA patterns, color contrast, focus management, and provides actionable fixes for violations.
</objective>

<quick_start>
1. Read HTML/Astro files for the page
2. Audit against WCAG 2.1 Level A and AA criteria
3. Check for common accessibility anti-patterns
4. Generate structured pass/fail report
5. Provide specific fixes for each violation
</quick_start>

<wcag_2_1_requirements>

## Level A (Critical - Must Pass)

| Criterion | Check | Implementation |
|-----------|-------|----------------|
| **1.1.1 Non-text Content** | All images have alt text | `<img alt="Descriptive text">` |
| **1.3.1 Info and Relationships** | Semantic HTML structure | Use `<nav>`, `<main>`, `<article>`, not just `<div>` |
| **1.3.2 Meaningful Sequence** | Logical reading order | DOM order matches visual order |
| **2.1.1 Keyboard** | All functionality via keyboard | No mouse-only interactions |
| **2.4.1 Bypass Blocks** | Skip navigation link | First focusable element links to `#main-content` |
| **2.4.2 Page Titled** | Descriptive `<title>` | Unique, descriptive page title |
| **2.4.4 Link Purpose** | Descriptive link text | No "click here" or "read more" alone |
| **3.1.1 Language of Page** | `<html lang>` attribute | `<html lang="en">` or appropriate |
| **3.2.2 On Input** | No unexpected context changes | Form inputs don't auto-submit |
| **4.1.1 Parsing** | Valid HTML | No duplicate IDs, proper nesting |
| **4.1.2 Name, Role, Value** | Proper ARIA or native elements | Buttons are `<button>`, not `<div onclick>` |

## Level AA (Required - Must Pass)

| Criterion | Check | Implementation |
|-----------|-------|----------------|
| **1.4.3 Contrast (Minimum)** | 4.5:1 for normal text | Text vs background contrast |
| **1.4.3 Contrast (Minimum)** | 3:1 for large text (18pt+) | Headings, large UI text |
| **1.4.5 Images of Text** | Avoid text in images | Use real text with CSS styling |
| **2.4.5 Multiple Ways** | Navigation + search/sitemap | At least two ways to find pages |
| **2.4.6 Headings and Labels** | Descriptive headings/labels | Clear, informative text |
| **2.4.7 Focus Visible** | Visible focus indicator | `:focus-visible` styles on all interactive elements |
| **3.1.2 Language of Parts** | `lang` on foreign language sections | `<span lang="es">Hola</span>` |
| **3.2.3 Consistent Navigation** | Same nav order across pages | Header/footer structure consistent |
| **3.2.4 Consistent Identification** | Same icons/labels for same functions | Search icon always means search |

</wcag_2_1_requirements>

<common_issues>

## Anti-Patterns to Check

### Semantic HTML Violations

```html
<!-- BAD: Divs for everything -->
<div class="button" onclick="submit()">Submit</div>
<div class="nav">
  <div onclick="navigate()">Home</div>
</div>

<!-- GOOD: Semantic elements -->
<button type="submit">Submit</button>
<nav>
  <a href="/">Home</a>
</nav>
```

### Missing ARIA or Incorrect Usage

```html
<!-- BAD: No label -->
<input type="text" placeholder="Email">

<!-- GOOD: Explicit label -->
<label for="email">Email</label>
<input type="text" id="email" name="email">

<!-- BAD: Redundant ARIA -->
<button aria-label="Submit">Submit</button>

<!-- GOOD: Let native semantics work -->
<button>Submit</button>
```

### Focus Management Issues

```html
<!-- BAD: No focus styles -->
button:focus { outline: none; }

<!-- GOOD: Clear focus indicator -->
button:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
}
```

### Color Contrast Failures

```css
/* BAD: Insufficient contrast */
color: #999; /* 2.8:1 on white - fails AA */

/* GOOD: Sufficient contrast */
color: #666; /* 5.7:1 on white - passes AA */
```

### Images Without Alt Text

```html
<!-- BAD: Missing alt -->
<img src="logo.png">

<!-- BAD: Redundant alt -->
<img src="logo.png" alt="Logo image">

<!-- GOOD: Descriptive alt -->
<img src="logo.png" alt="Company Name">

<!-- GOOD: Decorative images -->
<img src="decoration.png" alt="">
```

### Skip Link Missing

```astro
<!-- GOOD: Skip link pattern -->
<a href="#main-content" class="skip-link">
  Skip to main content
</a>

<style>
  .skip-link {
    position: absolute;
    top: -40px;
    left: 0;
    background: var(--primary);
    color: white;
    padding: 8px 16px;
    z-index: 100;
    transition: top 0.2s;
  }

  .skip-link:focus {
    top: 0;
  }
</style>
```

### Heading Hierarchy Violations

```html
<!-- BAD: Skipping levels -->
<h1>Page Title</h1>
<h3>Subsection</h3> <!-- Skipped h2 -->

<!-- GOOD: Proper hierarchy -->
<h1>Page Title</h1>
<h2>Section</h2>
<h3>Subsection</h3>
```

### Touch Target Size Issues

```css
/* BAD: Too small for touch */
.button {
  padding: 2px 4px; /* ~20px total */
}

/* GOOD: Meets 44x44px minimum */
.button {
  min-height: 44px;
  padding: 12px 24px;
}
```

### External Links Without Indication

```html
<!-- BAD: No indication -->
<a href="https://external.com">Link</a>

<!-- GOOD: Screen reader indication -->
<a href="https://external.com" target="_blank">
  Link
  <span class="sr-only">(opens in new tab)</span>
</a>
```

</common_issues>

<audit_process>

## Step-by-Step Audit

**Step 1: Read Files**
- Main HTML/Astro layout
- Component files referenced
- Global CSS files

**Step 2: Level A Checks**
- [ ] All `<img>` tags have `alt` attribute (can be empty for decorative)
- [ ] Semantic HTML used (`<nav>`, `<main>`, `<header>`, `<footer>`, `<article>`, `<section>`)
- [ ] Single `<h1>` per page
- [ ] Skip link exists as first focusable element
- [ ] All form inputs have associated `<label>` (via `for`/`id` or wrapping)
- [ ] `<html lang="...">` attribute present
- [ ] Links have descriptive text (not "click here" or "read more" alone)
- [ ] No duplicate `id` attributes
- [ ] Interactive elements are `<button>` or `<a>`, not `<div onclick>`

**Step 3: Level AA Checks**
- [ ] `:focus-visible` styles defined for all interactive elements
- [ ] Focus indicator has sufficient contrast (3:1 minimum)
- [ ] Heading hierarchy is logical (h1 → h2 → h3, no skips)
- [ ] Color not sole indicator of information (use icons/text too)
- [ ] Touch targets are minimum 44x44px
- [ ] External links indicate they open in new tab (for screen readers)
- [ ] Navigation is consistent across pages

**Step 4: Color Contrast Audit**
- Extract color values from CSS
- Calculate contrast ratios for text/background pairs
- Flag ratios below 4.5:1 (normal text) or 3:1 (large text)

**Step 5: ARIA Audit**
- Check for unnecessary ARIA (native semantics preferred)
- Validate ARIA roles, states, properties
- Ensure `aria-label` is only used when native label insufficient

**Step 6: Generate Report**
- List all violations with severity (A vs AA)
- Provide specific line numbers and fixes
- Calculate pass/fail percentage

</audit_process>

<color_contrast_calculation>

## Calculating Contrast Ratios

WCAG uses relative luminance to calculate contrast:

```
Contrast Ratio = (L1 + 0.05) / (L2 + 0.05)

Where:
- L1 = relative luminance of lighter color
- L2 = relative luminance of darker color
```

### WCAG Thresholds

| Text Size | Minimum Ratio | Level |
|-----------|---------------|-------|
| Normal text (<18pt) | 4.5:1 | AA |
| Large text (≥18pt or ≥14pt bold) | 3:1 | AA |
| UI components, graphics | 3:1 | AA |

### Common Color Pairs (on white #FFFFFF)

| Color | Hex | Ratio | Pass? |
|-------|-----|-------|-------|
| Black | #000000 | 21:1 | ✅ AAA |
| Dark gray | #666666 | 5.74:1 | ✅ AA |
| Medium gray | #767676 | 4.54:1 | ✅ AA (normal) |
| Light gray | #999999 | 2.85:1 | ❌ Fail |
| Primary blue | #1B9AAA | 3.45:1 | ❌ Fail (normal), ✅ Pass (large) |

### Tools for Manual Checking

- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Coolors Contrast Checker](https://coolors.co/contrast-checker)
- Chrome DevTools: Inspect element → Contrast ratio in color picker

</color_contrast_calculation>

<screen_reader_utilities>

## Required CSS Utilities

### Visually Hidden (Screen Reader Only)

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

### Focus Visible (Modern Approach)

```css
/* Remove default outline */
*:focus {
  outline: none;
}

/* Add custom focus indicator only for keyboard navigation */
*:focus-visible {
  outline: 2px solid var(--primary);
  outline-offset: 2px;
}

/* Higher contrast for critical elements */
button:focus-visible,
a:focus-visible {
  outline: 3px solid var(--primary);
  outline-offset: 3px;
}
```

### Reduced Motion Support

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

</screen_reader_utilities>

<output_format>

## Structured Audit Report

```
═══ ACCESSIBILITY AUDIT: [filename] ═══

LEVEL A (Critical):
├── Images with alt text:      [PASS|FAIL] ([X]/[Y] images)
│   └── Missing alt: [list files/line numbers]
├── Semantic HTML:              [PASS|FAIL]
│   └── Issues: [list divs that should be semantic elements]
├── Single h1:                  [PASS|FAIL]
│   └── Found: [count] h1 elements
├── Skip link:                  [PASS|FAIL]
│   └── [Missing|Present at line X]
├── Form labels:                [PASS|FAIL] ([X]/[Y] inputs)
│   └── Unlabeled: [list inputs]
├── HTML lang attribute:        [PASS|FAIL]
│   └── [Missing|Present: lang="X"]
├── Link text:                  [PASS|FAIL]
│   └── Generic links: [list "click here" etc.]
├── Duplicate IDs:              [PASS|FAIL]
│   └── [None|Found: list duplicates]
└── Native elements:            [PASS|FAIL]
    └── Interactive divs: [list div onclick etc.]

LEVEL AA (Required):
├── Focus visible:              [PASS|FAIL]
│   └── [:focus-visible styles present|Missing]
├── Color contrast:             [PASS|FAIL] ([X]/[Y] combinations)
│   └── Failures:
│       • [color] on [background]: [ratio] (needs [threshold])
├── Heading hierarchy:          [PASS|FAIL]
│   └── [Proper|Skipped: h1 → h3]
├── Touch targets:              [PASS|FAIL]
│   └── Too small: [list elements < 44x44px]
├── External link indication:   [PASS|FAIL]
│   └── [All indicated|Missing on X links]
└── Color not sole indicator:   [PASS|FAIL]
    └── Issues: [list color-only indicators]

OPTIONAL ENHANCEMENTS:
├── Reduced motion support:     [YES|NO]
├── Dark mode compatibility:    [YES|NO]
└── ARIA landmarks:             [Complete|Partial|Missing]

FIXES REQUIRED: [count]

Critical (Level A):
[List specific fixes with line numbers]

Important (Level AA):
[List specific fixes with line numbers]

OVERALL: [PASS|NEEDS ATTENTION]
Score: [X]% compliant ([Y]/[Z] checks passed)

═══════════════════════════════════════════════
```

</output_format>

<integration>

## Integration with Other Skills

**web-architect** - Invoke during Phase 5 QA:
```
Phase 5 QA must run: Skill(a11y-audit)
```

**seo-preflight** - Run together for launch checklist:
```
1. Skill(a11y-audit)
2. Skill(seo-preflight)
3. Lighthouse audit
```

**superdesign** - Design systems should consider a11y from start:
```
Color palette must meet 4.5:1 contrast (invoke a11y-audit to verify)
```

</integration>

<success_criteria>
Skill is complete when:
- [ ] All WCAG 2.1 Level A criteria checked
- [ ] All WCAG 2.1 Level AA criteria checked
- [ ] Specific violations identified with line numbers
- [ ] Actionable fixes provided for each violation
- [ ] Color contrast ratios calculated where applicable
- [ ] Structured report generated
- [ ] Overall pass/fail status clear
</success_criteria>
