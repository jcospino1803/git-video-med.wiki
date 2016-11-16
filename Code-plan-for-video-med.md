/*Add Global constant and variables
set the sampling frequency
variable to transmit packet
variable to write in the transmission packet 
variable to begin channel
variable for divider  to get Cal_sig
variable for current value

first add function name  toggle_led1
add parameter 
input to no
output to no
action to switches over


second function toggle_Gal_sig
add parameter
input to no
input to no 
action switches over Gal_sig

fuction name: set up 
add parameters
input to no
output to  no
Action initializes all eripherals 


set up led1 direction
set up led state
write packet header and footer 
swithches state

library Timer2 used to set up analog channesl by sampling it frequency and packet update
serial port 
set speed to 57600 bps
sleep mode = iddle 


Fucion name timer2_overflow 
read the 6 AD inputs and store current values in packet
wirte high 
write low

send packet 
increment the packet
generate the calSignal 
increment the divider 


fuction loop sleep*/