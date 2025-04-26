# HEALTH STYLE
Sunset HUD currently supports two styles of health:

![68747470733a2f2f692e696d6775722e636f6d2f5a503334686d542e706e67](https://github.com/user-attachments/assets/2e20cc84-de89-4f4c-b6f1-95f44b8be15b)

The normal health without health cross will be enabled by default, if you want to switch to the health cross:

* Navigate to the `customizations` folder and open the `healthstyles.res`
* Inside the file remove the double `//` before `#base...` from the health cross customization line in order to enable it
* Now add the double `//` to the other line that was previously active in order to disable it. ONLY ONE LINE SHOULD STAY UNCOMMENTED (NO //).

the final result should look like this where the `HEALTH CROSS ENABLED` line is uncommented (Active) and the HEALTH CROSS DISABLED is commented (Inactive)

![68747470733a2f2f692e696d6775722e636f6d2f4478716e35425a2e706e67](https://github.com/user-attachments/assets/8e7b5dbe-c931-4fe0-8f49-193ce7309a5c)

The same process can be used the other way around to enable or disable either customization line!