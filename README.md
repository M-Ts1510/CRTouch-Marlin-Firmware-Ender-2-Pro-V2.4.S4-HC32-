This is a Marlin firmware for an Ender2-Pro with V2.4.S4 board and HC32 to work with the CR-Touch sensor.
A huge thanks to Shadow578 for making the basic firmware which was the base for this one.
I have done the configurations for the printer but you have to know that you might need to do some changes depending on your machine!
To make the firmware work you have to get an SD Card (ideally 8GB or less), format it to FAT32 and put the .bin file inside a folder called "factory".!!!Note that the printer doesn't recognize update files with the same name twice so rename the file as something random!!!
Additionally the firmware has default E-Steps at 800!You need to adjust them from your printer to about 93.
Lastly, you will need to change the start G-Code on your slicer. Personally I used this one but you can make adjustments.

G28 ; Home all axes
G29 ; Start Auto Bed Leveling
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
