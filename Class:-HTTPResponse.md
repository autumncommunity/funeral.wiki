Class created by [HTTPRequestBuilder](Class%3A-HTTPRequestBuilder) for the callback.

# Methods
## IsServerError
``@returns`` boolean - is response code is server error

Example
```lua
res:SetCode(200)
print(res:IsServerError()) -- => output: false

res:SetCode(500)
print(res:IsServerError()) -- => output: true
```

## IsClientError
``@returns`` boolean - is response code is client error

Example
```lua
res:SetCode(400)
print(res:IsServerError()) -- => output: true
```

## IsError
``@returns`` boolean - is response has error

Example
```lua
print(res:IsError()) -- => output: false
```

## GetError
``@returns`` string - error message

Example
```lua
if res:IsError() then
    print(res:GetError()) -- => output: "invalid url"
end
```

## IsSuccess
``@returns`` boolean - is response success

Example
```lua
if res:IsSuccess() then
    ...
end
```

## GetCode
``@returns`` number - response code

Example
```lua
print(res:GetCode()) -- output => 200
```

## GetHeaders
``@returns`` table - headers

Example
```lua
dump(res:GetHeaders())
```

## GetBody
``@returns`` table/string - body - the body of the response. If Content-Type = JSON, then the response body will be automatically converted to a table.

Example
```lua
dump(res:GetBody()) -- output: {}
```