# Сучасна пекарня (Modern Bakery)

Адаптивний лендінг для локальної пекарні, розроблений за принципами Mobile First із модульною структурою HTML-паршалів і CSS-файлів.

**Live Demo:** [https://serg0372.github.io/modern-bakery-ua/](https://serg0372.github.io/modern-bakery-ua/)  
**Figma:** [Макет «Сучасна пекарня»](https://www.figma.com/design/fUTZwjyh8159skmzuYHpYj/%D0%A1%D1%83%D1%87%D0%B0%D1%81%D0%BD%D0%B0-%D0%BF%D0%B5%D0%BA%D0%B0%D1%80%D0%BD%D1%8F--Copy-?t=4mJjVETcriGRliny-0)

## PageSpeed Insights

| Метрика | Мобільний | Комп'ютер |
| :--- | :---: | :---: |
| Ефективність | 99 | 100 |
| Доступність | 96 | 96 |
| Оптимальні методи | 100 | 100 |
| SEO | 100 | 100 |
| Агентний вебперегляд | 2/2 | 2/2 |

## Стек

- **HTML5** — семантична розмітка, модульні HTML-паршали, ARIA-атрибути
- **CSS3** — Mobile First, Flexbox, CSS Custom Properties (`:root`), `calc()`, `clamp()`, `@media`
- **Vite** — збірка активів у `dist/` та локальна розробка
- **Графіка** — `srcset` (`1x`, `2x`) для Retina-дисплеїв, SVG-іконки

## Особливості реалізації

- Секції: Hero, Advantages, Traditions, Chefs, Formats, Contacts, Footer.
- Інтерактивність і UX: модальні вікна замовлення, кнопка прокрутки вгору, мобільне меню.
- Адаптивна типографіка й відносні одиниці (`rem`, `em`, `%`, `vh`/`vw`) без горизонтального скролу.

## Структура проєкту

```text
├── public/
├── src/
│   ├── css/
│   │   ├── base/
│   │   │   ├── base.css
│   │   │   ├── fonts.css
│   │   │   ├── reset.css
│   │   │   └── variables.css
│   │   ├── components/
│   │   │   ├── animations.css
│   │   │   ├── buttons.css
│   │   │   ├── icons.css
│   │   │   ├── mobile-menu.css
│   │   │   └── modal.css
│   │   ├── layout/
│   │   │   ├── footer.css
│   │   │   └── header.css
│   │   ├── sections/
│   │   │   ├── advantages-section.css
│   │   │   ├── chefs-section.css
│   │   │   ├── contacts-section.css
│   │   │   ├── formats-section.css
│   │   │   ├── hero-section.css
│   │   │   └── traditions-section.css
│   │   └── styles.css
│   ├── img/
│   ├── js/
│   ├── partials/
│   │   ├── advantages-section.html
│   │   ├── button-scroll.html
│   │   ├── chefs-section.html
│   │   ├── contacts-section.html
│   │   ├── footer.html
│   │   ├── formats-section.html
│   │   ├── header.html
│   │   ├── mobile-menu.html
│   │   └── modal.html
│   └── main.js
├── index.html
└── README.md
