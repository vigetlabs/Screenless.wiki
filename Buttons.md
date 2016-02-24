## BUTTON SETUP

Before setup()

    #include "SLbutton.h"
    SLbutton  ibbutton;

Inside setup()

    ibbutton.initialize();

Inside determineState()

    ibbutton.updateState();

## Click
Checks for a button press

`wasReleased(int button)`

Example:

    ibbutton.wasReleased(0)

## Hold
Checks for a button hold

`wasHeld(int button)`

Example:

    ibbutton.wasHeld(0)

## Click Sequence
Check the 'click' *buffer* for a click sequence.

`hasSequence(sequence)`

sequence: string (limit to 7 clicks)

Example:

    ibbutton.hasSequence("123")
where buttons 1,2,3 are pressed in sequence.