# Simple explanation for getting things running
(Assuming you are on the computer in the lab machine)
(If you are not, you may need to look up some instructions for setting up the build tool. Google something like "atmel studio arduino mega 2560" and you should be able to find the instructions. I'm not sure if the information in this link actually works as expected but you might be able to follow the instructions here: https://slightlyovercomplicated.com/2015/11/13/programming-arduino-with-atmel-studio-7/)

* Make sure you know what COM port your device is on (check the Windows device manager)
* Open the project in Atmel studio
* Build the solution
* Select "Tools" in the top toolbar
* Find the (custom) tool option for the the board & port you are using
* Click it
* If a screen pops up and it looks like everything build and is running as expected, cool you are set
* If a screen flashes and then disappears, make sure you selected the right port and that no other processes are currently using that port (or data visualizer window is open)
* Use the "data visualizer" option in the tools menu to communicate through the UART interface with the device (find the proper port number from available connected devices in order to open it)


(If anything doesn't work send me an email (ofrim'at'ualberta.ca). I wrote this without access to Atmel Studio to confirm that it works as I said it should.)