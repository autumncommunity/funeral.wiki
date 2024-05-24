The HTTPRequestBuilder class was created as an abstraction over sending HTTP requests.\
It simplifies sending HTTP requests, makes it easier to understand.

# Methods

## new *(constructor)*
``@argument`` URL (string) - The URL link that will be used to send the request.\
``@argument`` Method (enum) - The method through which the request will be sent.

Example
```lua
local req = HTTPRequestBuilder:new("https://google.com", METHODS.GET)
```