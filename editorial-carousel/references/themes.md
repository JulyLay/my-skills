# Теми

Теми - це пресети CSS-змінних на `<body data-theme="...">`. Постав `spec.theme` як імʼя пресету або кастомний обʼєкт.

## Вбудовані пресети (9)

| name | вайб | bg | text | accent | head font | loud? |
|------|------|----|------|--------|-----------|-------|
| `dark-editorial` | дефолт; moody, преміум | `#0d0d0f` | `#f4f4f0` | `#f0b429` amber | Manrope 800 | - |
| `light` | чистий, повітряний, мінімал | `#f4f2ec` | `#16151a` | `#c2410c` rust | Manrope 800 | - |
| `warm-film` | беж, журнал, аналог | `#ece4d6` | `#2a2218` | `#b4541f` terracotta | Fraunces (serif) | - |
| `bold-gradient` | гучний, бʼючкий | фіолет→рожевий градієнт | `#ffffff` | `#fde047` жовтий | Archivo 900 | - |
| `crimson` | глибокий червоний, рубчик | `#7a1518` (corduroy) | `#f6ece2` | `#dcab84` tan | Archivo 800 | - |
| `pink-lime` | білий + поп-кольори | `#ffffff` | `#181818` | `#ec4899` pink / `#a3b80f` lime | Manrope 800 | ✅ |
| `blush` | мʼякий пастельний рожевий | `#f7d9e2` | `#1c1418` | `#e35d92` pink | Manrope 800 | - |
| `magenta-noir` | чорний + кислотна маджента | `#0a0a0a` | `#ffffff` | `#ff2e93` magenta | Archivo 900 | ✅ |
| `burgundy` | вино + мʼята, журнал | `#4b1226` | `#f0e7d6` | `#ecc14f` gold / `#a7d8c8` mint | Fraunces (serif) | ✅ |

Медіа-слайди (фото/відеофони) завжди йдуть зі світлим текстом на темному скримі незалежно від теми - там за темою йде тільки **акцентний** колір.

## Пари шрифтів (`spec.font`)

Незалежні від теми - оверрайдять шрифт заголовків/тіла. Постав `spec.font` як один з:

| id | heading | body |
|----|---------|------|
| `manrope` | Manrope 800 | Manrope |
| `fraunces` | Fraunces (serif) | Manrope |
| `unbounded` | Unbounded 800 (display) | Manrope |
| `archivo` | Archivo 900 | Manrope |

Пропусти `spec.font`, щоб лишити шрифт теми. Візуальний конфігуратор (`scripts/configurator.py`) ставить це за тебе.

## "Loud" стиль акценту

Теми з позначкою **loud** (`pink-lime`, `magenta-noir`, `burgundy`) рендерять **kicker як заповнений чип** у `--accent-2` і **`[[keyword]]` як підсвічений блок** у `--accent` - той самий look з референсних каруселей у соцмережах. Вони використовують `--on-accent` / `--on-accent-2` для кольору тексту на цих блоках і трохи більший `line-height` заголовків, щоб блоки не накладалися. Щоб зробити нову тему loud, додай її `data-theme` у три loud-селекторні групи в `styles.css` і встанови `--on-accent` / `--on-accent-2`.

## Кастомна тема (з онбордингу)

Якщо користувач хоче свої кольори/шрифти, передай обʼєкт замість рядка:

```jsonc
"theme": {
  "base": "dark-editorial",                 // пресет, від якого наслідуємо лейаут/відчуття
  "fonts": [                                 // опційно: додаткові <link> на стиль (напр. Google Fonts)
    "https://fonts.googleapis.com/css2?family=Unbounded:wght@700;800&display=swap"
  ],
  "vars": {                                  // оверрайд будь-якої CSS-змінної
    "--bg": "#0a0e1a",
    "--text": "#eef2ff",
    "--accent": "#22d3ee",
    "--head-font": "'Unbounded', sans-serif",
    "--head-weight": "800"
  }
}
```

### Змінні, які можна оверрайдити

`--bg` (колір або градієнт), `--text`, `--muted` (lead/body), `--soft` (num/нік на суцільних слайдах),
`--accent`, `--accent-2` (другий колір - для роздільника і loud-чипів),
`--on-accent` / `--on-accent-2` (колір тексту на loud-блоці кейворда / чипі),
`--head-font`, `--head-weight`, `--body-font`, `--mono-font`,
`--grid` (колір текстурних ліній; постав transparent, щоб вимкнути), `--ghost` (велика цифра-бейдж),
`--divider` (опційно; дефолт `--accent-2`, далі `--accent`).

### Кастомні локальні шрифти
Щоб використовувати файли шрифтів замість Google Fonts - додай `@font-face` через URL стилю або розшир `assets/styles.css` тим самим `@font-face` і пропиши родину в `--head-font`. Тримай файли шрифтів усередині `assets/fonts/` скіла, щоб він лишався портативним.

## Як додати новий постійний пресет
Додай блок `body[data-theme="my-name"] { --bg: ...; ... }` в `assets/styles.css` і задокументуй тут. Тоді `spec.theme: "my-name"` просто запрацює.
