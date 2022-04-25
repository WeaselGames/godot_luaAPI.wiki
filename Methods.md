## do_string(String)
do_string() will load a string into the lua state. But will not execute it. call the top of the lua stack using pcall (Protected Call).
### Example:
```gdscript
extends Node2D

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.do_string("for i=1,10,1 do print('Hello lua!') end")
```

## do_file(String)
do_file() will load a file into the lua state using the files absolute path. This could cause issues if using files form the res:// folder after the game has been exported. In these cases it may be safer to get the file's contents as a string and call [do_string(String)](#do_stringstring).
### Example:
```gdscript
extends Node2D

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.do_file("user://file.lua")
```

## set_error_handler(Callable)
set_error_handler() will stop lua errors from being reported as errors and instead call your callback with the error message.
### Example:
```gdscript
extends Node2D

var lua: Lua

func luaCallBack(err):
	print(err)

func _ready():
	lua = Lua.new()
	lua.set_error_handler(luaCallBack)
	lua.do_string("print(This wont work)")
```

## push_variant(Variant, String)
push_variant() will push a copy of a Variant to the lua stack as a global with the name passed as value number 2. If the value is instead a Object it will be a referenced value.
### Example:
```gdscript
extends Node2D

var lua: Lua
var test = "Hello lua!"

func _ready():
	lua = Lua.new()
	lua.push_variant(test, "str")
	lua.do_string("print(str)")
```

## expose_function(Callable, String)
expose_function() will expose a global function to lua with the name passed as value number 2. Currently only supports 1 return value and 5 arguments. Return type can be a Variant or Object.
### Example:
```gdscript
extends Node2D

var lua: Lua

func luaAdd(a, b):
	return a + b

func _ready():
	lua = Lua.new()
	lua.expose_function(luaAdd, "add")
	lua.expose_function(func(a, b): return a+b, "addLamda")
	lua.do_string("print(add(2, 4), addLamda(3,3))")
```

## lua_function_exists(String)
lua_function_exists() will return true if a lua function is defined with the given name.
### Example:
```gdscript
extends Node2D

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.do_file("user://file.lua")
	if(lua_function_exists("test")):
		print("yes")
	else:
		print("no")
```

## call_function(String, Array)
call_function() will call a lua function of the given name, and pass each element from the array passed as a argument.
### Example:
```gdscript
extends Node2D

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.do_file("user://file.lua")
	lua.call_function("test", ["Val1", 2, true])
```

## bind_libs(Array)
bind_libs() Takes a array of strings and binds the lua state to each library. It is case insensitive. Please keep in mind that some libraries like IO and OS can be dangerous to use. Available options:
- table
- string
- math
- os
- io
- coroutine
- debug
- package
- utf8

### Example:
```gdscript
extends Node2D

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.bind_libs(["base", "table", "string"])
```

## expose_constructor(Object*, String)
expose_constructor() will take any Object that has a 'new' method and expose it to lua with the given name. This allows lua to "own" the Object.
### Example:
```gdscript
extends Node2D

extends Node2D
var lua: Lua
class Player:
	var pos = Vector2(0, 0)
	#If lua_funcs is not defined or returns a empty array, all functions will be aval
	func lua_funcs():
		return ["move_forward"]
	#lua_fields behaves the same as lua_funcs but for fields.
	func lua_fields():
		return ["pos"]
	func move_forward():
		pos.x+=1

var lua: Lua

func _ready():
	lua = Lua.new()
	lua.expose_constructor(Player, "Player")
	lua.do_string("player = Player() player.move_forward() print(player.pos.x)")
	var player = lua.pull_variant("player")
	print(player.pos)
```