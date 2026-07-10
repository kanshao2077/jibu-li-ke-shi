# Visual specification

Apply this visual system unless the user supplies a stronger brand requirement.

## Palette and texture

- Use a warm rice-paper base: `#FDF6E3`.
- Build restrained natural accents from sky blue `#E0F2F7`, grass green `#9DBF8B`, earth brown `#A67C52`, ink brown `#3A2E2C`, and amber `#FFB300`.
- Use dark brown, moss, or charcoal rather than pure black. On a dark panel, use soft ivory rather than stark white.
- Add a faint hand-drawn paper texture with low-opacity CSS gradients. Keep it visually subordinate to the content.
- Use one accent colour's transparent gradient per element. Never blend unrelated bright accents together.

## Type and proportion

- Load `Noto Sans SC` and `Open Sans` from Google Fonts. Use `Noto Sans SC` for Chinese display text.
- Make focal display copy use `font-size: clamp(3rem, 10vw, 8rem)`, `font-weight: 900`, and `line-height: 1`.
- Make numerical highlights use `font-size: clamp(2.5rem, 6vw, 5rem)` and `font-weight: 700`.
- Pair very large Chinese type with small, letter-spaced English labels. Keep body copy generous and easy to read.

## Cards, light, and movement

- Use semi-transparent white cards (`rgba(255,255,255,.75)`), `backdrop-filter: blur(12px)`, a 1.5rem radius, and soft layered shadows.
- Provide pale-blue card variants (`rgba(224,242,247,.75)` and `rgba(206,229,234,.8)`) for rhythm, not every card.
- On hover, raise cards about 5px and deepen their shadow over 300ms. Preserve `:focus-visible` treatment for keyboard users.
- Put amber radial glows inside selected cards at low opacity. Pulse slowly (around 8 seconds) and turn the animation off under `prefers-reduced-motion: reduce`.

## Baseline CSS

Start from this pattern and extend it instead of replacing it with a generic dark dashboard:

```css
body {
  font-family: 'Open Sans', 'Noto Sans SC', sans-serif;
  background-color: #FDF6E3;
  background-image:
    linear-gradient(45deg, rgba(210, 180, 140, .03) 25%, transparent 25%),
    linear-gradient(-45deg, rgba(210, 180, 140, .03) 25%, transparent 25%),
    linear-gradient(45deg, transparent 75%, rgba(210, 180, 140, .03) 75%),
    linear-gradient(-45deg, transparent 75%, rgba(210, 180, 140, .03) 75%);
  background-size: 20px 20px;
  color: #3A2E2C;
}
.font-noto-sans-sc { font-family: 'Noto Sans SC', sans-serif; }
.highlight-text, .highlight-stat { color: #FFB300; }
.card {
  position: relative; overflow: hidden; padding: 1.5rem;
  background: rgba(255,255,255,.75); backdrop-filter: blur(12px);
  border-radius: 1.5rem;
  box-shadow: 0 10px 25px rgba(0,0,0,.05), 0 4px 10px rgba(0,0,0,.03);
  transition: transform .3s ease-out, box-shadow .3s ease-out;
}
.card:hover { transform: translateY(-5px); box-shadow: 0 20px 35px rgba(0,0,0,.08), 0 8px 15px rgba(0,0,0,.05); }
.card-alt-bg { background: rgba(224,242,247,.75); }
.card-darker-alt-bg { background: rgba(206,229,234,.8); }
.tech-glow::before {
  content: ''; position: absolute; inset: 50% auto auto 50%; width: 250%; height: 250%;
  transform: translate(-50%, -50%); z-index: 0;
  background: radial-gradient(circle, rgba(255,179,0,.15) 0%, rgba(255,179,0,.05) 40%, transparent 70%);
  animation: pulseGlow 8s infinite ease-in-out;
}
.content-z { position: relative; z-index: 1; }
@keyframes pulseGlow {
  0%,100% { opacity: .7; transform: translate(-50%, -50%) scale(.95); }
  50% { opacity: 1; transform: translate(-50%, -50%) scale(1.05); }
}
.ultra-large-text { font-size: clamp(3rem, 10vw, 8rem); font-weight: 900; line-height: 1; }
.large-stat-text { font-size: clamp(2.5rem, 6vw, 5rem); font-weight: 700; }
@media (prefers-reduced-motion: reduce) { *,*::before,*::after { animation-duration: .01ms !important; transition-duration: .01ms !important; } }
```
