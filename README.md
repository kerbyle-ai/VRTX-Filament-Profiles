# VRTX · Filament profiles & material data
Филаменты для 3D-печати · Профили, свойства и выбор партии по задаче.

[Подобрать материал](CATALOG.md) · [Запросить оптовый счёт](https://3dvortex.ru/wholesale?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=readme) · [Сравнить VRTX и ERYONE](COMPARISONS.md)

| Задача | Материал | Карточка |
|---|---|---|
| Оснастка и жёсткие детали | PETG-CF | [vw-petg-carbon-fiber](https://3dvortex.ru/catalog/vw-petg-carbon-fiber?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=vw-petg-carbon-fiber) |
| Антистатическая оснастка | PETG ESD | [vw-petg-esd](https://3dvortex.ru/catalog/vw-petg-esd?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=vw-petg-esd) |
| Печать обуви и гибких элементов | TPU ShoeFlex 9075A | [vw-tpu-shoeflex](https://3dvortex.ru/catalog/vw-tpu-shoeflex?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=vw-tpu-shoeflex) |
| Уличные корпуса | ASA-CF | [q:asa-cf](https://3dvortex.ru/quantum-open/asa-cf?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=q-asa-cf) |
| Инженерные детали | PC-CF | [q:pc-cf](https://3dvortex.ru/quantum-open/pc-cf?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=q-pc-cf) |
| Серийная печать | PETG | [vw-petg](https://3dvortex.ru/catalog/vw-petg?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=vw-petg) |

## Скачать / Downloads

- [Bambu Studio · модели и сопла / Printer compatibility](COMPATIBILITY.md)
- [OrcaSlicer & Creality Print · исходные настройки](source/02_Профили_печати/Creality_Print_OrcaSlicer) · [OrcaSlicer · проект системных профилей](orca-candidate)
- [Dowell / Klipper](source/02_Профили_печати/Dowell_Klipper) · [Stereotech STE Slicer](source/02_Профили_печати/Stereotech_STE_Slicer)
- [Паспорта / TDS](TDS.md) · [Фотографии и испытания / Samples & test reports](engineering/Документы_по_разделам)
- [Калькулятор себестоимости / Print cost XLSX](source/03_%D0%9A%D0%B0%D0%BB%D1%8C%D0%BA%D1%83%D0%BB%D1%8F%D1%82%D0%BE%D1%80_%D1%81%D0%B5%D0%B1%D0%B5%D1%81%D1%82%D0%BE%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8/%D0%9A%D0%B0%D0%BB%D1%8C%D0%BA%D1%83%D0%BB%D1%8F%D1%82%D0%BE%D1%80_%D1%81%D0%B5%D0%B1%D0%B5%D1%81%D1%82%D0%BE%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8_%D0%BF%D0%B5%D1%87%D0%B0%D1%82%D0%B8_3dVortex.xlsx) · [Все сравнения](source/04_Сравнения_материалов) · [Ещё сравнения](engineering/Сравнения_отдельные)
- [Catalog JSON](catalog.json) · [Comparison data](comparisons.json) · [История версий / File history](HISTORY.md)

## Перед печатью / Before printing

Скачайте файл через Download raw file. Сверьте материал, диаметр, сопло и температуру с паспортом. В исходных пользовательских настройках ASA-GF, PET-GF, PETG-GF и PLA HT GF встречаются обозначения CF. У части композитов указан родитель PA-CF. Проверьте наследуемые настройки и сделайте тестовый образец. Макросы Dowell относятся к конкретной конфигурации оборудования.

These are supplier presets. Check inherited settings, including GF versus CF labels, before use. Review Klipper macros against your machine configuration. Orca candidates are experimental and have not been accepted upstream. No claim of independent testing or current inventory is made.

[3dvortex.ru](https://3dvortex.ru/?utm_source=github&utm_medium=referral&utm_campaign=vrtx_profiles&utm_content=home) · info@3dvortex.ru


[М-Шейп · PA6-GF20 и PPA-GF10](MShape.md)
