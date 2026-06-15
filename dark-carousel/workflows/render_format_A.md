# Workflow - Рендер формату A (Бренд-особистість)

Див. також: `knowledge/visual_dna_format_A.md`, `templates/slide_format_A.html`.

---

## Передумови

- Пройдений `workflows/onboarding.md` + `workflows/plan_and_approve.md`
- Апрув від користувача отримано
- Знаєш імена фото для слайдів 1, 5, 9 (varied `outfit_set`)

---

## Крок 1: Підготовка фото

1. Прочитай `Фото для каруселей/photos_index.json` (НЕ скануй JPG/PNG).
2. Обери фото з урахуванням `outfit_set`, `mood`, `recommended_for`. **Варіюй outfit між слайдами.**
3. Кропи `IMG_5224*` - один кадр у 4 версіях, не брати два поспіль.
4. Якщо потрібен візуальний ре-скан - відкрий прев'ю з `.thumbs/` (700px JPEG, ~50KB).
5. Перед `Read` будь-якого PNG/JPG > 2000px → `sips -Z 2000 file.jpg`.

## Крок 2: Завантаження фото у Higgsfield (якщо нове)

```
media_upload(filename, content_type="image/jpeg")
→ curl -X PUT "{upload_url}" --data-binary @"/path/to/photo.jpg"
→ media_confirm(media_id)
```

## Крок 3: Генерація фото-слайдів (1, 5, 9)

```
generate_image(
  model="nano_banana_2",
  prompt="<преамбула з prompts/higgsfield_photo.md> + <контент слайда>",
  aspect_ratio="4:5",
  resolution="1k",
  medias=[{"value": "<media_id>", "role": "image"}]
)
→ job_display(job_id)
→ curl -o "готові/<назва>/0N_*.png" "{image_url}"
```

Див. ліміти ітерацій → `workflows/safe_higgsfield_iteration.md`.

## Крок 4: Рендер типографських слайдів через Playwright

Кожна карусель створює свій `generate_slides.py` у папці `готові/<назва>/чернетки/`.
Еталон-генератор: `examples/Карусель Архетипи/generate_slides.py` - береш його за основу.

```bash
cd "готові/<назва>/чернетки"
python3 generate_slides.py    # читає slides_data.json → рендерить PNG → кладе у батьківську папку
```

HTML-шаблон: `templates/slide_format_A.html` (цієї папки скіла).
Дизайн-параметри: `config/settings.yml` + `knowledge/visual_dna_format_A.md`.

## Крок 5: Self-check

Прочитати 1-2 ключових PNG (1080×1350, у межах ліміту 2000px - безпечно). Не більше 5 за раз.

## Крок 6: Здача

- Файли у `готові/<назва>/` з іменами `01_*.png` … `NN_*.png`
- `підпис_під_пост.md` поруч
- Показати сітку (1-2 ключових через preview, решта шляхом)
