# Class=527 (0x020F) - Class2 Level I Data

    CLASS2.LEVEL1.DATA

## Description

This class mirrors the [CLASS1.DATA](./class1.data.md) class but use a different data format with a GUID stored in the first 16 bytes of the data followed by the standard data thus offset with 16-bytes.

See [CLASS2.LEVEL1.PROTOCOL](./class2.level1.protocol.md) for more information on the data format.
## Type=0 (0x00) - General event :id=type0

```
VSCP_TYPE_DATA_GENERAL
```
General event.




----


## Type=1 (0x01) - I/O value :id=type1

```
VSCP_TYPE_DATA_IO
```
General I/O value. First data byte defines format. 

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=2 (0x02) - A/D value :id=type2

```
VSCP_TYPE_DATA_AD
```
General A/D value. First data byte defines format. 

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=3 (0x03) - D/A value :id=type3

```
VSCP_TYPE_DATA_DA
```
General D/A value. First data byte defines format. 

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=4 (0x04) - Relative strength :id=type4

```
VSCP_TYPE_DATA_RELATIVE_STRENGTH
```
Relative strength.  

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. |


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Integer | Integer value from 0 to a maximum set by the byte count (byte count 2: 0-255, byte count 3: 0-65535, ...). |  | value | value | 
 | 1 | dB | Relative level in decibel. | dB | value | value | 
 | 2 | dBV | Voltage level in decibel relative to 1 V. | dBV | value | value | 
 | 3 | dBm | Power level in decibel relative to 1 mW. | dBm | value | value | 
 | 4 | dBu (Only available in Level II) | Voltage level in decibel relative to 0.775 V (Level II only). | dBu | value | value | 


----


## Type=5 (0x05) - Signal Level :id=type5

