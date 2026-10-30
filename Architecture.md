# Architecture (HLD)

## Компоненты системы
1. **Data Ingestion** — модуль `src/eda.py` (загрузка CSV).
2. **Preprocessor** — заполнение пропусков, создание лагов.
3. **Analyzer** — статистики, поиск выбросов.
4. **Visualizer** — построение графиков.
5. **Report Generator** — сохранение Markdown.

## Связи
- Аналитик запускает скрипт и получает отчет.
- Kaggle — источник данных.
- Все работает локально (CLI).

## HLD-диаграмма
<img width="757" height="788" alt="hld" src="https://github.com/user-attachments/assets/21dfc1f2-f0ce-46fd-a4a3-cd52bd9676b5" />

   > **Ссылка на исходный скрипт:** [docs/hld.puml](https://github.com/elizabet24/project/blob/main/docs/hld.puml)