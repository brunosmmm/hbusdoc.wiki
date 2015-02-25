# Structure and organization #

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

### Device address ###

All devices are assigned an address number made of two fields (each one a byte): the bus number (0-31) and the device's number in it's corresponding bus (0-31).

# Communications protocol #

## HBUS packet ##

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


## HBUS commands ##

There is a number of commands available for communication between the devices. Each command is identified by a single byte. Depending on the command, there may be parameters to be passed in the same packet.

Command list:

| Command name | Byte value | Parameters | Description |
| :----------- | :--------- | :--------- | :---------- |
| SETCH        | 0x01       | Object's address and size in bytes | Writes in a device object if there are write permissions |
| GETCH        | 0x04       | Object's address | Reads the value from a device object if there are read permissions |
| RESPONSE     | 0x10       | Source object address and size in bytes | Sends the value of object requested |
| SEARCH       | 0x03      |  None      | Initiates device enumeration or pings a previously enumerated device |
| ACK          | 0x06      | None | Acknowledges a previous communication |
| ERROR        | 0x20      | Error code | Optional command for error code return |
| QUERY        | 0x07      | Object address | Requests object information |
| QUERY_EP     | 0x11      | Endpoint address | Requests endpoint information |
| QUERY_INT    | 0x12      | Interrupt address | Requests interrupt information |
| QUERY_RESP   | 0x08      | Source object address | Returns object, endpoint and interrupt information requested |
| STREAMW      | 0x40      | Endpoint address and block size | Writes to endpoint if there are write permissions |
| STREAMR      | 0x41      | Endpoint address  | Reads from endpoint if there are read permissions |
| BUSLOCK      | 0xF0      | None   | Locks bus traffic between two devices |
| BUSUNLOCK    | 0xF1      | None   | Unlocks (frees) bus |
| SOFTRESET    | 0xF2      | Master authentication block | Induces a soft-reset in a device |
| KEYSET       | 0xA0      | Master's public key | Broadcasts master PUBKEY to a device
| KEYRESET     | 0xA1      | Master authentication block | Resets master PUBKEY for a device |

## Device enumeration ##

At all times, all devices must be _enumerated_, meaning that each device has been assigned an address and has acknowledged it correctly, making it ready to operate correctly.

After a powr cycle, the device has no address and must wait for the master to issue an address to it. This process consists of several steps which are detailed next.

### The broadcast address ###

As detailed before, the address #255 is a reserved address. All devices listen for communications issued on this bus address. When a device boots up it assumes the address #255 temporarily.

### Enumeration phases ###

Enumeration of a device consists of several steps, in order:

* The device boots up and waits for communications on address #255.
* The master starts the enumeration procedure by issuing a **SEARCH** command using the broadcast address as target address.
* The device waits for a guard interval (few milliseconds typically). This period is determined randomly.
* After this guard interval, the device issues a **BUSLOCK** command targeting the master. The bus is locked for traffic between this master-device pair only. The device waits for the master.
* The master issues a **GETCH** command, requesting the device's object zero, in order to obtain information about the device's capabilities.
* Device responds to the previous command, sending object contents.
* If the device has auth support, the master issues a **KEYSET** command targeting the address that the device must assume.
* If the device doesn't have auth support, the master issues a **SEARCH** command targeting the address that the device must assume.
* The device accepts the previous command and assumes the address that it was sent to as its new bus address.
* The device completes the cycle by issuing a **BUSUNLOCK** command.

### The guard interval ###

The guard interval is a necessary element to prevent addressing collisions. Once two devices generate two different guard intervals, it is guaranteed that they will not try to start the enumeration process simultaneously.

When one of the devices issues a **BUSLOCK**, the next ones present must wait until the bus is free to generate and wait for a new guard interval. This assures that all devices present can successfully get enumerated sequentially, without collisions.



   

