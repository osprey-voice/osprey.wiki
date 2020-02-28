## Command Mode

- Need to limit the vocabulary to only the words that appear in commands to improve accuracy.
- Need to use a grammar instead of a language model.
	- We don't really want too much context based inference in command mode since sequences of words in commands are kind of arbitrary.
	- We could also add the phrases in the commands to the grammar in addition to the words themselves.
- The grammar needs to be generated at runtime based on the commands in a user's configuration.

## Speech Mode

- Need a large vocabulary.
- Need a good language model.

## Composing Modes

- Need to do one of the following dynamically during speech transcription:
	- switch between two models for one speech recognition engine
	- switch between two different speech recognition engines each with a different model
