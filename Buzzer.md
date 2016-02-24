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

song: string

Structure your songs by separating notes from their length with a comma.

Example:
    ibbuzzer.createSong("G6,8,D6,8,C6,8,E6,4,G5,4,E5,4");