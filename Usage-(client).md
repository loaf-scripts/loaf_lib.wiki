## Getting the library
To use the functions, you first need to get the library by adding the following code to your client script:
```lua
local lib = exports["loaf_lib"]:GetLib()
```

## Get a ped headshot/mugshot as base64
```lua
local result = lib.GetBase64(PlayerPedId())
if result.success then
    print(result.base64)
else
    print("Error", result.error)
end
```

## Blips
for blip options, see [loaf_lib/client/functions.lua](https://github.com/loaf-scripts/loaf_lib/blob/main/client/functions/blips.lua#L6)
```lua
local coords = vector3(-881.92, 414.05, 85.74)
-- create blip
local blip = lib.AddBlip({
    coords = coords,
    label = "A house blip!",
    sprite = 40,
})
-- remove blip
lib.RemoveBlip(blip)
```