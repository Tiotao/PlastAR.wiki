This document records the scene hierarchy of the Unity project.

# Area Learning
## Canvas
This game object stores various screens that are available to users.
### contentUI
This game object stores three menu buttons that navigates user around Cast, Building and Story.
### CastRotateView
This game object contains the UI of rotatable cast view.
### StoryView
This game object contains the UI of story function, where user sees cast related postcards.
### GameControlPanel
This game object contains menu that appears on every view.
### BuildingView
This game object contains the UI of AR building function, where user can place building models on the floor.
### Shot
This game object contains phototaking UI.

## CastModels
This game object contains the current cast information, including cast, building and stories.

## MarkerManager
This game object stores marker information.

## UIController
This game object contains UI logic.

## AssetsLoader
This game object loads Asset Bundle from external sources and pass it to MarkerManager. 