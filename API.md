## osprey.config

#### `set_config(dict)`

Set any config options.
The list of config options and their defaults is available at https://github.com/osprey-voice/osprey/blob/master/osprey/config.py.
Only the options that you want to change need to be provided, the rest will be provided from the default.

## osprey.control

#### `quit_program()`

Quits Osprey.

## osprey.open

#### `open(str)`

Opens a given file with the default program.

## osprey.voice

### Context

#### `Context(str, context_group=default_context_group)`

#### `Context.set_commands(dict[str: lambda(dict[str: int|list|str])])`

- `[]`
- `(|)`
- `*`
- `+`
- `<phrase>`
- `<n>`
- `<{choice}>`

#### `Context.set_choices(dict[str: list])`

### ContextGroup

#### `ContextGroup(str)`

#### `ContextGroup.enable()`

#### `ContextGroup.disable()`

### Keypress

#### `insert(str)`

Inserts a given string by pressing one key at a time.

#### `press(str)`

Presses a key or key combination.
The list of keys supported is available at: https://github.com/osprey-voice/osprey/blob/master/osprey/keys.py.
Uppercase letters are also supported.
Key modifiers are separated by a space.

#### `repeat(int)`

Repeats the previous `insert` or `press` a given number of times.

#### `undo_insert()`

Undoes the previous `insert` by pressing `Backspace` the same number of times as the length of the previously inserted string.

### Variables

#### `context_groups: dict[str: ContextGroup]`

#### `default_context_group: ContextGroup`

#### `IS_WAYLAND_RUNNING: bool`
