## API

### Added

### Changed

- `Context.keymap` changed to `Context.set_commands`
- `Context.list` changed to `Context.set_choices` and it now takes a dict of lists instead of just one list
- Specifying a list in a rule has changed from `{context.list}` to `<list>`
- `Str` has been changed to `insert` and it's now just a regular function instead of creating and returning a callback
- `Rep` has been changed to `repeat` and it's not just a regular function instead of creating and returning a callback
- `press` has been changed so that the key separator is now ' ' instead of '-'
- The default `ContextGroup` has been renamed from `talon` to `default_context_group`
- `ContextGroup`s are now loaded automatically so you don't need to call `ContextGroup.load()`
- `<dgndictation>` has been replaced with `<phrase>`

### Removed

- `Key` has been removed in favor of `press`

## Other

- Osprey is open source
- Osprey uses Kaldi while Talon uses wav2letter and Dragon Dictation
