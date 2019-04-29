To Create the LED dance floor, we need to have 9 units in a three by three grid. Each grid contains a three by three grid of squares, each of which will have their own colors.

This image lays out the design of each individual block, and the topology that will connect them together:

![](https://github.com/popege/Bus/blob/master/UNADJUSTEDNONRAW_thumb_5b7.jpg?raw=true)





**Topology**

This design will implement a "S"-shaped bus topology, in which all of the "blocks" will receive input from a single master microcontroller. The bus topology will be advantageous for this situation because there is a relatively small number of devices that need to receive input, and it will be cheaper to wire. It also allows for additional blocks to be added easier.

**Protocol**

The Serial Protocol Interface(SPI) will be the most useful for this type of short distance communication. Each of the 9 grids within a single block will require 3 bits for each respective color output, so each unit will need a shift register. Since each brick contains 27 bits and there are 9 bricks, 243 total bits will be required. Information from the master microcontroller (most likely an FPGA) will be transmitted to each of the 9 bricks on the rising or falling edge of the clock, and the last brick will transmit its data back to the master microcontroller. 

**How to Sync the Colors?**

Because SPI protocol is a synchronous data bus, it will use too separate lines: one to transfer data, and another for the clock. The clock will tell the receiving bricks exactly when to sample the bits on the data line. The rising or falling edge of the clock will tell the bricks to read in the next data bit. The use of the clock's rising and falling edge will allow the master controller and the receivers to be in sync.

**Time to communicate the entire picture?**

Sample DE2 - 115 FPGA data rate = 10Mb per second
Total bits = 243

243 bits / 10 Mbits/second = 24.3 Microseconds

**Cost**

FPGA:  $30 - $50
Shift Registers(9):  $4.50
Wiring: $5
LEDs: $6









