## Общие особенности
* Используется единый с ЗП модуль `xrGame.dll`, благодаря чему большинство возможностей движка из ЗП доступны в ЧН и наоборот.
* Для файла конфигурации ножа (файл `gamedata\configs\weapons\w_knife.ltx`) используются параметры из ЗП.
* Обнаружение аномалий определяется теперь по секциям, а не по классам (файл `gamedata\configs\misc\radiation_counter.ltx`).
* Используется система обнаружения артефактов у детектора "Велес" из ЗП (файл `gamedata\configs\ui\ui_detector_artefact.xml`).
* Портированы из ЗП скрипты `level_weathers.script`, `ph_door.script`, `sr_no_weapon.script` и `xr_sound.script`.

## Стандартные значения в `engine_external.ltx`

Папка gamedata от Чистого Неба, в отличие от её ЗП аналога, имеет отличия в стандартных параметрах файла конфигурации движка `engine_external.ltx`. Вот список отличий:

```ini
[general]
Platform = cs ; Версия платформы, в данном случае cs (Чистое Небо)


[ui]
WeaponIconScale = 0.65 ; Размер иконки патронов в maingame.xml. В ЗП по умолчанию стоит значение 0.8, в ЧН - 0.65.
ShowLoadingStages = true ; Стадии загрузки, например "Клиент: Синхронизация"
DisableMotionIcon = true ; Отключение использования счётчиков шума и видимости, потому что в ЧН их нету
PdaRearrangeTabButtons = true ; Использование старой формулы расчёта размера вкладок в КПК по типу "Война группировок"

[gameplay]
EnableInventoryPistolSlot = true ; Использовать второй слот только для пистолетов

[render]
DisableLoadScreenTips = true ; Отключение использования советов на загрузочном экране
```