```
VSCP_TYPE_DATA_SIGNAL_LEVEL
```
Signal Level is a relative strength value that (as default) has its maximum at 100 and minimum at 0 interpreted as a percentage. For a digital transmission Signal Level it can be used to give an indication of the analogue signal and [CLASS1.DATA, Type = 6, Signal Quality](./class1.data.md#type6) can be used to give an indication of the quality of the digital part as BER (Bit Error Ratio) for example.

 | Data byte | Description                         | 
 | :---------: | -----------                         | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. |


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Percent | Level 0-100 percent. |  | value | value | 
 | 1 | Integer | Integer value. |  | (value*100)/max | value | 


----


## Type=6 (0x06) - Signal Quality :id=type6

```
VSCP_TYPE_DATA_SIGNAL_QUALITY
```
Signal Quality be used to give an indication of the quality of the digital part as BER (Bit Error Ratio) for example.

 | Data byte | Description                         |
 | :---------: | -----------                       |
 | 0         | Data coding.                        |
 | 1-7       | Data with format defined by byte 0. |


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Percent | Level 0-100 percent. |  | value | value | 
 | 1 | Integer | Integer value. |  | value | value | 
 | 2 | RSSI | Receive Signal Strength in dBm. |  | value | value | 


----


## Type=7 (0x07) - General counter value :id=type7

```
VSCP_TYPE_DATA_GENERAL_COUNTER
```
General counter value. First data byte defines format. 

 | Data byte | Description                         | 
 | :---------: | -----------                         | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 

| Code | Description                                                                                        |
 | :----: | -----------                                                                                     |
 | 0    | Count                                                                                   |
 | 1    | Reserved |
 | 2    | Reserved |
 | 3    | Reserved |

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Counts | Counter value. |  | value | value | 


----


## Type=8 (0x08) - Parts per x :id=type8

```
VSCP_TYPE_DATA_PARTS_PER_X
```
Parts per x. Amount or usage of some resource. 

 | Data byte | Description  | 
 | :---------: | -----------  | 
 | 0         | Data coding  | 
 | 1-7 | data as of coding |

| Code | Description                                                                                        |
 | :----: | -----------                                                                                     |
 | 0    | 0-100, Percent                                                                                    |
 | 1    | 0-1000 PPT - Parts per thousand |
 | 2    | 0-1000000 PPM - Parts per million |
 | 3    | 0-1000000000 PPB - Parts per billion |
 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Percent | Parts per hundred. | % | value | value | 
 | 1 | ppt | Parts per thousand. | ‰ | value/100 | value*100 | 
 | 2 | ppm | Parts per million. | ㏙ | value/1000000 | value*1000000 | 
 | 3 | ppb | Parts per billion. | ppb | value/1000000000 | value*1000000000 | 


----


## Type=9 (0x09) - State :id=type9

```
VSCP_TYPE_DATA_STATE
```
A numerical discrete state. 

 | Data byte | Description  | 
 | :---------: | -----------  | 
 | 0         | Data coding  | 
 | 1-7 | Data as of coding |




----


## Type=11 (0x0B) - PID-P :id=type11

```
VSCP_TYPE_DATA_PID_P
```
The P (proportional) part of a PID controller output. First data byte defines format.

The value is the proportional term Kp·e(t), that is the current error e(t) (setpoint minus process value) multiplied by the proportional gain Kp. It is the term's current contribution to the controller output, not the gain itself, and is typically sent periodically to monitor or tune a control loop. The sum of the P, I and D terms is the controller output. The value has the same unit as the controller output and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index for the [PID-I](./class1.data.md#type12) and [PID-D](./class1.data.md#type13) events of the same loop. The gain Kp itself is sent with [PID-Kp](./class1.data.md#type15).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=12 (0x0C) - PID-I :id=type12

```
VSCP_TYPE_DATA_PID_I
```
The I (integral) part of a PID controller output. First data byte defines format.

The value is the integral term Ki·∫e(t)dt, that is the accumulated error over time multiplied by the integral gain Ki. It is the term's current contribution to the controller output, not the gain itself, and is typically sent periodically to monitor or tune a control loop. The sum of the P, I and D terms is the controller output. The value has the same unit as the controller output and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index for the [PID-P](./class1.data.md#type11) and [PID-D](./class1.data.md#type13) events of the same loop. The gain Ki itself is sent with [PID-Ki](./class1.data.md#type16).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=13 (0x0D) - PID-D :id=type13

```
VSCP_TYPE_DATA_PID_D
```
The D (derivative) part of a PID controller output. First data byte defines format.

The value is the derivative term Kd·de(t)/dt, that is the rate of change of the error multiplied by the derivative gain Kd. It is the term's current contribution to the controller output, not the gain itself, and is typically sent periodically to monitor or tune a control loop. The sum of the P, I and D terms is the controller output. The value has the same unit as the controller output and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index for the [PID-P](./class1.data.md#type11) and [PID-I](./class1.data.md#type12) events of the same loop. The gain Kd itself is sent with [PID-Kd](./class1.data.md#type17).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=14 (0x0E) - Reserved :id=type14

```
VSCP_TYPE_DATA_RESERVED14
```
Reserved



----


## Type=15 (0x0F) - PID-Kp :id=type15

```
VSCP_TYPE_DATA_PID_KP
```
The proportional gain Kp of a PID controller. First data byte defines format.

The value is the tuning parameter Kp that the current error e(t) (setpoint minus process value) is multiplied by to give the [PID-P](./class1.data.md#type11) term (P = Kp·e(t)). It is the configured gain of the controller, not the term's current value, and is typically sent when a node reports its controller settings, at start up or when the gain is changed. The gain has no fixed unit (it depends on the units of the error and the controller output) and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the [PID-Ki](./class1.data.md#type16), [PID-Kd](./class1.data.md#type17) and PID-P/I/D term events of the same loop.

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=16 (0x10) - PID-Ki :id=type16

```
VSCP_TYPE_DATA_PID_KI
```
The integral gain Ki of a PID controller. First data byte defines format.

The value is the tuning parameter Ki that the accumulated error ∫e(t)dt is multiplied by to give the [PID-I](./class1.data.md#type12) term (I = Ki·∫e(t)dt). It is the configured gain of the controller, not the term's current value, and is typically sent when a node reports its controller settings, at start up or when the gain is changed. The gain has no fixed unit (it depends on the units of the error and the controller output) and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the [PID-Kp](./class1.data.md#type15), [PID-Kd](./class1.data.md#type17) and PID-P/I/D term events of the same loop.

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=17 (0x11) - PID-Kd :id=type17

```
VSCP_TYPE_DATA_PID_KD
```
The derivative gain Kd of a PID controller. First data byte defines format.

The value is the tuning parameter Kd that the rate of change of the error de(t)/dt is multiplied by to give the [PID-D](./class1.data.md#type13) term (D = Kd·de(t)/dt). It is the configured gain of the controller, not the term's current value, and is typically sent when a node reports its controller settings, at start up or when the gain is changed. The gain has no fixed unit (it depends on the units of the error and the controller output) and the unit should be set to zero.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the [PID-Kp](./class1.data.md#type15), [PID-Ki](./class1.data.md#type16) and PID-P/I/D term events of the same loop.

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=18 (0x12) - PID-Setpoint :id=type18

```
VSCP_TYPE_DATA_PID_SETPOINT
```
The setpoint of a PID controller. First data byte defines format.

The value is the setpoint r(t), the value the controller tries to bring the process value to. It is typically sent when the setpoint is changed and periodically when monitoring a control loop.

The value has the unit of the controlled process value (for example °C for a temperature loop); as for the other PID events the unit should be set to zero. The value can be given in the unit of the process value in a [CLASS1.MEASUREMENT](./class1.measurement.md) event when the unit needs to be stated.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the other PID events of the same loop ([PID-Setpoint](./class1.data.md#type18), [PID-Process value](./class1.data.md#type19), [PID-Error](./class1.data.md#type20), the terms [PID-P](./class1.data.md#type11), [PID-I](./class1.data.md#type12), [PID-D](./class1.data.md#type13) and the gains [PID-Kp](./class1.data.md#type15), [PID-Ki](./class1.data.md#type16), [PID-Kd](./class1.data.md#type17)).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=19 (0x13) - PID-Process value :id=type19

```
VSCP_TYPE_DATA_PID_PROCESS_VALUE
```
The process value of a PID controller. First data byte defines format.

The value is the process value y(t) (also called the measured or controlled variable), the value the controller reads from the process and compares with the setpoint. It is typically sent periodically when monitoring a control loop.

The value has the unit of the controlled process value (for example °C for a temperature loop); as for the other PID events the unit should be set to zero. The value can be given in the unit of the process value in a [CLASS1.MEASUREMENT](./class1.measurement.md) event when the unit needs to be stated.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the other PID events of the same loop ([PID-Setpoint](./class1.data.md#type18), [PID-Process value](./class1.data.md#type19), [PID-Error](./class1.data.md#type20), the terms [PID-P](./class1.data.md#type11), [PID-I](./class1.data.md#type12), [PID-D](./class1.data.md#type13) and the gains [PID-Kp](./class1.data.md#type15), [PID-Ki](./class1.data.md#type16), [PID-Kd](./class1.data.md#type17)).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


## Type=20 (0x14) - PID-Error :id=type20

```
VSCP_TYPE_DATA_PID_ERROR
```
The error of a PID controller. First data byte defines format.

The value is the error e(t) = setpoint − process value, the input to the P, I and D terms (see [PID-P](./class1.data.md#type11)). A positive error means the process value is below the setpoint. It is typically sent periodically when monitoring or tuning a control loop.

The value has the unit of the controlled process value (for example °C for a temperature loop); as for the other PID events the unit should be set to zero. The value can be given in the unit of the process value in a [CLASS1.MEASUREMENT](./class1.measurement.md) event when the unit needs to be stated.

The sensor index identifies the control loop when a node has more than one PID controller. Use the same sensor index as for the other PID events of the same loop ([PID-Setpoint](./class1.data.md#type18), [PID-Process value](./class1.data.md#type19), [PID-Error](./class1.data.md#type20), the terms [PID-P](./class1.data.md#type11), [PID-I](./class1.data.md#type12), [PID-D](./class1.data.md#type13) and the gains [PID-Kp](./class1.data.md#type15), [PID-Ki](./class1.data.md#type16), [PID-Kd](./class1.data.md#type17)).

 | Data byte | Description                         | 
 | :---------: | -----------                       | 
 | 0         | Data coding.                        | 
 | 1-7       | Data with format defined by byte 0. | 



----


[filename](./bottom_copyright.md ':include')