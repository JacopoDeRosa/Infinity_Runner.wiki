# Welcome to the Infinity Runner Scripts API

Here you will find definitions for all public Methods, Variables and Properties that exist
within the project.

<details>
<summary> <h1> Audio </h1> </summary>

## [AudioSourceLoop](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Audio/AudioSourceLoop.cs)

Audio Source Loop is a mono class that reads data from a Loopable Audio Clip and wraps around a pre-existing audio source allowing it to play pre-cut pieces of an audio clip without needing to load more than 1 clip in memory.

### Public Methods

`void SetNewClip(LoopableAudioClip)` 
> Resets the audio source’s time and starts playing the provided clip.

## [LoopableAudioClip](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Audio/LoopableAudioClip.cs)

A ScriptableObject that contains a reference to an AudioClip, an array of Vector2's to define its loopable segments and a float to define the intro length, the intro can never be played twice and always starts from 0 hence the float instead of a Vector2.

### Public Variables and Properties
`Vector2[] LoopStops { get; }`
> Returns all the provided times for when loops start and end
---
`float IntroLenght { get; }`
> Returns the length of the intro as a float
---
`AudioClip AudioClip { get; }`
> Provides the AudioClip to be played

</details>

<details>
<summary> <h1> Characters </h1> </summary>

## [EffectContainer](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Characters/EffectContainer.cs)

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

## [Health](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Characters/Health.cs)

Can be used to store the health of any object in the game.

### Public Methods
`void ChangeHP(int)`
> Adds the provided int to the current hp, raises the onDeath event once the current hp equals 0, always raises the onHpChanged event.

### Public Variables and Properties
`int CurrentHP { get; }`
> Returns the current HP

## [PlayerCharacter](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Characters/PlayerCharacter.cs)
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

</details>

<details>

<summary> <h1> Game Map </h1> </summary>

TIP: To read more about map generation consult [About Map Generation](https://github.com/JacopoDeRosa/Infinity_Runner/wiki/About-Map-Generation)

## [CellObstacle](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/CellObstacle.cs)

Class that provides GameObject data and Cell Type to the Map Cell Class.

### Public Methods
`void CellObstacle(ObTypes)`
> Sets the cell Type

### Public Variables and Properties
`ObTypes CellType { get; }`
> Returns the cell type as an enum
---
`GameObject CellObject { get; }`
> Return the GameObject assigned to this cell type;

## [ChunkCell](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/ChunkCell.cs)
Main Component of the Map Chunk, each map chunk is made up of 3 Chunk Cells. Each cell contains GameObjects for all obstacle types, when a Cell is initialised it set active only the given Obstacle Type.

### Public Methods
`void Init(ObTypes)`
>Disables active Obstacles and sets the given Obstacle GameObject as active.

## [Lanes](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/ELanes.cs)
Enum used to define each of the 3 map lanes.

## [ObTypes](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/EObTypes.cs)
Enum used to define the type of Cell Obstacle.

## [MapChunk](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/MapChunk.cs)

### Public Methods
`void Init(bool)`
> Initiates the chunk as either an obstacle or a clear path based on the provided boolean
---
`void ResetChunk()`
> Resets the chunk disabling non essential objects and decorations.

## [MapGenerator](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/MapGenerator.cs)

Main class for handling chunk recycling and chunk movement, for more information consult [About Map Generation](https://github.com/JacopoDeRosa/Infinity_Runner/wiki/About-Map-Generation)

## [PickupInitializer](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Game%20Map/PickupsInitializer.cs)

### Public Methods
`void Initialize()`
> Chooses a random pickup to set active.

</details>

<details>

<summary> <h1> Interaction </h1> </summary>

## [Stance](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Interaction/EStance.cs)

Enum used to check the main character’s stance, used by tiles to calculate damage immunity by tiles and to lock controls while a stance other than running is active.

## [IController](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Interaction/IController.cs)

Interface that can be called  on character death to lock all scripts that provide user input to the character.

### Public Methods
`void Lock()`
`void Unlock()`

## [PlayerLaneController](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Interaction/PlayerLaneController.cs)
This class reads pointer clicks and the pointer’s position, if the player clicks on the left side of the screen it will try to move the character left, if the player clicks on the right of the screen it will try to move the character right.

## [PlayerStanceController](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Interaction/PlayerStanceController.cs)

This class reads pointer delta, if the pointer delta is positive and above the specified threshold it will set the character’s Stance  to Jumping and set an animator trigger to make the character jump, when the character is done jumping its animator will call the ResetStance() method setting the Stance  to Running once more. If the delta is negative and below the specified threshold it will set the character’s Stance  to Sliding and set an animator trigger to make the character slide again when the slide is over the animator will call the ResetStance() method setting the Stance  to Running. If the character’s Stance isn’t set to Running no input will be processed by the class

</details>

<details>

<summary> <h1> Items </h1> </summary>

## [InteractiveTile](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Items/InteractiveTile.cs)

Base class for all interactive map tiles
### Public Methods
`virtual void Activate(PlayerCharacter)`
> Virtual method, can be overridden by any children class, when the player character collides with an Interactive Tile it calls Activate passing itself as the argument.

## [DamageTile](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Items/DamageTile.cs)
`override void Activate(PlayerCharacter)`
> Checks the character’s stance, if it is not one the immune stances the tile’s damage will be applied to the character.

## [PickupTile](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Items/PickupTile.cs)
`override void Activate(PlayerCharacter)`
> Applies the provided effect to the character and disables itself to be recycled later with the chunk

</details>

<details>

<summary> <h1> Pickups </h1> </summary>

## [PickUpEffect](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Pickups/PickupEffect.cs)

### Public Methods
`abstract void Begin(PlayerCharacter)`
> Gets called by the PlayerCharacter when an effect is applied.
---
`abstract void End(PlayerCharacter)`
> Gets called by the main character when the effect's container reaches its maximum lifetime.

### Public Variables and Properties
`float Duration { get; }`
> Returns the effect's lifetime.

## [HealthEffect](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Pickups/HealthEffect.cs)
Child of PickupEffect

### Public override Methods
`override void Begin(PlayerCharacter)`
> Applies the specified amount of healing to the character.

## [SpeedEffect](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/Pickups/SpeedEffect.cs)
Child of PickupEffect

### Public override Methods
`override void Begin(PlayerCharacter)`
> Adds the provided value to the character’s target speed.
---
`override void End(PlayerCharacter)`
> Subtracts the provided value to the character’s target speed.

</details>

<details>

<summary> <h1> UI </h1> </summary>

## [UI_Functions](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/UI/UI_Functions.cs)

Container for all common public methods called by UI elements

### Public Methods
`void ReloadCurrentScene()`
> Loads a scene using the active scene index.
---
`void Quit()`
> Exits the application
---
`void LoadMainScene()`
> Loads the scene at build index 1

## [UI_Heart](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/UI/UI_Heart.cs)
Script used to control a single life display.

### Public Methods
`void SetFull()`
> Sets the target image's sprite to the Full Sprite
---
`void SetEmpty()`
> Sets the target image's sprite to the Empty Sprite

## [UI_Lives](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/UI/UI_Lives.cs)
Controller for an array of UI_Heart instances, read the hp from the health class event onHpChange.

## [UI_Manager](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/UI/UI_Manager.cs)
Manages the various UI screens by listening to events.

## [UI_Timer](https://github.com/JacopoDeRosa/Infinity_Runner/blob/master/Assets/Scripts/UI/UI_Timer.cs)
Displays Time.time in string clock format

</details>

