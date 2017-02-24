This document records the scene hierarchy of the Unity project.

# Area Learning

## Canvas
This game object stores various screens that are available to users.
### CastRotateView
* RotatableCast
* Slider
* HotSpotSprites
  * HotSpotSprite (spawned)
  * HotSpotSprite (spawned)
  * ...

## Cast Models
This game object stores cast models that are used to project hotspots. Each cast model follows the following structure

* cast_name (includes cast mesh)
  * HotSpots
    * HotSpot_1(includes `HotSpotInformation`)
    * HotSpot_2
    * HotSpot...