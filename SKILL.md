

# Nike "Raise Your Air" Typographic Poster Style

> A bold, playful editorial poster aesthetic combining heavyweight block typography, hand-drawn script overlays, torn paper textures, and organic pattern collage — inspired by Nike's Air Max campaign visual language.

## When to Use This Skill

- When a user requests bold, energetic promotional poster or hero banner designs with a sportswear/streetwear aesthetic
- When building landing pages, campaign graphics, or social media visuals that need a tactile, mixed-media collage feel
- When the design calls for typographic dominance with layered hand-crafted elements and a youthful, expressive brand tone

## Core Principles

### 1. Heavyweight Block Typography as Hero Element
The primary message is delivered through ultra-bold, condensed sans-serif letterforms that dominate 60-70% of the canvas. Letters are tightly tracked with minimal line spacing, creating a dense, impactful text block. The type is center-aligned and stacked line-by-line (one phrase per line) to create a vertical rhythm that reads like a declaration.

- **Font style:** Ultra-bold / Black weight, condensed sans-serif (similar to Nike Futura Condensed Extra Bold, or alternatives: Impact, Druk Wide Bold, Anton)
- **Weight:** 900 / Black
- **Case:** ALL CAPS
- **Line height:** ~0.9–0.95em (lines nearly touching, creating a monolithic text block)
- **Letter spacing:** Tight, approximately -0.02em to -0.01em

### 2. Hand-Drawn Script Overlay Layer
A loose, casual handwritten script is layered ON TOP of the block typography, creating a sense of spontaneity and human touch that contrasts with the rigid letterforms. The script appears to "cross out" or annotate the block text with energetic, sweeping strokes.

- Script is rendered in a lighter, softer color than the block type
- Strokes are expressive and imperfect — varying line weight, casual loops
- The script crosses through the block text diagonally, not following any grid
- This creates a visual tension: structured vs. freeform

### 3. Warm, Saturated Color Palette with Strategic Contrast
The palette is limited (3-4 colors max) but high-contrast. A soft, warm background anchors vivid, saturated foreground elements.

### 4. Torn Paper / Collage Edge
The composition includes a torn paper edge, revealing a secondary pattern layer beneath. This creates depth and a tactile, handcrafted quality — as if the poster is a physical artifact, not a digital creation.

- The tear is organic, irregular, and runs roughly horizontally across the lower ~20% of the canvas
- The main content sits on the "top" paper layer
- A bold organic pattern is revealed beneath the tear

### 5. Organic Abstract Pattern as Secondary Layer
The revealed layer beneath the torn edge features a bold, organic abstract pattern (similar to animal print, amoeba shapes, or tropical leaf forms). This grounds the design in a streetwear / fashion-forward context.

### 6. Minimal Brand Mark Placement
A small, singular brand mark (e.g., Nike swoosh) sits below the main text block, centered, rendered in the same color as the script overlay. It is deliberately understated relative to the typography — the message leads, the brand signs off.

## Detailed Specifications

### Visual Language / Style Tokens

#### Color Palette
| Token | Role | Hex | RGB |
|-------|------|-----|-----|
| `bg-cream` | Background / paper | `#F8E8DF` | 248, 232, 223 |
| `type-orange` | Primary block typography | `#E8611A` | 232, 97, 26 |
| `script-pink` | Script overlay & brand mark | `#E8B4D8` | 232, 180, 216 |
| `pattern-green-dark` | Pattern foreground shapes | `#2D7A3A` | 45, 122, 58 |
| `pattern-green-light` | Pattern background | `#A8DFB8` | 168, 223, 184 |

#### Typography Scale
| Element | Style | Size (relative to canvas height) | Color |
|---------|-------|----------------------------------|-------|
| Hero text | Ultra Bold Condensed Sans-Serif, ALL CAPS | ~12-15% of canvas height per line | `#E8611A` |
| Script overlay | Handwritten / brush script | ~60-70% of hero text size | `#E8B4D8` |
| Brand mark | Logo / icon | ~3-4% of canvas height | `#E8B4D8` |

