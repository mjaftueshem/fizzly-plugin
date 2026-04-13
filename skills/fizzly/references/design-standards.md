# Design Standards Reference

## Scoring Scale
- **9-10** — Critical: breaks usability or trust, must fix before launch
- **7-8** — High: significantly hurts experience, fix in next iteration
- **5-6** — Medium: noticeable friction, fix when possible
- **3-4** — Low: minor issue, polish when bandwidth allows
- **1-2** — Trivial: negligible impact

## Nielsen's 10 Usability Heuristics
1. **Visibility of system status** — Always keep users informed about what's happening
2. **Match between system and real world** — Use language and concepts familiar to the user
3. **User control and freedom** — Provide undo/redo and clear exit paths
4. **Consistency and standards** — Follow platform conventions; same words = same things
5. **Error prevention** — Design to prevent problems before they occur
6. **Recognition over recall** — Minimize what users must remember; make options visible
7. **Flexibility and efficiency** — Offer shortcuts for expert users without burdening novices
8. **Aesthetic and minimalist design** — Remove irrelevant information; every element competes
9. **Help users recognize and recover from errors** — Plain language errors with a solution
10. **Help and documentation** — Provide easy-to-search help focused on user tasks

## Information Architecture
- **Hierarchy depth**: Navigation should be max 2 levels deep for primary content
- **Grouping**: Related items must be visually and structurally grouped
- **Labeling**: Nav labels must be self-explanatory — no jargon, no cleverness
- **Scannability**: Users scan in F-pattern; critical info belongs top-left
- **Breadcrumbs**: Required on pages more than 2 levels deep
- **Search**: Must be present when content exceeds 20 items

## Interaction Design
- **Affordances**: Interactive elements must look interactive (buttons look pressable, links look clickable)
- **Feedback**: Every action needs feedback within 100ms (visual, haptic, or auditory)
- **Touch targets**: Minimum 44x44px for any tappable element
- **Error states**: Inline validation, not post-submit errors
- **Loading states**: Skeleton screens preferred over spinners for content loads >300ms
- **Empty states**: Every empty state needs a message and a call to action
- **Hover states**: All interactive elements need distinct hover/focus states

## Visual Hierarchy
- **Contrast ratio**: 4.5:1 minimum for body text, 3:1 for large text (WCAG AA)
- **Type scale**: Maximum 3 font sizes per view; clear hierarchy (H1 > H2 > body)
- **Spacing**: Use an 8pt grid system; all margins and padding in multiples of 8
- **Primary CTA**: One dominant CTA per view; secondary actions visually subordinate
- **White space**: Minimum 16px padding around content blocks
- **Color**: Maximum 3 brand colors in active use per view; semantic colors for status

## Component Evaluation Criteria

### Navigation
- Top-level items: 5-7 maximum (Miller's Law)
- Active state clearly indicated
- Mobile: hamburger acceptable only below 768px

### CTA Buttons
- Primary button: filled, high contrast, verb-first label ("Start trial", not "Trial start")
- Secondary button: outline or ghost, clearly subordinate
- Destructive action: red, requires confirmation
- Disabled state: visually distinct, not just greyed text

### Cards
- Consistent padding (16px or 24px — pick one)
- Clear visual hierarchy within card (title > body > action)
- Interactive cards need hover state

### Forms
- Labels above inputs (not placeholder-only)
- Error messages below the field, not at top of form
- Required fields marked with asterisk + legend
- Submit button at bottom right (LTR layouts)

### Modals
- Max width: 560px for content, 800px for complex tasks
- Always include X close button top-right
- Clicking backdrop closes modal (unless destructive action)
- Focus trapped inside modal when open

## Brand Identity Preservation Guidelines
When user chooses to **keep brand identity**:
- Preserve existing color palette (exact hex values)
- Preserve existing typeface(s)
- Preserve logo, wordmark, and icon
- Only restructure layout, spacing, hierarchy, and component style

When user chooses to **redesign from scratch**:
- Propose a new color system (primary, secondary, neutral, semantic)
- Propose new type pairing (display + body)
- Restructure layout, navigation, and component system entirely
- Keep company name and core content only
