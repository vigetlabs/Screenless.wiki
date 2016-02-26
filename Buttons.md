This library provides for the detection of button clicks and holds.

## BUTTON SETUP

Include the ScreenlessButton.h library and create an instance. Run these before setup () 

    #include "ScreenlessButton.h"
    ScreenlessButton  screenlessButton;

Run the initialize method in setup()

    screenlessButton.initialize();

This library follows [determine/show state architecture](https://viget.com/extend/organizing-large-arduino-code-bases#state-display), so this must be run as often as possible

    screenlessButton.updateState();

For Example:

    #include "ScreenlessButton.h"
    ScreenlessButton  screenlessButton;

    void setup() {
        screenlessButton.initialize();
    }

    void loop() {
        determineState();
        displayState();
    }

    void determineState() {
        screenlessButton.updateState();

        if (screenlessButton.wasReleased(0)) {
            // turn LED on
        }
    }

## Button Numbering
Buttons are numbered as follows:

0 = Down  (orientation: also where USB plug is located)  
1 = Left  
2 = Up  
3 = Right  

## wasClicked(int button)
Checks for a button press.

Function signature: `bool wasReleased(int button)`

Example:

    if (screenlessButton.wasReleased(0)) {
        // turn LED on
    }

## wasHeld(int button)
Checks for a button hold

Function signature: `bool wasHeld(int button)`

Example:

    if (screenlessButton.wasHeld(0)) {
        // turn LED on
    }

## hasSequence(string sequence)
Check the 'click' *buffer* for a click sequence.

Function signature: `bool hasSequence(string sequence)`

Example:

    if (screenlessButton.hasSequence("123")) {
        // turn LED on
    }

*Where buttons 1,2,3 are pressed in sequence.*