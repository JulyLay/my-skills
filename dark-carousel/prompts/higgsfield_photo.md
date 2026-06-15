# Higgsfield - Преамбула для слайдів З ФОТО / людиною

Використовуй цю преамбулу на початку промту для слайдів, де має бути людина або фотореалістичний об'єкт (cover-слайди з обличчям автора, photo-overlay).

```
PHOTOREALISTIC editorial design. NO cartoon. NO illustration. NO vector art. NO flat 2D style. NO physical mockups. NO 3D page-fold effects. NO magazine physical objects.
TYPOGRAPHY — ALL text uses ONE font only: ultra-bold condensed grotesque sans-serif, weight 900 (Black/Heavy). Use: Druk Wide Heavy, Helvetica Neue Black (900), Impact, or Anton. ZERO serif. ZERO italic. ZERO thin/light. ZERO decorative. Letter-spacing tight. All large text in ALL CAPS.
```

## Коли використовувати
- Cover-слайди з обличчям автора
- Слайди з фото-референсом через `medias: [{value: media_id, role: "image"}]`
- Photo-overlay композиції

## Параметри виклику
```
generate_image(
  model="nano_banana_2",
  prompt="<ця преамбула> + <конкретний контент слайда>",
  aspect_ratio="4:5",
  resolution="1k",
  medias=[{"value": "<media_id>", "role": "image"}]
)
```

## Пов'язано
- `prompts/higgsfield_typography.md` - для слайдів БЕЗ людей
- `prompts/higgsfield_3d_object.md` - для 3D-об'єктів БЕЗ тексту
- `knowledge/known_bugs.md` (Баг 2) - чому преамбулу копіюємо в кожен промт
