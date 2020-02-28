## Command Mode

- Need to limit the vocabulary to only the words that appear in commands to improve accuracy.
- Need to use a language model that either has no context based inference or only uses inference for the phrases in the commands.
	- We don't really want too much context based inference in command mode since sequences of words in commands are kind of arbitrary.
- The language model needs to be generated at runtime based on the commands in a user's configuration.

## Speech Mode

- Need a large vocabulary.
- Need a good language model.

## Composing Modes

- Need to do one of the following dynamically during speech transcription:
	- switch between two models for one speech recognition engine
	- switch between two different speech recognition engines each with a different model
