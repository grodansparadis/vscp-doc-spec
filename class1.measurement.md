# Class=10 (0x0A) - Measurement

    CLASS1.MEASUREMENT

## Description

Measurements are derived from the [SI units and from SI derived units](https://en.wikipedia.org/wiki/International_System_of_Units). The SI unit (or the SI derived unit) is also used as the default unit. As in the SI unit standard, names for a unit is in lower case ("newton") and the unit ("N") is in upper case.

**Byte 0** is the data coding byte for all measurement packages. The default unit has bits 0,1,2 set to 000 and the first optional unit 001 and so on. It also have a field for the item ( if more than one sensor is controlled by the node) that the value belongs to. See [data-coding](./vscp_measurements.md?id=datacoding) for a full description on data coding used.

All events in this class are mirrored in [CLASS1.MEASUREMENT32=70 (0x46)](./class1.measurement32.md) as a single precision float. Default unit is used.

All events in this class are mirrored in [CLASS1.MEASUREMENT64=60 (0x3C)](./class1.measurement64.md) as floating point values using only the default unit .

All events in this class are mirrored in [CLASS1.MEASUREZONE=65 (0x41)](./class1.measurezone.md) as normalized integer values with index, zone, sub-zone. Default unit is used.

All events in this class are mirrored in [CLASS1.SETVALUEZONE=85 (0x55)](./class1.setvaluezone.md) as a normalized value using only the default unit but with index/zone/subzone.

All of the above is also available as [LEVEL I events over Level II](./level_i_events_over_level_ii.md).

All events in this class are mirrored in
[CLASS2.MEASUREMENT_STR=1040 (0x410)](./class2.measurement_str.md) as the events, in the range 0-255, which use decimal string values.

All events in this class are mirrored in
[CLASS2.MEASUREMENT_FLOAT=1060 (0x424)](./class2.measurement_float.md) as the events, in the range 0-255, which use decimal float values.

The relationship between Level II measurement events and Level I measurement events is like this

  - [CLASS1.MEASUREMENT=10 (0x0A)](./class1.measurement.md) which is mirrored as Level II measurements 0-255.
  - [CLASS1.MEASUREMENT=11 (0x0B)](./class1.measurementx1.md) which is mirrored as Level II measurements 256-511.
  - [CLASS1.MEASUREMENT=12 (0x0C)](./class1.measurementx2.md) which is mirrored as Level II measurements 512-767.
  - [CLASS1.MEASUREMENT=13 (0x0D)](./class1.measurementx3.md) which is mirrored as Level II measurements 768-1023.
  - [CLASS1.MEASUREMENT=14 (0x0E)](./class1.measurementx4.md) which is mirrored as Level II measurements 1024-1279.

Level II measurement events with type >= 1280 have no relation to any Level I measurement events.

## Data format
| Data byte | Description | 
 | :---------: | ----------- | 
 | 0 | [Data coding](./vscp_measurements.md?id=datacoding).  | 
 | 1-7 | Data with format defined by byte 0. | 

 

## Type=0 (0x00) - General event :id=type0
```
VSCP_TYPE_MEASUREMENT_GENERAL
```
This is a general (custom) measurement event that can be used if no other event is suitable. 


----

## Type=1 (0x01) - Count :id=type1
```
VSCP_TYPE_MEASUREMENT_COUNT
```
This is a discrete value typical for a count. There is no unit for this measurement just a discrete value. 


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Count | Count. |  | value | value | 

----

## Type=2 (0x02) - Length/Distance :id=type2
```
VSCP_TYPE_MEASUREMENT_LENGTH
```

This is a measurement of a length or a distance.


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Meter | Meter. | m | value | value | 

----

## Type=3 (0x03) - Mass :id=type3
```
VSCP_TYPE_MEASUREMENT_MASS
```

This is a measurement of a mass. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Kilogram | Kilogram. | kg | value | value | 

----

## Type=4 (0x04) - Time :id=type4
```
VSCP_TYPE_MEASUREMENT_TIME
```
A time measurement.

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Seconds | Time in seconds. | s | value | value | 
 | 1 | Milliseconds | Time in milliseconds. | ms | value/1000 | value*1000 | 
 | 2 | yymdhms | Date. |  | value | value | 
 | 3 | HHMMSS | Time. |  | value | value | 

----

## Type=5 (0x05) - Electric Current :id=type5
```
VSCP_TYPE_MEASUREMENT_ELECTRIC_CURRENT
```

This is a measurement of an electric current. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Ampere | Ampere | A | value | value | 

----

## Type=6 (0x06) - Temperature :id=type6
```
VSCP_TYPE_MEASUREMENT_TEMPERATURE
```

This is a measurement of a temperature. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Kelvin | Degrees Kelvin | K | value | value | 
 | 1 | Celsius | Degrees Celsius | °C | value + 273.15 | value - 273.15 | 
 | 2 | Fahrenheit | Degrees Fahrenheit | °F | (value + 459.67) * 5/9 | value * 9/5 - 459.67 | 

----

## Type=7 (0x07) - Amount of substance :id=type7
```
VSCP_TYPE_MEASUREMENT_AMOUNT_OF_SUBSTANCE
```

This is a measurement of an amount of a substance. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | mole | Amount of substance in mole | mol | value | value | 

----

## Type=8 (0x08) - Luminous Intensity (Intensity of light) :id=type8
```
VSCP_TYPE_MEASUREMENT_INTENSITY_OF_LIGHT
```

This is a measurement of luminous intensity. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | candela | Candela | cd | value | value | 

----

## Type=9 (0x09) - Frequency :id=type9
```
VSCP_TYPE_MEASUREMENT_FREQUENCY
```


This is a measurement of regular events during a second. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | hertz | Hertz | Hz | value | value | 
 | 3 | rpm | Revolutions per minute | rpm | value/60 | value*60 | 

----

## Type=10 (0x0A) - Radioactivity and other random events :id=type10
```
VSCP_TYPE_MEASUREMENT_RADIOACTIVITY
```

This is a measurement of rates of things, which happen randomly, or are unpredictable. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | becquerel | Becquerel | Bq | value | value | 
 | 1 | curie | Curie | Ci | value*3.7e10 | value/3.7e10 | 
 | 2 | rutherford | Rutherford | Rd | value*1e6 | value/1e6 | 

----

## Type=11 (0x0B) - Force :id=type11
```
VSCP_TYPE_MEASUREMENT_FORCE
```

This is a measurement of force. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | newton | Newton | N | value | value | 

----

## Type=12 (0x0C) - Pressure :id=type12
```
VSCP_TYPE_MEASUREMENT_PRESSURE
```

This is a measurement of pressure. 

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | pascal | Pascal | Pa | value | value | 
 | 1 | bar | Bar | bar | value*1e5 | value/1e5 | 
 | 2 | psi | Psi | psi | value*6894.757293168 | value/6894.757293168 | 
 | 3 | atm | Standard atmosphere | atm | value*101325 | value/101325 | 
 | 4 | torr (Only available in Level II) | Torr | torr | value*133.322368421 | value/133.322368421 | 
 | 5 | at (Only available in Level II) | Technical atmosphere | at | value*98066.5 | value/98066.5 | 
 | 6 | cmH2O (Only available in Level II) | Centimeters of water column | cmH2O | value*98.0665 | value/98.0665 | 

----

## Type=13 (0x0D) - Energy :id=type13
```
VSCP_TYPE_MEASUREMENT_ENERGY
```

This is a measurement of energy. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | joule | Joule | J | value | value | 
 | 1 | kwh | Kilowatt-hour | kWh | value*3600000 | value/3600000 | 
 | 2 | wh | watt-hour | Wh | value*3600 | value/3600 | 
 | 3 | eV | electron Volt | eV | value*1.602176634e-19 | value/1.602176634e-19 | 

----

## Type=14 (0x0E) - Power :id=type14
```
VSCP_TYPE_MEASUREMENT_POWER
```

This is a measurement of power. 


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt | Watt | W | value | value | 
 | 1 | Horsepower Metric | Horsepower Metric | cv | value*735.49875 | value/735.49875 | 
 | 2 | Horsepower Imperial | Horsepower Imperial | hp | value*745.69987158227 | value/745.69987158227 | 

----

## Type=15 (0x0F) - Electrical Charge :id=type15
```
VSCP_TYPE_MEASUREMENT_ELECTRICAL_CHARGE
```

This is a measurement electrical charge. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | coulomb | Coulomb | C | value | value | 

----

## Type=16 (0x10) - Electrical Potential (Voltage) :id=type16
```
VSCP_TYPE_MEASUREMENT_ELECTRICAL_POTENTIAL
```

This is a measurement of electrical potential. 

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | volt | Volt | V | value | value | 

----

## Type=17 (0x11) - Electrical Capacitance :id=type17
```
VSCP_TYPE_MEASUREMENT_ELECTRICAL_CAPACITANCE
```

This is a measurement of electric capacitance.

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | farad | Farad | F | value | value | 

----

## Type=18 (0x12) - Electrical Resistance :id=type18
```
VSCP_TYPE_MEASUREMENT_ELECTRICAL_RESISTANCE
```

This is a measurement of resistance. 

 
### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | ohm | Ohm | Ω | value | value | 

----

## Type=19 (0x13) - Electrical Conductance :id=type19
```
VSCP_TYPE_MEASUREMENT_ELECTRICAL_CONDUCTANCE
```

This is a measurement of electrical conductance. 

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | siemens | Siemens | S | value | value | 

----

## Type=20 (0x14) - Magnetic Field Strength :id=type20
```
VSCP_TYPE_MEASUREMENT_MAGNETIC_FIELD_STRENGTH
```

This is a measurement of magnetic field strength. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | ampere per meter | Ampere per meter | A/m | value | value | 
 | 1 | Oersted | Oersted | oe | value*1000/(4*3.141592653589793) | value*4*3.141592653589793/1000 | 

----

## Type=21 (0x15) - Magnetic Flux :id=type21
```
VSCP_TYPE_MEASUREMENT_MAGNETIC_FLUX
```

This is a measurement of magnetic flux. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | weber | Weber (B) | Wb | value | value | 

----

## Type=22 (0x16) - Magnetic Flux Density :id=type22
```
VSCP_TYPE_MEASUREMENT_MAGNETIC_FLUX_DENSITY
```


This is a measurement of flux density or field strength for magnetic fields (also called the magnetic induction). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | tesla | Tesla (B) | T | value | value | 
 | 1 | gauss | Gauss | G | value*1e-4 | value*1e4 | 

----

## Type=23 (0x17) - Inductance :id=type23
```
VSCP_TYPE_MEASUREMENT_INDUCTANCE
```

This is a measurement of inductance. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | henry | Henry | H | value | value | 

----

## Type=24 (0x18) - Luminous Flux :id=type24
```
VSCP_TYPE_MEASUREMENT_FLUX_OF_LIGHT
```

This is a measurement of luminous Flux. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | lumen | Lumen | lm | value | value | 

----

## Type=25 (0x19) - Illuminance :id=type25
```
VSCP_TYPE_MEASUREMENT_ILLUMINANCE
```

This is used to express both Illuminance (incidence of light) and Luminous Emittance (emission of light). 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | lux | Lux | lx | value | value | 

----

## Type=26 (0x1A) - Radiation dose (absorbed) :id=type26
```
VSCP_TYPE_MEASUREMENT_RADIATION_DOSE_ABSORBED
```


This is a measurement of a radiation dose (Absorbed dose of ionizing radiation). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | gray | Gray | Gy | value | value | 

----

## Type=27 (0x1B) - Catalytic activity :id=type27
```
VSCP_TYPE_MEASUREMENT_CATALYTIC_ACTIVITY
```

This is a measurement of catalytic activity used in biochemistry. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | katal | Katal | kat | value | value | 

----

## Type=28 (0x1C) - Volume :id=type28
```
VSCP_TYPE_MEASUREMENT_VOLUME
```

This is a measurement of volume. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | cubic meter | Cubic meter | m³ | value | value | 
 | 1 | litre | Litre | dm³ | value/1e3 | value*1e3 | 
 | 2 | millilitre | Millilitre | cm³ | value/1e6 | value*1e6 | 
 | 3 | decilitre | Decilitre | dl | value/1e4 | value*1e4 | 
 | 4 | centilitre (Only available in Level II) | Centilitre | cl | value/1e5 | value*1e5 | 

----

## Type=29 (0x1D) - Sound intensity :id=type29
```
VSCP_TYPE_MEASUREMENT_SOUND_INTENSITY
```

This is a measurement of sound intensity (acoustic intensity). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per square meter | watt per square meter | W/m² | value | value | 

----

## Type=30 (0x1E) - Angle, direction or similar :id=type30
```
VSCP_TYPE_MEASUREMENT_ANGLE
```

This is a measurement of an angle or a direction or similar. 

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | radian | Radian | rad | value | value | 
 | 1 | degree | Degree | ° | value*3.141592653589793/180 | value*180/3.141592653589793 | 
 | 2 | arcminute | Arcminute | arcmin | value*3.141592653589793/10800 | value*10800/3.141592653589793 | 
 | 3 | arcsecond | Arcsecond | arcsec | value*3.141592653589793/648000 | value*648000/3.141592653589793 | 

----

## Type=31 (0x1F) - Position WGS 84 :id=type31
```
VSCP_TYPE_MEASUREMENT_POSITION
```

This is a (decimal) measurement of a position as of WGS 84. Normally given as a floating point value. See [./class1.gps.md](CLASS1.GPS) for a better candidate to use for position data.

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Longitude | Longitude | long | value | value | 
 | 1 | Latitude | Latitude | lat | value | value | 

----

## Type=32 (0x20) - Speed :id=type32
```
VSCP_TYPE_MEASUREMENT_SPEED
```

This is a measurement of a speed. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | meter per second | Meters per second | m/s | value | value | 
 | 1 | kilometers per hour | Kilometers per hour | km/h | value/3.6 | value*3.6 | 
 | 2 | miles per hour | Miles per hour | mph | value*0.44704 | value/0.44704 | 
 | 3 | knot | International nautical mile per hour [1 kt = 1 INM/h] | kt | value*1852/3600 | value*3600/1852 | 

----

## Type=33 (0x21) - Acceleration :id=type33
```
VSCP_TYPE_MEASUREMENT_ACCELERATION
```

This is a measurement of acceleration. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | Metre per second squared | Metre per second squared | m/s² | value | value | 

----

## Type=34 (0x22) - Tension :id=type34
```
VSCP_TYPE_MEASUREMENT_TENSION
```

This is a measurement of tension. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | newton per meter | Newton per meter | N/m | value | value | 

----

## Type=35 (0x23) - Damp/moist (Hygrometer reading) :id=type35
```
VSCP_TYPE_MEASUREMENT_HUMIDITY
```

This is a measurement of relative moistness (Humidity). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | relative humidity (0-100%) | Relative humidity (0-100%) | % | value | value | 

----

## Type=36 (0x24) - Flow :id=type36
```
VSCP_TYPE_MEASUREMENT_FLOW
```

This is a measurement of flow. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | cubic meters per second | Cubic meters per second | m³/s | value | value | 
 | 1 | litres per second | Litres per second | dm³/s | value/1000 | value*1000 | 

----

## Type=37 (0x25) - Thermal resistance :id=type37
```
VSCP_TYPE_MEASUREMENT_THERMAL_RESISTANCE
```

This is a measurement of thermal resistance. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | kelvins per watt | Kelvins per watt | K/W | value | value | 

----

## Type=38 (0x26) - Refractive (optical) power :id=type38
```
VSCP_TYPE_MEASUREMENT_REFRACTIVE_POWER
```

This is a measurement of refractive (optical) power. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | refractive (optical) power | Refractive (optical) power | dpt | value | value | 

----

## Type=39 (0x27) - Dynamic viscosity :id=type39
```
VSCP_TYPE_MEASUREMENT_DYNAMIC_VISCOSITY
```

This is a measurement of dynamic viscosity. 



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | pascal second | Pascal second | Pa s | value | value | 
 | 1 | poiseuille | Poiseuille | Pl | value | value | 
 | 2 | poise | poise | P | value/10 | value*10 | 

----

## Type=40 (0x28) - Specific acoustic impedance :id=type40
```
VSCP_TYPE_MEASUREMENT_SOUND_IMPEDANCE
```

This is a measurement of specific acoustic impedance (sound pressure divided by particle velocity). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | rayl | Rayl (pascal second per metre) | Pa·s/m | value | value | 

----

## Type=41 (0x29) - Sound resistance :id=type41
```
VSCP_TYPE_MEASUREMENT_SOUND_RESISTANCE
```

This is a measurement of sound resistance.



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | acoustic ohm | Acoustic ohm | Pa·s/m³ | value | value | 

----

## Type=42 (0x2A) - Electric elastance :id=type42
```
VSCP_TYPE_MEASUREMENT_ELECTRIC_ELASTANCE
```

This is a measurement of electric elasticity. 

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | reciprocal farad (daraf) | Reciprocal farad (daraf) | 1/F | value | value | 

----

## Type=43 (0x2B) - Luminous energy :id=type43
```
VSCP_TYPE_MEASUREMENT_LUMINOUS_ENERGY
```

This is a measurement of luminous energy.

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | talbot | Talbot | tb | value | value | 

----

## Type=44 (0x2C) - Luminance :id=type44
```
VSCP_TYPE_MEASUREMENT_LUMINANCE
```

This is a measurement of luminance.



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | candela per square metre | Candela per square metre | cd/m² | value | value | 

----

## Type=45 (0x2D) - Chemical (molar) concentration :id=type45
```
VSCP_TYPE_MEASUREMENT_CHEMICAL_CONCENTRATION_MOLAR
```


This is a measurement of chemical mol/ppm/percent concentration. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | mol per cubic metre | Mol per cubic metre | mol/m³ | value | value | 
 | 1 | mol per litre | Mol per litre | mol/L | value*1000 | value/1000 | 
 | 2 | ppm | Parts per million | ppm | value | value | 
 | 3 | percent | Percent | % | value | value | 

----

## Type=46 (0x2E) - Chemical (mass) concentration :id=type46
```
VSCP_TYPE_MEASUREMENT_CHEMICAL_CONCENTRATION_MASS
```

This is a measurement of chemical mass concentration. 


### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | kilogram per cubic metre | Kilogram per cubic metre | kg/m³ | value | value | 

----

## Type=47 (0x2F) - Reserved :id=type47
```
VSCP_TYPE_MEASUREMENT_RESERVED47
```
Reserved





----

## Type=48 (0x30) - Reserved :id=type48
```
VSCP_TYPE_MEASUREMENT_RESERVED48
```
Reserved 



----

## Type=49 (0x31) - Dew Point :id=type49
```
VSCP_TYPE_MEASUREMENT_DEWPOINT
```

This is a measurement of the Dew Point. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | kelvin | Degrees Kelvin | K | value | value | 
 | 1 | celsius | Degrees Celsius | °C | value + 273.15 | value - 273.15 | 
 | 2 | fahrenheit | Degrees Fahrenheit | °F | (value + 459.67) * 5/9 | value * 9/5 - 459.67 | 

----

## Type=50 (0x32) - Relative Level :id=type50
```
VSCP_TYPE_MEASUREMENT_RELATIVE_LEVEL
```

This is a relative value for a level measurement without a unit. It is just relative to the min/max value for the selected data representation, typically percentage or per mille or similar. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | relative value | relative | relative | value | value | 

----

## Type=51 (0x33) - Altitude :id=type51
```
VSCP_TYPE_MEASUREMENT_ALTITUDE
```

Altitude in meters. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | meter | meter | m | value | value | 
 | 1 | feet | Feet | ft | value*0.3048 | value/0.3048 | 
 | 2 | inch | Inch | in | value*0.0254 | value/0.0254 | 

----

## Type=52 (0x34) - Area :id=type52
```
VSCP_TYPE_MEASUREMENT_AREA
```

Area in square meter. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | square meter | Square meter | m² | value | value | 
 | 1 | are | 1 are = 100 m2; | a | value*100 | value/100 | 
 | 2 | hectare | 1 hectare = 100 ares = 10000 m2 = 0.01 km2 | ha | value*10000 | value/10000 | 
 | 3 | square kilometer | Square kilometer | km² | value*1000000 | value/1000000 | 

----

## Type=53 (0x35) - Radiant intensity :id=type53
```
VSCP_TYPE_MEASUREMENT_RADIANT_INTENSITY
```

Radiated power per room angle. 

 
### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per steradian | Watt per steradian | W/sr | value | value | 

----

## Type=54 (0x36) - Radiance :id=type54
```
VSCP_TYPE_MEASUREMENT_RADIANCE
```

This is the radiant flux emitted, reflected, transmitted or received by a surface.

  

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per steradian per square metre | Watt per steradian per square metre | W⋅sr^−1⋅m^−2 | value | value | 

----

## Type=55 (0x37) - Irradiance, Exitance, Radiosity :id=type55
```
VSCP_TYPE_MEASUREMENT_IRRADIANCE
```

Power emitted from or striking onto a surface or area. 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per square metre | Watt per square metre | W/m² | value | value | 

----

## Type=56 (0x38) - Spectral radiance :id=type56
```
VSCP_TYPE_MEASUREMENT_SPECTRAL_RADIANCE
```

Radiance of a surface per unit frequency or wavelength.

                        

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per steradian per square metre per nanometre | Watt per steradian per square metre per nanometre | W·sr⁻¹·m⁻²·nm⁻¹ | value | value | 
 | 1 | watt per steradian per square metre per metre | Watt per steradian per square metre per metre | W·sr⁻¹·m⁻²·m⁻¹ | value/1e9 | value*1e9 | 
 | 2 | watt per steradian per square metre per hertz | Watt per steradian per square metre per hertz | W·sr⁻¹·m⁻²·Hz⁻¹ | value | value | 

----

## Type=57 (0x39) - Spectral irradiance :id=type57
```
VSCP_TYPE_MEASUREMENT_SPECTRAL_IRRADIANCE
```

Irradiance of a surface per unit frequency or wavelength.

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | watt per square metre per nanometre | Watt per square metre per nanometre | W·m⁻²·nm⁻¹ | value | value | 
 | 1 | watt per square metre per metre | Watt per square metre per metre | W·m⁻²·m⁻¹ | value/1e9 | value*1e9 | 
 | 2 | watt per square metre per hertz | Watt per square metre per hertz | W·m⁻²·Hz⁻¹ | value | value | 

----

## Type=58 (0x3A) - Sound pressure (acoustic pressure) :id=type58
```
VSCP_TYPE_MEASUREMENT_SOUND_PRESSURE
```

This is a measurement of sound pressure (acoustic pressure). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | pascal | Pascal | Pa | value | value | 

----

## Type=59 (0x3B) - Sound energy density :id=type59
```
VSCP_TYPE_MEASUREMENT_SOUND_DENSITY
```

Sound energy density or sound density is the sound energy per unit volume.

                        
### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | pascal | Pascal | Pa | value | value | 

----

## Type=60 (0x3C) - Sound level :id=type60
```
VSCP_TYPE_MEASUREMENT_SOUND_LEVEL
```

Sound level expressed in decibel. This event is supplied for convenience.

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | decibel | Decibel | dB | value | value | 

----

## Type=61 (0x3D) - Radiation dose (equivalent) :id=type61
```
VSCP_TYPE_MEASUREMENT_DOSE_EQUIVALENT
```


This is a measurement of a radiation dose (Equivalent dose of ionizing radiation). 

 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | sievert | Sievert | Sv | value | value | 
 | 1 | rem | Rem | rem | value/100 | value*100 | 

----

## Type=62 (0x3E) - Radiation dose (exposure) :id=type62
```
VSCP_TYPE_MEASUREMENT_RADIATION_DOSE_EXPOSURE
```

This is a measurement of a radiation dose (Exposed dose of ionizing radiation). 

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | coulomb per kilogram | Coulomb per kilogram | C/kg | value | value | 
 | 1 | röntgen | Röntgen | R | value*2.58e-4 | value/2.58e-4 | 

----

## Type=63 (0x3F) - Power factor :id=type63
```
VSCP_TYPE_MEASUREMENT_POWER_FACTOR
```

This is a measurement of a power factor. Power factor is an expression of energy efficiency. It is usually expressed as a percentage—and the lower the percentage, the less efficient power usage is.

Power factor (PF) is the ratio of working power, measured in kilowatts (kW), to apparent power, measured in kilovolt amperes (kVA). Apparent power, also known as demand, is the measure of the amount of power used to run machinery and equipment during a certain period. It is found by multiplying (kVA = V x A). The result is expressed as kVA units.



### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | cos(a) | Ratio between power in kW and apparent power in kVA | PF | value | value | 

----

## Type=64 (0x40) - Reactive Power :id=type64
```
VSCP_TYPE_MEASUREMENT_REACTIVE_POWER
```

In electric power transmission and distribution, volt-ampere reactive (VAr) is a unit of measurement of reactive power. Reactive power exists in an AC circuit when the current and voltage are not in phase. The term var was proposed by the Romanian electrical engineer Constantin Budeanu and introduced in 1930 by the IEC in Stockholm, which has adopted it as the unit for reactive power. Special instruments called varmeters are available to measure the reactive power in a circuit. The unit "var" is allowed by the International System of Units (SI) even though the unit var is representative of a form of power. SI allows one to specify units to indicate common sense physical considerations. Per EU directive 80/181/EEC (the "metric directive"), the correct symbol is lower-case "var", although the spellings "Var" and "VAr" are commonly seen, and "VAR" is widely used throughout the power industry.

Definition from Wikipedia

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | VAr | Reactive effect in V*A | VAr | value | value | 
 | 1 | kVAr | Reactive effect in kilo V*A | kVAr | value*1000 | value/1000 | 
 | 2 | MVAr | Reactive effect in mega V*A | MVAr | value*1000000 | value/1000000 | 

----

## Type=65 (0x41) - Reactive Energy :id=type65
```
VSCP_TYPE_MEASUREMENT_REACTIVE_ENERGY
```

Reactive Energy is the electrical Energy produced, flowing or supplied by an electric circuit during a time interval, measured in units of kVArh or standard multiples thereof.

### Units

 | Unit | Name | Description | Symbol | To unit 0 | From unit 0 | 
 | :----: | ---- | ----------- | :----: | --------- | ----------- | 
 | 0 | kVArh | Reactive energy in kilo V*A*h | kVArh | value | value | 
 | 1 | MVArh | Reactive energy in mega V*A*h | MVArh | value*1000 | value/1000 | 
 | 2 | VArh | Reactive energy in V*A*h | VArh | value/1000 | value*1000 | 

----

[filename](./bottom_copyright.md ':include')