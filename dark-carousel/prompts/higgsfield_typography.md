# Higgsfield - Преамбула для слайдів БЕЗ ФОТО (типографіка / UI / формули)

Використовуй для слайдів з текстом, формулами, UI-елементами - без людей і фотографій.

```
FLAT 2D digital graphic, displayed on screen. NO physical mockups. NO 3D effects. NO book pages. NO magazine physical objects. NO product photos. NO people. NO photographs.
TYPOGRAPHY — ALL text uses ONE font only: ultra-bold condensed grotesque sans-serif, weight 900 (Black/Heavy). Use: Druk Wide Heavy, Helvetica Neue Black (900), Impact, or Anton. ZERO serif. ZERO italic. ZERO thin/light. ZERO decorative. Letter-spacing tight. All large text in ALL CAPS.
```

## Коли використовувати
- Слайди з текстом / формулою / equation
- UI-mockup'и для ілюстрації
- Типографські слайди

## Параметри
```
generate_image(
  model="nano_banana_2",
  prompt="<ця преамбула> + <контент>",
  aspect_ratio="4:5",
  resolution="1k"
)
```

## Пов'язано
- `prompts/higgsfield_photo.md` - для слайдів З фото/людьми
- `knowledge/known_bugs.md` (Баг 2) - чому преамбулу копіюємо в кожен промт
