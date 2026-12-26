[English](README.md) · **Русский**

# Максим Клещенок

Разрабатываю ML-сервисы и инструменты для проверки их качества и скорости. В ИТМО я занимался оптическими измерениями. Когда оптимизирую код, задаю тот же вопрос, что и в лаборатории. **Что мы измерили и сохранилась ли точность?**

[LinkedIn](https://www.linkedin.com/in/kleshchenok/) · [Научные работы в ORCID](https://orcid.org/0000-0003-1787-214X)

## Три примера с кодом и проверками

- **Обработка японского текста.** Я изменил [поиск слов в словаре Sudachi.rs](https://github.com/WorksApplications/sudachi.rs/pull/348). На Apple M4 Max с полным словарём медианное время обработки 16 000 предложений сократилось **с 197,5 до 180,5 мс**. Для каждой версии провёл 31 замер. Разбиение текста полностью совпало.
- **Производительность GPU.** В [hotkernel](https://github.com/gulldan/hotkernel) я добавил проверку размерностей и типа данных на выходе ядра. Даже если операция ускорилась, вся модель может замедлиться. Теперь в том же инструменте можно [сравнить обе версии модели целиком](https://github.com/gulldan/hotkernel/pull/12).
- **ИИ-агенты.** Сервис мог объяснить причину ошибки, но детали терялись по пути к вызывающему коду. Я исправил передачу ошибок в [серверной](https://github.com/a2aproject/a2a-rs/pull/515) и [клиентской](https://github.com/a2aproject/a2a-rs/pull/508) частях Agent2Agent Rust SDK.

## Инструменты и командные проекты

| Проект | Что посмотреть |
| --- | --- |
| [udlex](https://github.com/gulldan/udlex) | Библиотека на Rust приводит слова к словарной форме. [Словари для 224 языков](https://github.com/gulldan/udlex/releases/tag/v1.1.0) и [результаты замеров](https://github.com/gulldan/udlex/tree/main/benchmarks). |
| [Хакатон «Норникеля»](https://github.com/gulldan/nornickel-ai-hackathon-2026) | Мы разработали помощника, который ранжирует исследовательские идеи. В [демо](https://github.com/gulldan/nornickel-ai-hackathon-2026/blob/master/docs/product/presentation/demo.webm) можно проследить путь от предложения до фрагмента первоисточника. |
| [GameDevAI](https://github.com/gulldan/gamedevai2025) | Наш [прототип генератора 3D-моделей по изображению](https://github.com/gulldan/gamedevai2025/blob/master/demo/2_image_promt.mp4) занял первое место в треке генерации 3D в 2025 году. |
| [DataCon](https://github.com/gulldan/datacon2025hack) | Мы получили и описали отрицательный результат. Из 814 кандидатов ни один не прошёл все 13 критериев отбора. [Презентация](https://github.com/gulldan/datacon2025hack/blob/master/pres_datacon2025.pdf) · [Проверки](https://github.com/gulldan/datacon2025hack/tree/master/tests) |
| [FetalCare](https://github.com/gulldan/lct2025-kvadriceps-fetal-public) | На хакатоне мы связали эмулятор медицинского монитора с рабочим местом врача. [Устройство прототипа](https://github.com/gulldan/lct2025-kvadriceps-fetal-public/blob/master/docs/tech-doc.md) |

[Активность на GitHub](README.md#activity)
