# The communications protocol #

HBUS defines a communication protocol for communication between one master and a number of slaves, which are called _devices_ in the project terminology.

## The design approach ##

The set of definitions from which all implementation stems is geared towards a lightweight communication protocol, which is to operate in a moderately fast bus (100k baud serial communication).

The initial definitions allow for a total of 32 busses. In each bus a total of 32 devices can coexist. All communication is made through the same channel, which is half-duplex for simplicity. This means that devices should not be wasting time transmitting, and thus locking the bus, unless it really needs to do so.

Being so, all communications are to be initiated by the master, except interrupts which are initiated by the devices.

## Communications structure ##

All communications are done via packets sent between master and devices. The structure of a packet is seen:

### HBUS packet ###

The basic packet structure is as follows:

![](https://raw.githubusercontent.com/brunosmmm/hbusdoc/master/media/hbuspacket.png)


