# A godot signals example:
[bind.hpp](https://github.com/vorlac/godot-roguelite/blob/main/src/util/bind.hpp) is the main translation unit in charge of interfacing with the godot API for signaling.
The following steps take you through roguelite's code, with the stated file where each code snippet can be found, and what it does.

1. [constants.hpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/core/constants.hpp#L40) Define an event name as a string
```c++
namespace event
{
    constexpr inline auto character_shoot{ "character_shoot" };
}
```

2. [character_controller.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/controller/character_controller.cpp#L57) The following code adds a signal binding. Basically the place where functions can be inserted for being called when the signal is emitted.
```c++
void CharacterController::_bind_methods()
{
    signal_binding<CharacterController, event::character_shoot>::add<godot::Object*>();
}	
```
*Might be neater to do this in the header file, but it's a source file example here.*

`<CharacterController,` is the name of the node class which we will add the binding to.

`event::character_shoot>` is the name of the event which we defined in step 1. If this event name is emitted from an `emit_signal`, any callback methods bound to this binding through `signal` will be called.

`add<godot::Object*>()` is a `<typename... TArgs>();`, a succession of  method arguments callbacks attached through `signal` to this binding expect to receive.

*This signal binding roguelite example won't be visible in editor inspector since it's created and bound at runtime. And can't be seen in runtime remote view either since godot disables the inspector node tab at runtime as of writing this. 

*For an example of custom bindings which ARE visible, check out the inspector node tab for Player.tscn's root node, which has the `position_changed` and `spawn_projectile` (`character.hpp`) custom bindings visible for demonstration purposes.* 

3. [character.hpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.hpp#L50) Define a method as `[[signal_slot]]` (signal_slot is just a custom attribute for ease of identification). This method is the one that "subscribes" or is "called back" by the signal.
```c++
protected:
    [[signal_slot]] void on_character_shoot();
```
Don't forget to also implement it of course, with whatever the received signal should trigger.

4. [character.hpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.hpp#L60) Bind the member (callback) function to the godot engine, this makes it accessible from the engine (runnable from gdscript, attachable to signal bindings...)
```c++
void CharacterController::_bind_methods()
{
    bind_member_function(Character, on_character_shoot);
}	
```
*Might be neater to do this in the header file, but it's a source file example here.*

5. [character.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.cpp#L57) The following code binds a function to the previously defined signal binding. In godot you would select a node and method when double clicking the binding from the inspector. This is the same, but through code.
```c++
_ready()
{
    signal<event::character_shoot>::connect<CharacterController> 
    (m_character_controller) <=> signal_callback(this, on_character_shoot);
}
```
As you can see, the `signal` template argument `<event::character_shoot>` defines which signal event we're talking about, through it's string event name. 

The `connect` member function `<CharacterController>` template argument defines the class type of the object where the binding (declared in step 3) is located (essentially the signal owner). 

We also need a reference to the object itself where the binding is created, in this case `m_character_controller`.

In custom cases you are free to determine how you will reference the node with the bindings. Some ideas would be referencing with a property bind from `bind.hpp`, or binding a C++ method manually through the actual godot inspector. Both are done from the godot inspector and require the node to be instanced in the same scene though.

The `signal_callback` part receives two arguments, the first is the class for the callback method (the method that will be called when the `emit_signal` function is called further on from `player_controller.cpp`), and the actual function name, in this case `on_character_shoot` which we defined in `character.cpp` on step 2 as `[[signal_slot]]`.

6. [player_controller.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/controller/player_controller.cpp#L17) You can now call `emit_signal`, This method has to be called from the same node where the binding for the signal being emitted was set in step 2. In this case the signal event is `event::character_move` and triggers all callbacks attached to the signal binding.
```c++
this->emit_signal(event::character_shoot);
```

# Transfering information through signals:
This is also a "faster guide" if you wish to ignore all of the details above.
It's actually possible to transfer information through signals:

[character.hpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.hpp#L52) The callback member function accepts a `godot::Vector2` and `double`:
```c++
[[signal_slot]] void on_character_movement(godot::Vector2 movement_velocity, double delta_time);
```

[character.hpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.hpp#L58) Member function registration for the engine:
```c++
static void _bind_methods()
{
    bind_member_function(Character, on_character_movement);
}
```

[character_controller.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/controller/character_controller.cpp#L55C52-L55C66) Binding:
```c++
signal_binding<CharacterController, event::character_move>::add<godot::Vector2, double>();
```

[character.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/character/character.cpp#L51) Signal connect and callback:
```c++
signal<event::character_move>::connect<CharacterController>(m_character_controller) <=>
	signal_callback(this, on_character_movement);
```

[player_controller.cpp](https://github.com/vorlac/godot-roguelite/blob/2a7f03075993fe766dbca9dda115c53f7cfffaa5/src/entity/controller/player_controller.cpp#L24) Signal emit:
```c++
this->emit_signal(event::character_move, velocity, delta_time);
```