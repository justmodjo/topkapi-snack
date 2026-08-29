# Animate.css — Animation Utility System for Claude Code

> A Claude Code rule that integrates [animate.css](https://animate.style) animations into any web project.  
> Provides animation classes, composition patterns, and accessibility-safe defaults.

---

## ✦ Command: `/animate`

Lists available animation categories. Use in any HTML/CSS/JSX context.

---

## ✦ Installation

```html
<!-- CDN -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css">
```

```bash
# npm
npm install animate.css
```

```js
// Import
import 'animate.css';
```

---

## ✦ Animation Categories

### 🎬 Attention Seekers
| Class | Effect | Best for |
|-------|--------|----------|
| `animate__bounce` | Bounces in place | CTA buttons, notifications |
| `animate__flash` | Quick flash | Alerts, state changes |
| `animate__pulse` | Gentle pulse | Loading indicators |
| `animate__rubberBand` | Stretch bounce | Celebrations, confirmations |
| `animate__shakeX` | Horizontal shake | Error states, invalid inputs |
| `animate__shakeY` | Vertical shake | Warnings |
| `animate__headShake` | Subtle head shake | "Not quite" feedback |
| `animate__swing` | Pendulum swing | Toggle states |
| `animate__tada` | Celebration pop | Confetti-lite, achievements |
| `animate__wobble` | Wobble effect | Fun reveals |
| `animate__jello` | Jelly oscillation | Playful micro-interactions |
| `animate__heartBeat` | Heartbeat pulse | Favorite/like toggles |

### 🚪 Entrance
| Class | Effect |
|-------|--------|
| `animate__backInDown` / `backInLeft` / `backInRight` / `backInUp` | Scale + slide from direction |
| `animate__bounceIn` / `bounceInDown` / `bounceInLeft` / `bounceInRight` / `bounceInUp` | Bouncing entrance |
| `animate__fadeIn` / `fadeInDown` / `fadeInDownBig` / `fadeInLeft` / `fadeInLeftBig` / `fadeInRight` / `fadeInRightBig` / `fadeInUp` / `fadeInUpBig` / `fadeInTopLeft` / `fadeInTopRight` / `fadeInBottomLeft` / `fadeInBottomRight` | Fade + slide |
| `animate__flipInX` / `flipInY` | Card flip entrance |
| `animate__lightSpeedInLeft` / `lightSpeedInRight` | Ease-out speed entrance |
| `animate__rotateIn` / `rotateInDownLeft` / `rotateInDownRight` / `rotateInUpLeft` / `rotateInUpRight` | Rotate entrance |
| `animate__jackInTheBox` | Spring-compress entrance |
| `animate__rollIn` | Roll from left |
| `animate__zoomIn` / `zoomInDown` / `zoomInLeft` / `zoomInRight` / `zoomInUp` | Scale entrance |
| `animate__slideInDown` / `slideInLeft` / `slideInRight` / `slideInUp` | Slide entrance |

### 🚪 Exit
| Class | Effect |
|-------|--------|
| `animate__backOutDown` / `backOutLeft` / `backOutRight` / `backOutUp` | Scale + slide exit |
| `animate__bounceOut` / `bounceOutDown` / `bounceOutLeft` / `bounceOutRight` / `bounceOutUp` | Bouncing exit |
| `animate__fadeOut` / `fadeOutDown` / `fadeOutDownBig` / `fadeOutLeft` / `fadeOutLeftBig` / `fadeOutRight` / `fadeOutRightBig` / `fadeOutUp` / `fadeOutUpBig` / `fadeOutTopLeft` / `fadeOutTopRight` / `fadeOutBottomLeft` / `fadeOutBottomRight` | Fade exit |
| `animate__flipOutX` / `flipOutY` | Card flip exit |
| `animate__lightSpeedOutLeft` / `lightSpeedOutRight` | Speed exit |
| `animate__rotateOut` / `rotateOutDownLeft` / `rotateOutDownRight` / `rotateOutUpLeft` / `rotateOutUpRight` | Rotate exit |
| `animate__hinge` | Door hinge drop |
| `animate__jackInTheBox` reverse | Un-spring exit |
| `animate__rollOut` | Roll right exit |
| `animate__zoomOut` / `zoomOutDown` / `zoomOutLeft` / `zoomOutRight` / `zoomOutUp` | Scale exit |
| `animate__slideOutDown` / `slideOutLeft` / `slideOutRight` / `slideOutUp` | Slide exit |

---

## ✦ Usage Patterns

### Basic
```html
<div class="animate__animated animate__fadeInUp">
  Content fades in from below
</div>
```

### With Duration
```html
<div class="animate__animated animate__bounceIn animate__slow">
  2s duration
</div>
<div class="animate__animated animate__bounceIn animate__slower">
  3s duration
</div>
<div class="animate__animated animate__bounceIn animate__fast">
  800ms duration
</div>
<div class="animate__animated animate__bounceIn animate__faster">
  500ms duration
</div>
```

### With Delay
```html
<div class="animate__animated animate__fadeIn animate__delay-1s">1s delay</div>
<div class="animate__animated animate__fadeIn animate__delay-2s">2s delay</div>
<div class="animate__animated animate__fadeIn animate__delay-3s">3s delay</div>
<div class="animate__animated animate__fadeIn animate__delay-4s">4s delay</div>
<div class="animate__animated animate__fadeIn animate__delay-5s">5s delay</div>
```

### With Repeat
```html
<div class="animate__animated animate__pulse animate__repeat-1">Repeat once</div>
<div class="animate__animated animate__pulse animate__repeat-2">Repeat twice</div>
<div class="animate__animated animate__heartBeat animate__infinite">Loop forever</div>
```

### Staggered Children
```html
<div class="stagger-container">
  <div class="animate__animated animate__fadeInUp" style="--animate-duration: 0.3s;">Item 1</div>
  <div class="animate__animated animate__fadeInUp" style="--animate-duration: 0.3s; animation-delay: 0.1s;">Item 2</div>
  <div class="animate__animated animate__fadeInUp" style="--animate-duration: 0.3s; animation-delay: 0.2s;">Item 3</div>
</div>
```

### Exit on Click
```html
<button onclick="this.classList.add('animate__animated','animate__fadeOutUp')">
  Click to dismiss
</button>
```

---

## ✦ Composition & Best Practices

### DO:
- ✅ Use entrance animations on page/content load
- ✅ Use attention seekers for feedback (shake on error, pulse on save)
- ✅ Keep durations short: 300ms–1000ms for most cases
- ✅ Respect `prefers-reduced-motion`
- ✅ Stagger multi-element animations by 50–150ms
- ✅ Fade transitions are safest — always prefer `fadeIn`/`fadeOut` first

### DON'T:
- ❌ Animate everything — it becomes noise
- ❌ Use `infinite` on entrances/exits (only on subtle attention seekers)
- ❌ Animate critical content that users need immediately
- ❌ Stack multiple animation classes on one element
- ❌ Use exit animations without a cleanup fallback (display: none)

### CSS Custom Properties
```css
.my-element {
  --animate-duration: 0.5s;
  --animate-delay: 0.3s;
  --animate-repeat: 2;
}
```

### Accessibility — `prefers-reduced-motion`
```css
@media (prefers-reduced-motion: reduce) {
  .animate__animated {
    animation: none !important;
  }
}
```

---

## ✦ Framework Quickstart

### React
```jsx
import 'animate.css';

function FadeIn({ children }) {
  const [show, setShow] = useState(false);
  useEffect(() => setShow(true), []);
  return (
    <div className={show ? 'animate__animated animate__fadeIn' : 'opacity-0'}>
      {children}
    </div>
  );
}
```

### Tailwind CSS
```html
<!-- Tailwind + animate.css work together -->
<div class="animate__animated animate__fadeInUp bg-blue-500 text-white p-4 rounded">
  Styled card with animation
</div>
```

---

## ✦ Quick Search

```
Attention:      bounce, flash, pulse, rubberBand, shakeX, shakeY, headShake, swing, tada, wobble, jello, heartBeat
Entrance fade:  fadeIn, fadeInUp, fadeInDown, fadeInLeft, fadeInRight
Entrance zoom:  zoomIn, zoomInUp, zoomInDown
Entrance slide: slideInUp, slideInDown, slideInLeft, slideInRight
Entrance back:  backInUp, backInDown, backInLeft, backInRight
Exit:           fadeOut, zoomOut, slideOut, backOut, bounceOut, flipOut, rotateOut, hinge, rollOut
Utilities:      animate__slow, animate__slower, animate__fast, animate__faster
                animate__delay-{1,2,3,4,5}s
                animate__repeat-{1,2,3}
                animate__infinite
```

> Formatted for Claude Code `.claude/rules/`.
