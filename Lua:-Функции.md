### CActor
```lua
bool is_first_person() -- Активна ли камера "От первого лица"
void set_first_person() -- Установить камеру "От первого лица"
void set_third_person() -- Установить камеру "От третьего лица"

bool is_booster_influence(EBoostParams) -- Влияет ли бустер на актора (параметр буста из EBoostParams)
float get_booster_influence_time(EBoostParams) -- Получить время влияния бустера на актора (параметр буста из EBoostParams)

void apply_booster(string) -- Применить бустер (имя секции с параметрами бустера)
void set_booster_time(number, EBoostParams) -- Установить время влияния бустера (время, параметр буста из EBoostParams)
```

### EBoostParams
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