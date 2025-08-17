> [!IMPORTANT]  
> **Статус**: Поддерживается <br>
> **Минимальная версия**: 1.3

# Общее
Опциональные настройки для шейдеров находятся в [gamedata/configs/engine_external.ltx](https://github.com/ixray-team/ixray-1.6-stcop/blob/default/gamedata/configs/engine_external.ltx). 

Стандартный режим выглядит так:
```ini

[shaders_options]
USE_LEGACY_LIGHT = 1

; Hozar: Use brga skycolor format
; USE_BGRA_SKYCOLOR = 1;

; Hozar: Use original GSC format for sky ToneMapping
; USE_LEGACY_SKY_TONEMAP = 1

; Hozar: Use normal on Hemi calc
; USE_NORMAL_HEMI_DISTRIBUTION = 1

; Hozar: For PBS pipeline
; IBL_FAKE_IRRADANCE = 1
; IBL_REMAP_IRRADANCE = 1
; IBL_REMAP_REFLECTIONS = 1
; IBL_REMAP_POSITIVE_Y = 1
; IBL_MAX_LOD = 10
; USE_FULL_SKY_SPHERE = 1
```

# Параметры
## USE_LEGACY_LIGHT
* Оригинальная модель просчёта освещения (Diffuse + Specular)

## USE_BGRA_SKYCOLOR 
* Расчёт цвета неба из погодных конфигов с использованием `BRGA` расстановки каналов 
* * В выключенном варианте используется `RGBA`

## USE_LEGACY_SKY_TONEMAP
* Использование оригинального алгоритма цветокоррекции неба

## USE_NORMAL_HEMI_DISTRIBUTION
## IBL_FAKE_IRRADANCE
## IBL_REMAP_IRRADANCE
## IBL_REMAP_REFLECTIONS
## IBL_REMAP_POSITIVE_Y
## IBL_MAX_LOD
## USE_FULL_SKY_SPHERE