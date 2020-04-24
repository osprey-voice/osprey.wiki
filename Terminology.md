## Voice Typing

- action: What gets executed when a transcription matches a rule in an Osprey script.
- command: A pairing of a rule and action.
- modes
	- command mode: When dictating commands. Used for general computer usage and programming. This is the default mode.
	- speech mode: When dictating natural language like words, phrases, and sentences.
- Osprey script: A Python file that includes user-specified commands and is loaded by Osprey at runtime.
- rule: A pattern of words that a transcription is matched against.
- transcript: A sequence of words that a speech recognition engine generates based on some audio.
- voice typing: Using your voice as a form of computer input.

## Speech Recognition

- ASR: Automatic Speech Recognition
- data sets:
	- supervised: Speech data with matching transcriptions included.
		- Common Voice: An initiative from Mozilla to create an open speech data set with audio sourced from the community. It's also the name of the data set. It currently has over 1,000 hours of audio in English.
		- LibriSpeech: A popular speech data set with about 1,000 hours of English audio.
		- Switchboard: A speech data set of conversations between people on the phone that is commonly used to test WER.
	- unsupervised: Speech data with audio only.
- decoder: The component of the speech recognition engine that does the decoding by searching the FST.
- decoding/transcribing: The process of converting audio to text.
	- online decoding: Streaming audio in chunks to be decoded in real time with multiple intermediate results and one final result.
	- offline decoding: Decoding one chunk of audio and getting one result. If using offline decoding to transcribe a microphone stream, you have to use a VAD to segment the audio and then decode each segment.
- DNN / deep learning: Deep Neural Network. A more modern architecture for building speech recognition engines. Requires more data, resources, and time to train.
- enrollment/training: When an individual speaker reads text or vocabulary to a speech recognition system to fine-tune the system for that individual.
- FSA: Finite State Acceptor. A modified version of an FST specifically for language models.
- FST/WFST: (Weighted) Finite State Transducer. A modified version of a finite state machine that is commonly used in speech recognition to model certain types of data like grammars. Data models in this format commonly use the '.fst' file extension. This is what is searched during decoding to find a match.
- grapheme: A sequence of one or more letters that describe a phoneme, like the letter 'c' or the letters 'sh'.
- HMM: Hidden Markov Model. A more traditional and statistical way of building speech recognition engines. Requires less resources and time to train.
- models:
	- acoustic model: Models the relationship between an audio signal and phonemes.
	- decoding graph / search graph / FST / model: An FST that is created by combining the other models into one graph that is given to a speech recognition engine and searched during decoding.
	- language model / LM / acceptor: A statistical model for a language that assigns probabilities to words and phrases based on the context. Also controls the vocabulary.
		- BERT: A pre-trained language model from Google that can be applied to a large array of NLP tasks.
		- GPT-2: A pre-trained language model from OpenAI that can be used to predict and generate text.
	- grammar / acceptor: Similar to a language model except that the words and phrases are explicitly described. Also controls the vocabulary.
	- pronunciation model: Connects phonemes together to form words.
- phoneme: A phonetic unit of a language.
- RTF: Real Time Factor. Measures how quickly a speech recognition engine is able to return results.
- SOTA: State Of The Art
- speech recognition engine: Transcribes speech based on a given model.
- speaker dependent: Systems that use enrollment/training.
- speaker independent: Systems that do not use enrollment/training.
- STT: Speech To Text
- TER: Total Error Rate
- VAD: Voice Activity Detection
- vocabulary: The set of words that a speech recognition engine can transcribe with a given model.
- WER: Word Error Rate
