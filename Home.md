## **The analog shield**
**Todo list**

 - [ ] Update with new schematics and new references
 - [ ] Build welding instructions
 - [ ] Use local pictures

## Blocks description

![enter image description here](https://lh3.googleusercontent.com/zxS2xqkhRxhTIb8dkAdN-eqtE5M-srhArA-NpoyRWda12FdaNSq01rgEHo1lnbYiSaN-YzFySg4)

### global
The leaf shield.sch brings together the connectors and the different functional blocks. The input connectors on the right are 5.08mm pitch screw terminals for connecting the different sensors. The connectors on the left are 2.54mm pitch type connectors.

A two-screw terminal block (5VDC101) is present allowing a power supply of the card with a voltage of 5V. Two filter capacitors are connected between + 5V and GND. The values of 10uF and 100nF were chosen by experience

![enter image description here](https://lh3.googleusercontent.com/ngIkHft6euk6a2v6DjsPlWYezjI2-Z5JgDk93UwsznjWYTTHF6Qzhn-BupuMcXTp65d7m6byf1U)

The RPM101 connector is used to connect a rotation sensor, it has a GND terminal, + 5V and an RPM signal terminal connected to + 5V by a pull-up resistor. This sensor is not defined, this configuration seemed optimal.

### Anemometer
![enter image description here](https://lh3.googleusercontent.com/yCSbEtycI0Vl_hFtcbQVK8eB4tqeFY1jqSDqT-qD2hgZqPbX7CD2yk0F-Sdxs2Mjgerru8wKMMc)
![enter image description here](https://lh3.googleusercontent.com/MuqWrF9PRDe7zD0ylwm69eLRqUfw1ErfpFFiRQcEgfVmeeupnFb2QCUVxuWKjcvsY8lbFSLXIwY)
  
Hall effect: This treatment is mainly used with anemometers type NRG40c, generating a sinusoid whose frequency is proportional to the wind speed.
  
ILS: Anemometer with output either ILS or open collector, a simple pull-up resistor have to be used. (330 Ohms in the case of a NRG 40H under 5V)

### Windvane
 ![enter image description here](https://lh3.googleusercontent.com/pZJR3Aw-UBIEwxsak1RcSwvV2X7M4C4p59wzttvn_7B5yOh4hskm1YV9C894UWyFEM01HYV8DvY)

 ![enter image description here](https://lh3.googleusercontent.com/-Fe5k1HENIe6AHhLt7fo042FJ_rmr8Wpodwhl8LuYewFOGTy0WMj7nZpojml0KOAn3cOS95ABok)

 A wind vane behaves like a potentiometer, but to be able to rotate continuously, it has a dead band so that it doesn't have a short-circuit when its cursor goes back to 0. Two resistors of 100 Ohms are used to cover this dead band in terms of values but also protect against short circuits.

### Voltage sensors
  ![enter image description here](https://lh3.googleusercontent.com/5szwyfEE6O6N81G_auBambJHCcGcPkd-2nQF2mAauHgZt9CNaNZSY-Ce4AKE6ujCro_JFEyRxqY)

  ![enter image description here](https://lh3.googleusercontent.com/oKkZfF0whE19mqh_ba2ZQQEfLg-lFEjF5Y7g39Eh8hdDeURGKK5cFJ3IqDeBOaB3n6AkUoFi-jk)

 - **AC voltmeter**
It is a transformer serves as an alternating voltage sensor. A model assigned to a 9V voltage image was chosen. Type: Ideal Power Ltd. 77DE-06-09 

The principle here is to have an image of the voltage UAC_in output in a voltage range between 0 and + 5V.

 - **DC voltmeter**
Depending of the installation, the value of resistance R401 allows to measure different voltages. For installation on a 12V isolated site, for example, use a 150k ohm resistor. In stand-alone operation, a 60 kOhm resistor can monitor a 4 * AA battery pack.

Changed for:

![enter image description here](https://lh3.googleusercontent.com/ufQbB5HttSIJSQ5RrY0TMe6gjAGLep027f3Az6yFpst9lvvmZngNqH-SGYvjjMHxD7FMfgYy_ic)

### Current sensors
![enter image description here](https://lh3.googleusercontent.com/3uqSctt2ohMDFSQl3nc1ljEsTvGbYTMsrjuia-YMvKbsA1PVob3ouxjTPW6ESEwFQKaIaI_PBCM)
![enter image description here](https://lh3.googleusercontent.com/5AoFBCe6mPsX_KuEHEBxr-GKS9foWZEc87ppc1ePNWY-TCwAuIC7DR7WBTp77aeEp9Pu-x1C164)
  
The sensors used can be for alternating currents or for continuous currents: 
Continuous current: Lem Hass 50-s, -50 / + 50A possible. Lem HTFS 200, -200 / + 200A possible.
Alternating current: SCT-013-000, 0-100A possible, choose the burden resistor for the precision.
   
 - **DC operation**: To use the Hass 50-s or HTFS 200 LEM probes, no burden resistor is needed, the sensor provides directly an image voltage centered on + 5V / 2 provided by Ix_lo.

 - **AC operation**: The resistor called "burden resistor" makes it possible to obtain an image of the current coming from the sensor. The value of this resistance varies according to the amperage

![enter image description here](https://lh3.googleusercontent.com/qdVnZa9O86IpQaJZatqGRUlXVN_saqkr7gD1mEVA4aCvNlrhfbL7BXFkKOxydJ6yaeR2qGsXZvU)

## Welding instructions
The instructions o weld the board are [HERE](https://github.com/netbomo/windlogger_shield/wiki/Welding_instructions).

## Bibliography

The project bibliography is availlable [HERE](https://github.com/netbomo/windlogger_shield/wiki/Bibliography).