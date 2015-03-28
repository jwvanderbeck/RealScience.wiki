The Orbit condition allows you to define orbital properties that mus be met.

`conditionType`: **Orbit**

* `eccentricityMin - float - default=0`
* `eccentricityMax - float - default=1`
* `apoapsisMin - float - default=float.MinValue`
* `apoapsisMax - float - default=float.MaxValue`
* `periapsisMin - float - default=float.MinValue`
* `periapsisMax - float - default=float.MaxValue`
* `inclinationMin - float - default=0`
* `inclinationMax - float - default=180`
* `velocityMin - float - default=0`
* `velocityMax - float - default=float.MaxValue`

**Note**: `velocityMin` and `velocityMax` in this condition refer to orbital velocity only.