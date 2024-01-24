This page is the plan for the black box implementing the part of the project that takes in audio and audio metadata, and outputs a video.


# Input
These inputs are divided into **real-time**:
- Frequency breakdown
 - amplitude (volume) at each frequency range in a point in time
- librosa analysis
 - chords
and **static** variables:
 - Spotify song metadata
 - genre
 - tempo
 - valence
 - etc.

# Image Elements
These are the aspects of the image we can change
- hue
- saturation
- value
- temperature
- color scheme

# Process
Two parts, start with preloading the information based on static variables, then real-time processing uses the real-time variables.

## Preloading
To start off with, the video will be an abstract blob or noise, (anything you'd imagine as a default desktop background.
### Producing Static Image
Color scheme based on genre


## Real-time
### Animated Video
The image could pulse at the tempo
or could pulse based on delta amplitude in bass frequency ranges
Based on sound amplitude

### Responsiveness through Filters
saturation and value can be determined through chord quality

# Output
video 