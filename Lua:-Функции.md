## Глобальное пространство 
```cpp
bool IsDedicated(); //-- Скрипт был вызван на Dedicated сервере
bool OnClient();    //-- Скрипт был вызван на стороне клиента 
bool OnServer();    //-- Скрипт был вызван на стороне сервера
```
## CActor
### Новое
* Статус ГГ
```cpp
bool is_god_mode() //-- Находится ли ГГ в "режиме бога"
```
* Камера
```cpp
bool is_first_person();  //-- Активна ли камера "От первого лица"
void set_first_person(); //-- Установить камеру "От первого лица"
void set_third_person(); //-- Установить камеру "От третьего лица"
```
* [Бустеры](https://github.com/ixray-team/ixray-1.6-stcop/wiki/Lua:-Enums#eboostparams)
```cpp
bool is_booster_influence(EBoostParams);        //-- Влияет ли бустер на актора (параметр буста из EBoostParams)
float get_booster_influence_time(EBoostParams); //-- Получить время влияния бустера на актора (параметр буста из EBoostParams)

void apply_booster(string);                     //-- Применить бустер (имя секции с параметрами бустера)
void set_booster_time(number, EBoostParams);    //-- Установить время влияния бустера (время, параметр буста из EBoostParams)
```
* Тень от ГГ
```cpp
bool is_actor_shadow();  //-- Проверить включена ли тень от ГГ
void set_actor_shadow(bool); //-- Включить/выключить тень от ГГ
```
* Движение
```cpp
bool get_movement_state(EMovementStates, EMoveCommand); //-- Получить состояние движения актора (стейт, команда)
void set_movement_state(EMovementStates, EMoveCommand, bool); //-- Установить состояние актора (стейт, команда, статус)
```
## CoC Extended
* Weapon
```cpp
//-- State
u8 get_weapon_substate();
int get_ammo_count_for_type(type);
u32 get_main_weapon_type();
u32 get_weapon_type();

string weapon_get_ammo_section(ammo_type);
void weapon_addon_attach(obj);
void weapon_addon_detach(obj);

//-- Upgrades
bool install_upgrade(name);
bool has_upgrade(name);
void iterate_installed_upgrades();
```
* Other
```cpp
void iterate_feel_touch(function bool(id)); //-- Перебирать объекты вокруг актера до нахождения нужного
void hide_detector();                       //-- Убрать детектор
bool IsOnBelt(obj);                         //-- Проверить предмет на поясе
obj item_on_belt(ItemID);                   //-- Получить предмет по ID
u32 play_hud_motion(Name, UseMix, state);   //-- Проиграть анимацию на худе
void switch_state(state);                   //-- Переключить state оружия
u32 get_state();                            //-- Получить state худового предмета
u16 ammo_get_count();                       //-- Получить количество патронов 
void AmmoSetCount(count);                   //-- Установить кол-во патронов
int AmmoBoxSize();                          //-- Получить кол-во патронов в 1 пачке 
```
## CCar
```cpp
void AddFuel(float);   //-- Добавить топливо (с учётом предела m_fuel_tank)
property fuel;         //-- Свойство объекта: текущее топливо
property fuel_tank;  //-- Свойство объекта: размер топливного бака
```

## CLevel
### From Lost Alpha
```cpp
LPCSTR get_past_wdesc();                    //-- получить предыдущую погоду
LPCSTR get_next_wdesc();                    //-- получить следующую погоду
float get_past_wdesc_execution_time();      //-- получить время исполнения прошлой погоды
float get_next_wdesc_execution_time();      //-- получить время следующей погоды
float get_weather_game_time();              //-- получить погодное время
void set_past_wdesc(LPCSTR WeatherSection); //-- установить предыдущую погоду
void set_next_wdesc(LPCSTR WeatherSection); //-- установить следующую погоду
```

## CUIGameCustom
```lua
AddHudMessage(string) -- Вывести сообщение на экран 
```

## alife_simulator
```lua
teleport_object(id, game_vertex_id, level_vertex_id, position) -- Переместить alife объект 
iterate_info(id, function)
reprocess_spawn(sobj) 
set_objects_per_update(count)
set_process_time(time)
get_children(sobj)
```
* Object Iterator (Lost Alpha)
```lua
for id, se_obj in alife():objects() do
    ...
```

## game
### CTime
```lua
save(packet) --// Сохраняет время в сжатом виде (4 байта) 
load(packet) --// Загружает время в сжатом виде (4 байта) 
```
## `save`
```lua
set_stage(name) --// Передать название текущего чанка в движок (отладочная информация)
call_error()    --// Вызвать ошибку при сохранении (отладочная информация)
```
## [animslot](https://github.com/ixray-team/ixray-1.6-stcop/wiki/HUD:-%D0%90%D0%BD%D0%B8%D0%BC%D0%B0%D1%86%D0%B8%D0%B8)
```lua
animslot::play(section, anim) //-- Проиграть анимацию на худе 
```

## [CEatableItem](https://github.com/ixray-team/ixray-1.6-stcop/wiki/Используемые-предметы)
* Функции
```cpp
bool Empty();              //-- Предмет больше не может быть использован
bool CanDelete();          //-- Предмет будет удалён, если его нельзя будет использовать
bool GetMaxUses();         //-- Кол-во максимальных использований 
u8 GetRemainingUses();     //-- Кол-во оставшихся использований
void SetRemainingUses(u8); //-- Установить кол-во оставшихся использований
float Weight();            //-- Текущий вес предмета
int Cost();                //-- Стоимость предмета
```
* Свойства 
```cpp
bool m_bRemoveAfterUse;  //-- Предмет будет удалён, если его нельзя будет использовать
float m_fWeightFull;     //-- Начальный вес предмета 
float m_fWeightEmpty;    //-- Вес пустого предмета 
```