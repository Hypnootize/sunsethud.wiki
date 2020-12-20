# DAMAGE NUMBERS

## HOW TO ENABLE THE FLOATING DAMAGE NUMBERS
Open the game console and type in `hud_combattext 1` to activate the damage numbers

## HOW TO ENABLE THE STATIC DAMAGE NUMBERS
* Navigate to the `customizations` folder and open the `damage.res` file
* Inside the file remove the double `//` before `#base...` from the DAMAGE ABOVE THE HEALTH ENABLED customization line in order to enable it
* Now add the double `//` to the other line that was previously active in order to disable it. ONLY ONE LINE SHOULD STAY UNCOMMENTED (NO //).

The same process can be used the other way around to enable or disable either customization line!

## FLOATING DAMAGE NUMBERS COLOR
The floating damage numbers color can be changed only through TF2 commands, precisely:

`hud_combattext_red`

`hud_combattext_green`

`hud_combattext_blue`

along each one of these commands you can add a value between `0` and `255`

for example `hud_combattext_red 255; hud_combattext_green 255; hud_combattext_blue 255` will get us white damage numbers

## STATIC DAMAGE NUMBERS COLOR
If enabled the color of the static damage numbers _(damage numbers above the health)_ can be changed from `sunsethud\customizations\colors.res` and edit the color of `"Last Damage Done"`

## HEALING NUMBERS
The number color for positive damage (for example when you hit an arrow as medic) can be changed from `sunsethud\customizations\colors.res` under `"Heal Numbers"`
