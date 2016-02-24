## Setup

Before setup()

    #include "SLbutton.h"
    SLbutton  ibbutton;

Inside setup()

    ibbutton.initialize();

## Click
Checks for a button press

`wasHeld(int button)`

Example:

    ibbutton.wasReleased(0)

## Hold

Example:

    wasHeld(int button)

## Click Sequence
Check the most recent 'click' buffer for a click sequence.

`hasSequence(sequence)`

sequence: string (limit to 7 clicks)

Example:

    ibbutton.hasSequence("123")
where buttons 1,2,3 are pressed in sequence.