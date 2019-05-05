# Install via Executable

Note that currently, with SKORE v1, the released executable is only available for Windows. The .exe file can be found within the release section of this GitHub repository. Simply **download** the installation file and **run** it. 

Here is the focused-view installation directory content

```
├── conversion_test
│   ├── midi_samples
│   ├── mp3_samples
│   ├── pdf_samples
├── ...
├── skore-(...).exe
```

Within the installed SKORE application, a collection of MIDI, MP3, and PDF files are provided to test the file conversions and the application.

Additionally, the executable will be in the base directory with a timestamp after the slash. 

# Required External Applications

For performing complex file conversions, SKORE utilized external applications; therefore, they are required to be installed within the local computer for SKORE to be completely functional. 

Here is a list of the required applications:
 - [Audiveris] (For PDF to MIDI)
 - [MuseScore 3] (For MP3 to WAV & MIDI to PDF)
 - [AmazingMIDI] or [AnthemScore] (For WAV/MP3 to MIDI)

More detailed instructions on how to install these applications can be found on their websites.

# Optional Installation: Clone, & Run
To download the entire SKORE application, including its source files, we have chosen the "clone, & run" methodology.

### Clone
To begin with the cloning of the SKORE repository, you will need the git version control system to be installed in your local computer. 

Open a terminal window, and within a directory where you would like to store the SKORE source files, use this command:

```
$> git clone https://github.com/MrCodingRobot/SKORE.git
```

After downloading all these files, a new sub-directory named "SKORE" will be created.

To move into this sub-directory, use this command:

```
$> cd SKORE
```

### Run

To run the SKORE application, you will require a [Python 3.6.6] interpreter.

Once within the SKORE directory, you need to find the main file of the application, by using this command:

```
$\SKORE> cd Software\python
```

This will take us into the sub-directory that contains all the software source code that pertains to the SKORE desktop application.

To run the application (assuming you are using the python interpreter), simply run this command:

```
$\SKORE\Software\python> python skore.py
```

[Audiveris]: https://github.com/Audiveris/audiveris

[MuseScore 3]: https://musescore.org/en/3.0

[AmazingMIDI]: http://www.pluto.dti.ne.jp/~araki/amazingmidi/

[AnthemScore]: https://www.lunaverus.com/

[Python 3.6.6]: https://www.python.org/downloads/release/python-366/