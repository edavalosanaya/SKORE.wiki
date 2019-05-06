<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202359-dbb78f00-6f69-11e9-98de-dd8f27418261.png" width="900">
</p>

# The Menus

The Menu Bar provides the user with the most general functions that
control the SKORE application. It allows the user to upload and
convert files, change the SKORE settings, and seek further technical
help regarding the SKORE project. Here is a general outline of the
Menu Bar.

```
Menu Bar
├── File 
|    ├── Upload File
|    ├── Record 
|    ├── Create MIDI
|    ├── Create PDF
|    ├── Exit
├── Settings
|    ├── Config
├── Help
     ├── Website
     ├── About
```

### File

This menu provides the user with direct control of uploading/recording
a file, converting it and automatically saving the new file.

### Settings

Currently, the settings menu simply redirects the user to the
configurations of the SKORE application. More information regarding the settings is elaborated within the "Settings" page of the SKORE wiki.

### Help

This menu provides a way to reach the SKORE website and to learn more
about the SKORE project, such as the individuals involved in its
development and its licenses.

# The Toolbar

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202283-2a185e00-6f69-11e9-954c-7ee41e410386.PNG" width="800">
</p>

The Toolbar is the collection of multiple live features to alter the
tutoring experience. These include the Restart/Play/Stop, Track
Manager, Tutoring Mode, Speed, Transpose, Go To, Skip Event, and Loop
features. Each feature plays a role in making the tutoring experience
flexible for different people’s preferences and needs. In the
following sections, we will be explaining the meaning of each feature.

### Restart / Play / Stop

The Restart button simply restarts the songs and stops the tutoring
session. The user requires to press the Play button to enable the
tutoring. To Stop the tutoring session, press the Stop button, which
is the same button as the Play button only during a live session.

### Track Manager

The track manager allows the user to select which tracks SKORE should
base the tutoring on. Typically, MIDI files have multiple tracks for
different instruments. Piano MIDI files additionally divide the tracks
commonly into right and left hands.

<p align="center">
  <img src="https://user-images.githubusercontent.com/40870026/57202280-1e2c9c00-6f69-11e9-93d9-05d16b512234.PNG" width="250">
</p>

To select different tracks, highlight the desired tracks and press
‘OK’.

### Tutoring Modes

The SKORE application contains three tutoring modes with varying
levels of difficulty. These tutoring modes are classified as
‘Beginner’, ‘Intermediate’, and ‘Expert’.

The ‘Beginner’ mode waits for the user to press the lighten LEDs in
the LED Rod to continue to the next chord/note. This tutoring mode is
intended to teach initially the user how to play the song. The
‘Intermediate’ mode does not wait for the user’s input of the target,
but the LED Bar lights up the upcoming note/chord. This tutoring mode
is intended to test the user’s timing once they have already an
understanding of the song. The ‘Expert’ mode does not wait for the
user’s input of the target and does not provide an upcoming notice to
the user. It simply lights up the note/chord when it’s meant to be
played.

### Speed / Transpose

The speed feature allows the user to change the speed of the notes
within the graphics. Note: if the speed value is too high, it might
cause the application to crash since it cannot catch the note(s) when
it passes the timing box in the graphics. By simply reducing the speed
until the application stops causing issues, this problem can be
resolved.

Transposing the MIDI file shifts the pitch of the entire song by some
pitch value. This allows for songs to change their composition and
sound.

### Go To / Skip Event / Loop

There are three main methods for controlling the flow of the tutoring
session. These include the following: Go To, Skip Event, and Loop. The
Go To feature allows the user to go to a certain point of the MIDI
file. The Skip Event feature allows the user to skip a note or a
chord. This is intended to assist the user if the chord is impossible
to play with only two hands. Sometimes the output of the file
conversion does not account for this issue. The Loop feature provides
the repeating of a section of the MIDI file to practice smaller
sections of the MIDI file