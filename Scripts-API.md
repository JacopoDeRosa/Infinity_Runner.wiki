# Welcome to the Infinity Runner Scripts API

Here you will find definitions for all public Methods, Variables and Properties that exist
within the project.


# Audio

## [AudioSourceLoop](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Audio/AudioSourceLoop.cs)

Audio Source Loop is a mono class that reads data from a Loopable Audio Clip and wraps around a pre-existing audio source allowing it to play pre-cut pieces of an audio clip without needing to load more than 1 clip in memory.

### Public Methods

* `void SetNewClip(LoopableAudioClip)` Resets the audio source’s time and starts playing the provided clip.