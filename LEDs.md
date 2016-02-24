# API:
### LED

Before Setup/Loop:
`OBLED ibleds;`

In Setup:
`ibleds.initialize();`

#### Breath
`createBreath(int cycleLength, int duration, uint32_t sColor, uint32_t fColor, uint32_t fadeToColor)`

cycleLength: int  
duration: int  
startColor: uint32_t color hex  
finishColor: uint32_t color hex  
fadeToColor: uint32_t color hex  

Example:
`ibleds.createBreath(500,4000,VORANGE,VBLUE);`

####Fade

`createFade(duration, startColor, finishColor)`

duration: int  
startColor: uint32_t color hex  
finishColor: uint32_t color hex  

Example:
'ibleds.createFade(duration, VORANGE, VBLUE)'

####Runner
`ibleds.createRunner(color, speed, duration, taillength, direction)`

color: uint32_t color hex  
speed: int  
duration: int  
taillength: int  
direction: bool  

Example:
`ibleds.createRunner(GREEN,800,1000*60*2,0,CLOCKWISE);`

####Quad
`ibleds.createQuad(array, breath, pace)`

1. array: int array[4]
2. breath: bool  
3. pace: int

The display is split into quadrents with one blank LED separating each. You control the color of each quadrant by passing creatQuad() an int array with four elements. Each element can have one of these values:  
0 = BLANK, 1 = GREEN, 2 = RED, 3 = YELLOW, 4 = RED_BLUE  
Rotating the quad is handled within the `createQuad` method.

Example:  

    int newReservationQuad[] {0,0,0,0};
    ibleds.createQuad(newReservationQuad,false,6000);