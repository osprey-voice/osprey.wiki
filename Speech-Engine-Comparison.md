### Google Cloud Speech-to-Text

#### Pros

- is amazing for speech mode
	- uses context based inference
	- has a large vocabulary
- supports a lot of languages

#### Cons

- proprietary
- can be expensive over time
- uses a remote server
	- requires an internet connection
	- probably adds some latency
- isn't great for command mode
	- doesn't allow you to limit the vocabulary
		- allows you to specify preferred phrases which helps but isn't good enough
	- uses context-based inference
		- certain keywords having a harder time of being picked up depending on the context
		- gives non-deterministic results based on the context
- at the mercy of Google since it's service-based

### Kaldi

#### Pros

#### Cons

- uses a custom neural-net toolkit
	- there is some ongoing work to port it to PyTorch

### wav2letter

#### Pros

#### Cons

- uses a custom neural-net toolkit
- requires a lot of resources and data to train

### Mozilla DeepSpeech

#### Pros

#### Cons

### PocketSphinx

Deprecated in favor of using Kaldi with a lightweight model like one of [these](https://github.com/alphacep/kaldi-android-demo/releases).

### Dragon Dictation

#### Pros

- I hear it gives great results but I can't confirm because I've never tried it

#### Cons

- proprietary
- only works on Windows and macOS
	- it's possible to run it in a VM or on another computer and stream the results but this can be difficult to set up
