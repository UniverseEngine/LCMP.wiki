## Audio
| Function | Returns | Description |
| -------- | ------- | ----------- |
| audio.playFrontEndSound(int id) | |
| audio.playFrontEndTrack(int track, int flag) | |
| audio.stopFrontEndTrack() |  |
| audio.playOneShot(int audioEntityId, int oneShot, float volume) | |
| audio.isMP3RadioChannelAvailable() | boolean |

## Blip
| Function | Returns | Description |
| -------- | ------- | ----------- |
| blip.position | object Vector |
| blip.scale | float |
| blip.color | object RGBA |
| blip.sprite | int |

## Building
| Function | Returns | Description |
| -------- | ------- | ----------- |

## Camera
| Function | Returns | Description |
| -------- | ------- | ----------- |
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
| client.name | |
| client.id | |
| client.player | |

## DirectX
| Function | Returns | Description |
| -------- | ------- | ----------- |
| dx.drawText(String text, Rect rect, float scaleX, float scaleY, RGBA rgba, [ String fontname = "default", String alignX = "left", String alignY = "top", bool noClip = false, bool wordBreak = true ] | |
| dx.drawRectangle(int x, int y, float width, float height, RGBA rgba) | |

## Element
| Function | Returns | Description |
| -------- | ------- | ----------- |
| getElement(int id) | |
| element.id | |
| element.elementType | |
| element.syncer | |
| element.owner | |

## Entity
| Function | Returns | Description |
| -------- | ------- | ----------- |
| entity.model | |
| entity.status | |
| entity.usesCollision | |

## Explosion
| Function | Returns | Description |
| -------- | ------- | ----------- |
| explosion.addExplosion(Entity entity, Entity culprit, eExplosionType type, Vector pos, int lifetime) | |

## Font
| Function | Returns | Description |
| -------- | ------- | ----------- |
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
| addEvent(String name, function func) | |
| addCommand(String name, function func) | |
| bindKey(int key) | |
| triggerEvent(String name, ...) | |
| callRemoteFunc(String name, ...) | |
| message(String text) | |
| getDistance(Vector vec1, Vector vec2) | float |
| getDistance2D(Vector2D vec1, Vector2D vec2) | float |

## GTA
| Function | Returns | Description |
| -------- | ------- | ----------- |
| gta.findPlayerCoors() | object Vector |
| gta.findPlayerPed() | object PlayerPed |
| gta.respawnPlayer(Vector pos, float heading) | |
| gta.createPickup(int model, Vector pos, int type) | |
| gta.createMarker(bool isSet, int type, Vector pos, float size, RGBA rgba, int pulsePeriod, float pulseFraction, int rotateRate) | |
| gta.createBlip(Vector pos, float size, int color, int sprite, Entity entity) | |
| gta.removeNearestBuilding(Vector pos, float radius, int model) | |
| gta.restoreNearestBuilding(Vector pos, float radius, int model) | |
| gta.swapNearestBuilding(Vector pos, float radius, int model, int newmodel) | |
| gta.openGarage(int id) | |
| gta.closeGarage(int id) | |
| gta.isBoat(int model) | |
| gta.setWeather(int weather) | |
| gta.setGameClock(int hour, int min) | |