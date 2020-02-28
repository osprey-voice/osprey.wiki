## Command Mode

- Need to limit the vocabulary to only the words that appear in commands to improve accuracy.
- Need to either remove the language model entirely or use a language model that matches the phrases of commands.
	- We don't really want too much context based inference in command mode since sequences of words in commands are kind of arbitrary.
- Both the vocabulary and the optional language model need to be generated at runtime.

## Speech Mode

- Need a large vocabulary.
- Need a good language model.

## Composing Modes

- Need to do one of the following:
	- dynamically switch between two models for one speech recognition engine
	- dynamically switch between two different speech recognition engines each with a different model
