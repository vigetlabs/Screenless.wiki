## BUZZER SETUP

Before setup()

    #include "SLbuzzer.h"
    SLbuzzer  ibbuzzer;

Inside setup()

    ibleds.initialize();

Inside determineState()

    ibbuzzer.updateState();

Inside displayState()

    ibbuzzer.show();

## Song
Create a song with the buzzer

`createSong(String song)`

Structure your songs by separating notes and note lengths (4, or 8th notes) with a comma.

Example:

    ibbuzzer.createSong("G6,8,D6,8,C6,8,E6,4,G5,4,E5,4");