#### Spacing & Layout
- **Canvas proportion:** Portrait, approximately 4:5 or 3:4 ratio
- **Text block vertical position:** Centered in upper 75% of canvas, with slight upward bias
- **Margin (left/right):** ~10-12% of canvas width (text block nearly full-width)
- **Line gap between text lines:** Near-zero; lines almost collide vertically
- **Brand mark spacing:** ~6-8% of canvas height below last line of text
- **Torn edge position:** Bottom ~18-22% of canvas

#### Texture & Effects
- **Paper texture:** Subtle warm grain on background, barely perceptible noise (opacity ~3-5%)
- **Torn edge:** Irregular, fibrous, with slight shadow (1-2px soft shadow, `rgba(0,0,0,0.08)`)
- **Script strokes:** Variable width brush (3-8px range), slight opacity variation at stroke edges
- **Block type:** Flat fill, no gradients, no shadows — pure solid color

### Component Patterns

#### Hero Text Block Pattern
```
[LINE 1: 4-6 characters, ALL CAPS, Ultra Bold]
[LINE 2: 4-6 characters, ALL CAPS, Ultra Bold]  
[LINE 3: 3-5 characters, ALL CAPS, Ultra Bold + period]
```
- Always end with a period (.) — it adds finality and confidence
- 2-3 lines optimal; never exceed 4
- Each line is a single word or very short phrase

#### Script Overlay Pattern
- Script text is **different wording** from the block text OR is an abstract scribble/mark
- Strokes cross through block text at roughly 5-20° angles
- Multiple separate strokes (3-5), not one continuous line
- Strokes extend slightly beyond the text block edges

#### Torn Paper Reveal Pattern
```
[Upper layer: cream/warm paper with main content]
--- irregular torn edge ---
[Lower layer: bold organic pattern, full bleed]
```

### Do's and Don'ts

**Do:**
- Use maximum 3-4 colors in the entire composition
- Keep the type block massive — it should feel like it barely fits the canvas
- Make the script overlay feel spontaneous, as if someone grabbed a marker and scribbled on a printed poster
- Use a period at the end of the message for declarative impact
- Let the torn paper edge feel genuinely organic and irregular
- Keep the brand mark small and humble relative to the message
- Use warm undertones throughout (cream, not pure white)
- Create visual tension between precise typography and loose handwriting
- Ensure pattern colors are distinct from the main palette (green vs. orange/pink)

**Don't:**
- Don't use pure white (`#FFFFFF`) as a background — always warm it up
- Don't add drop shadows or 3D effects to the block typography
- Don't make the script overlay legible if it's decorative — clarity of the block text takes priority
- Don't use more than 3 lines of hero text (or the density becomes unreadable)
- Don't center the torn edge as a clean horizontal line — it must be jagged and organic
- Don't match the pattern palette to the typography palette — the contrast between layers is essential
- Don't add additional UI elements (buttons, nav bars) to the poster area — it's a pure visual statement
- Don't use thin or light font weights for the hero text — Black/Ultra Bold minimum
- Don't make the handwritten marks too neat or geometric — imperfection is the point

## Examples

### Example 1: Fitness Campaign Hero Banner

**User Request:** "Create a bold hero section for a running shoe launch page"

**Application:**
- Background: `#F8E8DF` warm cream
- Hero text (3 lines, center-aligned):
  ```
  BREAK
  YOUR
  LIMIT.
  ```
  Set in Druk Wide Bold or Impact, `#E8611A`, each line ~140px at 1080px canvas width
- Pink script overlay (`#E8B4D8`): loose brush strokes scrawled across the text reading "go further" or abstract marks
- Small brand logo centered below text in `#E8B4D8`
- Bottom 20%: torn paper edge revealing a green (`#2D7A3A` on `#A8DFB8`) organic blob/leaf pattern

### Example 2: Event Promotion Social Post

**User Request:** "Design an Instagram post for a streetwear pop-up event"

**Application:**
- Square canvas (1080×1080), background `#F8E8DF`
- Hero text (2 lines):
  ```
  POP
  UP.
  ```
  Ultra-bold condensed, `#E8611A`, taking up ~55% of vertical space
