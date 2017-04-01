# Marker
Each marker is organized in following structure:
[[/images/AssetStructure.png]]

## MarkerModel
Information: AR markers placed on real cast, to catch attention.

## Building
Information: Building models and hotspots

Specification:
* ParticleSystem (if exist) should not be emitting.
* Renderer (if exist) should be disabled.
### BuildingModel
Contains building model

Specification:
* ParticleSystem (if exist) should not be emitting.
* Renderer (if exist) should be disabled.
### Hotspot3DContainer
Contains multiple hotspots in 3D. Hotspots are placed in place with regards to the building model in BuildingModel.
#### Hotspot3D
Contains one hotspot information.

Name: name of the hotspot.

Description: description of the hotspot

Specification:
* ParticleSystem (if exist) should not be emitting.
* Renderer (if exist) should be disabled.
## Cast
Information: Cast images, models and hotspots
### CastModel
Contains low poly cast model. CastModel is oriented in the same direction as the first cast image in DefaultSprites.

Specification:
* ParticleSystem (if exist) should not be emitting.
* Renderer (if exist) should be disabled.

### DefaultSprites
Contains images of the cast from multiple (19 by default) angles
### Hotspot2DContainer
multiple hotspots in 2D. Hotspots are placed in place with regards to the cast model in CastModel.
#### Hotspot2D
Contains one hotspot information.

Name: name of the hotspot.

Description: description of the hotspot

Sprites: contains a collection of cast image viewing from multiple angles (19 by default). In every image, the hotspot area is highlighted.



## Story
to be updated