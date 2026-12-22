# AGENTS.md — Щоб статті блогу вели клієнтів на сторінки послуг

Завдання DevGuide: https://devguide.com.ua/practice/internal-links-blog-20 · starter v1.0.0 · категорія: seo

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- twenty-links: Є 20 нових посилань із природними анкорами.
- relevance: Посилання відповідають темам абзаців; не більше трьох на статтю.
- http200: Усі цільові послуги відкриваються без помилок і перенаправлень.
- no-self: Немає посилань сторінки на себе або вигаданих цитат.
- related-report: Є блок схожих статей та підсумкова таблиця.

Паспорт: `task.slug` = `internal-links-blog-20`, `task.version` = `1.0.0`.