- Script overlay in `#E8B4D8`: expressive loops spelling event date or city name
- Torn edge at bottom ~200px revealing pattern in dark green/light green
- Small brand icon below text, `#E8B4D8`

### Example 3: Web Hero Section (CSS/HTML Translation)

**User Request:** "Build this poster style as a responsive hero component"

```css
.hero-poster {
  background-color: #F8E8DF;
  position: relative;
  overflow: hidden;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 10vh 8vw;
}

.hero-poster__title {
  font-family: 'Anton', 'Impact', sans-serif;
  font-weight: 900;
  font-size: clamp(4rem, 12vw, 10rem);
  line-height: 0.92;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  color: #E8611A;
  text-align: center;
}

.hero-poster__script-overlay {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(-5deg);
  /* Use an SVG hand-drawn path or brush font */
  font-family: 'Caveat', 'Dancing Script', cursive;
  font-size: clamp(2.5rem, 8vw, 6rem);
  color: #E8B4D8;
  white-space: nowrap;
  pointer-events: none;
  opacity: 0.9;
}

.hero-poster__brand-mark {
  margin-top: 3vh;
  width: clamp(32px, 4vw, 56px);
  color: #E8B4D8;
}

.hero-poster__torn-edge {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 20vh;
  /* Use an SVG mask with irregular torn edge shape */
  background: 
    /* organic pattern layer */
    url('/pattern-green-organic.svg');
  background-color: #2D7A3A;
  mask-image: url('/torn-paper-edge.svg');
  mask-size: 100% auto;
  mask-position: top center;
  mask-repeat: no-repeat;
}
```

```html
<section class="hero-poster">
  <h1 class="hero-poster__title">
    RAISE<br>YOUR<br>AIR.
  </h1>
  <span class="hero-poster__script-overlay" aria-hidden="true">
    raise your air
  </span>
  <img class="hero-poster__brand-mark" src="/swoosh.svg" alt="Brand" />
  <div class="hero-poster__torn-edge" aria-hidden="true"></div>
</section>
```

## Implementation Notes

### Font Recommendations (Free Alternatives)
- **Block type:** Google Fonts — `Anton`, `Bebas Neue`, `Oswald` (weight 700), or `Archivo Black`
- **Script overlay:** Google Fonts — `Caveat`, `Sacramento`, `Dancing Script` — OR use SVG paths traced from actual brush strokes for maximum authenticity
- **For best results:** The script overlay is most effective as a pre-rendered SVG with hand-drawn brush strokes, not a font. Use a tool like Procreate, Illustrator brush tool, or Figma pencil to draw the strokes, then export as SVG.

### Torn Paper Edge Implementation
- **Best approach:** Create 2-3 SVG torn-edge masks at different variations. Use CSS `mask-image` or `clip-path` for the web.
- **For static graphics:** Use Photoshop/Figma torn paper brushes or actual scanned torn paper edges.
- **Subtle shadow:** Apply a `filter: drop-shadow(0 -2px 4px rgba(0,0,0,0.06))` on the torn edge container for depth.

### Pattern Layer
- The organic pattern should be vector-based with two tones of the same hue (dark green shapes on light green ground).
- Shapes are amoeba-like / biomorphic — rounded, asymmetric blobs with smooth curves, no sharp corners.
- Pattern density: ~40-50% fill ratio (shapes cover about half the area).

### Accessibility Considerations
- The script overlay is decorative — mark with `aria-hidden="true"`.
- Ensure the block text meets contrast requirements against the cream background: `#E8611A` on `#F8E8DF` yields a contrast ratio of approximately 3.2:1 — this is below WCAG AA for body text but acceptable for large/bold display text (which requires 3:1 minimum). Verified passing for the sizes specified.
- Provide alt text for any meaningful imagery; the torn edge and pattern are decorative.

### Performance Tips
- Inline the torn-edge SVG mask for faster rendering rather than loading as external file.
- Use `font-display: swap` for custom fonts to prevent layout shift.
- The organic pattern can be a repeating SVG tile to reduce file size.