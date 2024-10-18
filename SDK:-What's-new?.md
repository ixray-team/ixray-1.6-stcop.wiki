## Введение 
> Данная страница описывает изменения SDK, в сравнении с оригинальным SDK версии 0.7. 

Изменения, описанные здесь включают следующее: 
* Изменения 0.8 SDK от RedPanda
* Изменения из OMP SDK (взятые в наш)
* Изменения из Hybrid SDK (взятые в наш)
* Изменения от B.O.R.S.C.H.T SDK (взятые в наш)
* Изменения от TSMP SDK (взятые в наш)
* Наши изменения 

**Конкретно что и кому принадлежит описывается в чейнжлоге!**

## Общие изменения
* Добавлен GPU Skinning, позволяющий работать с High-Poly моделями без потери производительности
* * Actor Editor: Engine Mode
* * Level Editor: PIE
* Поддержка 127 костей для динамических моделей
* Поддержка 32 rpoint 
* Увеличена LOD карта до 4096x4096
* Снято ограничение на Wallmarks
* Level Editor не режет мелкие полигоны 
* Поддержка 32-битных анимаций 
* Actor Editor: Режим групп сглаживания из 0.4 SDK 
* Actor Editor: Поддержка групп сглаживаний по Normal Map

## Lock Object 
Восстановлен функционал __Lock Object__ из 0.5/0.6 SDK

