# The communications protocol #

HBUS defines a communication protocol for communication between one master and a number of slaves, which are called _devices_ in the project terminology.

## The design approach ##

The set of definitions from which all implementation stems is geared towards a lightweight communication protocol, which is to operate in a moderately fast bus (100k baud serial communication).

The initial definitions allow for a total of 32 busses. In each bus a total of 32 devices can coexist. All communication is made through the same channel, which is half-duplex for simplicity. This means that devices should not be wasting time transmitting, and thus locking the bus, unless it really needs to do so.

Being so, all communications are to be initiated by the master, except interrupts which are initiated by the devices.

## Device organization ##

A device is a slave unit that can be used as an I/O unit. All the devices are required to have an internal structure which organizes its possible inputs and outputs. Each of these I/Os are called _device objects_. The master can read/write these objects, thus sensing and commanding the system as a whole.

### The device's objects ###

The device's objects are used to read external or internal device data and also control the device's operation or output to the external world. These objects also must contain information about themselves that can be retrieved by the master at will (typically when a new device is detected in the bus).

Complete documentation on the object structure is provided in the device software stack page.

## Communications structure ##

### Device address ###

All devices are assigned an address number made of two fields (each one a byte): the bus number (0-31) and the device's number in it's corresponding bus (0-31).

### HBUS packet ###

All communications are done via packets sent between master and devices. The structure of a packet is seen:

The basic packet structure is as follows:

![](https://raw.githubusercontent.com/brunosmmm/hbusdoc/master/media/hbuspacket.png)

Where:

| Field | Description |
| ----- | :---------- |
| SBID  | Source device bus number |
| SDID  | Source device dev number |
| TBID  | Target device bus number |
| TDID  | Target device dev number |
| CMD   | Command                  |
| STP   | Terminator   (0xFF)      |


### HBUS commands ###

There is a number of commands available for communication between the devices. Each command is identified by a single byte. Depending on the command, there may be parameters to be passed in the same packet.

Command list:

| Command name | Byte value | Parameters | Description |
| :----------- | :--------- | :--------- | :---------- |
| SETCH        | 0x01       | Object's address and size in bytes | Writes in a device object if there is write permissions |


