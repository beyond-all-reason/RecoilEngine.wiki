Mod Rules can be used to configure the behaviour of the engine. As they get added to the engine they will be documented here.


* `bool system.enableSmoothMesh` use to enable/disable the SmoothGroundMesh, often used to help aircraft navigate drastic changes in terrain. `Default = true`
* `float movement.maxCollisionPushMultiplier` use to restrict the maximum distance, relative to a unit's max speed, a unit can be pushed as a result of collision deconfliction in a single frame. Setting to `1` cuts down the ability of many fast units pushing a slow unit faster than it should go. `Default = infinity`