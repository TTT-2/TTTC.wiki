ConVars are made to dynamically change the settings of the server:
So you should add these ConVars (with modified names!) to your custom class addon

# ConVars

````lua
CreateConVar("ttt_customclasses_enabled", "1") [SHARED]
````

This can be used to enable/disable the class selection.

***

````lua
CreateConVar("ttt2_classes_shooter_enabled", "1") [SHARED]
````

should be "ttt2_classes_" .. name .. "_enabled".
This can be used to enable/disable a specific class.
#### This will be automatically initialized