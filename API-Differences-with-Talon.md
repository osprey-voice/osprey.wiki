### Added

- Add `Context.set_regexes` so you can match against a custom regex
- Add `osprey.voice.preferred_phrases`

### Changed

- `Context.keymap` changed to `Context.set_rules`
- `Context.list` changed to `Context.set_lists` and it now takes a dict of lists
- Rules now use a python regex instead of a custom version
- The default `ContextGroup` has been renamed from `talon` to `default_context_group`
- Specifying a list in a rule has changed from `{context.list}` to `{list}`
- `Str` has been changed to `insert` and it does the insertion immediately instead of returning a call back
- `Rep` has been changed to `repeat` and it does the repetition immediately instead of returning a call back
- `press` has been changed so that the key separator is now ' ' instead of '-'
- `ContextGroup`s are now loaded automatically so you don't need to call `ContextGroup.load()`

### Removed

- `<dgndictation>` and friends has been removed in favor of `Context.set_regexes`
- `Key` has been removed in favor of `press`