![image](https://github.com/user-attachments/assets/0304126a-3d92-43b8-b529-7d8101595153)

## Image Editor
* Поддержка BC7

![image](https://github.com/user-attachments/assets/09c7ded8-7ab6-43c3-a548-a5ec45cb472a)

* Следующие MIP фильтры не поддерживаются:
> Gaussian, Sinc, Bessel, Hanning, Hamming, Blackman

## Library Editor
* Убран экспорт в LWO
* Добавлен собственный вьюпорт для работы с объектами 

![image](https://github.com/user-attachments/assets/f73299f6-4326-4777-958f-dbd7a2211f38)

## Particles Editor
* Исправлен Distor рендер 

![image](https://github.com/user-attachments/assets/8557389e-86fe-47f9-9519-77365ffdb7f2)


## Кубический env_mod
* Добавлена поддержка кубического env_mod

![image](https://github.com/user-attachments/assets/1c4b5a2b-70af-40b9-93de-c9c29b924a24)

## Viewbox 
![image](https://github.com/user-attachments/assets/41d39c8e-9424-4c8b-a1d2-628aee2fa897)

Вьюбокс для отображения направления камеры, относительно 0.0.0
## Компиляция
Добавлена поддержка запуска компиляторов из Level Editor'a. 

![image](https://github.com/user-attachments/assets/67a4c4be-6ea7-4b25-b482-6ad2be7b3285)

* Так же пути для компилятора можно указать в настройках: 

![image](https://github.com/user-attachments/assets/db08d18b-0248-44e3-ae78-b324662c6aa3)

## Gizmo
Реализовано полноценное управление объектами через манимулятор [ImGuizmo](https://github.com/CedricGuillemet/ImGuizmo/)

![image](https://github.com/user-attachments/assets/f1d94803-8f95-45f5-a2ef-a9fbf45b8b94)

* Старую модель управления можно включить в настройках SDK: **"Preference -> Viewport -> Buttons"**

![image](https://github.com/user-attachments/assets/b3369494-15df-49c2-ab67-2a8848359c90)

* Скейл по боксу для статических объектов и шейпов 

![image](https://github.com/user-attachments/assets/4a2359e4-a071-4a7b-936c-c0e4e4a9bc06)

* Для сферических шейпов используется скейл по радиусу

![image](https://github.com/user-attachments/assets/a9b41216-8b9c-450a-bb0d-80076ba3521c)

## Interface
### Docking 
Добавлена поддержка докинга, благодаря чему можно кастомизировать положения окон.

![image](https://github.com/user-attachments/assets/ffc0eefe-bf84-48b4-a1bc-91b8d29452e2)
### Theme
![image](https://github.com/user-attachments/assets/d6a06646-0e67-448b-8c24-dca66ceb8214)

Во вкладке **"Windows -> Theme"** можно открыть редактор интерфейса приложения, чтоб настроить его цвета на свой вкус:

![image](https://github.com/user-attachments/assets/8a6df6e3-a0ab-49e2-8fa1-6d3972932134)
## Actor Editor: Skip Optimization
Возможность пропуска оптимизации для динамики 

![image](https://github.com/user-attachments/assets/63cfa5a5-d259-4693-b1a4-97fec0d59130)

## Dialogs 
Старые диалоговые окна Windows были заменены Win7 (и выше) аналогами

![image](https://github.com/user-attachments/assets/7bfa8457-b674-4403-9be2-45bef1a6ed2a)

## World Properties
 Параметры локации вынесены в отдельное окно, которое можно открыть **"Scene -> World Properties"**: 

![image](https://github.com/user-attachments/assets/47cf2f38-12de-4165-b4c1-24b4d2bbadf0)

## Object Reference
**Object Reference** - это система, позволяющая менять параметры объекта на уровне, не изменяя основную модель (.object). 

![image](https://github.com/user-attachments/assets/97b2b381-ea8f-4149-be57-84bd4d8110f6)

## Content Browser
![image](https://github.com/user-attachments/assets/4d619049-933d-4a36-ba1d-592d9e253807)

**Content Browser -** окно для работы с объектами. Позволяет помещать **объекты/группы/spawn элементы** на сцену, конвертировать .tga в .dds, удалять файлы. **(Находится в разработке)**

__Текущий функционал:__
* Конвертация TGA <-> PNG
* Конвертация DDS -> TGA
* Конвертация DDS -> PNG
* Открытие уровней
* Удаление файлов
* Копирование файлов (с учётом thm)
* Открытие TGA для преобразования в DDS
* Поиск по файлам/спавн элементам
* Перемещение файлов/спавн элементов на вьюпорт путём Drag-n-Drop'a.

[YouTube](https://www.youtube.com/watch?v=wAazMqGHhxo)

## Play in Editor (PIE)
 PIE - система запуска симуляции на уровне внутри редактора. Для запуска режима требуется скомпилированный CForm, AI Map, Spawn Elements. При запуске PIE автоматически происходит валидация, однако, её можно провести вручную, сделав "Make Game" (для Spawn Elements) или же использовать данные кнопки: 

![image](https://github.com/user-attachments/assets/554b4bbf-af25-42e5-a8f7-c1c4702b54bc)

На текущий момент реализовано:
* A-Life
* Weather
* Dynamic Light [(YouTube)](https://www.youtube.com/watch?v=EI3NBB-dfb0)
* Sound Environments [(YouTube)](https://www.youtube.com/watch?v=-r738Zd1zlE)
* Particles (+ Distort)
* Screen Space Shadows

![image](https://github.com/user-attachments/assets/052b801c-2888-4de2-82d6-575876c6e0ab)

## PostProcess Editor
* Был перемещён в **Actor Editor -> Windows -> Post Process**

![image](https://github.com/user-attachments/assets/75b3fd37-80ea-4163-939f-d06aa245ee0f)

## Различные кнопки
### Recalculate Portals
Удаляет существующие порталы и создаёт их заново.

![image](https://github.com/user-attachments/assets/9f267fc6-f1ca-4acb-af4b-89f71a275828)

### Hot-Key: Dublicate
Создаёт копию выделенного объекта в том же месте. (Быстрая операция копировать-вставить)

![image](https://github.com/user-attachments/assets/cbe0c71a-ed13-4b6b-9fd8-d613f947a1c8)

## Level Type: FreeMP
![image](https://github.com/user-attachments/assets/eec33ede-4625-4e23-ad97-fe650f3b911b)

`FreeMP` - тип уровня для игры в режиме **Free MP**, представляющего свободную многопользовательскую игру. (Совместимо с OMP)
## Puddles
Puddles -> Это динамические лужи, появляющиеся при дожде. Компиляция: **"Compile -> Make -> Make Puddles"**

![image](https://github.com/user-attachments/assets/706028ce-1bea-4a1b-882a-a8fff206230e)
