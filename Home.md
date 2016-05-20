Welcome to the SparrowCam wiki!

For the brief description of the program, please read README.md

# How to start

Ensure that you have the adaptor for your camera registered in Matlab. If not run in your Matlab shell:

`imaqregister('path to the library')`

Specify the name of adaptor in _SparrowCam.ini_ and the id of your camera. Available adaptors on your system you can check with

`imaqhwinfo`

To ensure correct measurement specify also size of pixels of your camera. Ideally retrieved as _Length_Of_Chip/Number_Of_Pixels_.

Now you should be able to start the program with

`SparrowCam`

entered in your Matlab shell.

# User interface

Some basic ways how to use the beam profiler:

## Format selection

Select the the depth and resolution (format) from the dropdown menu. After clicking on the desired format the window will restart and run under the new resolution.

## Region of interest

To process only some part of the picture use the magnifier tool of Matlab figure window. It is recommended to drag a rectangular selection. Unfortunately, zoomed region does not have to completely correspond to your selection. Do not use unzooming magnifier since it is buggy. To unzoom right click the picture and set 'reset to original view'.

## Removing background

Background can be removed by pushing _Subtract Background_ button.

## Capturing (Saving)

To save your measurement you can capture whole window by using the save figure function by Matlab. To save only the picture, push save button. The picture will be saved with a timestamp like a name.
