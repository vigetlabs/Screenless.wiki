This library provides for the detection of button clicks and holds.

## BUZZER SETUP

Include the ScreenlessBuzzer.h library and create an instance. Run these before setup () 

    #include "ScreenlessBuzzer.h"
    ScreenlessBuzzer  screenlessBuzzer;

This library follows [determine/show state architecture](https://viget.com/extend/organizing-large-arduino-code-bases#state-display), so this must be run as often as possible

    screenlessBuzzer.updateState();

For Example:

    #include "ScreenlessBuzzer.h"
    ScreenlessBuzzer  screenlessBuzzer;

    void setup() {
        // nothing to initialize
    }

    void loop() {
        determineState();
        displayState();
    }

    void determineState() {
        screenlessBuzzer.updateState();

        if (screenlessButton.wasReleased(0)) {
            ibbuzzer.createSong("G6,8,D6,8,C6,8,E6,4,G5,4,E5,4");
        }
    }

## Structuring a song
Structure songs by separating notes and note lengths (4, or 8th notes) with a comma. 

Example: 'G6,8,D6,8'

Where G6 = note, 8 = length, D6 = note, 8 = length

## createSong(String song)
Create a song with the buzzer.

Function signature: `void createSong(String song)`

Example:

    ibbuzzer.createSong("G6,8,D6,8,C6,8,E6,4,G5,4,E5,4");