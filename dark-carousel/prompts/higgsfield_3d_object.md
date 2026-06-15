# Higgsfield - Преамбула для 3D-об'єктів (БЕЗ тексту всередині)

Використовується для cover'ів формату B і для іконок-елементів усередині слайдів.

```
Editorial 3D render. Photorealistic 3D object on cream-beige background #EFEAE0. Negative space, minimal composition. Soft natural lighting from top-left. Subtle shadow. Studio product photography aesthetic.
NO TEXT inside image. NO logos. NO captions. NO labels.
NO cartoon. NO illustration. NO flat 2D. NO physical mockups with text.
Center the object, leave breathing room around it.
```

## Коли використовувати
- Cover-слайди формату B (статуя / 3D-об'єкт / символ)
- Іконки-елементи для вставки у HTML-слайди
- Slide 02 «приземлення» - візуальний об'єкт, що позначає тему

## Параметри
```
generate_image(
  model="nano_banana_2",
  prompt="<ця преамбула> + <опис об'єкта>",
  aspect_ratio="4:5",
  resolution="1k"
)
```

## Принцип
- Текст НЕ всередині картинки. Текст накладаємо HTML/CSS поверх через `workflows/build_cover.md`.
- Це вирішує баг 2 (Cyrillic пливе) і дає повний контроль над типографікою.

## Пов'язано
- `workflows/build_cover.md` - як накладати HTML-overlay поверх Higgsfield-генерації
- `knowledge/visual_dna_format_B.md` - кольори і сітка
