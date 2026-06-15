# Workflow - Рендер формату B (Higgsfield + HTML гібрид)

Див. також: `knowledge/visual_dna_format_B.md`, `knowledge/animation_specs.md`.

---

## Передумови

- Пройдені `workflows/onboarding.md` + `workflows/plan_and_approve.md`
- Апрув від користувача
- ТЗ на cover (Higgsfield) і контент решти слайдів готове

---

## Крок 1: Cover-слайд (Higgsfield)

Див. `workflows/build_cover.md` - окремий воркфлоу для cover з HTML-overlay.

Якщо cover простий (без overlay) - генеруй напряму:
```
generate_image(
  model="nano_banana_2",
  prompt="<преамбула з prompts/higgsfield_3d_object.md> + <ТЗ>",
  aspect_ratio="4:5",
  resolution="1k"
)
```
Ліміти ітерацій → `workflows/safe_higgsfield_iteration.md`.

## Крок 2: Контентні слайди (HTML+Playwright)

Еталон проєкту: `examples/Карусель Архетипи/` (2026-05-05).

### 2a. Без анімацій (PNG)
- Використовуй `templates/slide_format_B_static.html` як стартовий шаблон.
- Підстав контент у локальний скрипт (за аналогією з `examples/Карусель Архетипи/generate_slides.py`).
- Рендер через Playwright → PNG 1080×1350.

### 2b. З анімаціями (MP4)
- Еталон анімації: `examples/Карусель Архетипи/тести/animation_FINAL.html`
- Специфікація: `knowledge/animation_specs.md` (тайм-лайн, тривалість 8.5s)
- Скрипт batch HTML→MP4: `examples/Карусель Архетипи/render_animations.py`
- `DURATION_MS = 8500` для фінальних рендерів.

## Крок 3: Self-check

**ВАЖЛИВО:** Launch preview блокує `file://` джерела (sandbox Chrome) - зовнішні картинки не підвантажаться.

- Для еталонних HTML вбудовуй картинки **base64 inline** (`data:image/png;base64,...`)
- Для production-слайдів у `фінал/html/` відносні шляхи ОК - Playwright при batch-рендері їх коректно резолвить
- Перш ніж показати користувачу - відрендер PNG/MP4 через Playwright і прочитай сам.

## Крок 4: Захист від падіння сесії

- Не читай > 5 PNG поспіль
- Перед `Read` PNG > 2000px → `sips -Z 2000`
- Готові слайди 1080×1350 - у межах ліміту, безпечно
- Batch-операції - послідовно (`generate_slides.py` і `render_animations.py` вже послідовні)

## Крок 5: Здача

- `фінал/html/` - HTML з анімаціями
- `фінал/mp4/` - рендер для постингу
- `підпис_під_пост.md` поруч
