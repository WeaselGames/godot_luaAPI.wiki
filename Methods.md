## execute()
when execute() is called it will call the top of the lua stack using pcall (Protected Call). If you did not call [add_file(String)](https://github.com/Trey2k/lua/wiki/Methods#add_filestring) or [add_string(String)](https://github.com/Trey2k/lua/wiki/Methods#add_stringstring) before calling execute() it will cause the game to freeze.

If a error occurs while executing lua it will be printed to the console as a error by default. If you have set a error handler callback function using [set_error_handler(Callable)](https://github.com/Trey2k/lua/wiki/Methods#set_error_handlercallable) than instead it will call the call back function passing the error as a string.

## add_string(String)
add_string() will load a string into the lua state. But will not execute it.
### Example:
```gdscript
extends Node2D

lua = Lua.new()

func _ready():
	lua = Lua.new()
	lua.add_string("for i=1,10,1 do print('Hello lua!') end")
	lua.execute()
```