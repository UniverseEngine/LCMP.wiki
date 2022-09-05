## Audio
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| audio.playFrontEndSound(int id) | |
| audio.playFrontEndTrack(int track, int flag) | |
| audio.stopFrontEndTrack() |  |
| audio.playOneShot(int audioEntityId, int oneShot, float volume) | |
| audio.isMP3RadioChannelAvailable() | boolean |

## Blip
| Function | Returns | Description |
| -------- | ------- | ----------- |
| createBlip(Vector pos, float size, int color, int sprite, Entity entity) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| blip.position | object Vector |
| blip.scale | float |
| blip.color | object RGBA |
| blip.sprite | int |

## Building
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |

## Camera
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| camera.restore | |
| camera.restoreWithJumpCut | |
| camera.setFadeColour(int r, int g, int b) | |
| camera.shake(float strength, float x, float y, float z) | |
| camera.shakeNoPos(float strength) | |
| camera.setCamPositionForFixedMode(Vector source, Vector offset) | |

## Client
| Function | Returns | Description |
| -------- | ------- | ----------- |
| getClient(int id) | |
| getClientFromPlayerID(int id) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| client.name | |
| client.id | |
| client.player | |

## DirectX
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| dx.drawText(String text, Rect rect, float scaleX, float scaleY, RGBA rgba, [ String fontname = "default", String alignX = "left", String alignY = "top", bool noClip = false, bool wordBreak = true ] | |
| dx.drawRectangle(int x, int y, float width, float height, RGBA rgba) | |

## Element
| Function | Returns | Description |
| -------- | ------- | ----------- |
| getElement(int id) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| element.id | |
| element.elementType | |
| element.syncer | |
| element.owner | |

## Entity
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| entity.model | |
| entity.status | |
| entity.usesCollision | |

## Fire
| Function | Returns | Description |
| -------- | ------- | ----------- |
| createFire(Vector pos, bool propagation, float strength) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| fire.extinguish() | | Extinguishes the fire
| fire.position | object Vector |
| fire.propagation | bool |
| fire.strength | float |

## Font
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| font.printString(float x, float y, String text) | |
| font.printStringFromBottom(float x, float y, String text) | |
| font.setScale(float x, float y) | |
| font.setSlantRefPoint(float x, float y) | |
| font.setSlant(float s)) | |
| font.setJustifyOn() | |
| font.setJustifyOff() | |
| font.setRightJustifyOn() | |
| font.setRightJustifyOff() | |
| font.setCentreOn() | |
| font.setCentreOff() | |
| font.setWrapx(float x) | |
| font.setCentreSize(float s) | |
| font.setBackgroundOn() | |
| font.setBackgroundOff() | |
| font.setBackgroundOnlyTextOn() | |
| font.setBackgroundOnlyTextOff() | |
| font.setPropOn() | |
| font.setPropOff() | |
| font.setFontStyle(int style) | |
| font.setRightJustifyWrap(float wrap) | |
| font.setAlphaFade(float fade) | |
| font.setDropShadowPosition(int pos) | |
| font.setColor(RGBA rgba) | |
| font.setDropColor(RGBA rgba) | |
| font.drawFonts() | |

## Functions
| Function | Returns | Description |
| -------- | ------- | ----------- |
| print(String string) | |
| addEventHandler(String name, function func) | |
| addCommandHandler(String name, function func) | |
| bindKey(int key) | |
| triggerEvent(String name, ...) | |
| callRemoteFunc(String name, ...) | |
| message(String text) | |
| getDistance(Vector vec1, Vector vec2) | float |
| getDistance2D(Vector2D vec1, Vector2D vec2) | float |

## GTA
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| gta.findPlayerCoors() | object Vector |
| gta.findPlayerPed() | object PlayerPed |
| gta.respawnPlayer(Vector pos, float heading) | |
| gta.createPickup(int model, Vector pos, int type) | |
| gta.createMarker(bool isSet, int type, Vector pos, float size, RGBA rgba, int pulsePeriod, float pulseFraction, int rotateRate) | |
| gta.removeNearestBuilding(Vector pos, float radius, int model) | |
| gta.restoreNearestBuilding(Vector pos, float radius, int model) | |
| gta.swapNearestBuilding(Vector pos, float radius, int model, int newmodel) | |
| gta.openGarage(int id) | |
| gta.closeGarage(int id) | |
| gta.isBoat(int model) | |
| gta.setWeather(int weather) | |
| gta.setGameClock(int hour, int min) | |
| gta.addExplosion(Entity entity, Entity culprit, eExplosionType type, Vector pos, int lifetime) | |

