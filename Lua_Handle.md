### UnitFeatureCollision(number colliderUnitId, number collideeFeatureId)
This callback is triggered whenever a unit collides with a feature.

_Note: this function used to allow a bool to be returned. When set to true it would prevent the engine from processing the collision. This is now **deprecated**._

### UnitUnitCollision(number colliderUnitId, number collideeUnitId)
This callback is triggered whenever a unit collides with another unit.

_Note: this function used to allow a bool to be returned. When set to true it would prevent the engine from processing the collision. This is now **deprecated**._