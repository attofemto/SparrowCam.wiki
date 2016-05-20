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