## Loader
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| loader.loadVehicleXml(string path) | bool |
| loader.loadHud(string path) | bool |
| loader.loadWeaponDat(string path) | bool |
| loader.loadTimeCycleDat(string path) | bool |
| loader.loadHandlingCfg(string path) | bool |
| loader.swapDFF(string modelname, string path) | bool |
| loader.swapTXD(string modelname, string path) | bool |
| loader.swapCOL(string modelname, string path) | bool |
| loader.loadRadarSprite(string path) | bool |

## Marker
| Function | Returns | Description |
| -------- | ------- | ----------- |
| createMarker(bool isSet, int type, Vector position, float size, RGBA rgba, int pulsePeriod, float pulseFraction, int rotateRate) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| marker.position | object Vector |
| marker.type | int |
| marker.size | float |
| marker.color | object RGBA |
| marker.pulsePeriod | int |
| marker.pulseFraction | float |
| marker.rotateRate | int |

## Messages
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| messages.pager(string msg, int speed, int priority) | |
| messages.clear() | |
| messages.clearSmallMessagesOnly() | |
| messages.small(string msg, int time, int pos) | |
| messages.big(string msg, int time, int style) | |

## Object
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| object.uprootLimit | |
| object.isPickup | |
| object.glassCracked | |
| object.glassBroken | |
| object.useVehicleColours | |
| object.collisionDamageMultiplier | |
| object.collisionDamageEffect | |
| object.specialCollisionResponseCases | |
| object.cameraToAvoidThisObject | |
| object.endOfLifeTime | |
| object.refModelIndex | |
| object.colour1 | |
| object.colour2 | |

## Ped
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| ped.pedState | |
| ped.health | |
| ped.armour | |
| ped.rotationCur | |
| ped.rotationDest | |
| ped.vehicle | |
| ped.inVehicle | |
| ped.pedType | |
| ped.currentWeapon | |
| ped.wepSkills | |
| ped.wepAccuracy | |
| ped.kindaStayInSamePlace | |

## Physical
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| physical.moveSpeed | |
| physical.turnSpeed | |
| physical.moveFriction | |
| physical.turnFriction | |
| physical.audioEntityId | |

## Pickup
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| pickup.model | |
| pickup.position | |
| pickup.type | |

## Placeable
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| placeable.position | |
| placeable.heading | |

## PlayerPed
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| playerped.wantedLevel | |
| playerped.money | |
| playerped.infiniteSprint | |

## Sound
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| sound.open(string path) | |

| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| sound.status | |
| sound.position | |
| sound.play() | |
| sound.pause() | |
| sound.resume() | |
| sound.close() | |
| sound.setVolume(float vol) | |

## Sprite2d
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| sprite2d.drawRect(Rect rect, RGBA rgba) | |

## Sprite
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| sprite.calcScreenCoors(Vector vec, bool farClip) | |
| sprite.renderOneXLUSprite(Vector vec, float w, float h, RGBA rgba, int intens, float recipz) | |

## Timer
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| timer.getTimeInMilliseconds() | |
| timer.getPreviousTimeInMilliseconds() | |

## Vehicle
| Object Function | Returns | Description |
| --------------- | ------- | ----------- |
| vehicle.colour1 | |
| vehicle.colour2 | |
| vehicle.alarm | |
| vehicle.driver | |
| vehicle.numPassengers | |
| vehicle.locked | |
| vehicle.engineOn | |
| vehicle.canBeDamaged | |
| vehicle.health | |
| vehicle.getPassenger(int id) | |
| vehicle.isSphereTouchingVehicle(Vector vec, float radius) | |
| vehicle.setHydraulics(bool status) | |

## World
| Class Function | Returns | Description |
| -------------- | ------- | ----------- |
| world.add(Entity ent) | |
| world.remove(Entity ent) | |
| world.findGroundZFor3DCoord(Vector vec) | |
| world.findGroundZForCoord(Vector vec) | |
| world.processLineOfSight(Vector vec1, Vector vec2, bool checkBuildings, bool checkVehicles, bool checkPeds, bool checkObjects, bool checkDummies, bool ignoreSeeThrough, bool ignoreSomeObjects) | |
| world.findObjectsInRange(Vector vec, float radius, bool ignoreZ, bool checkBuildings, bool checkVehicles, bool checkPeds, bool checkObjects, bool checkDummies) | |