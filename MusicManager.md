# MusicManager
#### extends [BaseMediaManager](https://github.com/ichabodphage/lanny/wiki/BaseMediaManager)
MusicManager is a class that handles loading and playing of music. MusicManager is designed for playing long audio files once at a time, and is not meant for playing multiple sounds all at once.

the class can be retrived from MediaHub via its get function
```cpp
globalMedia->get<lny::MusicManager>()
```
## public members

### MusicManager

```cpp
MusicManager()
```
default constructor for MuiscManager, initalizes its asset folder as the base asset folder

***

### loadTrack
```cpp
void loadTrack(std::string name, std::string file)
```
loads and stores the file path of an audio file from MusicManager's asset folder
#### parameters
- name : name used to retrieve the audio track
- file : directory of the music file in the music asset folder

***

### playTrack
```cpp
void playTrack(std::string name, bool repeat = false)
```
plays a track loaded into the MusicManager with a specific name, also has a flag on wheather or not to repeat playing the file

#### parameters
- name   : name of the track to play
- repeat : flag for wheather or not to repeat playing the track after its done playing. default set to false

***

### pauseCurrentTrack
```cpp
void pauseCurrentTrack()
```
causes the current track being played to be paused, can be resumed by calling playTrack again with the same track.
does not reset where to play the paused track from. playing the track again will resume where the track was paused from
***

### stopCurrentTrack
```cpp
void stopCurrentTrack()
```
stops the current track from playing entirely and resets when to play the track from. playing the track again will cause it to start from the begining
