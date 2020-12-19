## INTRODUCTION

Sunset HUD menus do not support all aspect ratios by default therefore its need to apply the correct resolution fixes once the HUD is installed.

## PROCESS

* Navigate to `Sunset Hud\customizations\resolutions`
* **Remove** the underscore from the folder matching your aspect ratio
* **Add** the underscore to any folder that was previously missing one. 

**NOTE: ONLY ONE FOLDER SHOULD STAY WITHOUT UNDERSCORE.**

**EXAMPLE:** if I want to activate the 4:3 fix I will remove the underscore from the `4x3_` folder in order to achieve `4x3` and then I will add the underscore to the `16x9` folder > `16x9_`. In the end it should look something like this:

![](https://i.imgur.com/lmB1m3O.png)


In short you remove the underscore from the folder you want to activate and add the underscore to any folder that shouldn't be active!