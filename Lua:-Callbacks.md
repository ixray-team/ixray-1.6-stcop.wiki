### CGameObject
```lua
item_to_belt(obj) -- предмет переместился на пояс
item_to_slot(obj) -- предмет переместился в слот 
item_to_ruck(obj) -- предмет переместился в инвентарь 

on_foot_step(power, b_play, b_ground, b_hud_view)

weapon_jammed(owner, weapon)
weapon_fired(owner, weapon, ammo_elapsed, ammo_type)
weapon_zoom_in(owner, weapon)
weapon_zoom_out(owner, weapon)
weapon_magazine_empty
```

### CActor
```lua
weapon_magazine_empty(weapon, ammo_count)
hud_animation_end(hud_obj, hud_obj_section, current_motion, state, anim_slot)
actor_before_death(killer_id)
```