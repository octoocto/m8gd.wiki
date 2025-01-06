# Device Connection

```gdscript
static m8gd.list_devices() -> Array[String]
```
> Returns a list of valid M8 serial device names. Connect to a device name `device` with `connect(device)`.

```gdscript
m8gd.connect(device: String) -> bool
```
> Connect to an M8 with serial device name `device`. Get a list of valid device names with `M8GD.list_devices()`.
>
> Returns true if the connection was successful.

```gdscript
m8gd.disconnect() -> void:
```
> Disconnect the currently connected M8. Does nothing if there is no M8 connected.

```gdscript
m8gd.is_connected() -> bool:
```
> Returns true if there is an M8 connected.

# Input