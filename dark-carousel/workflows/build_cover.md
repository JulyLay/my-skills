# Workflow - Збирання cover-слайда (Higgsfield + HTML overlay)

Використовується для cover-слайдів формату B (і опціонально формату A), коли потрібен Higgsfield-візуал + точний кириличний текст поверх.

---

## Навіщо розділяти Higgsfield і текст

Див. `knowledge/known_bugs.md` (Баг 2): nano_banana_2 «пливе» з кирилицею між слайдами. Рішення - Higgsfield малює ТІЛЬКИ візуал (без тексту), а текст накладаємо HTML/CSS через Playwright.

---

## Крок 1: Higgsfield - генерація чистого візуалу

Преамбула: `prompts/higgsfield_3d_object.md` (без тексту, без логотипів).

```
generate_image(
  model="nano_banana_2",
  prompt="<преамбула 3d_object> + <ТЗ об'єкта> + NO TEXT inside",
  aspect_ratio="4:5",
  resolution="1k"
)
```

Ліміти ітерацій → `workflows/safe_higgsfield_iteration.md` (макс 3 ретраї).

## Крок 2: Скачати PNG

```bash
curl -o "/tmp/cover_bg.png" "{image_url}"
sips -g pixelWidth -g pixelHeight "/tmp/cover_bg.png"
# якщо > 2000 → sips -Z 2000 "/tmp/cover_bg.png"
```

## Крок 3: HTML-overlay через Playwright

Створи HTML де:
- background-image: `data:image/png;base64,...` (inline base64 для надійності через `file://`)
- Поверх - текстові шари (хук, підзаголовок, нік `@julylay`, лічильник)
- Шрифти: Inter (див. `knowledge/visual_dna_format_B.md`)

Рендер:
```python
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page(viewport={"width": 1080, "height": 1350}, device_scale_factor=1)
    page.goto(f"file://{html_path}")
    page.wait_for_timeout(500)
    page.screenshot(path=output_png, omit_background=False)
```

## Крок 4: Self-check

Прочитай готовий PNG (1080×1350, у межах ліміту). Покажи користувачу.

## Пов'язано

- `prompts/higgsfield_3d_object.md` - преамбула для bg
- `knowledge/visual_dna_format_B.md` - кольори і типографіка overlay
- `knowledge/instagram_ui.md` - заборонені зони
