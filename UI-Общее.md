## Общее

### CUICursor
* Добавлена возможность настройки UI элемента. Подробности смотреть в ```cursor.xml```

### CUIDoubleProgressBar 
* Поддержка установки диапазона минимального <-> максимального цвета 
```xml
<first_min_color color="pda_red" />
<first_middle_color color="pda_green" />
<first_max_color color="pda_red" />
```
## Информация о предмете 
### CUIKnifeParams
```xml
<knife_params x="0" y="0" width="212" height="70">
	<prop_line x="0" y="0" width="212" height="9" stretch="1">
		<texture>ui_inGame2_hint_wnd_Properties</texture>
	</prop_line>
	<static_damage x="0" y="10" width="14" height="18" stretch="1">
		<texture>ui_wp_prop_damage</texture>
	</static_damage>
	<static_handling x="0" y="28" width="14" height="18" stretch="1">
		<texture>ui_wp_prop_ergonomics</texture>
	</static_handling>
	<static_dist x="0" y="46" width="14" height="18" stretch="1">
		<texture>ui_wp_prop_distantion</texture>
	</static_dist>
	<cap_damage x="18" y="12" width="80" height="8">
		<text font="letterica16" color="ui_2" align="l">ui_inv_damage</text>
	</cap_damage>
	<cap_handling x="18" y="30" width="80" height="8">
		<text font="letterica16" color="ui_2" align="l">ui_inv_handling</text>
	</cap_handling>
	<cap_dist x="18" y="48" width="80" height="8">
		<text font="letterica16" color="ui_2" align="l">ui_inv_dist</text>
	</cap_dist>

	<progress_damage x="104" y="14" width="101" height="9" horz="1">
		<progress>
			<texture a="150">ui_inGame2_hint_wnd_bar_alfa_line_16</texture>
		</progress>
		<background>
			<texture>ui_inGame2_hint_wnd_bar_16</texture>
		</background>
		<color_less color="pda_red"  />
		<color_more color="pda_green"/>
	</progress_damage>
	<progress_handling x="104" y="32" width="101" height="9" horz="1">
		<progress>
			<texture a="150">ui_inGame2_hint_wnd_bar_alfa_line_16</texture>
		</progress>
		<background>
			<texture>ui_inGame2_hint_wnd_bar_16</texture>
		</background>
		<color_less color="pda_red"  />
		<color_more color="pda_green"/>
	</progress_handling>
	<value_dist1 x="104" y="48" width="10" height="8">
		<text font="letterica16" align="l"/>
	</value_dist1>
	<value_dist2 x="123" y="48" width="10" height="8">
		<text font="letterica16" align="l"/>
	</value_dist2>
	<value_dist_delimiter x="119" y="48" width="1" height="8">
		<text font="letterica16" color="ui_2" align="l"/>
	</value_dist_delimiter>
	<meters_name x="137" y="48" width="80" height="8">
		<text font="letterica16" color="ui_2" align="l"/>
	</meters_name>
</knife_params>
```
## Ползунки
### CUITrackBar
* Добавлена возможность настройки UI элемента. Подробности смотреть в ```trackbar.xml```
* Поддержка вывода цифрового показателя значения справа от слайдера при указании атрибута `show_value="1"`
![image](https://github.com/ixray-team/ixray-1.6-stcop/assets/13867290/d53f08a2-1d18-4942-b669-fd7eb132956f)

### CUICustomSpin
* Добавлена возможность настройки UI элемента. Подробности смотреть в ```custom_spin.xml```
* Добавлена поддержка горизонтальных ползунков при указании атрибута `horz="1"`. Горизонтальные ползунки настраиваются в файле ```custom_spin_horz.xml```

## Прочее
### CUIStatic | CUITextWnd
* Добавлена поддержка смены цвета при наведении курсора на текст, как в билдах ТЧ.

```highlight_text``` - Включить подсветку текста.

```hA``` - альфа-канал подсветки

```hR``` - красный цвет у подсветки

```hG``` - зелёный цвет у подсветки

```hB``` - синий цвет у подсветки

Пример реализации:
```xml
        <cap_screenshot_format x="26" y="3" width="108" height="24" highlight_text="1" hA="255" hR="255" hG="0" hB="0">
            <text r="170" g="170" b="170" font="letterica16" align="r" vert_align="c">ui_mm_screenshot_format</text>
        </cap_screenshot_format>
```
* Добавлена поддержка градиентов для шрифтов при указании аттрибута `gradient="1"`.

Также можно менять направление градиента с помощью аттрибута `gradient_mode`. Принимаемые значения: 

```vert``` - сверху вниз (стандартное значение)

```horz``` - слева направо

```back``` - справа налево

```down``` - снизу вверх

Цвет градиента можно менять аттрибутом `gradient_color`. Работает по тому же принципу, что и обычный аттрибут `color`.

![image](https://github.com/user-attachments/assets/041a244d-fee1-48bc-a1d5-d705fda5d248) 

Пример реализации:
```xml
	    <caption x="0" y="20" width="467" height="30">
		    <text font="graffiti32" align="c" color="red" gradient="1" gradient_mode="vert" gradient_color="blue">ui_mm_load_game</text>
	    </caption>
```
### CUIMotionIcon
* Добавлена поддержка ```motion_icon.xml``` из ТЧ.

### CUIZoneMap
* Добавлена поддержка квадратной миникарты, как в ЧН/ТЧ.

![image](https://github.com/user-attachments/assets/9473739e-71c0-4d11-8dd9-6a1322901095)

### CHUDTarget
* Теперь шрифт, цвета, текстуру и шейдер можно менять в файле ```hud_target.xml```