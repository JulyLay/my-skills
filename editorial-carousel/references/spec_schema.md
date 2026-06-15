# Схема spec каруселі

Карусель описується одним JSON-файлом. `build.py` робить з нього HTML, `render.py` експортує PNG/MP4.

## Верхній рівень

```jsonc
{
  "theme": "dark-editorial",      // рядок-пресет (9 пресетів) АБО кастомний обʼєкт теми (див. themes.md)
  "font": "unbounded",            // опційний оверрайд пари шрифтів: manrope|fraunces|unbounded|archivo
  "numbering": "counter",         // опційно: counter (малий NN/TT) | ghost (велика прозора #) | none
  "numberScope": "all",           // опційно: all (1..N) | skip-cover (2-й слайд = 1) | middle (без обкладинки і фіналу)
  "nick": "@yourname",            // внизу зліва на кожному слайді (по центру на CTA). "" = сховати
  "size": [1080, 1350],           // опційно, дефолт - Instagram portrait
  "slides": [ ... ]               // впорядкований список слайд-обʼєктів
}
```

## Обʼєкт слайда

Загальні опційні поля: `kicker`, `background`.

Текстові поля підтримують 2 інлайн-конвенції:
- `\n` → перенос рядка (`<br>`). Використовуй, щоб контролювати, де переноситься великий заголовок.
- `[[слово]]` → span у колір акценту. Наприклад `"5 правил спокійного [[ранку]]"`.

### Типи

| type | обовʼязково | опційно | примітки |
|------|-------------|---------|----------|
| `cover` | `title` | `kicker`, `lead`, `background` | слайд 1. Великий заголовок. `lead` додає роздільник + підзаголовок. |
| `context` | `title` | `kicker`, `body`, `background` | слайд «про що цей пост». |
| `tip` | `title` | `kicker`, `body`, `badge`, `visual`, `background` | пронумерований пункт. `badge` = велика прозора цифра ("01"). `visual` = SVG id (див. backgrounds.md). |
| `quote` | `title` | `author`, `background` | пул-цитата, рендериться у « ». |
| `cta` | `title` | `kicker`, `lead` | фінальний заклик до дії, по центру. |

`tip` може мати **або** `visual` **або** фон фото/відео - не одночасно. Якщо задано обидва, фон виграє, а visual ігнорується.

### background

```jsonc
"background": { "kind": "photo",  "src": "raw/cover.jpg" }   // кропається через CSS cover; СПОЧАТКУ підготуй фото
"background": { "kind": "video",  "src": "raw/water.mp4" }   // експортується як MP4 (текст+скрим поверх кліпа)
"background": { "kind": "preset", "name": "spotlight" }      // вбудований градієнтний фон (див. backgrounds.md)
// зовсім пропустити background → звичайний фон теми
```

`src` шукається відносно spec-файлу. `build.py` копіює медіа в `build/assets/` з безпечними іменами (тож кирилиця / пробіли в шляхах ніколи не ламають рендер).

## Мінімальний приклад

```json
{
  "theme": "dark-editorial",
  "nick": "@test_account",
  "slides": [
    { "type": "cover",   "kicker": "тестова карусель", "title": "5 правил спокійного [[ранку]]",
      "lead": "Маленькі звички, через які день перестає починатися з хаосу.",
      "background": { "kind": "photo", "src": "raw/cover.jpg" } },
    { "type": "context", "title": "Ранок вирішує\nвесь день",
      "body": "Перші 30 хвилин після пробудження задають темп усьому дню. Нижче - 4 звички." },
    { "type": "tip", "badge": "01", "kicker": "звичка перша", "title": "Не хапай\nтелефон",
      "body": "Дай собі 20 хвилин без стрічки.", "background": { "kind": "photo", "src": "raw/tip.jpg" } },
    { "type": "tip", "kicker": "звичка друга", "title": "Склянка води\nі світло",
      "body": "Вода запускає тіло, світло - внутрішній годинник.", "visual": "glass-water" },
    { "type": "cta", "kicker": "це була проба", "title": "Сподобався\nформат?",
      "lead": "Збережи карусель і спробуй одне правило завтра вранці." }
  ]
}
```

## Пайплайн

```
python scripts/prep_media.py photo raw/cover.jpg raw/cover_crop.jpg   # кроп фото (face-safe)
python scripts/build.py  spec.json                                    # -> build/carousel.html + manifest
python scripts/render.py build                                        # -> output/NN_*.png і NN_*.mp4
```
