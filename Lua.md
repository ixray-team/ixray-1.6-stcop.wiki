### CActor
```lua
bool is_first_person() -- Активна ли камера "От первого лица"
void set_first_person() -- Установить камеру "От первого лица"
void set_third_person() -- Установить камеру "От третьего лица"
```

### CUIGameCustom
```lua
AddHudMessage(string) -- Вывести сообщение на экран 
```

### alife_simulator
```lua
teleport_object(id, game_vertex_id, level_vertex_id, position) -- Переместить alife объект 
iterate_info(id, function) -- 
reprocess_spawn(sobj) -- 
set_objects_per_update(count) --
set_process_time(time) --
get_children(sobj) --
```