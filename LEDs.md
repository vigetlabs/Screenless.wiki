## LED SETUP

Before setup()

    #include "SLLED.h"
    OBLED ibleds;

Inside setup()

    ibleds.initialize();

Inside determineState()

    ibleds.updateState();

Inside displayState()

    ibleds.show();

## Fade
Fades from one color to another color.

`createFade(int duration, uint32_t sColor, uint32_t fColor)`

duration: int  
startColor: uint32_t color hex  
finishColor: uint32_t color hex  

Example:

    ibleds.createFade(duration,0x3e96b7,0xe3773e)


## Breath
Repeatedly fades between two colors before fading to a final color.

`createBreath(int cycleLength, int duration, uint32_t sColor, uint32_t fColor, uint32_t fadeToColor)`

cycleLength: int  //should divide evenly into duration  
duration: int  
startColor: uint32_t color hex  
finishColor: uint32_t color hex  
fadeToColor: uint32_t color hex  

Example:

    ibleds.createBreath(500,4000,0x3e96b7,0xe3773e);

## Runner
Sends a single LED around the perimeter in either direction.

`createRunner(uint32_t color, int speed, int duration, bool direction)`

color: uint32_t color hex  
speed: int  
duration: int  
taillength: int  
direction: bool  

Example:

    ibleds.createRunner(0x3e96b7,800,1000*60*2,0,CLOCKWISE);

## Quad
Splits the LEDs into controllable quadrants with one blank LED separating each.

`createQuad(int data[4], int pace)`

1. array: int array[4]
2. breath: bool  
3. pace: int

Set the color of each quadrant by passing createQuad() an int array with four elements. Each element should have one of these values:  
0 = BLANK, 1 = GREEN, 2 = RED, 3 = YELLOW, 4 = RED_BLUE  
Rotating the quad is handled within the `createQuad` method.

Example:  

    int newReservationQuad[] {1,1,0,0};
    ibleds.createQuad(newReservationQuad,false,6000);