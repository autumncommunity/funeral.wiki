WebUI is a technology that allows you to make UI through HTML/CSS/JS in Garry's Mod.\
It is an abstraction over [DHTML](https://wiki.facepunch.com/gmod/DHTML).

It implies that the player has a Chromium branch *

# Methods

## new (constructor)
``@argument`` Name/ID (string) - unique ID of WebUI's panel
``@argument`` URL (string) - URL to HTML page, that will be rendered
``@argument`` SaveOnClose? (boolean) - if true, WebUI will not removed after ``:Close()``

Example
```lua
local webui_panel = WebUI:new("Scoreboard", "https://autumngmod.ru/webui/scoreboard")
```

## *static* Prepare