## osprey.config

#### `set_config(dict)`

https://github.com/osprey-voice/osprey/blob/master/osprey/config.py

## osprey.control

#### `quit_program()`

## osprey.open

#### `open(str)`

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

#### `press(str)`

https://github.com/osprey-voice/osprey/blob/master/osprey/keys.py

#### `repeat(int)`

#### `undo_insert()`

### Variables

#### `context_groups: dict[str: ContextGroup]`

#### `default_context_group: ContextGroup`

#### `IS_WAYLAND_RUNNING: bool`
