# LOWLIGHT

<p align="center">
  <strong>A compact 3D browser flight game</strong><br>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/type-3D%20flight%20arcade-5061d8">
  <img alt="Technology" src="https://img.shields.io/badge/graphics-WebGL%202-blue">
  <img alt="Language" src="https://img.shields.io/badge/code-JavaScript-yellow">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <strong>Original game creator:</strong> Hamid Yarali (حمید یارعلی)
</p>

> This repository package contains the original `index.html` game source with supporting documentation. The original creator and copyright notice are retained. Hamid Yarali is credited for preparing this GitHub-ready package and its documentation, not as the original creator of the game.

## English

### About the game

**LOWLIGHT** is a single-player 3D flight and score-chasing game that runs directly in a modern web browser. Pilot a small jet above a vast sea, steer through glowing gates, and keep the daylight alive for as long as possible.

Fly close to the water to recharge your boost, line up with the next ring, and pass through gates to score and extend the remaining daylight. Consecutive successful gates build a score multiplier. Avoid the surrounding terrain: a collision or the arrival of night ends the run.


### Controls

| Input | Action |
|---|---|
| Any key | Start the game |
| Arrow keys | Steer the aircraft |
| Space | Activate boost |
| P | Pause / resume |
| M | Toggle audio mute |
| F | Toggle fullscreen |
| I | Invert controls |
| H | Hide / show the HUD |

The game advertises gamepad support. Keyboard controls are the recommended way to play on desktop.

### Technology and format

- Native WebGL 2 rendering
- JavaScript and GLSL
- One self-contained HTML entry point (`index.html`)
- No separate asset directory or third-party JavaScript/CSS files in the supplied source
- Approximately 11 KB for the original HTML file (11,272 bytes in this package)
- No build step or package installation is required

### Run locally

You can open `index.html` in a WebGL 2-capable desktop browser. For a local HTTP server, run:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

### Repository layout

```text
LOWLIGHT/
├── index.html
├── README.md
├── LICENSE
├── SECURITY.md
└── docs/
    └── screenshots/
        ├── source-inspection.png
        └── observed-source-flow.png
```





---

## فارسی

### معرفی بازی

**LOWLIGHT** یک بازی سه‌بعدی پرواز و امتیازگیری است که مستقیماً در مرورگر اجرا می‌شود. شما یک هواپیمای کوچک را بر فراز دریا هدایت می‌کنید، از میان حلقه‌های نورانی عبور می‌کنید و تلاش می‌کنید روشنایی روز را تا حد ممکن حفظ کنید.

با پرواز نزدیک سطح آب، نیروی Boost را شارژ کنید؛ سپس به سمت حلقهٔ بعدی بروید و با عبور از دروازه‌های نورانی امتیاز بگیرید. عبورهای موفق و پشت‌سرهم ضریب امتیاز را افزایش می‌دهند. مراقب برخورد با کوه‌ها و تمام‌شدن زمان روشنایی باشید؛ هرکدام می‌تواند به پایان مرحله منجر شود.

### کنترل‌های بازی

| کلید | عملکرد |
|---|---|
| هر کلید | شروع بازی |
| کلیدهای جهت‌نما | هدایت هواپیما |
| Space | فعال‌کردن Boost |
| P | توقف یا ادامهٔ بازی |
| M | قطع یا وصل صدا |
| F | ورود یا خروج از حالت تمام‌صفحه |
| I | معکوس‌کردن جهت کنترل‌ها |
| H | مخفی یا نمایش‌دادن HUD |

بازی پشتیبانی از گیم‌پد را نیز اعلام می‌کند؛ برای رایانهٔ رومیزی، استفاده از صفحه‌کلید روش پیشنهادی است.

### فناوری‌های استفاده‌شده

- رندر سه‌بعدی با WebGL 2
- JavaScript و GLSL
- یک فایل HTML مستقل به‌عنوان ورودی اصلی (`index.html`)
- بدون پوشهٔ جداگانهٔ فایل‌های گرافیکی و بدون فایل JavaScript یا CSS خارجی در سورس ارسالی
- حجم فایل اصلی در این بسته: ۱۱٬۲۷۲ بایت، حدود ۱۱ کیلوبایت
- بدون نیاز به نصب وابستگی یا اجرای فرایند Build

### اجرای محلی

فایل `index.html` را با مرورگر دسکتاپی که از WebGL 2 پشتیبانی می‌کند باز کنید. همچنین می‌توانید در پوشهٔ پروژه دستور زیر را اجرا کنید:

```bash
python -m http.server 8000
```

سپس نشانی <http://localhost:8000> را در مرورگر باز کنید.

### ساختار مخزن

```text
LOWLIGHT/
├── index.html
├── README.md
├── LICENSE
├── SECURITY.md
└── docs/
    └── screenshots/
        ├── source-inspection.png
        └── observed-source-flow.png
```

