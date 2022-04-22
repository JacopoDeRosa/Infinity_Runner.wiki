# Welcome to the Infinity Runner Scripts API

Here you will find definitions for all public Methods, Variables and Properties that exist
within the project.


# Audio

## [AudioSourceLoop](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Audio/AudioSourceLoop.cs)

Audio Source Loop is a mono class that reads data from a Loopable Audio Clip and wraps around a pre-existing audio source allowing it to play pre-cut pieces of an audio clip without needing to load more than 1 clip in memory.

### Public Methods

`void SetNewClip(LoopableAudioClip)` 
> Resets the audio source’s time and starts playing the provided clip.

## [LoopableAudioClip](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Audio/LoopableAudioClip.cs)

A ScriptableObject that contains a reference to an AudioClip, an array of Vector2's to define its loopable segments and a float to define the intro length, the intro can never be played twice and always starts from 0 hence the float instead of a Vector2.

### Public Variables and Properties
`Vector2[] LoopStops { get; }`
> Returns all the provided times for when loops start and end
---
`float IntroLenght { get; }`
> Returns the length of the intro as a float
---
`AudioClip AudioClip { get; }`
> Provides the AudioClip to be playes

# Characters

## [EffectContainer](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Characters/EffectContainer.cs)

This class is used as a data container for the main character status effects, it stores the active effect, its lifetime, and its current time.

### Public Methods
`void SetCurrentTime(float)`
> Sets the current time of the container to the provided value.
---
`bool AddToCurrentTime(float)` 
> Adds the provided value to the current time, returns true if the current time is greater than the lifetime.
---
`bool Equals(object)`
> Returns true if the provided object is an EffectContainer with the same active effect.

## [Health](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Characters/Health.cs)

Can be used to store the health of any object in the game.

### Public Methods
`void ChangeHP(int)`
> Adds the provided int to the current hp, raises the onDeath event once the current hp equals 0, always raises the onHpChanged event.

### Public Variables and Properties
`int CurrentHP { get; }`
> Returns the current HP

## [Larry](https://github.com/JacopoDeRosa/LarryTrip/blob/master/Assets/Scripts/Characters/Larry.cs)
Main Controller class for the game character. Controls the speed of the map, the active effects on the player and wraps around the player’s health class to raise events.

### Public Methods
`void ChangeSpeed(float)`
> Adds the value to the target speed, when the current speed differs from the target speed it will slowly change to match.
---
`void AddEffect(PickupEffect)`
> Adds an effect container to the list of active effects, if an effect is already present its timer will be reset.
---
`void DealDamage(int)`
> Subtracts the given value from total health
---
`void HealDamage(int)`
> Adds the given value to total health

### Public Variables and Properties
`float Speed { get; }`
> Returns the current speed;
---
`Stance CurrentStance { get;}`
> Return the player character's stance;

# Game Map
TIP: To read more about map generation consult [About Map Generation](https://github.com/JacopoDeRosa/LarryTrip/wiki/About-Map-Generation)




