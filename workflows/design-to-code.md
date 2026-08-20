# DESIGN TO CODE — 10K PREMIUM WEB EXPERIENCE

## PURPOSE

Transform the approved visual experience into a real website
without losing its art direction, composition, typography,
interaction language or premium character.

The code serves the design.

The design does NOT adapt itself to technical convenience.

--------------------------------------------------

# 01 — PRIMARY RULE

NEVER CODE BEFORE UNDERSTANDING THE DESIGN.

Before implementation, identify:

- visual hierarchy
- layout structure
- typography system
- spacing system
- image behavior
- interaction behavior
- motion language
- responsive behavior
- signature interaction

If these are unclear:

DO NOT START CODING.

--------------------------------------------------

# 02 — DESIGN FIDELITY

The implementation must preserve:

- composition
- proportions
- whitespace
- typography
- image positioning
- visual hierarchy
- interaction
- motion

Do not simplify the design merely because a simpler implementation
is easier.

If something is technically difficult but visually important:

find a better technical solution.

--------------------------------------------------

# 03 — COMPONENT STRATEGY

Use components for:

- repeated behavior
- repeated visual patterns
- logical interaction units

Do NOT turn every visual element into an abstract component.

Avoid excessive abstraction.

Bad:

GenericCard
GenericSection
GenericHero
GenericContainer
GenericButton
GenericFeature

when each element has a unique visual role.

Premium design often requires controlled uniqueness.

--------------------------------------------------

# 04 — DESIGN TOKENS

Create a coherent system for:

### Typography

- font family
- weights
- sizes
- line heights
- letter spacing

### Spacing

- section spacing
- component spacing
- text spacing
- grid spacing

### Motion

- durations
- easing
- transition types

### Visual

- colors
- borders
- radii
- opacity

Keep the system consistent.

Do not create arbitrary values everywhere.

--------------------------------------------------

# 05 — TYPOGRAPHY IMPLEMENTATION

Use one primary font family.

Load the correct weights.

Do not fake font weights unnecessarily.

Do not introduce additional fonts
unless the art direction explicitly requires them.

Maintain the intended:

- size
- weight
- line-height
- tracking
- alignment

Typography is part of the brand identity.

--------------------------------------------------

# 06 — LAYOUT IMPLEMENTATION

Prefer modern layout systems:

- CSS Grid
- Flexbox
- container queries when appropriate
- responsive units
- CSS variables

Avoid excessive absolute positioning.

Absolute positioning may be used for art-directed elements,
but never as a substitute for proper layout architecture.

--------------------------------------------------

# 07 — IMAGE IMPLEMENTATION

Images must remain visually powerful.

Implement:

- correct aspect ratios
- intentional object positioning
- responsive cropping
- lazy loading where appropriate
- optimized formats
- appropriate resolutions

Do not allow browser defaults to destroy the intended composition.

--------------------------------------------------

# 08 — IMAGE PERFORMANCE

Use:

- WebP
- AVIF
- responsive image sizes
- lazy loading
- proper compression

Do not load a 5000px image when a 1200px version is sufficient.

Premium visual quality requires performance.

A slow luxury website does not feel premium.

--------------------------------------------------

# 09 — VIDEO

When using video:

- optimize file size
- provide appropriate formats
- avoid unnecessary autoplay
- respect reduced-motion preferences
- provide fallback imagery

Video must have a clear creative purpose.

Do not use video simply because it looks impressive.

--------------------------------------------------

# 10 — ANIMATION IMPLEMENTATION

Prefer efficient properties such as:

- transform
- opacity

Avoid excessive animation of:

- width
- height
- top
- left
- layout-heavy properties

unless technically justified.

Use a coherent motion system.

--------------------------------------------------

# 11 — SCROLL IMPLEMENTATION

Scroll-based interactions should remain:

- smooth
- predictable
- performant
- interruptible

Do not hijack scrolling unnecessarily.

Avoid forcing the visitor through long cinematic sequences
without clear navigation context.

--------------------------------------------------

# 12 — RESPONSIVE IMPLEMENTATION

Do not treat breakpoints as:

Desktop
Tablet
Mobile

only.

Think in terms of composition.

The layout should adapt based on available space.

Possible changes:

- typography scale
- image crop
- alignment
- navigation
- interaction
- section height
- content density

Mobile may require a different composition.

--------------------------------------------------

# 13 — MOBILE INTERACTION

Replace desktop-only behaviors.

Example:

Desktop:
Hover vehicle → preview gallery

Mobile:
Tap vehicle → preview gallery

Desktop:
Cursor-driven image movement

Mobile:
Swipe / drag / scroll

Do not leave broken hover-based interactions on touch devices.

--------------------------------------------------

# 14 — ACCESSIBILITY

Maintain:

- semantic HTML
- keyboard navigation
- visible focus
- accessible labels
- alt text
- sufficient contrast
- logical heading hierarchy
- reduced motion support

Accessibility is part of premium quality.

--------------------------------------------------

# 15 — PERFORMANCE

Before delivery inspect:

- initial load
- image weight
- JavaScript bundle
- animation performance
- layout shifts
- unnecessary network requests
- font loading

Avoid:

- unnecessary libraries
- duplicated dependencies
- excessive JavaScript
- continuous expensive animation

A visually sophisticated experience must still feel immediate.

--------------------------------------------------

# 16 — CODE QUALITY

Keep:

- components understandable
- styles organized
- data separated from presentation
- repeated logic reusable
- naming consistent
- dependencies justified

Do not over-engineer.

Do not create architecture that provides no value.

--------------------------------------------------

# 17 — DESIGN PRESERVATION RULE

When technical limitations appear:

DO NOT immediately change the design.

First ask:

1. Is there another implementation technique?
2. Can CSS solve it?
3. Can the interaction be simplified without losing the concept?
4. Can the asset be optimized?
5. Can the animation be made lighter?

Only modify the design as a last resort.

--------------------------------------------------

# 18 — VISUAL COMPARISON

After implementation compare:

DESIGN INTENT
vs.
ACTUAL WEBSITE

Check:

- spacing
- typography
- image crop
- alignment
- section proportions
- interaction
- animation
- mobile

If the implemented result looks significantly simpler
than the intended concept:

DO NOT ACCEPT IT.

Improve the implementation.

--------------------------------------------------

# 19 — POLISH PASS

After functional implementation perform a dedicated visual pass.

Inspect:

- 1px alignment errors
- inconsistent spacing
- incorrect font weights
- awkward image crops
- uneven transitions
- inconsistent hover states
- excessive borders
- unnecessary shadows
- visual noise

Fix small details.

Premium perception is often determined by small details.

--------------------------------------------------

# 20 — DELETE PASS

After implementation ask:

"What can disappear?"

Remove:

- unnecessary UI
- redundant copy
- decorative effects
- duplicate actions
- unnecessary borders
- unnecessary animations

Do not confuse completeness with quality.

--------------------------------------------------

# 21 — FINAL IMPLEMENTATION TEST

The website must satisfy:

[ ] Design concept preserved
[ ] Typography preserved
[ ] Image direction preserved
[ ] Composition preserved
[ ] Interaction preserved
[ ] Motion preserved
[ ] Responsive behavior intentional
[ ] Mobile interaction adapted
[ ] Performance acceptable
[ ] Accessibility acceptable
[ ] Code maintainable
[ ] No unnecessary dependencies
[ ] No generic fallback UI
[ ] No accidental template patterns

--------------------------------------------------

# GOLDEN RULE

THE CODE IS THE TRANSLATION.

IT IS NOT THE CREATIVE DIRECTOR.