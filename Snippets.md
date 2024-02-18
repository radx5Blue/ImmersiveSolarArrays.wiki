# Change container capacity in a few lines

```lua
Events.OnObjectAdded.Add(function(isoObject)
    if isoObject:getTextureName() == "solarmod_tileset_01_0" then isoObject:getContainer():setCapacity(1) end
end)
```
