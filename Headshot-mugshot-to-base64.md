To get a players headshot / mugshot as base64, you can do like this:
```lua
local result = lib.GetBase64(PlayerPedId()) -- PlayerPedId() is the player ped to get the mugshot of
if result.success then
    print("Base64:", result.base64)
else
    print("Error:", result.error)
end
```