
All HBUS devices are required to run a software stack that provides minimal functions that does the following:

* Defines device's properties
* Supports communications between master and device
* Manages interrupts
* Supports other optional features

![](https://raw.githubusercontent.com/brunosmmm/hbusdoc/master/media/hbusdevice.png)

# Device Objects #

The device objects are data structures that provide an interface to data being manipulated by the bus master. Each of these objects have a 1-byte address (0-255).

The standard HBUS software stacks describes an object as follows:

```c
typedef struct HBUSOBJECTS
{
  HBUSOBJINFO objectInfo;
  byte * objectData;
  void * (*getObjectData)(void);
  void (*setObjectData)(void *, int);
} HBUSOBJ;
```

| Field | Description |
| :---- | :---------- |
| objectInfo | Data structure containing object information (shown next) |
| objectData | Pointer to memory where value related to object is stored |
| getObjectData | Pointer to function which reads object value |
| setObjectData | Pointer to function which writes object value |

Objects can be accessed in two main ways:

* Objects are directly read/written from/to memory using the objectData pointer
* Objects are manipulated through functions

The mandatory objectInfo field which further describes an object is defined by the standard HBUS stack as:

```c
typedef struct HBUSOBJECTINFOS
{
  byte objectFlags;
  byte objectSize;
  byte objectDataTypeInfo;
  byte objectDescStringSize;
  byte * objectDescString;
} HBUSOBJINFO;
```

| Field | Description |
| :---- | :---------- |
| objectFlags | Object flags |
| objectSize  | Object value size in bytes |
| objectDataTypeInfo | Secondary data on object type for value parsing by master |
| objectDescStringSize | Object descriptor size in bytes |
| objectDescString | Pointer to a simple string that describes this object (object name) |

The possible flags for an object are:

| Flag | Value | Description |
| :--- | :---- | :---------- |
| HBUSOBJ_READ | 0x01 | Read permission |
| HBUSOBJ_WRITE | 0x02 | Write permission |
| HBUSOBJ_CRYPTO | 0x04 | Value data must be encrypted when transmitting |
| HBUSOBJ_HIDDEN | 0x08 | Object is not visible to final user |

# Special objects #

There are some objects in the device's object directory that have special purposes. Their support is mandatory.

## Object zero ##

This object always resides at the address 0 and points to a special structure that describes the device itself. This must be a read-only object. In this case, the _objectData_ field must point to a structure of type ***HBUSOBJLISTINFO*** which is seen below:

```c
typedef struct HBUSOBJECTLISTINFOS
{
  byte objectListSize;
  byte endpointListSize;
  byte interruptListSize;
  byte slaveCapabilities;
  dword uniqueDeviceInfo;
} HBUSOBJLISTINFO;
```

| Field | Description |
| :---- | :---------- |
| objectListSize | Size of the object list (total number of objects) |
| endpointListSize | Size of the endpoint list (total number of endpoints) |
| interruptListSize | Size of the interrupt list (total number of interrupts |
| slaveCapabilities | Optional functions supported by device |
| uniqueDeviceInfo  | An unique idendtifier (4 bytes)        |

The endpoints and interrupts are special features discussed in more depth in other pages of this documentation.

The _slaveCapabilities_ field exposes which of a number of optional features specified by the HBUS standard is suported by the device. The possible flags for this field are:

| ID | Description |
| :---- | :---------- |
| 0x01 | Device has cryptography support |
| 0x02 | Device has endpoint support |
| 0x04 | Device has interrupt support (can issue interrupts) |
| 0x08 | Device has master authentication support |
| 0x10 | Device has microcode support |
| 0x20 | Device has reverse auth support (device auth) |

## The broadcast object ##

This is another special object that resides on address 255. This is not a declared object but the HBUS communication stack watches for writes on this object.

The master can use this object to periodically broadcast messages to all devices (sync messages for example). The actual contents are identified by a subclass which is defined by the first two data bytes issued. The first 128 (0-128) subclasses are reserved to the HBUS specification. All others are free for implementation by stack users.

# Object data types #

Data types help the master on how to parse values read from the device's objects. There are four major data types:

| Data type | Description |
| :-------- | :---------- |
| HBUSOBJ_DTYPE_INT | Integer value |
| HBUSOBJ_DTYPE_UINT | Unsigned integer value |
| HBUSOBJ_DTYPE_FIXP | Fixed point value |
| HBUSOBJ_DTYPE_BYTE | Byte string |

The secondary data type information will tell the master how to parse:

## Integer type ##

This type does not have any secondary information. Integers are parsed as a default 4 byte signed integer.

## Unsigned integer type ##

If there are no flags present, then this is parsed as an unsigned integer. The possible flags are:

| Flag | Description |
| :--- | :---------- |
| HBUSOBJ_DTYPE_UINT_PERCENT | Data is parsed as a percentual value (0-100%) |
| HBUSOBJ_DTYPE_UINT_LIN_PERCENT | Data is parsed as a percentual value inside a linear scale |
| HBUSOBJ_DTYPE_UINT_LOG_PERCENT | Data is parsed as a percentual value inside a log scale |
| HBUSOBJ_DTYPE_UINT_TIME  |  Data is a temporal value in HBUS standard time format |
| HBUSOBJ_DTYPE_UINT_DATE  | Data is a date value in HBUS standard date format |

## Fixed point type ##

This is parsed as a signed integer. The secondary type information contains the dot position (offset).

## Byte string type ##

This objects are a sequence of bytes with no maximum size defined. It is possible to parse this kind of values as follows, depending on the present flags:

| Flag | Description |
| :--- | :---------- |
| HBUSOBJ_DTYPE_BYTE_BASE_HEX | Data is displayed in hexadecimal base |
| HBUSOBJ_DTYPE_BYTE_BASE_DEC | Data is displayed in decimal base |
| HBUSOBJ_DTYPE_BYTE_BASE_OCT | Data is displayed in octal base |
| HBUSOBJ_DTYPE_BYTE_BASE_BIN | Data is displayed in binary |
| HBUSOBJ_DTYPE_BYTE_STRING | Data is displayed as ASCII characters |

## Invisible Objects ##

Invisible objects are those that are present and are declared as a normal device object and are accessible to the master but must be abstracted out at the system user's viewpoint.

These objects do not have identifiers or data type information, and should be used to transfer extended object information such as valid data limits or other.

## Invisible object declaration ##

The extended information is stored as a string, using the _objectDescString_ field. The syntax is extremely simple:

```
n:FIELD
```

Where field  is one of the following identifiers:

| Field | Use   |
|:----- | :---- |
| MIN   | Specifies a maximum valid value for an object |
| MAX   | Specifies a minimum valid value for an object |
| UNIT  | Attributes an measure unit for an object's value |
| STR   | Attributes a string to an object |
| USR   | User data |
| PUBKEY | Device's public key when reverse authentication is supported. Must be associated to object 0 |

## Usage example ##

A sample device object declaration is shown:

```c
const HBUSOBJ X_VAL = {
                       {HBUSOBJ_WRITE|HBUSOBJ_READ|HBUSOBJ_DTYPE_UINT,2,0x00,12,"X VALUE"},
					   0x00,
					   READ_X,
					   WRITE_X
				      };
```

Suppose this object has a valid value range. One uses two invisible objects to set this range:

```c
const word MIN_VAL = 0x0010;
const word MAX_VAL = 0xF000;

const HBUSOBJ X_VAL_MIN = {
                           {HBUSOBJ_READ|HBUSOBJ_HIDDEN,2,0x00,5,"1:MIN"},
				           (byte*)&MIN_VALUE,
						   0x00,
						   0x00
					      };

const HBUSOBJ X_VAL_MAX = {
                           {HBUSOBJ_READ|HBUSOBJ_HIDDEN,2,0x00,5,"1:MAX"},
				           (byte*)&MAX_VALUE,
						   0x00,
						   0x00
					      };
```

When the master queries information about the device's objects it will be aware of the possible value range for this data.
