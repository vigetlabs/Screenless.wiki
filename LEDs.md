This library provides a number of basic LED effects.

# LED SETUP

Include the ScreenlessLed.h library and create an instance. Run these before setup () 

    #include "ScreenlessLed.h"
    ScreenlessLed  screenlessLed;

Run the initialize method in setup()

    screenlessLed.initialize();

These must be run as often as possible

    screenlessLed.updateState();
    screenlessLed.show();

For Example:

    #include "ScreenlessLed.h"
    ScreenlessLed  screenlessLed;

    void setup() {
        screenlessLed.initialize();
    }

    void loop() {
        screenlessLed.updateState();

        if (screenlessButton.wasReleased(0)) {
            screenlessLed.createRunner(0x3e96b7,1000,4000,CLOCKWISE);
        }

        screenlessLed.show();
    }

## createFade(...)
Fades from one color to another color.

Function signature: `createFade(int duration, uint32_t sColor, uint32_t fColor)`

Example:

    if (screenlessButton.wasReleased(0)) {
        screenlessLed.createFade(4000,0x3e96b7,0xe3773e);
    }

## createBreath(...)
[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Screenless_Breath.gif]]

Repeatedly fades between two colors before fading to a final color.

Function signature: `createBreath(int cycleLength, int duration, uint32_t sColor, uint32_t fColor, uint32_t fadeToColor = BLANK)`

Example:

    if (screenlessButton.wasReleased(0)) {
        screenlessLed.createBreath(2000,8000,0x3e96b7,0xe3773e);
    }

## createRunner(...)
[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Screenless_Runner.gif]]

Sends a single LED around the perimeter in either direction.

Function signature: `createBreath(int cycleLength, int duration, uint32_t sColor, uint32_t fColor, uint32_t fadeToColor = BLANK)`

Example:

    if (screenlessButton.wasReleased(0)) {
        screenlessLed.createRunner(0x3e96b7,1000,4000,CLOCKWISE);
    }

## createQuad(...)
[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Screenless_LedQuad.png]]

Splits the LEDs into controllable quadrants with one blank LED separating each.

Function signature: `createQuad(int data[4], int pace)`

Set the color of each quadrant by passing createQuad() an int array with four elements. Each element should have one of these values:  
0 = BLANK, 1 = GREEN, 2 = RED, 3 = YELLOW, 4 = RED_BLUE

Example:

    if (screenlessButton.wasReleased(0)) {
        int newQuad[] {1,1,0,0};
        screenlessLed.createQuad(newQuad,6000);
    }

Also, rotating the quad is possible by modifying the `void ScreenlessLed::createQuad(int data[4], int pace)` method.