[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Screenless_components_lego.jpg]]

Screenless is a relatively simple electronics and 3D printing project. The Particle Internet Button serves as the backbone, while a 3D printed envelope keeps everything safe. In addition, Shapeways provides on-demand 3D printing for those without a 3D printer.

This tutorial assumes you have already followed [Particle’s instructions](https://docs.particle.io/guide/getting-started/connect/core/) for connecting to wifi.

## What you'll need:

1x Internet Button ($50 - [Buy from Particle](https://www.particle.io/button))  
1x USB cable ($4 - [Buy from SparkFun](https://www.sparkfun.com/products/512))  
1x 3D printed top (3D print or buy - [Download STL](https://drive.google.com/open?id=0B9J07AxZkXB7cWFtTnU3SXZ4bmM), [Modify Fusion 360 files](http://a360.co/1S89BOQ), [Buy from Shapeways](https://www.shapeways.com/product/82NRFFRW6/thing-button-top?optionId=58609382))  
1x 3D printed base (3D print or buy - [Download STL](https://drive.google.com/open?id=0B9J07AxZkXB7TWdzVEw2RER2dVE), [Modify Fusion 360 files](http://a360.co/1S89BOQ), [Buy from Shapeways](https://www.shapeways.com/product/3HBEAFG6L/thing-button-base?optionId=58609366))  
1x Soldering iron, solder, and wire strippers  
1x Hot glue (or similar)  

## 1. 3D print base and  top

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/CAD_bottom.jpg]]

Print the base part with [ABS plastic](https://www.lulzbot.com/store/filament/abs) and a “normal” resolution print profile. This part has three chamfered screw hole options for mounting to a wall or similar. Use one of the u-shaped gaps to route the USB wire away from the device, or possibly into a wall (don’t be a hero, hire the office electrician).

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/CAD_side.jpg]]

Finding translucent plastic might be difficult. We recommend the clear [t-glase material](https://www.lulzbot.com/store/filament/t-glase) and a “fine” resolution print profile. The top part includes a gap for the USB wire to pass through. Additionally, two notches help secure the part to the PCB. 

## 2. Test fit

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Assembly_pcb_bottom.jpg]]

A snug fit is desirable between the buttons and base part. Adjust the [bottom 3D model](https://s3.amazonaws.com/vigesharing-is-vigecaring/jsinichko/4109untig.jpg) as necessary with Fusion 360 or your slicer utility. In Fusion 360 you can adjust the “[ButtonGripGap](https://s3.amazonaws.com/vigesharing-is-vigecaring/jsinichko/0609ub7qw.jpg)” user parameter.

[GIF OF ASSEMBLY]

Test fit with all four buttons. All four buttons should be very easy to click. When the base is over/undersized the buttons may be slightly tweaked and difficult to click. All 3D printers are unique and introduce their own variances. Simply adjust as needed and try again.

[PHOTO OF TOP testing fit]

Now test fit the top to the base. Adjust the [top 3D model](https://s3.amazonaws.com/vigesharing-is-vigecaring/jsinichko/5809n0m2x.jpg) as needed with Fusion 360 or your slicer utility. Fusion 360 user parameter: “TopGapPCB”

## 3. Power

Unfortunately the Internet Button has 11 permanently connected LEDs. This means the string of LEDs will constantly draw a current. This would significantly limit the life of a battery-powered-device, so instead we go with the wired approach. 

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/USB_1.jpg]]

Remove the end of a USB cable. Strip the red (5v) and black (negative) wires. The wires inside a USB cable vary in color. Use a multimeter to verify voltages.

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Solder_1.jpg]]

Insert wires on the button side of the board so they emerge on the LED side of the board. Bend the wires off to the side.

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Solder_2.jpg]]

Make two solder connections on the LED side of the board. Finally, attached the Photon. Be careful that your solder connections do not touch the Photon. Plug everything in and ensure the Photon connects to the internet.

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/USB_2.jpg]]

Any USB cable worth its salt will have extra wires (these are the data lines). They are not needed. Tape the wire ends and glue them so they are out of the way. Next, glue the USB cable to the PCB to prevent it from wiggling around.

## 4. Assembly

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/Assembly_top_usb.jpg]]

Bring the PCB and top together by firmly pressing the PCB into the top. It should press in relatively easy, but will take some work to get out. Be certain everything is fitting at this point and the orientation of components are correct. You don’t want to go backwards now.

[[https://github.com/vigetlabs/Screenless/blob/master/hardware/Images/grabadot.gif]]

Give it a few glorious clicks -- you’re done!