### CActor
```lua
bool is_first_person() -- Активна ли камера "От первого лица"
void set_first_person() -- Установить камеру "От первого лица"
void set_third_person() -- Установить камеру "От третьего лица"

bool is_health_restore_boost() -- Влияет ли на актора бустер восстановления здоровья
bool is_power_restore_boost() -- Влияет ли на актора бустер восстановления стамины
bool is_radiation_restore_boost() -- Влияет ли на актора бустер вывода радиации
bool is_bleeding_restore_boost() -- Влияет ли на актора бустер свёртывания крови
bool is_weight_boost() -- Влияет ли на актора бустер повышения максимального переносимого веса
bool is_radiation_protect_boost() -- Влияет ли на актора бустер защиты от радиации
bool is_telepatic_protect_boost() -- Влияет ли на актора бустер защиты от пси-излучения
bool is_chemical_burn_protect_boost() -- Влияет ли на актора бустер защиты от химического ожога
bool is_burn_immunity_boost() -- Влияет ли на актора бустер защиты от ожога
bool is_shock_immunity_boost() -- Влияет ли на актора бустер защиты от электричества
bool is_radiation_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от радиации
bool is_telepatic_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от пси-излучения
bool is_chemical_burn_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от химического ожога
bool is_expl_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от взрыва
bool is_strike_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от удара
bool is_fire_wound_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от огнестрельного ранения
bool is_wound_immunity_boost() -- Влияет ли на прочность костюма/шлема/актора бустер уменьшения прочности от ранения

float get_health_restore_boost_time() -- Время действия бустера на восстановление здоровья
float get_power_restore_boost_time() -- Время действия бустера на восстановление стамины
float get_radiation_restore_boost_time() -- Время действия бустера на вывод радиации
float get_bleeding_restore_boost_time() -- Время действия бустера на свёртывание крови
float get_weight_boost_time() -- Время действия бустера на повышение максимального переносимого веса
float get_radiation_protect_boost_time() -- Время действия бустера на защиту от радиации
float get_telepatic_protect_boost_time() -- Время действия бустера на защиту от пси-излучения
float get_chemical_burn_protect_boost_time() -- Время действия бустера на защиту от химического ожога
float get_burn_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от ожога
float get_shock_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от электричества
float get_radiation_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от радиации
float get_telepatic_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от пси-излучения
float get_chemical_burn_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от химического ожога
float get_expl_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от взрыва
float get_strike_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от удара
float get_fire_wound_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от огнестрельного ранения
float get_wound_immunity_boost_time() -- Время действия бустера на прочность костюма/шлема/актора от ранения

void apply_booster(string) -- Применить бустер (имя секции с параметрами бустера)
void set_booster_time(number, EBoostParams) -- Установить время влияния бустера (время, параметр буста из EBoostParams)

-- EBoostParams
-- {
	-- eBoostHpRestore - Восстановление здоровья
	-- eBoostPowerRestore - Восстановление стамины
	-- eBoostRadiationRestore - Выведение радиации
	-- eBoostBleedingRestore - Свёртывание крови
	-- eBoostMaxWeight - Увеличение максимального переносимого веса
	-- eBoostRadiationProtection - Увеличение защиты от радиации
	-- eBoostTelepaticProtection - Увеличение защиты от пси-излучения
	-- eBoostChemicalBurnProtection - Увеличение защиты от химического ожога
	-- eBoostBurnImmunity - Уменьшение влияния ожога на прочность костюма/шлема/актора
	-- eBoostShockImmunity - Уменьшение влияния электричества на прочность костюма/шлема/актора
	-- eBoostRadiationImmunity - Уменьшение влияния радиации на прочность костюма/шлема/актора
	-- eBoostTelepaticImmunity - Уменьшение влияния пси-излучения на прочность костюма/шлема/актора
	-- eBoostChemicalBurnImmunity - Уменьшение влияния химического ожога на прочность костюма/шлема/актора
	-- eBoostExplImmunity - Уменьшение влияния взрыва на прочность костюма/шлема/актора
	-- eBoostStrikeImmunity - Уменьшение влияния удара на прочность костюма/шлема/актора
	-- eBoostFireWoundImmunity - Уменьшение влияния огнестрельного ранения на прочность костюма/шлема/актора
	-- eBoostWoundImmunity - Уменьшение влияния ранения на прочность костюма/шлема/актора
-- }
```

### CUIGameCustom
```lua
AddHudMessage(string) -- Вывести сообщение на экран 
```

### alife_simulator
```lua
teleport_object(id, game_vertex_id, level_vertex_id, position) -- Переместить alife объект 
iterate_info(id, function)
reprocess_spawn(sobj) 
set_objects_per_update(count)
set_process_time(time)
get_children(sobj)
```

### level
```lua
void spawn_item(section, position, lvid, parent_id) -- Улучшенный аналог alife():create
CScriptGameObject* get_target_obj() -- Объект, на который смотрит камера
float get_target_dist() -- Дистанция до объекта перед камерой 

void press_action(action_id)
void release_action(action_id)
void hold_action(action_id)

xrTime get_start_time()

bool valid_vertex(vid) 

float get_compass_direction()
```