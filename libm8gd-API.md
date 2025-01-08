# Signals

```gdscript
signal system_info(hardware: String, firmware: String)
```
> Emitted when the M8 first connects.
>
> `hardware` is the physical model of the M8 and will be one of: `["headless", "beta", "model_01", "model_02"]`.
>
> `firmware` is the current firmware on the M8 and will be in the form `<major version>.<minor version>.<patch version>` (ex. `4.0.0`)

```gdscript
signal disconnected()
```
> Emitted when a connected M8 disconnects.

```gdscript
signal key_pressed(key: M8Key, pressed: bool)
```
> Emitted whenever a key is pressed (or unpressed) on the M8, either through a physical M8 or libm8gd.

```gdscript
signal theme_changed(colors: PackedColorArray, is_complete: bool)
```
> Emitted in 3 cases:
> 1. the M8 first connects
> 2. the theme screen has been entered on the M8 for the first time since connecting to it
> 3. the theme has been changed
>
> For case (1), `is_complete` is false. `colors` is an array of 13 colors where `colors[0]` is the M8's background color and `colors[1..12]` is `Color.WHITE`.
>
> For cases (2) and (3), `is_complete` is true. `colors` is an array of 13 colors in the order as they appear on the theme screen.

```gdscript
signal font_changed(font: M8Font)
```
> Emitted when the font on the M8 changes. This is also emitted once when the M8 is first connected.

# Methods

## Device

General M8 devices methods.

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
m8gd.disconnect() -> void
```
> Disconnect the currently connected M8. Does nothing if there is no M8 connected.

```gdscript
m8gd.is_connected() -> bool
```
> Returns true if there is an M8 connected.

## Input

Methods that remotely control the connected M8.

```gdscript
m8gd.is_key_pressed(key: M8Key) -> bool
```
> Return if a key on the M8 is pressed or not.

```gdscript
m8gd.set_key_pressed(key: M8Key, pressed: bool) -> void
```
> Set the pressed state of a key on the M8 to `pressed`.
>
> Note: This function will set the state of the key regardless of if the physical key on the M8 is pressed or not.

```gdscript
m8gd.set_key_state(keybits: int) -> void
```
> Set the state of all eight of the M8 keys. Only the first 8 bits in `keybits` will be read.
> Refer to this table for which bit corresponds to which key:
> 
> Bit | Key
> --- | ---
> 1 | Edit
> 2 | Option
> 3 | Right
> 4 | Play
> 5 | Shift
> 6 | Down
> 7 | Up
> 8 | Left
>
> Note: This function will set the state of the keys regardless of if the physical keys on the M8 are pressed or not.

```gdscript
m8gd.send_keyjazz(note, velocity) -> void
```
> Send the M8 a keyjazz signal. This will play the note `note` at velocity `velocity`, where Note 0 is C-1
>
> Note 1: Notes 0-27 control the M8's keys/mutes/solos.
>
> Note 2: Note 255 @ Velocity 0 sends a note OFF. 

## Display

Methods related to the M8's display.

```gdscript
m8gd.get_display() -> ImageTexture
```
> Returns the texture containing the M8's display

```gdscript
m8gd.get_pixel(x: int, y: int) -> Color
```
> Get the color of a specific pixel on the M8's display.

```gdscript
m8gd.set_display_background_alpha(float alpha) -> void
```
> Set the background alpha of the M8's display returned by `m8gd.get_texture()`.

```gdscript
m8gd.get_theme_colors() -> PackedColorArray
```
> Returns an array containing the M8's current theme colors.

```gdscript
m8gd.set_theme_color(index: int, color: Color) -> void
```
> Set one of the M8's theme colors directly for index `index`.
>
> The indices are in the order as they appear in the M8's theme settings screen. For example, index 0 is background color.

```gdscript
m8gd.load_font(font: M8Font, bitmap: BitMap) -> void
```
> Assign a font spritesheet to a specific font. When the M8 font changes, it will use the assigned spritesheet.

## Misc

Other misc and debug methods.

```gdscript
m8gd.send_reset_display() -> void:
```
> Send the M8 a "reset display" serial command. This will force the M8 to redraw the entire screen.