## Command Mode

- Need to limit the vocabulary to only the words that appear in commands to improve accuracy.
- Need to either remove the language model entirely or use a language model that matches the phrases of commands.
	- We don't really want too much context based inference in command mode since sequences of words in commands are kind of arbitrary.

## Speech Mode

- Need a large vocabulary.
- Need a good language model.

## Composing Modes

- Need to do one of the following:
	- have one speech recognition engine with two models that we dynamically switch between
	- use two different speech recognition engines with different models that we dynamically switch between
