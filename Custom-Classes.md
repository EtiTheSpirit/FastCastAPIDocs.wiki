# Caster
A Caster is the object created when you call FastCast.new(). It features all of the properties, functions, and events listed on [The API](https://github.com/XanTheDragon/FastCastAPIDocs/wiki/API). Please see this page for all information.

***

# RBXLuaScriptSignal
An unofficial wrapped variant of an [RBXScriptSignal](https://developer.roblox.com/api-reference/datatype/RBXScriptSignal) featuring versatile API used to create custom events. This object is created via the Signal module included in FastCast through the `Signal:CreateNewSignal()` method.

#### **RBXLuaScriptSignalConnection** Connect(Function _f_)
Runs `f` when the event fires, passing in all of the arguments specified in Fire(...) to this function.

#### **Tuple** Wait()
Delays the current thread until the event has fired, returning all of the arguments specified when the event was fired.

#### **void** DisconnectAll()
Forces all connections made to this RBXLuaScriptSignal to disconnect. This should be called if your custom object is destroyed, otherwise you may cause memory leaks.

#### **void** Fire(**Tuple** args)
Fires the event with the specified arguments.

## RBXLuaScriptSignalConnection
This is a connection object returned by the Connect method of RBXLuaScriptSignal:Connect()

#### **void** Disconnect()
Causes this event to disconnect from its parent RBXLuaScriptSignal (it will never be run when the event is fired after disconnection)