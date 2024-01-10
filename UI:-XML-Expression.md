**XML Expression** - это система простого скриптового кода для UI элементов. На текущий момент поддерживает: 
1. Обновление значений прогресс-бара (CUIProgressBar). 
2. Установки текста в подсказки (UIHintWindow).

## Типы данных
* `float`
* `int`
* `u32` (unsigned int)
* `u16`(unsigned short)
* `xr_string` (std::string)
* `bool` (std::string)

## Функции
### Математика 
* [floor](https://en.cppreference.com/w/cpp/numeric/math/floor)
* [ceil](https://en.cppreference.com/w/cpp/numeric/math/ceil)
### Игровые данные
> flt - float; int - int; str - xr_string
* fltActorOutfitBurnProtection
* fltActorOutfitShockProtection
* fltActorOutfitChemicalBurnProtection	
* fltActorOutfitRadiationProtection	
* fltActorOutfitTelepaticProtection	
* fltActorOutfitWoundProtection		
* fltActorOutfitFireWoundProtection	
* fltActorOutfitStrikeProtection		
* fltActorOutfitExplosionProtection	
* fltActorOutfitMaxFireWoundProtection
* fltActorHelmetBurnProtection			
* fltActorHelmetShockProtection		
* fltActorHelmetChemicalBurnProtection	
* fltActorHelmetRadiationProtection	
* fltActorHelmetTelepaticProtection	
* fltActorHelmetWoundProtection		
* fltActorHelmetFireWoundProtection	
* fltActorHelmetStrikeProtection		
* fltActorHelmetExplosionProtection
* fltActorBoostRadiationProtection		
* fltActorBoostTelepaticProtection		
* fltActorBoostChemicalBurnProtection
* fltArtefactsBurnProtection			
* fltArtefactsShockProtection			
* fltArtefactsChemicalBurnProtection	
* fltArtefactsRadiationProtection		
* fltArtefactsTelepaticProtection		
* fltArtefactsWoundProtection			
* fltArtefactsFireWoundProtection		
* fltArtefactsStrikeProtection			
* fltArtefactsExplosionProtection
* fltZoneMaxPowerBurnProtection		
* fltZoneMaxPowerShockProtection		
* fltZoneMaxPowerChemicalBurnProtection
* fltZoneMaxPowerRadiationProtection	
* fltZoneMaxPowerTelepaticProtection	
* fltZoneMaxPowerWoundProtection		
* fltZoneMaxPowerFireWoundProtection	
* fltZoneMaxPowerStrikeProtection	
* fltZoneMaxPowerExplosionProtection
* intPDAActiveContacts
* strPlayerName
* fltPlayerHealth
* fltPlayerRad
* fltPlayerPsy
* fltPlayerPower
* fltPlayerSatiety
* fltPlayerRestoreSpeed
* fltPlayerBleedingSpeed

## Пример
```xml
<state_progress x="19" y="1" width="98" height="18" horz="1" min="0" max="1" pos="0"
	expression="floor(fltActorOutfitRadiationProtection + fltActorHelmetRadiationProtection + fltActorBoostRadiationProtection + fltArtefactsRadiationProtection / fltZoneMaxPowerRadiationProtection * 31.0) / 31.0">
```