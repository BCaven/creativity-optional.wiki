## Real Time Audio Input and Analysis

We can use **[Pyaudio](https://people.csail.mit.edu/hubert/pyaudio/)** and **[Soundcard](https://github.com/bastibe/SoundCard)** to get the realtime audio output of the system. 
**Pyaudio/soundcard** takes the audio that the system is outputting and reads it one chunk at a time, with each chunk being about a twentieth of a second. These chunks are read into a buffer.

**Librosa** can read the audio buffer as it updates and approximate valuable information such as BPM, when a beat happens, chords, and frequency waves. As it turned out, Librosa was too slow for real-time analysis and has been removed from the project.

## Miscellaneous input

You can give the local application shell scripts to run on a given interval.
These are generally formatted as:
[KEY] [INTERVAL] [COMMAND]

KEY is the outward facing label for the output
INTERVAL is how long the program waiting between commands
COMMAND is a shell command that gets run by the program

Please note, at the moment, the command is not escaped in any way and you are responsible for the commands that get run
For larger/more complex commands it is recommended to put them in their own file and call that file.
Look at [local_misc_client](https://github.com/BCaven/creativity-optional/blob/develop/local_application/local_misc_client.py) for more information.