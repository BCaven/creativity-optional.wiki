## Real Time Input

We can use **Pyaudio** to get the realtime audio output of the system. 
- **Pyaudio** takes the audio that the system is outputting and reads it one chunk at a time, with each chunk being about a twentieth of a second. These chunks are read into a buffer.

**Librosa** can read the audio buffer as it updates and approximate valuable information such as BPM, when a beat happens, chords, and frequency waves.

This system can output in real time
- Frequency
- Harmonic progression (approximate)
- BPM and beat events (approximate)

## API Input

Currently we are planning on interfacing with spotify API using **spotipy**

From Spotify API we can get a user's currently playing song. We can get the following information about the song:
- Valence
- Danceability
- Energy
- Speechiness
- Acousticness

Most of this will probably be unimportant.