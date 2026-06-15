# Анімації Формату B - Затверджена фінальна версія v2.1

Після ітерацій v2 parallax / v3 typewriter / v4 editorial → FINAL (2026-05-05) → FAST FINAL (2026-05-06).

**Еталон:** `skills/dark-carousel/examples/Карусель Архетипи/тести/animation_FINAL.html`
**Production-генератор:** `skills/dark-carousel/examples/Карусель Архетипи/generate_slides.py`
**Batch HTML→MP4:** `skills/dark-carousel/examples/Карусель Архетипи/render_animations.py`

---

## Що входить у фінальну анімацію (v2.1 - прискорена)

| Елемент | Ефект | Тайминг | Звідки |
|---|---|---|---|
| **Bookmark** | stampIn rotate −30°→0° + scale 0→1 | 0.4s @ 0.2s | v4 |
| **Counter** "NN/16" | fadeIn, JetBrains Mono | 0.3s @ 0.2s | базовий |
| **Header** (номер + назва + tagline) | maskReveal по діагоналі 135° | **0.5s @ 0.1s** | v4 |
| **Number** (#1...#12) | num-roll slot-machine, зупиняється на фінальній + glow pulse | **1.0s @ 0.25s** | v3 |
| **Logos** (фото в центрі) | Ken Burns scale 1.0→1.12 + translate, infinite alternate | 8s @ 0.7s | v2 |
| **Nick** @julylay | charStagger letter-spacing 30px→1px | 0.8s @ 1.0s | v2 |
| **Card** (Бажання/Страх/Бренди) | fadeUp + scale + blur, потім порядковий typewriter | 0.5s @ 1.3s | v3 |
| **Typewriter rows** | row1 @ 1.7s / row2 @ 2.4s / row3 @ 3.0s | — | v3 |
| **Footer** | fadeIn + drawLine underline | @ 3.7s + 4.0s | v4 |
| **Arrow** "→" | bounce slide infinite | 1.4s @ 4.5s | v2 |
| **Background** | gridShift 40px drift, infinite | 10s linear | v3 |

## Тайм-лайн (у секундах)

```
0.0  - старт
0.1  - header maskReveal (назва з'являється майже одразу)
0.2  - bookmark stamps in / counter fades in
0.25 - number починає прокрутку
0.7  - logos з'являються + Ken Burns стартує
1.0  - nick charStagger
1.25 - number зупиняється на фіналі
1.3  - card fadeUp
1.7  - typewriter row 1 (Бажання)
2.4  - typewriter row 2 (Страх)
3.0  - typewriter row 3 (Бренди)
3.7  - footer fadeIn
4.0  - drawLine underline під footer
4.5  - arrow починає нескінченний slide
8.5  - тривалість відеозахвату (ТЗ для render_animations.py)
```

## ТЗ для майбутніх рендерів

**Тривалість відеозахвату = 8.5s** (`DURATION_MS = 8500` у `render_animations.py`).
Це дає 4.5s насиченої вступної анімації + 4s на «дихання» циклів (Ken Burns, arrowSlide).
Партію mp4 (2026-05-06) було відрендерено з `6500` для швидкості - для наступних рендерів повертаємось до **8500**.
