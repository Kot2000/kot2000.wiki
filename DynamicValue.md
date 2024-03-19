<h6>Roblox → DynamicValue (Module)</h6>

# Setup
* Download [DynamicValue](roblox).
* Import to your studio.

# Code
### DynamicValue.new()
Create new DynamicValue with it.<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()
```
### Value:set()
Add value to Value.<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:set("example key", "example value")
```
### Value:remove()
Remove value from Value.<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:remove("example key")
```
### Value:on()
Do easy operations on Value.<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:on()
```
#### :is()
Test if "example key" is a "example value".<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:set("example key", "example value")

print(Value:on("example key"):is("example value")) -- output: true

print(Value:on("example key"):is("not example value")) -- output: false
```
#### :get()
Get "example value".<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:set("example key", "example value")

print(Value:on("example key"):get()) -- output: "example value"
```
### Value:on()
Do function when something changed or removed in key.<br>
Expamle code:
```lua
local DynamicValue = require(game.ReplicatedStorage.DynamicValue) -- Example Path

local Value = DynamicValue.new()

Value:set("example key", "example value")

Value:connect("example key", function(Value, UpdateMessage)
    if UpdateMessage == "set" then
	print("example key was changed")
    elseif UpdateMessage == "remove" then
	print("example key was removed")
    end
end)

Value:set("example key", "example value 2.0") -- value changed 

Value:remove("example key") -- value removed

-- output: 
-- first "example key was changed"
-- second: "example key was removed"
```