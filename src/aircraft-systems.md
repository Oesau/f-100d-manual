# Aircraft systems


## Source page 17

3. AIRCRAFT SYSTEMS
    3.1 COCKPIT CONTROLS AND INDICATORS




 1 OPTICAL SIGHT                                 28 FUEL FLOW INDICATOR
 2 STANDBY COMPASS                               29 ARRESTING HOOK RELEASE BUTTON
 3 RADAR LOCK-ON LIGHT                           30 ANTI-COLLISION LIGHT SWITCH
 4 BOMB RELEASE LIGHT                            31 ARRESTING HOOK INDICATOR LIGHT
 5 EL70 EL73 LIGHTS                              32 TRANSMITTER RESET BUTTON
 6 GLARE SHIELD                                  33 CLOCK
 7 ENGINE AIR INLET TEMPERATURE WARNING LIGHT    34 DRAG CHUTE HANDLE
 8 FIRE WARNING LIGHT                            35 MANUAL LANDING GEAR RELEASE HANDLE
 9 AIR SPEED AND MACH NUMBER INDICATOR           36 RADAR INDICATOR AND CONTROL PANEL
 10 AUTOMATIC PITCH CONTROL INDICATOR            37 RAM AIR TURBINE EXTENSION HANDLE
 11 VERTICAL SPEED INDICATOR                     38 EMERGENCY NOZZLE CLOSURE HANDLE
 12 ATTITUDE INDICATOR                           39 AMMUNITION ROUNDS COUNTER RESET SWITCH
 13 RPM INDICATOR                                40 LANDING GEAR POSITION INDICATOR LIGHTS
 14 CANOPY UNSAFE LIGHT                          41 WING FLAP POSITION INDICATORS
 15 UHF REMOTE FREQUENCY INDICATOR               42 ARMAMENT CONTROL PANEL
 16 PITCH TRIM INDICATOR                         43 OPTICAL SIGHT PANEL
 17 TURN AND SLIP INDICATOR                      44 IR SIGHT PANEL
 18 ACCELEROMETER                                45 CLEARANCE PLANE AND ANTENNA TILT INDICATOR
 19 UHF PRESET CHANNEL SELECTOR                  46 CABIN ALTIMETER
 20 RADAR ALTIMETER                              47 GROUND SPEED ERROR INDICATOR
 21 ALTIMETER                                    48 HYDRAULIC SYSTEM PRESSURE GAGES
 22 POSITION AND HOMING INDICATOR (PHI)          49 INTERNAL FUEL QUANTITY INDICATOR
 23 STANDBY ATTITUDE INDICATOR                   50 EXTERNAL FUEL QUANTITY INDICATOR
 24 EXHAUST GAS TEMPERATURE GAGE                 51 EXTERNAL FUEL QTY INDICATOR SELECTOR SWITCH
 25 OIL PRESSURE GAGE                            52 RUDDER PEDAL ADJUSTMENT HANDLE
 26 COMPRESSOR INLET TEMPERATURE GAGE            53 WEAPONS SELECTOR PANEL
 27 EXHAUST NOZZLE POSITION INDICATOR            54 CANOPY JETTISON HANDLE

## Source page 18

1 STICK SHAKER MOTORING GROUND TEST SWITCH    16 UHF RADIO CONTROL PANEL
 2 GUN FIRING OVERRIDE GROUND TEST SWITCH      17 RADAR CONTROL PANEL
 3 CIRCUIT BREAKERS                            18 VOICE EMER GUARD
 4 EMERGENCY UHF RADIO CONTROL PANEL           19 NARROW SCAN SWITCH
 5 STABILITY CONTROL SWITCHES                  20 ROCKET SELECT SWITCH
 6 RUDDER TRIM SWITCH                          21 UHF ANTENNA SELECT SWITCH
 7 AUTOMATIC PITCH CONTROL CUTOUT SWITCH       22 LANDING GEAR LEVER
 8 EXTERNAL TANK FUEL SELECTOR SWITCH          23 DOWN-LOCK MECH OVERRIDE BUTTON
 9 SELECTED TANK EMPTY LIGHT                   24 EXTERNAL STORES JETTISON BUTTON
 10 FUEL SHUT-OFF SWITCH                       25 ENGINE START SWITCHES
 11 AUXILIARY TRIM CONTROL SWITCH              26 ANNUNCIATOR LIGHTS PANEL
 12 AUXILIARY TRIM SELECTOR SWITCH             27 LANDING-TAXI LIGHT SWITCH
 13 WING FLAP LEVER                            28 ENG/DUCT ANTI-ICE SWITCH
 14 THROTTLE                                   29 ANTISKID SWITCH
 15 AUTOPILOT CONTROL PANEL




 1 STORM LIGHTS SWITCH                         18 DCU-9A CONTROL PANEL
 2 ENGINE OIL LEVEL LOW WARNING LIGHT          19 HEATING CONTROL PANEL
 3 OIL WARN TEST BUTTON                        20 VG/TAS SELECTOR PANEL
 4 EXTRA TIMER SWITCH                          21 DUAL TIMER PANEL
 5 WARNING LIGHTS PANEL                        22 STATION SELECTOR DIAL
 6 HYDRAULIC GENERATOR RESET BUTTON            23 PHI NAVIGATION CONTROL PANEL
 7 CANOPY DEFOGGER KNOB                        24 LIGHTING CONTROL PANEL
 8 OXYGEN QUANTITY GAGE                        25 C-2G COMPASS CONTROL PANEL
 9 GENERATOR SWITCHES                          26 INVERT ALIGN SWITCH
 10 FUEL QTY AND WARNING LIGHTS TEST SWITCH    27 OPTICAL SIGHT SERVOAMPLIFIER TEST BUTTON
 11 OXYGEN CONTROL PANEL                       28 CAMERA SHUTTER SELECTOR SWITCH
 12 EL70/EL73 CONTROL PANEL                    29 PYLON JETTISON SWITCH
 13 TACAN CONTROL PANEL                        30 ENGINE MOTORING
 14 INTERNAL LOCK LEVER                        31 CIRCUIT BREAKERS PANEL
 15 FRESH AIR SCOOP LEVER                      32 GROUND CREW BUTTON
 16 IFF CONTROL PANEL                          33 ALIGN CONTROL PANEL
 17 INS CONTROL PANEL                          34 EXTRA RUN-IN TIMER KNOB

## Source page 19

3.2 ENGINE
    Description
The F-104G powerplant is the General Electric J79-GE-11A turbojet engine. The 17-stage axial
flow compressor is driven by a 3-stage turbine.

The combustion gases, after passing through the turbine section, flow around the afterburner
spray bars where additional fuel can be added to obtain a substantial gain in thrust. The inlet
guide vanes and the first six stages of compressor stator vanes are variable to reduce the
possibility of compressor stall. The aft end of the engine is comprised of a variable area nozzle,
automatically operated, which increases exhaust gas velocity by decreasing the exhaust outlet
area. The mechanical energy to power the accessory components is obtained through engine-
mounted gearboxes.

The engine starter requires compressed air from a ground turbine to rotate the engine. The
receptacle is located in the right wheel well. There is also an electrical receptacle, located
adjacent to it, that permits electrical connection from the cockpit start switches to the
electrically controlled air valve on the ground starting unit by means of an auto-start cable, so
that the pilot can control the engine start.



    Controls
Throttle
The throttle control lever, installed in the throttle quadrant, adjusts engine RPM until 100% in
non-afterburner positions and thrust increase in afterburner operation, which is initiated when
the throttle is moved outboard and forward into the afterburner section.

The throttle quadrant is marked OFF, IDLE and FULL. It includes a throttle-actuated switch for the
landing gear warning signal circuit.

The afterburner detent position can be modified with an option in DCS Options special tab. See
figure 3-1 below.




                           Figure 3-2-1 Afterburner Detent Position in DCS Special Options


Start switches
Two start switches, marked 1 and 2, are located on the left forward panel. Each has START, STOP
START, and neutral positions, and is spring-loaded to neutral. Momentarily selecting START
supplies battery bus power to the ignition circuit, initiating a 45-second ignition cycle. The
switches can be reset during a cycle to start a new one. Selecting STOP START deenergizes the
ignition circuits but does not shut down the engine if combustion has started. With the auto-
start cable installed, the switches control the starting air valve. Both switches are used
simultaneously during air starts to ensure reliability.

## Source page 20

Engine motoring switch
The engine motoring switch, spring-loaded in the OFF position, receives power from the No. 1
battery bus, and is used to purge the engine by allowing ground turbine air to motor the engine
without energizing the ignition system.


Emergency nozzle closure handle
The T-handle labeled EMERGENCY NOZZLE CLOSURE permits selecting the normal or the
emergency system for controlling the nozzle. Pulling the handle from the normal (forward
detent) to the emergency (aft detent) closes the nozzle and actuates the nozzle locks, though
some modulation will still occur when changing thrust setting.



    Indicators
Tachometer
This instrument, powered by a tachometer generator, indicates engine speed in a percentage of
the maximum rated speed of 7460 RPM.


Compressor inlet temperature gage
The instrument is graduated from -70º C to +150º C and is powered by the 28V primary DC bus.


SLOW warning light
In the Compressor Inlet Temperature (CIT) warning light flashes the word SLOW when the CIT
exceeds a predetermined value, alerting the pilot to reduce the airplane speed to prevent the
CIT from exceeding the limit of 120°C, which will happen near Mach 2. This light receives power
from the No. 1 emergency DC bus.


Exhaust gas temperature gage
The instrument indicates from 0°C to 1200°C and is powered by the primary fixed-frequency AC
bus.


Exhaust nozzle position indicator
This instrument, labeled NOZZLE POSITION, indicates the exit area of the exhaust nozzle from 0
to 10, and is powered by the primary fixed-frequency AC bus.

## Source page 21

3                                                                  1




                                                                                     2




                                      Figure 3-2-2 Throttle Quadrant

 1 SPEED BRAKE                                      2 MICROPHONE PUSHBUTTON
 3 FLAP LEVER




              Figure 3-2-3 Start Switches                   Figure 3-2-4 Engine Motoring Switch




                                                              Figure 3-2-5 Emergency Nozzle Closure
                                                              Handle

## Source page 22

Figure 3-2-6 Tachometer                Figure 3-2-7 Compressor Inlet Temperature Gage




                                                             Figure 3-2-8 SLOW Warning Light




    Figure 3-2-9 Exhaust Gas Temperature Gage         Figure 3-2-10 Exhaust Nozzle Position Indicator




    3.3 FUEL SYSTEM
    Description
Engine fuel system
Fuel is supplied by four main tank booster pumps to the engine fuel pump, then pressurized and
routed to the fuel control unit, which meters fuel and uses it hydraulically to position the variable
stator vanes. It then passes through the fuel-oil cooler and is distributed to the 10 nozzles for
injection into the airstream.


Afterburner fuel system
The afterburner fuel system supplies and regulates fuel sprayed into the tailpipe, where ignited
fuel-air mixture further heats and expands the exhaust gases to increase thrust. Afterburner
operation requires the throttle to be in the afterburner range and engine speed above
approximately 93.4% RPM. The ignition is initiated and maintained by a pilot burner, which

## Source page 23

provides an intense flame during afterburner operation to ensure positive afterburner fuel
ignition. The pilot burner consists of a small combustion chamber, a fuel nozzle and a sparkplug,
energized by the afterburner ignition system. Once the system is actuated the pilot burner
remains lighted until the engine is shut down.


Fuel supply system
The aircraft internal fuel system consists of the following tanks and cells:

    a) forward main fuel tank. Bladder type non-self-sealing cells
    b) aft main fuel tank (composed of three interconnected cells)
    c) forward and aft auxiliary fuel cells (which are interconnected)

It also consists of four submerged boost pumps mounted in the forward main fuel cell.

The forward main and aft main fuel tanks are bladder type non-self-sealing cells, while the
auxiliary tanks are metal.

The fuel is fed to the engine from the forward main fuel cell.

Three internal extended range tanks are also incorporated when gun and ammunition
equipment or reconnaissance cameras are not installed (not implemented in this simulation).

There are four boost pumps in the forward main cell, operated by 3-phase AC motors. No. 1 and
No. 4 boost pumps are powered by No. 1 secondary AC bus. No. 2 is normally powered by the
No. 2 generator and will continue operating after an engine failure down to a 40% of engine
RPM. During normal engine operation, if the No. 2 generator fails the No. 2 boost pump will be
transferred to the No. 1 generator, this assures that No. 2 boost pump will operate with any fault
except both generators failure. No. 3 boost pump is powered by the emergency AC bus. The
pumps supply fuel at a pressure of 20 to 26 psi. The FUEL BOOST PUMPS FAIL warning light
illuminates when the fuel pressure falls below ~12 psi. Failure of all boost pumps is required to
illuminate the warning light.

The aircraft can also carry tip and pylon tanks with automatic drop system and means for
electrically jettisoning the tip tanks, pylon racks and pylon tanks. Fuel transfer from the external
tanks must be selected manually. When both pylon and tip tanks are installed, normally, pylon
tanks should be selected first. When they are empty the selected tank empty light on the left
console will illuminate. Fuel transferred from the external tanks empties into the aft main and
auxiliary fuel cells through the refueling shutoff valves.

If either a pylon or tip tank disengage accidentally, a tip and pylon automatic drop system will
automatically jettison the corresponding tank on the opposite wing, provided the No. 1
emergency DC bus is energized.

## Source page 24

FUEL QUANTITY DATA
                         Data basis: ground test, standard day conditions, conversion factor: 6.5 lb per us gal
                                              Usable fuel in level flight attitude            Fully serviced fuel in static attitude
                                                  lb                        us gal                     lb                    us gal
                    Main cells                 4901                          754                     4959                     763
 Internal fuel
                    Auxiliary cell              923                          142                      929                     143
                    Tip tank                   1105                          170                     1137                     175
 External fuel
                    Pylon tank                 1267                          195                     1293                     199
                                           TOTAL USABLE FUEL IN LEVEL FLIGHT ATTITUDE
 Internal cells (main & auxiliary)             5824                          896
 + tip tanks                                   8034                         1236
 + pylon tanks                                 8359                         1286
 + tip & pylon tanks                          10,569                        1626



    Controls
Fuel shut-off switch
This switch, labelled ON and OFF and guarded in the ON position, actuates electrically the motor-
driven fuel shut-off valve, powered by the No. 1 battery bus. It is used to shut off fuel to the
engine.


External tank fuel selector switch
The three-position switch, labeled PYLON, TIP and OFF, activates solenoid-operated, external fuel
selector valves that permit fuel to be transferred from both tip tanks or from both pylon tanks.
The selector valves are connected to the No. 1 emergency DC bus.


External fuel quantity indicator selector switch
The two positions, TIP and PYLON, permit connecting the external fuel quantity indicator to
either tip or pylon tanks. It uses power from the No. 1 emergency DC bus.

Fuel quantity and warning lights test switch
Pressing this switch to the FUEL QTY position when the airplane electrical system is energized,
will make both internal and external fuel quantity gage needles to go towards zero and return to
the original position when the switch is released, if the system is functioning properly. The switch
is also used to check the warning light circuits, when placed in the WARNING LIGHTS TEST
position.


    Indicators
Fuel flow indicator
This indicator shows the consumption rate in lb/h and is graduated from 0 to 12,000. It receives
26 V AC from the primary fixed-frequency AC bus, and does not indicate afterburner fuel flow.


Internal fuel quantity indicator
This instrument indicates the fuel remaining in the internal cells, from 0 to 7200, in pounds.
The system is powered by the secondary fixed-frequency AC bus and the No. 1 emergency
DC bus.

## Source page 25

External fuel quantity indicator
This instrument consists of two needles that show the fuel remaining, in pounds, in the left
(L) and right (R) tip or pylon tanks, as selected. The system is powered by the secondary
fixed-frequency AC bus and the No. 1 emergency DC bus.


Selected tank empty light
This red push-to-test light illuminates when the tip or pylon tanks (as selected) are empty. It is
powered from the No. 1 emergency DC bus.


Fuel low level warning light
The FUEL LOW LEVEL warning light illuminates in the warning light panel when the fuel level falls
to ~1275±250 lb in level flight.


Fuel boost pump failure warning light
The light FUEL BOOS PUMPS FAIL will illuminate if fuel pressure, monitored by the pressure
switch installed downstream of boost pumps, falls below ~12 psi.




                                                    1




                                                         1 FUEL SHUT-OFF SWITCH
                                                         2 EXTERNAL TANK FUEL SELECTOR SWITCH
3                                                        3 SELECTED TANK EMPTY LIGHT
                                                    2




            Figure 3-3-1 Fuel Control Panel




    Figure 3-3-2 External Fuel Quantity Indicator            Figure 3-3-3 Fuel Quantity and Warning Lights
                   Selector Switch                                             Test Switch

## Source page 26

Figure 3-3-4 Fuel Flow Indicator




    Figure 3-3-5 Internal Fuel Quantity Indicator        Figure 3-3-6 External Fuel Quantity Indicator




 Figure 3-3-7 Fuel Low Level Warning Light               Figure 3-3-8 Fuel Boost Pump Failure Warning
                                                                             Light

## Source page 27

Figure 3-3-9 Engine Fuel System Diagram

## Source page 28

Figure 3-3-10 Fuel Supply System Diagram

## Source page 29

3.4 OIL SYSTEM
    Description
The engine oil system operates automatically. It is a closed system that stores the oil and
regulates its temperature and pressure. The oil is used to lubricate the engine components and
to actuate the variable exhaust nozzle system.

The oil system comprises the following three sections:

    d) Oil supply section
               Delivers filtered oil to the engine.
    e) Scavenge section
               Recovers oil and then filters, cools and returns it to the supply tank.
    f) Pressurizing section
               Maintains the correct relation between ambient and internal pressure.



    Indicators
Oil pressure gage
The gage reads oil pressure in pounds per square inch. It receives power from the primary fixed-
frequency AC bus.


Engine oil level low warning light
The warning light ENGINE OIL LEVEL LOW illuminates in the warning light panel when oil level in
the tank drops below the primary nozzle pump inlet line.




            Figure 3-4-1 Oil Pressure Gage         Figure 3-4-2 Engine Oil Level Low Warning Light

## Source page 30

Figure 3-4-3 Oil System Diagram


    3.5 ELECTRICAL SYSTEM
    Description
AC power is provided by two engine-driven generators for normal operation, and by a ram air
turbine-driven generator for emergency operation. Fixed-frequency AC is supplied by a
hydraulically driven generator.

DC power is supplied by two transformer-rectifiers for normal operation, and two batteries for
emergency operation.

## Source page 31

There is a receptable, on the lower right side of the fuselage, for connecting an external AC power
supply to the electrical system.

See figure 3-5-7 for electrical power distribution and modes of operation.

    Controls
Generator switches
A guarded switch is provided for each of the 20-kva generators. These switches are powered by
the No. 2 battery bus. They have three positions, ON-RESET, OFF and NEUTRAL; the last one is
the normal position when guarded. The switches are spring-loaded to the NEUTRAL position.


Fixed-frequency reset button
This button permits reconnecting the hydraulically driven generator to the fixed-frequency buses
in case of nonpersistent hydraulic or electrical failure. It is powered by the No. 1 emergency DC
bus.


Ram air turbine extension handle
Pulling the yellow ram air turbine handle extends the ram air turbine, providing emergency AC.
It is not possible to retract the ram air turbine in flight.



    Indicators
Generator-out warning lights
Two generator-out warning lights, labelled GENERATOR NO. 1 OUT and GENERATOR NO. 2 OUT,
are located on the warning light panel. They are powered by the No. 1 emergency DC bus and
illuminate when the respective generator is off-frequency or is not generating power.


Instruments on emergency power warning light
The light INST ON EMER POWER, located on the warning light panel, is powered by the No. 1
emergency DC bus and illuminates when power from the hydraulically driven generator is
interrupted and the emergency AC bus is energizing the fixed-frequency AC buses.



    Circuit breakers
The circuit breaker panels contain push-to-reset pullout-type breakers for certain AC and DC
circuits.

## Source page 32

Figure 3-5-1 Generator Switches               Figure 3-5-2 Fixed-Frequency Reset Button




                             Figure 3-5-3 Ram Air Turbine Extension Handle




             Figure 3-5-4 Generator-Out Warning Lights                 Figure 3-5-5 Instruments On
                                                                     Emergency Power Warning Light

## Source page 33

Figure 3-5-7 Circuit Breaker Panel in Aft Section
                                                                         of Left Console



                            Figure 3-5-6 Circuit
                           Breaker Panel in Left
                                 Console




                                                          Figure 3-5-8 Circuit Breaker Panel in Right
                                                                           Console

## Source page 34

Figure 3-5-9 Electrical System Diagram

## Source page 35

3.6 HYDRAULIC SYSTEMS
    Description
Two entirely independent hydraulic systems (No. 1 and No. 2) and an emergency system supply
power to the aircraft's various hydraulically operated units. The No. 1 and No. 2 systems,
provided with separate reservoirs, operate simultaneously under all normal operations
delivering fluid at 3000 psi to their respective hydraulically operated units. Each system consists
of an engine-driven pump, an accumulator, a pressure transmitter, a pressure switch, and filters.
In case of failure of either No. 1 or No. 2 system, the remaining system will maintain fluid
pressure for flight control but at a reduced rate. If both systems fail, and sufficient fluid is
available in the No. 1 system, the emergency ram-air turbine-driven pump will provide enough
fluid pressure through the No. 1 system to operate flight controls at a reduced rate.

The No. 1 hydraulic system supplies the flight controls exclusively. A pressure switch in the No. 1
system allows the autopilot system to be energized when the No. 1 system pressure is above
1250 psi, and prevents operation of the automatic pilot if it drops to ~1250 psi. In this case, the
warning light on the warning light panel will illuminate.

The emergency hydraulic system includes a pump, powered by the ram air turbine, that is
supplied with fluid from the No. 1 system reservoir, and delivers hydraulic pressure to the No. 1
system. The ram air turbine extension handle is used to extend the ram air turbine, which powers
the emergency hydraulic pump.

The No. 2 hydraulic system supplies fluid at 3000 psi to the flight controls, pitch and roll damper
control valves, landing gear, anti-skid brake system, nosewheel steering, engine air bypass flaps,
speed brakes, and hydraulically driven generator. The system includes a reservoir, an engine-
driven pump, an accumulator. a pressure transmitter, a pressure switch, a relief valve, a priority
valve, and two filters. A pressure line carries fluid to the utility hydraulic system which includes
the engine air by-pass flaps, landing gear system, anti-skid brake system, nose wheel steering
system and speed brake selector valve.



    Indicators
Hydraulic systems pressure gages
The hydraulic systems pressure gages indicate the pressure available in the hydraulic systems,
from 0 to 4000 psi in increments of 500. The gages receive 26V from the primary fixed-frequency
AC bus.

Hydraulic system out warning light
The HYDRAULIC SYSTEM OUT warning light illuminates when the pressure in either the No. 1 or
No. 2 hydraulic system falls to ~1250 psi. The hydraulic systems pressure gages can be used to
determine which system is out.

## Source page 36

1




                                         2




   Figure 3-6-1 Hydraulic Systems Pressure Gages        Figure 3-6-2 Hydraulic System Out Warning Light

1 HYDRAULIC SYSTEM NO. 1 PRESSURE GAGE
2 HYDRAULIC SYSTEM NO. 2 PRESSURE GAGE

## Source page 37

Figure 3-6-3 Hydraulic System Diagram

## Source page 38

Figure 3-6-4 Utility Hydraulic System Diagram




    3.7 FLIGHT CONTROL SYSTEM
    Description
Flight controls consist of conventional cable and push rod systems, mechanical and electro-
hydraulic servo systems, electrical trim systems, electrical control systems, and hydraulic control

## Source page 39

systems. The primary flight control surfaces include the ailerons, a pivoted one-piece,
controllable horizontal stabilizer, and the rudder.

The ailerons, horizontal stabilizer and rudder depend on hydraulic power and an irreversible
control system that keeps controls in the required deflection, and prevents them from being
moved by external forces.

An artificial feel system is installed to provide a sense of control feel proportional to control
deflection and G force in the case of the stabilizer control system.

The control stick and rudder pedals are mechanically connected to control valves that direct
hydraulic power to the control surface actuators.

The aileron travel limiting system limits aileron travel when the flaps lever is in the up position,
and allows increased deflection when in take-off or land position.

The rudder travel limiting system allows a rudder travel of 20°±2 to either side of neutral when
the landing gear is down, and limits it to 6° when the gear is up.

The stability augmentation system improves airplane dynamic response and handling
characteristics, measuring the rate of change of airplane attitude. This signal directs hydraulic
pressure and is powered by the secondary fixed frequency AC bus. The system does not have
any effect on cockpit controls.

The automatic pitch control system (APC) provides artificial stall warnings and prevents
inadvertent stalls, and the resulting pronounced pitch-up typical of this airplane, by activating a
stick shaker and moving the control stick forward of neutral when the pitch rate or the angle of
attack (AOA) reach a critical value, slightly lower for the stick shaker. The stick shaker is operative
in all gear and flaps positions, while the kicker is inoperative with gear down or flap lever in LAND
position. Electrical power for the kicker is supplied by the primary fixed-frequency AC bus, and
hydraulic power by the No. 1 hydraulic system. Electrical power for the stick shaker is provided
by the No. 1 emergency DC bus. APC operation will cause the autopilot to disengage.

Trim motors for ailerons, stabilizer and rudder are powered by the No. 1 emergency DC bus.

Wing flaps consist of leading edge and trailing edge flaps. The control circuit is powered by the
No. 2 emergency DCS bus and the actuating power is from the emergency AC bus. The trailing
edge flaps include an asymmetry detection system that stop flaps travel when an asymmetry in
excess of 5° is detected.

A Boundary Layer Control System (BLC) bleeds air from the last compressor stage of the engine
over the upper surface of the trailing edge flaps when the LAND position is used. This high-
pressure, high-temperature air flow prevents airflow separation, resulting in a reduced landing
speed. This means that high engine power settings and smooth power reduction must be used
during landing in flaps LAND configuration.

The speed brakes consist of two flaps located on the rear fuselage. They are electrically
controlled by power from the No. 1 emergency DC bus and hydraulically actuated by the No. 2
hydraulic system, and close automatically in case of electrical power loss. No position indication
is provided for the speed brakes.

## Source page 40

1                        2




                                           3         1 AIR FLOW
                                                     2 BOUNDARY LAYER CONTROL NOZZLE
                                                     3 TRAILING EDGE FLAP
                                                     4 BOUNDARY LAYER CONTROL DUCT
                                                     5 AFT WING SECTION
           5               4
 Figure 3-7-1 Boundary Layer Control System (BLC)




    Controls
Control stick
The control stick includes the primary aileron and horizontal stabilizer trim switch, the nose
wheel steering button, the camera-armament trigger switch, the external stores jettison button
and the radar action/reject button.


Rudder pedals
The rudder is controlled by conventional rudder pedals that are mechanically connected to
a hydraulic actuator. They can be adjusted with the rudder pedal adjustment handle,
labeled PEDAL ADJ.


Roll, pitch and yaw damper switches
These switches, guarded to the ON position, are used to disconnect the stability
augmentation control system in any of the three axes. If any of the three channels are turned
off the autopilot will disengage.


APC cutout switch
This switch, guarded to the ON position, disconnects the APC system and the AUTO-PITCH CONT
OUT warning light illuminates when set to OFF. The switch receives power from the primary
fixed-frequency AC bus. For emergency disconnection of the APC, press and hold the
autopilot/APC disengage switch on the control stick.


Control stick aileron and stabilizer trim switch
Lateral and longitudinal trim control is normally provided by this spring-loaded thumb-
actuated switch located on the control stick.


Auxiliary trim selector switch
This guarded switch, labeled STICK TRIM and AUX. TRIM., allows the use of the auxiliary trim
switch in case of failure of the control stick trim switch.

## Source page 41

Auxiliary trim control switch
This spring-loaded toggle switch, labeled AUX. TRIM CONT., functions as a standby switch used
if the control stick trim switch fails, provided the auxiliary trim selector switch is in the AUX. TRIM
position. It is powered by the No. 1 emergency DC bus.


Rudder trim switch
Lateral trim control is provided by this three-position toggle switch, spring loaded to the center
position from the LEFT and RIGHT positions.


Flap lever
The flap lever is located in the throttle quadrant, its positions are UP, TAKE-OFF, and LAND.
Selecting the TAKE OFF position will extend both leading edge and trailing edge flaps 15°.
Selecting the LAND position leading edge flaps will extend 30° degrees and trailing edge flaps
will extend 45°.



    Indicators
Automatic pitch control system indicator
The APC system indicator is actuated by the APC rate gyro and the right AOA vane, and is
graduated from 0 to 5, which is the value when the APC becomes effective. It is powered by the
primary fixed frequency AC bus.


Automatic pitch control out warning light
The AUTO PITCH CONT OUT warning light on the warning panel and the master caution light
illuminate when the APC system or the No. 1 hydraulic system fail. It is powered by the No. 1
emergency DC bus.


Stabilizer, aileron and rudder takeoff trim indicator lights
These three lights are powered by the No. 1 emergency DC bus. With the airplane on the ground,
the electrical system energized and hydraulic systems under pressure, the trim indicator lights
can be energized either by use of the rudder trim switch control stick trim switch, the auxiliary
trim control switch, or by the warning light system test switch. The lights are provided to indicate
take-off trim position of the control surfaces. The lights AILERON, STABILIZER and RUDDER
illuminate whenever the trim motors are run through the take-off trim position of the control
surfaces by action of the trim switches. The lights will not remain on after the trim switch is
released. The aileron trim light will illuminate when airborne whenever the trim switch is pressed
and the aileron trim is in neutral.


Flap position indicators
Trailing and leading edge flap position indicators are provided. The left indicator is for trailing
edge flaps (TE) and the right one for leading edge flaps (LE). Their respective windows
display UP, T.O. or LAND according to flap deflection. Crosshatching indicates an

## Source page 42

intermediate position between placarded settings, a position other than the selected one,
or an unpowered electrical system. The indicators are powered by the 28V primary DC bus.

Trailing edge flap asymmetry warning light
This light illuminates when there is an asymmetrical trailing edge flap condition. It is powered by
the No. 1 emergency DC bus.


Speed brake switch
The thumb-operated, slide-type speed brake switch, located in the top of the throttle lever and
powered by the No. 1 emergency DC bus, has three positions: IN, NEUTRAL and OUT. Returning
the switch to NEUTRAL hydraulically locks the speed brakes at any intermediate position.



   2                                         1




   3

   4                                              1 AILERON AND STABILIZER TRIM SWITCH
                                                  2 DROPPABLE STORES RELEASE BUTTON (BOMB
                                                  BUTTON)
                                                  3 TRIGGER SWITCH
   5                                              4 ACTION REJECT BUTTON
                                                  5 NOSE WHEEL STEERING BUTTON
                                                  6 AUTOPILOT/APC DISENGAGE SWITCH
   6                                              7 STICK SHAKER ASSEMBLY




   7




               Figure 3-7-2 Control Stick

## Source page 43

1           2            3




                                                         1 ROLL, PITCH AND YAW DAMPER SWITCHES
                                                         2 RUDDER TRIM SWITCH
                                                         3 APC CUTOUT SWITCH




   Figure 3-7-3 Damper Switches, Rudder Trim and
                  APC Cutout Panel

           1                      2




                                                         1 AUXILIARY TRIM CONTROL SWITCH
                                                         2 AUXILIARY TRIM SELECTOR SWITCH




       Figure 3-7-4 Auxiliary Trim Control Panel




          Figure 3-7-5 APC System Indicator                  Figure 3-7-6 APC Out Warning Light




   Figure 3-7-7 Takeoff Trim Indicator Lights and            Figure 3-7-8 Flap Position Indicators
                   Antiskid Light

## Source page 44

2    1 EVENT BUTTON (not implemented)
   1                                                    2 TRAILING EDGE FLAP ASYMMETRY WARNING
                                                        LIGHT

       Figure 3-7-9 Trailing Edge Flap Asymmetry
            Warning Light and Event Button


    3.8 LANDING GEAR SYSTEM
    Description
The aircraft is equipped with two main landing gears and a nose gear. The system is normally
hydraulically operated and electrically controlled by the No. 1 emergency DC bus, with normal
extension/retraction taking 4 to 5 seconds. A manual release system allows emergency
extension, also requiring 4 to 5 seconds. The landing gear cannot be retracted after emergency
extension.

The nose wheel is hydraulically power-steered on the ground through the rudder pedals, with a
25-degree range on either side of center. Steering is controlled by a switch on the control stick
grip, and the wheel automatically centers during retraction.

Nose wheel steering is inoperative If the manual landing gear release handle is used to lower the
gear.

Brakes are applied by hydraulic pressure which is supplied through a power system or a standby
master system. Normally the power system with anti-skid control is used. The standby master
system is automatically available as an emergency back-up to the power system, and will be
available under any of the following conditions: antiskid switch OFF, operation of failsafe circuit
in the anti-skid system, loss of electrical power, loss of hydraulic system pressure, or after manual
gear extension.



    Controls
Landing gear lever
The two-position landing gear lever (UP and DOWN), electrically powered by the 28V No. 1
emergency DC bus, controls the hydraulic selector valves for the landing gear and its doors.


Landing gear lever uplock
A landing gear lever uplock mechanism is provided to prevent the gear lever from being lowered
inadvertently. A trigger on the top of the landing gear lever is used to release the lever uplock
mechanism.


Landing gear lever override button
A landing gear lever override button, just above the landing gear lever, may be used in an
emergency to override the lever down-lock if it becomes necessary to raise the gear when the
weight of the aircraft is on the landing gear.

## Source page 45

Manual landing gear release handle
This yellow handle, labeled MAN LDG GEAR, is used to lower the gear by gravity and air load
forces, the gear then locks by spring-loaded down-locks. The landing gear cannot be retracted
after lowering it with this handle.



Nose wheel steering button
This push-button on the control stick engages the nose wheel steering system when pressed and
held. The button will energize nose wheel steering only if primary DC bus power is available and
the weight of the aircraft is on the main landing gear.


Antiskid switch
This switch permits operation of the anti-skid system when set to ON, if the landing gear is
extended on the normal system and 28 V electrical power from the primary DC bus is available.



    Indicators
Landing gear position indicator lights
These three green lights, when illuminated, indicate that the landing gear is down and locked.
They are powered by the 28 V No. 1 emergency DC bus. The lights go off any time the gear is not
down and locked except when energized by the warning light test switch.


Landing gear unsafe light
This red warning light, installed in the transparent knob on the landing gear lever, provides a
visual signal whenever the landing gear is not in the position selected. It is powered by the 28 V
No. 1 emergency DC bus.


Landing Gear Aural Warning Signal
An aural signal is produced in the pilot's earphones through the interphone system when the
landing gear is not in the down and locked position, the throttle is retarded below 100%, the
altitude is below 10,000±1,500 ft and the airspeed is below ~220 knots IAS. It is energized by the
No. 1 emergency DC bus.


Antiskid light
The antiskid light comes on under the following conditions:

    a) Antiskid switch ON, airplane airborne and gear extended on the normal system.
    b) After activation of the fail safe circuit.

The antiskid light indicates to the pilot that:

    a) When illuminated in the air → the system is ready for use and brake pressure must be
       applied only after touchdown.
    b) Light off after touchdown → brake pressure can be applied through the antiskid system.

## Source page 46

c) Light on after touchdown → the antiskid system is not working properly and the fail safe
       circuit has shut off the power brake system. Brake pressure will be applied through the
       standby master brake system.




                                                   1




                                                       1 LANDING GEAR LEVER OVERRIDE BUTTON
                                                       2 LANDING GEAR LEVER UPLOCK TRIGGER
                                                       3 LANDING GEAR LEVER
                                                   2

                                                   3




           Figure 3-8-1 Landing Gear Lever




     Figure 3-8-2 Manual Landing Gear Release                   Figure 3-8-3 Antiskid Switch
                     Handle




    Figure 3-8-4 Landing Gear Position Indicator           Figure 3-8-5 Landing Gear Unsafe Light
                       Lights


    3.9 DRAG CHUTE SYSTEM
    Description
A drag chute is provided to reduce landing distances. It is located in the lower surface of the aft
fuselage and is mechanically controlled from the cockpit. The drag chute will release if deployed
at airspeeds above its limit. Deploying the chute causes a nose-down pitch moment; therefore,
it should not be deployed until the nose wheel is on the ground and speed is below the limit.

## Source page 47

Controls
Drag Chute Handle
The drag chute deploys when the drag chute handle is pulled to the stop, without turning the
handle. Then the drag chute can be released turning the handle 90 degrees clockwise and pulling
to the next stop. The handle is under spring tension during the final pull, and retracts to the first
stop when released.




                                                       Figure 3-9-1 Drag Chute Handle




      3.10 INSTRUMENTS
      Pitot and static systems
The pitot and static systems supply pressure data to the airspeed indicator, altimeter, vertical
speed indicator, and air data computer. The electrically heated pitot-static head is mounted on a
boom extending forward from the nose radome.


      Airspeed and Mach number indicator
                           1          2




5
                                                       3
                                                        1 AIRSPEED SETTING INDEX
                                                        2 AIRSPEED/ MACH NEEDLE
                                                        3 MAXIMUM SPEED POINTER
                                                        4 SET INDEX KNOB
                                                        5 MACH NUMBER SCALE



                                                       4



    Figure 3-10-1 Airspeed and Mach Number Indicator

## Source page 48

Altimeter
                  1          2
                                                      1 FAILURE FLAG
                                                      2 HUNDREDS OF FEET NEEDLE
                                                      3 KOLLSMAN WINDOW
                                                      4 RESET/STBY SWITCH
                                                      5 FEET DRUM



5

                                                      3



                                                      4



                 Figure 3-10-2 Altimeter


    Vertical speed indicator
Shows vertical speed in feet per minute.



    Accelerometer
The accelerometer indicates the instantaneous acceleration and the maximum values, positive
and negative, reached. The accelerometer reset button is used to reset the maximum and
minimum registered acceleration values.




                                                      1

        Figure 3-10-3 Vertical Speed Indicator             Figure 3-10-4 Accelerometer
                                                  1 ACCELEROMETER RESET BUTTON

## Source page 49

Standby Compass
The standby compass can be folded forward to improve front view. It includes a knob to adjust
compass light.



     Turn and slip indicator
The 4 minutes turn and slip indicator is powered by 28 V from the No. 1 emergency DC bus.




 1




        Figure 3-10-5 Standby Compass                    Figure 3-10-6 Turn and Slip Indicator
 1 COMPASS LIGHT KNOB


     Radar altimeter
The radar altimeter reads from 0 to 5000 ft. The index knob permits to adjust a reference
altitude, illuminating a warning light when flying below that altitude.




                           1


                                   Figure 3-10-7 Radar Altimeter
                           1 RADAR ALTIMETER INDEX KNOB

## Source page 50

Clock
The clock winding and time setting knob is used to wind the clock by rotating it clockwise, or to
set the clock time by rotating it when the clock winding/setting lever is pulled.
The clock winding/setting lever is used to select clock winding, when pushed, or clock setting,
when pulled.




                             1
                                                                     2

                                         Figure 3-10-8 Clock
                            1 CLOCK WINDING AND TIME SETTING KNOB
                            2 CLOCK WINDING/SETTING LEVER


    Attitude indicator
The attitude indicator is operated by signals from the pitch and roll outputs of the inertial
navigation system (INS). The OFF flag shows when there is a complete AC power failure or an INS
failure.




                                                  1 ATTITUDE ADJUSTMENT KNOB



                                              1


           Figure 3-10-9 Attitude Indicator

## Source page 51

Standby attitude indicator
The standby attitude indicator receives the signal required for its operation from self-contained
gyros, and is powered by the primary fixed-frequency AC bus. A knob below the indicator
performs a fast erection by pulling on it, or pitch adjustment by turning it.




                                                  1
                                                       1 FAILURE FLAG
                                                       2 PULL-TO-ERECT AND PITCH TRIM CORRECTION
                                                       KNOB


                                                  2


      Figure 3-10-10 Standby Attitude Indicator


    3.11 WARNING LIGHT SYSTEM
    Description
This system provides visual indication of failure of certain critical power equipment and in case
of failure or unsafe conditions in critical areas of the aircraft. The system consists of a warning
lights panel, a master caution push-light, two fire warning lights and the associated equipment.

The caution push-light illuminates when any of the warning panel lights are energized. It can be
pushed to deenergize just the caution light and permit it to indicate a subsequent malfunction.

The warning lights panel and the caution push-button are energized by the No. 1 emergency DC
bus, while the fire light is powered by the No. 2 battery bus.

The warning lights test switch is used to test the lights, pressing and holding it in the WARNING
LIGHTS TEST position.

## Source page 52

Figure 3-11-2 Master Caution Light




         Figure 3-11-1 Warning Lights Panel              Figure 3-11-3 Fire Warning Light




     3.12 CANOPY
     Description
The canopy operation is completely manual and automatically jettisoned during the pilot
ejection sequence.
The full open lock release must be pressed to release the canopy from the full-open
position, this allows the canopy to be lowered until it rests partially opened. To fully close
and lock it, the internal lock lever must be moved aft. To unlock the canopy and open it,
the internal lock lever must be moved forward, then open the canopy with the canopy
open/close handle.
The yellow canopy internal jettison handle is used to jettison the canopy independently
of the automatic canopy-seat ejection system, even with the ejection seat safety pin
installed.
The CANOPY UNSAFE warning light on the warning lights panel and the CANOPY UNSAFE
push-to-test warning light on the instrument panel right glareshield illuminate if the
canopy is nor properly locked.
The canopy breaking tool, located on the left sill, can also be used to break the canopy if
other methods of opening fail (not implemented in this simulation).


 1
                                              2   1 CANOPY HANDLE
                                                  2 FULL OPEN LOCK RELEASE


             Figure 3-12-1 Canopy Handle

## Source page 53

Figure 3-12-2 Internal Lock Lever




  Figure 3-12-3 Canopy Unsafe Push-to-Test Light        Figure 3-12-4 Canopy Unsafe Warning Light




       Figure 3-12-5 Canopy Jettison Handle                Figure 3-12-6 Canopy Breaking Tool

## Source page 54

3.13 EJECTION SEAT
     Description
This aircraft is equipped with a Martin-Baker GQ-7A ejection seat with zero-zero capability
(zero speed and zero altitude).

The seat height can be adjusted with the switch located in the right side of the seat.

             1              2



                                                    1 UPPER FIRING HANDLE
                                                    2 UPPER FIRING HANDLE SAFETY PIN


           Figure 3-13-1 Upper Firing handle


                                               2    1 LOWER FIRING HANDLE
 1
                                                    2 LOWER FIRING HANDLE SAFETY PIN



           Figure 3-13-2 Lower Firing handle




                                                    Figure 3-13-3 Seat Height Adjustment Switch




     3.14 AIR CONDITIONING AND PRESSURIZATION SYSTEM
     Description
Bleed air from the last (17th) stage of the engine compressor is heated and compressed for
cockpit air conditioning and pressurization. After passing through heat exchangers, refrigeration
unit, air mixing chamber and water separator, it is directed to the cockpit and also derived, at
certain stages of the process, to the fuel tank pressurization system, fresh air scoop, defogger,
rain-remover, canopy, electronics compartment, anti-G suit, radar pressurization, radar
equipment cooling, and gun gas purge system. Cockpit pressurization is controlled automatically
by a cockpit pressure regulator. The system is powered by the No. 2 AC bus and No. 1 emergency
DC bus. It is described graphically in figure 3-14-1.

## Source page 55

Figure 3-14-1 Air Conditioning and Pressurization System


    Controls
Cockpit temperature mode selector switch and cockpit heat rheostat
The cockpit heat rheostat normally controls cockpit temperature, which is automatically
maintained when the cockpit temperature mode selector switch is set to AUTO. With the mode
selector switch in the manual mode of operation (spring-loaded to off) the temperature is set in
response to movement of the mode selector switch to the COLD or HOT positions.

## Source page 56

Fresh air scoop lever
If the air entering the cockpit becomes contaminated, the pilot can alleviate this condition
moving the fresh air scoop lever forward, which allows outside ram air to enter the cockpit, shuts
off the flow of compressor air into the cockpit and releases cabin air overboard.


Cabin altimeter
This instrument indicates cockpit altitude in feet.




                                               2
 1
                                                   1 COCKPIT HEAT RHEOSTAT
                                                   2 COCKPIT TEMPERATURE MODE SELECTOR
                                                   SWITCH
                                                   3 PITOT-PITCH TEMPERATURE PROBE HEATERS
                                                   SWITCH
                                                   4 VENTILATION SUIT BLOWER SWITCH
 3                                                 5 RAIN REMOVER SWITCH

                                               5
 4



         Figure 3-14-2 Heating Control Panel




                                                   Figure 3-14-3 Fresh Air Scoop Lever




                                                   Figure 3-14-4 Cabin Altimeter




     3.15 DEFOGGER AND RAIN REMOVER SYSTEM
     Description
The system includes a defogger and a rain remover.

## Source page 57

Controls
Canopy defogger knob
This knob regulates the amount of air that is directed to the windshield and canopy defog
outlets to avoid fog or frost to be formed on the inside canopy surface.

Rain remover switch
The rain remover switch, located on the heating control panel, controls the flow of high-velocity
hot air over the outside base of the windshield to remove rain and prevent windshield icing.


WINDSHIELD DEFOG circuit braker
The windshield is electrically heated with power from the emergency AC bus. A circuit breaker
on the circuit braker panel in right console, labeled WINDSHIELD DEFOG, may be pulled to
deactivate the system in case of malfunction.




                                                 Figure 3-15-1 Canopy Defogger Knob




    3.16 ANTIC-ICING SYSTEM
    Description
The engine/duct anti-icing system prevents ice formation in the engine air inlets and on the
cones and scoops of the inlet ducts. Hot air flow from the 17th stage of the compressor is used
for engine air inlet anti-icing. The anti-icing valve is powered by the No. 2 AC bus.

Anti-icing of the cones and scoops of the inlet ducts is accomplished by electrical current from
the No. 1 secondary AC bus.



    Engine/duct anti-ice switch
This switch controls the flow of compressor air to the engine inlet guide vanes by actuating the
solenoid-operated engine anti-ice valve and the cone and scoop heater. Power from the No. 1
secondary AC bus energizes the circuits.



    Engine/duct anti-ice on warning light
The warning light, labeled ENG/DUCT ANTI-ICE ON, on the warning light panel indicates that the
engine duct anti-icing system is operating.

## Source page 58

Pitot-pitch and temperature probe heaters switch
The AOA vanes, the pitot-static head and the air temperature probe are heated electrically by
power from the No. 2 AC bus when placing this switch, located in the heating control panel, in
the PITOT-PITCH TEMP. PROBE position.




                                                Figure 3-16-1 Eng/Duct Anti-Ice Switch




                                                Figure 3-16-2 Eng/Duct Anti-Ice On Warning Light




    3.17 COMMUNICATIONS SYSTEM
    Description
The communications system consists of an AN/ARC-552 UHF radio for normal operation, a TR-3
UHF radio for emergency operation and an AN/AIC-18 interphone.



    AN/ARC-552 UHF radio
The radio permits a UHF frequency range selection from 225.0 through 399.9 megahertz each
half megahertz, resulting in 3500 possible frequencies. Any 27 of these 1689 frequencies may be
preset on the channel selector. An additional emergency guard receiver is fixed-tuned to 243
MHz.



    Controls
Manual frequency selector knobs
Four manual frequency selector knobs are provided to set up any desired operating frequency.

Tone button
When pressed the radio transmits a continuous tone for emergency signaling or direction-finding
operation.

Volume control knob
Sets the intensity of audio reception.

Mode switch
The MANUAL position permits selection of frequencies manually. The PRE-SET position
permits the use of the channel selector to set any of the 27 preset frequencies.

## Source page 59

Function switch
    -    OFF: deenergizes the equipment.
    -    T/R: Turns the equipment on. The transmitter and receiver operate in the same
         frequency.
    -    T/R + G: The main receiver, transmitter, and guard receiver are operative in this position.
         The main receiver and transmitter operate on the frequency set with the frequency
         controls. The guard receiver operates on a pre-tuned frequency preset on the ground.
         This position permits simultaneous monitoring of the main and guard receivers. This
         position does not permit transmission on the guard frequency. It is done with the preset
         channel selector on G or setting the guard frequency manually.
    -    ADF: inoperative.

Preset channel selector
This rotary selects a channel for transmission and reception when the function switch is in the
T/R or T/R + G position and the mode switch is in the PRE position. It includes 27 preset channels
plus G for the guard channel.

Antenna select switch
This switch permits selection of the desired antenna, TOP or BOTTOM, for proper reception.


    TR-3 emergency UHF radio
The emergency UHF radio transmission and reception in the event of AN/ARC-552 UHF failure.
It operates in the 242.0 to 244.0 megahertz range. The airplane microphone output is connected
to both the emergency UHF and the main UHF at all times. Both emergency UHF and main UHF
receiver outputs are connected to the headset. The microphone is connected to the emergency
UHF equipment only when the emergency UHF control panel RCV-RCV/XMT switch is in the
RCV/XMT position. Transmission is not possible on the normal UHF transmitter when the
RCVRCV/XMT switch is in the RCV/XMT position. In this case the status of the normal UHF radio
is receive only.

Channel Select Switch
This four-position switch sets the equipment to standby condition. Frequencies from 242.0 to
244.0 MHz can be preset in channels 1 and 2. The GUARD position selects the guard frequency
of 243.0 MHz.

RCV-RCV/XMT switch
The RCV-RCV/XMT switch transfers the microphone switching circuitry between the main UHF
(receive position) and emergency UHF (receive and transmit position). In the RCV position, 28 V
are supplied from the No. 1 emergency DC bus to the emergency UHF. When the switch is in the
RCV/XMT position, 28 V are supplied from the battery bus.

Volume control knob
The volume control knob adjusts audio level.

## Source page 60

AN/ AIC-18 interphone
The interphone system is powered by the No. 1 emergency DC bus. If the No. 1 emergency DC
bus fails, it will be supplied by the No. 1 battery bus.

The interphone provides amplification of all transmitted and received audio signals and
communication between the pilot and ground crew. The interphone is connected to the aircraft
through a jack in the external power receptacle. The pilot can receive communications from the
ground crew when the AN/ARC-552 radio is operating and his headset is connected. To transmit
to the ground crew, the pilot must depress and hold the interphone button located on the rear
section of the right console. The landing gear warning, missile signal tone, TACAN, and UHF radio
are connected to the interphone system.


 1
                                                     1 TONE BUTTON
 2                                                   2 MANUAL FREQUENCY SELECTOR KNOBS
                                                     3 PRESET CHANNEL SELECTOR
                                                 4
                                                     4 VOLUME CONTROL KNOB
 3                                               5   5 FUNCTION SWITCH


       Figure 3-17-1 UHF Radio Control Panel
                                                 2
                                                     1 CHANNEL SELECT SWITCH
 1                                                   2 VOLUME CONTROL KNOB
                                                 3   3 RCV-RCV/XMT SWITCH


     Figure 3-17-2 Emergency UHF Radio Control
                       Panel



                                                     Figure 3-17-3 Interphone Ground Crew Button




     3.18 IFF (IDENTIFICATION FRIEND OR FOE)
     Description
The STR700 transponder permits the identification, friend or foe, of an aircraft, using codified
answers. The interrogation is chosen from modes 1, 2, 3/A, C and 4.

The system receives power from the No. 1 emergency DC bus and from the emergency AC bus.

A basic IFF implementation is always on by default in DCS, it detects the coalition of each aircraft
in the mission.

## Source page 61

Controls
                                                6
 1                                                   1 MODE 4 REPLY INDICATOR LIGHT
                                                7    2 MODE 4 FUNCTION KNOB
 2                                              8    3 MODE 4 SELECTOR SWITCH
                                                     4 MODE 4 MONITOR SWITCH
 3                                              9    5 MODE 1, 2 AND 3/A CODE SELECTORS
                                                     6 TEST LIGHT
 4                                              10
                                                     7 POSITION IDENTIFICATION SWITCH
                                                     8 MASTER FUNCTION SELECTOR KNOB
 5                                                   9 MODE (M1 – MC) SELECTOR SWITCHES
                                                     10 FUNCTION SWITCH

                   Figure 3-18-1 IFF


     3.19 TACAN
     Description
The TACAN (Tactical Air Navigation System) provides distance and bearing from a ground station
within a line-of-sight distance of up to 292 NM, depending on aircraft altitude and terrain relief.
It receives power from the No. 1 emergency DC bus, the No. 2 AC bus and the secondary fixed-
frequency AC bus.



     Controls
Function selector switch
     -   OFF: Equipment deenergized.
     -   STBY: Equipment in standby and ready to use after a warmup of 90 seconds.
     -   REC: The receiver is operative and bearing information is available.
     -   T/R SHORT: Bearing and distance available up to 75 NM.
     -   T/R NORM: Bearing and distance available up to 292 NM.

Volume control knob
This knob adjusts identification audio level.

Channel selector
126 channels may be selected using the outer knob to select hundreds and tens (digits 100-120)
and the inner knob to select units (digits 0-9).



                                                2    1 CHANNEL SELECTOR
 1                                                   2 FUNCTION SELECTOR SWITCH
                                                3    3 VOLUME CONTROL KNOB


                   Figure 3-19-1 IFF

## Source page 62

3.20 AIR DATA COMPUTER
    Description
The air data computer consists basically of a transducer and computer units. The system utilizes
28 V from the primary DC bus and 115 V, 400 Hz, single phase AC power from the secondary
fixed-frequency AC bus. Input information in the form of angle of attack, pitot pressure, static
pressure, and total temperature are converted to electrical signals of air density ratio, angle of
attack, impact pressure, Mach number, pressure altitude, total pressure, and true airspeed. They
are then automatically supplied to the equipment as follows:

                      Signal                                          Equipment
 Impact pressure
 Mach number                                      Autopilot
 Pressure altitude
 Air density ratio
 Angle of attack
 Mach number                                      Radar
 Pressure altitude
 True airspeed
 Pressure altitude
                                                  In-range computer
 Total pressure
 Pressure altitude                                INS
 Impact pressure
                                                  Landing gear warning
 Pressure altitude
 True airspeed Navigation Computer                Navigation computer


    3.21 C-2G DIRECTIONAL GYRO SYSTEM
    Description
The C-2G directional gyro system provides stabilized magnetic heading to the position and
homing indicator and is used as a secondary backup system for the INS. The system consists of a
gyro-amplifier, a compass control panel, a power converter, and a flux valve. It is powered by the
primary fixed-frequency AC bus.



    Controls
DG-MAG Switch
The DG/ MAG switch selects the mode of operation of the directional indicator system.

    -    MAG: The system operates as a normal slaved gyro magnetic compass, and the
         directional indicator responds accordingly.
    -    DG: The compass operates as a directional gyro. This mode is intended for polar regions
         operations, where the earth’s magnetic field makes the slaved gyro-magnetic compass
         highly unreliable.


Annunciator
This annunciator operates in the MAG mode, indicating if the heading output and the sensed
direction of the flux valve are the same. When both values coincide, the annunciator’s white bar
centers, indicating system synchronization. Any discrepancy causes it to move toward the dot (•)

## Source page 63

or cross (+) markings, depending on the direction of misalignment. This fluctuation is normal and
indicates proper compass system operation.

Synchronizing knob
The knob provides manual synchronization in MAG mode by turning it in the direction indicated
by the panel arrow, according to the annunciator’s misalignment. When the white bar moves
toward the dot, the knob must be turned counterclockwise toward the adjacent dot marking. In
DG mode, the knob allows arbitrary rotation of the heading output.

            1              2           3

                                                    1 ANNUNCIATOR
                                                    2 DG-MAG SWITCH
                                                    3 SYNCHRONIZING KNOB

     Figure 3-21-1 C-2G Compass Control Panel


    3.22 INS
    Description
The INS (Inertial Navigation System) is an autonomous system that operates without emission of
electro-magnetic radiation. The system consists of a platform (with three gyroscopes, three
accelerometers, and three servomotors), and adapter and a computer to provide aircraft’s
attitude and position.

The principle of operation consists in measuring the aircraft acceleration, integrating that signal
to get its velocity and integrating the latter in turn to get the distance travelled by said aircraft.

To get all this, is needed a stable and horizontal platform (that is, constantly perpendicular to the
aircraft current position in relation to the Earth) and to know the initial position.

The INS platform incorporates three orthogonal gyroscopes and three orthogonal
accelerometers, that means, perpendicular to each other, in the three-coordinate axis. It also
incorporates three orthogonal servomotors that stabilize the platform according to the feedback
signal from the gyroscopes.

The INS is able to know by itself the latitude it is at, since it detects the vertical and horizontal
components of the earth rotation vector. Nevertheless, it can’t know the longitude; therefore,
in order to align the INS once it is switched on, it needs to be fed with the initial position.

The system is fed by the primary fixed frequency AC bus, the No. 1 primary AC bus and the No.
1 emergency DC bus. Cooling air is supplied by the electronics compartment air conditioning and
pressurization system. A self-contained heating system maintains the components at operating
temperatures. The system, during the first part of the alignment, receives inputs of pressure
altitude from the air data computer, magnetic heading from the flux valve and grivation (grid
variation) from the PHI navigator. The system provides outputs to the following equipment:

## Source page 64

Output                                         Equipmet
 X and Y position grid heading                    PHI navigator
 Grid heading, pitch and roll                     AFCS
 Roll                                             Optical sight
                                                  Radar
 Pitch and roll
                                                  Attitude indicator


    INS control panel
Mode selector switch
    -    OFF: This position deenergizes the INS and the attitude indicator
    -    STBY: The system is energized. An amber HEAT light illuminates until the system is at
         operating temperature.
    -    ALIGN: Alignment starts and is accomplished automatically in two pashes (course and
         fine align). Course alignment takes 1 minute and fine alignment take 1minute and 15
         seconds. After that fine leveling, the green mode light illuminates steady indicating the
         start of gyro-compassing. When the alignment is complete the mode light flashes
         indicating that the system is ready for operation in NAV mode.
    -    NAV: In this mode the INS provides the outputs listed in the chart above.
    -    COMP ONLY: The INS is deenergized. The CAUTION light and the INERTIAL NAV FAULT
         warning light illuminate and the OFF flap appears in the attitude indicator. Magnetic
         heading from the C-2G is supplied to the PHI.

Mode light
This light is off in all modes except in ALIGN mode, in which is off for the first 2 minutes and 15
seconds and then illuminates steady, indicating that the system has aligned in pitch and roll and
is fine aligning in azimuth. The light will start flashing when the INS is ready for accurate
navigation.

Heat light
The amber heat light illuminates in the STBY or ALIGN modes if the system is below operating
temperature.

Inertial navigation fault warning light
This light illuminates in case of INS fault.


    Align control panel
The initial X and Y set knobs in this panel are used to set the initial aircraft X and Y position
coordinates, indicated in degrees, minutes and tenths of minutes.

## Source page 65

1                                   2


                                                     1 MODE LIGHT
                                                     2 HEAT LIGHT
                                             3
                                                     3 MODE SELECTOR SWITCH




             Figure 3-22-1 INS Control Panel



                                                     1 INITIAL X SET KNOB
                                                 3   2 INITIAL Y SET KNOB
                                                     3 ALIGN CONTROL PANEL COVER

 1

          Figure 3-22-2 Align Control Panel


     3.23 VG-TAS SELECTOR AND GROUND SPEED ERROR INDICATOR
     Description
The VG-TAS selector permits selection of the desired ground speed (VG) or true air speed (TAS)
during flight. The selectable speeds are: 390, 450, 510, 529, 562, and 596 knots.

The ground speed error indicator shows, within 1 NM, the difference between the selected and
the true ground speed, in a scale from 0 to ± 50 kts from the selected speed.



                                                 2   1 VG-TAS SELECTOR KNOB
 1                                                   2 VG-TAS SELECTOR SWITCH

             Figure 3-23-1 VG-TAS Selector




                                                     Figure 3-23-2 Ground Speed Error Indicator

## Source page 66

3.24 PHI NAVIGATION SYSTEM
    Description
The PHI is an autonomous navigation system that consists of a Position Homing Indicator (PHI),
a PHI navigation control panel, and a computer that uses automatic dead reckoning to perform
navigational calculations, based on data obtained from other aircraft’s avionics equipment. The
PHI navigates on a cartesian coordinate grid map. East-West distances are measured in terms of
X and North-South distances in terms of Y. By knowing the X and Y position of the aircraft on the
grid, the computer determines the range and bearing to the selected destination point and
display it continuously within a 999 NM radius from the home base, provided the distance
between the aircraft and the selected station does not exceed 999 nautical miles. The system
incorporates a station selector unit in which the X and Y grid components of 12 reference points
may be inserted.

The PHI system gets inputs of TAS (True Air Speed) from the air data computer, bearing and
distance information from the TACAN, grid heading and X - Y distance information from the
inertial navigator, and magnetic heading from the C-2G compass system. Electrical power is
supplied from the primary and secondary fixed-frequency AC buses and No. 1 emergency DC
bus.

The system is maintained at the required temperature and altitude environmental conditions by
the electronics compartment air conditioning and pressurization system.



    Position Homing Indicator (PHI)
The PHI continuously presents grid heading, magnetic heading, station bearing, and distance to
the predetermined point selected on the station selector or to the station selected on the TACAN
control panel.


Indicators
Rotating azimuth card
Grid heading, magnetic heading, and station bearing are read in the card, which is stabilized by
inertial navigator azimuth outputs in the IN, TCN and TCN APP modes. If the inertial navigator
fault light illuminates and the attitude indicator off flag appears, the azimuth card will be driven
by the C-2G compass system. The azimuth card is stabilized by the C-2G compass system
whenever the DR or DR SET modes are selected.

Lubber line
This fixed line indicates magnetic heading of the aircraft whenever the azimuth card is driven by
the C-2G system. In normal operations, magnetic heading is indicated only if the grivation is
correctly set.

Grivation index
The grivation (grid variation) index indicates the grid heading of the aircraft when the azimuth
card is driven by the inertial navigator azimuth outputs. When the card is driven by C2G compass
system, grid heading is indicated only if the grivation is correctly set.
The grivation index can be rotated 40 degrees to either side of the lubber line.

## Source page 67

The angular difference between the grivation index and the lubber line is the difference between
magnetic heading and grid heading. When the bearing pointer is aligned with the grivation index,
the aircraft is on a homing course toward the selected station.
Grivation is measured as the angular difference between magnetic north and grid north. At the
reference meridian true north and grid north coincide.

Bearing pointer
The bearing pointer indicates bearing of the waypoint selected on the PHI control panel or
a selected TACAN beacon. It indicates magnetic grid bearing modified by PHI grivation
setting in DR and DR SET modes, while in TCN APP mode, it indicates magnetic bearing.


Fixed indexes
Four fixed indexes are provided at 45 and 90 degrees either side of the lubber line to
facilitate interpretation of the bearing pointer indication.


Range counter
Indicates distance to the station from 0 to 999 NM.


Grivation scale index pointer
Indicates grivation on the east/west grivation scale.


East/west grivation scale
This scale is calibrated in units of 2 from 0 to 40 indicating east grivation or west grivation.


Controls
Distance set knob
Pressing and rotating this knob permits to insert distance correction if it has been determined
that the system is in error after obtaining a fix. It also enables to insert correct range for the
computer before takeoff. The mode selector switch must be in DR SET or IN SET.


Bearing set knob
This knob is used to select the correct bearing information to be programmed by the computer.
To insert bearing correction in flight the distance set knob must first be pressed and then the
bearing set knob rotated to set the bearing, and the mode selector switch must be in DR SET or
IN SET.


Grivation set knob
This knob permits to set grivation on the PHI system indicator.

## Source page 68

Mode selector switch

    -    DR (Dead Reckoning): Used when the DR computer outputs are desired or in case of
         inertial navigator failure. The system uses manually set wind information, magnetic
         heading, true airspeed, and position memory to compute continuous indication of
         bearing and distance.
    -    DR SET (Dead Reckoning Set): This position must be selected before the distance set
         knob and bearing set knob can be used to correct distance and bearing settings as
         presented by the DR mode of operation.
    -    N (Inertial): Selects the primary mode of operation. The PHI computer gets position
         update information from the INS and continuously computes bearing and distance.
    -    IN SET (Inertial Set): This position must be selected before the distance and bearing set
         knobs can be used to correct distance and bearing setting as presented by the N mode
         of operation.
    -    TCN (TACAN): This position selects the TACAN mode of operation, displaying distance
         and bearing to the selected TACAN station.
    -    TCN APP (TACAN APPROACH): Not adequate indications. Not to be used.



    PHI navigation control panel
Station selector dial
This dial is used to select one of the 12 stations, which is indicated in a window in the knob.


Wind direction card
This card is a fixed azimuth ring calibrated in increments of 5 degrees from 0° to 360°.


Wind direction index
This movable index, that rotates around the wind direction card, indicates the wind direction
which is fed into the dead reckoning computer.


W/D Set Knob
Pushing and rotating the wind direction knob positions the movable wind index to set wind grid
direction.


W/S counter
The wind speed counter displays the wind speed that is fed into the DR computer, in a range
between 0 and 200 kts.


W/S set knob
Pushing and rotating this knob sets the wind speed on the wind speed counter.

## Source page 69

Mode sequence indicator light
This green light illuminates during a computer reset cycle.

Station selector unit release button
When pressed, releases the station selector unit to change it with another 12 waypoints unit.


Station storage unit
The station storage unit contains 12 preselected stations, which are selected with the station
selector dial.

         1            2    3          4

                                                        1 MODE SELECTOR SWITCH
                                                        2 LUBBER LINE
                                                        3 GRIVATION INDEX
                                                   5    4 GRIVATION SET KNOB
 12                                                     5 BEARING POINTER
 11                                                     6 RANGE COUNTER
                                                        7 BEARING SET KNOB
                                                6
                                                        8 EAST/WEST GRIVATION SCALE
                                                        9 GRIVATION SCALE INDEX POINTER
                                                        10 DISTANCE SET KNOB
 10                                             7
                                                        11 FIXED INDEXES
                                                        12 ROTATING AZIMUTH CARD
                          9       8
     Figure 3-24-1 Position Homing Indicator (PHI)

 1                                                 2    1 STATION SELECTOR DIAL
                                                        2 STATION STORAGE UNIT
                                                   3    3 WIND DIRECTION INDEX
 9                                                      4 W/S COUNTER
 8                                                 4    5 W/D SET KNOB
                                                        6 WIND DIRECTION CARD
                                                   5    7 MODE SEQUENCE INDICATOR LIGHT
 7                                                      8 W/S SET KNOB
                                                        9 STATION SELECTOR UNIT RELEASE BUTTON
 6

      Figure 3-24-2 PHI Navigation Control Panel




      3.25 AUTOPILOT
      Description
The autopilot provides modes for holding pitch and roll attitudes, altitude, Mach number,
heading, navigation and rate of turn. Inputs are obtained from the Air Data Computer, TACAN,
rate gyros, accelerometers, and INS. The system receives AC power from the secondary fixed
frequency bus and DC power from the DC primary bus.

The autopilot will disengage in these cases:

## Source page 70

-    Loss of electrical power.
    -    Loss of No. 1 or No. 2 hydraulic system pressure. (Loss of No. 2 system renders fixed
         frequency generator inoperative).
    -    Placing the yaw, roll or pitch stability augmenter switches OFF.
    -    APC kicker operation.
    -    Inertial navigation fault signal.
    -    Operation of stick grip trim button or auxiliary trim control.
    -    Operation of damper fail safe circuitry.
    -    Operation of stick emergency disconnect switch.
    -    Placing autopilot engage switch to OFF.
    -    Limiter disengagement.

Exerting a force of approximately 2.5 lb on the control stick in either pitch or roll will allow control
stick steering (CCS), while a force of 5 to 8 lb in pitch will disengage altitude hold or Mach hold,
and in roll will disengage NAV mode or standard turn.

The autopilot will maintain current roll or pitch attitude if the attitude is within approximately ±
66 degrees of pitch and within 7 to 66 degrees of bank angle.

Following a CSS maneuver, the autopilot will maintain the attitude at the time control stick forces
were removed if this attitude is within the above limits.



    Controls
Engage Switch
This switch, spring loaded to OFF, is held in the ENGAGE position if the autopilot is on, and will
return to OFF if, for any reason, the autopilot cannot assume smooth control of the aircraft. If
the autopilot is engaged while in a bank of less than 7°, it will roll the aircraft to a wings level
attitude and heading hold will engage.


Altitude hold switch
The aircraft will maintain the altitude existing at the time the switch is placed at ALTITUDE HOLD.
Rate of climb or descent should be of 5,000 fpm or less for a satisfactory control.


Mach hold switch
The aircraft will maintain the Mach number existing at the time the switch is placed in MACH
HOLD by controlling the pitch attitude. Engagement of the altitude hold mode will override it,
and it cannot be engaged if altitude hold is on.


Heading switch
This switch has two positions, HOLD and NAV. It is spring-loaded to the HOLD position and
solenoid held in the NAV position.
    - HOLD: The autopilot will maintain the aircraft at its existing heading.
    - NAV: the autopilot uses outputs from the PHI indicator which is driven by the TACAN or
        the INS. When within 10 miles of destination if using INS, or the zone of confusion if

## Source page 71

using TACAN, the navigation mode will automatically disengage and the autopilot will
         revert to heading hold.

Standard turn switch
This three positions switch (LEFT, OFF and RIGHT) and labeled TURN, is used to engage the
standard turn mode, producing left or right turning maneuvers at a bank angle which will not
exceed 48 degrees or slightly less than that required to operate the stick shaker, whichever is
less, except that the bank angle will never be limited to less than 15 degrees. It is solenoid-held
in the LEFT or RIGHT positions, and in the OFF position will cause the aircraft to roll to wings level
and heading hold will engage.

Emergency disengage switch
An emergency disengage switch is provided on the control stick.



      Indicators
Pitch trim indicator
The pitch trim indicator shows the trim condition of the aircraft when it is being controlled by
the autopilot. It provides an indication of control stick position with respect to stick rigged
neutral.


Autopilot disengage light
This light on the warning light panel illuminates whenever the autopilot disengages by any means
other than by use of the stick emergency disengage switch or the engage switch on the autopilot
control panel.


                                                2

  1                                             3    1 ENGAGE SWITCH
                                                     2 ALTITUDE HOLD SWITCH
                                                     3 MACH HOLD SWITCH
                                                     4 HEADING SWITCH
  5                                             4
                                                     5 STANDARD TURN SWITCH



        Figure 3-25-1 Autopilot Control Panel



                                                     Figure 3-25-2 Autopilot Disengage Light

## Source page 72

3.26 LIGHTING
    Description
Exterior lighting consists of landing and taxi, navigation and rotating beacon lights. Landing lights
are powered by the No. 2 AC bus, while navigation and beacon lights are powered by the primary
DC bus.

The interior lighting includes instrument lights, console panel lights, console floodlights,
thunderstorm lights, and spotlights. Power is provided by the No. 2 AC bus.




   1


                                                     1 INTERIOR INSTRUMENT LIGHT KNOB
                                                2    2 INTERIOR CONSOLE LIGHT KNOB
                                                     3 EXTERIOR LIGHTS DIM-BRIGHT SWITCH
                                                     4 ANTICOLLISION LIGHTS SWITCH
   6                                            3
                                                     5 STANDARD TURN SWITCH
                                                     6 EXTERIOR LIGHTS STEADY-OFF-FLASH SWITCH

   5                                            4




         Figure 3-26-1 Lighting Control Panel




        Figure 3-26-2 Landing and Taxi Light                    Figure 3-26-3 Map Light


    3.27 OXYGEN SYSTEM
    Description
A liquid oxygen system is used to supply oxygen.

## Source page 73

Controls
Emergency lever
The red emergency lever should be in the NORMAL position at all times, unless an oxygen
pressure increase is desired. The EMERGENCY position provides continuous positive pressure to
the mask. When held at TEST, oxygen at positive pressure is provided to test the mask.


Diluter lever
The white diluter lever should be at NORMAL, for normal oxygen use, or at the 100% position
for emergency oxygen use.


Supply lever
The green supply lever is used to shut-off the supply of oxygen.



       Indicators
Pressure gage and flow indicator
The pressure gage shows oxygen system pressure. The flow indicator is a blinker that shows black
and white alternately during the breathing cycle.


Oxygen quantity gage
This gage measures the quantity of liquid oxygen in liters from 0 to 5.


                                                  1 FLOW INDICATOR
   1                                        2     2 PRESSURE GAGE
                                                  3 SUPPLY LEVER
   5                                        3     4 DILUTER LEVER
                                                  5 EMERGENCY LEVER
                         4
             Figure 3-27-1 Oxygen Panel



                                                  Figure 3-27-2 Oxygen Quantity Gage




       3.28 ARMAMENT
       Description
The armament of the F-104 consists of a 20 mm gun, Sidewinder missiles, 70 mm FFAR
rockets, UAR rocket, and conventional bombs.

## Source page 74

The M-61 20 mm Gatling machine gun, located in the lower left side of the forward fuselage, is
capable of firing its 725 rounds at rates in excess of 4000 rounds per minute and its motor is
powered by the No. 1 secondary AC bus and the No. 2 AC bus.

The Sidewinder passive, infrared-homing missiles can be loaded in the wing tip, underwing
pylons and fuselage centerline station.

The rockets can be loaded in the underwing pylons, and bombs in the underwing pylons and
fuselage centerline station.



    Armament control panel
Armament mode selector switch
This switch has three positions: MISSILE, GUN and ROCKET. It provides individual selection of
forward-firing weapons.

External stores selector buttons and indicator lights
Each of these buttons permit individual selection for release of the particular store at its location.

When a button is pushed in a green light within the button illuminates to indicate that the
corresponding external store is armed and ready for release. The button will pop out and the
indicator light will extinguish when the weapon is released. The buttons may be manually pulled
out to disarm the corresponding store. If there is no external store on the station represented by
the button, the button will not remain in when pressed and the indicator will not illuminate. In
the case of rockets, the light does not extinguish after all rockets in the pod are fired, except
when the pod is jettisoned.


Forward firing master arming switch
This three-position guarded switch energizes the missiles, gun, rockets and camera in the ARMT
& CAM position, energizes the camera only in the CAM position, and deenergizes all circuits in
the OFF position.


Missile signal volume control
This knob controls the volume of the missile tone.


Bomb release switch
In MANUAL RELEASE the bombs drop as selected when the bomb button is depressed
momentarily. In AUTO RELEASE The dual timer bombing System is energized.


Bomb arming switch
This switch is used to arm the bomb fuze, it is placed in NOSE & TAIL or TAIL ONLY depending
upon where the bomb fuze is. In SAFE the bomb fuze is unarmed.

## Source page 75

Ammunition rounds counter
This counter indicates the number of rounds remaining after firing the M-61 gun, in units of 5
from 0 to 995.


Ammunition rounds counter reset switch
This switch is used to set in the ammunition rounds counter the number of rounds carried. The
FAST position operates the rounds counter at a rate of 50 rounds per second. Each time the
switch is placed to SLOW the counter reading changes 5 rounds.


Optical sight switch
This switch turns on or off the optical sight. When it is in the NORM position and the sight is
uncaged, the sight reticle is illuminated and the reticle position is determined by the position of
the armament mode selector switch and by the armament control computer after lock-on. When
it is in the MANUAL position, the sight reticle depression can be manually set with the manual
reticle depression control knob.


Manual reticle depression control indicator
This indicator shows the manually selected depression of the reticle from the MSL to 172 mil
(milliradians) below the ADL (Aircraft Datum Line) in increments of 4 mil.


Manual reticle depression control knob
This knob permits manual control of the sight reticle position. The reticle can be raised to the
missile reference line (MRL), 175 mil (1 degree) above the ADL, or lowered to 172 mil below the
ADL. The optical sight must be uncaged in the MANUAL position and radar on in order to
manually adjust the reticle position.


Mechanical cage knob
This knob permits to cage the optical sight reticle to the ADL. It is used when the sight is not in
use to protect the sight servos, and when the sight malfunctions. Rotating the knob clockwise
cages the sight reticle.


Optical sight reticle light control knob
This knob is used to adjust the brightness of the optical sight reticle light.


Infrared sight switch
This switch energizes the IR detection and tracking system.


Infrared brightness control knob
This knob adjusts the brightness of the IR sight.

## Source page 76

Special weapons selector panel
Drop lock switch
This guarded two-position switch is used to arm the release circuits of the stores carried on the
centerline bomb rack.


Special weapons emergency jettison button
This button is provided to jettison the bombs on the centerline bomb rack and also the
centerline-mounted missiles. The drop lock switch must be in the READY position.


External stores rotary selector switch
This switch permits selection of the UAR rocket launch, droppable stores, and selective release
of other stores. The positions and functions are:

    -    SPL STORES: selects stores on the lower fuselage.
    -    SAFE: disarms the circuits.
    -    PYLON BOMBS: selects pylon bomb stores.
    -    PYLON TANKS: selects pylon tank and sidewinder stores.
    -    TIP STORES: selects wing-tip stores.
    -    UAR: selects UAR rocket launching.


Bomb TOSS selector switch
This two-position switch (HI TOSS and LOW TOSS) provides fuzing of special stores.



    Special store monitor panel
Selector switch
The mechanically locked selector switch is placarded OFF, SAFE, GND, and AIR. In any position
other than OFF, it supplies the special store with power from the No. 1 emergency DC bus. Upon
release, the special store detonates in the air, upon ground contact, or is dropped safe,
depending on the selected position. With the lock set to SGA, the selector can be operated
between AIR, GND, and SAFE; with the lock set to OS, it can only be operated between OFF and
SAFE.


Lamp test switch
The lamp test switch is used to check WARNING light.


Warning light
The WARNING light illuminates upon detection of a special store malfunction. If the malfunction-
detection circuitry is operative, pressing the WARNING light causes it to illuminate.

## Source page 77

Control stick armament controls
Trigger switch
The trigger switch fires the selected and armed forward-firing weapons (M-61 gun, Sidewinders,
2.75-inch FFAR rockets, and UAR rocket) and energizes the camera. It has two detents. With the
forward-firing master armament switch in CAM, the camera (not implemented in this simulation)
operates at either detent. With the switch in ARM & CAM, the first detent operates the camera
only, while the second fires the selected forward-firing weapons and operates the camera
simultaneously.


Droppable stores release button (bomb button)
The bomb button releases all selected and armed droppable stores (bombs, fuel tanks, special
stores, etc.). For dual-timer bombing, with the bomb release switch in AUTO RELEASE, the button
must be held depressed until release occurs. When carrying centerline or pylon bombs without
using the dual-timer bombing system, the switch must be in MANUAL RELEASE, allowing the
selected stores to release upon momentary depression of the bomb button.

    Other controls and indicators
Gun firing override ground test switch
A ground test switch permits gun firing with the aircraft on the ground. To fire, the switch must
be held in NORMAL PURGE (engine running) or EXTERNAL PURGE (engine off), against its spring-
loaded NEUTRAL position, while depressing the trigger switch.


Camera shutter selector switch
The camera shutter may be adjusted placing this switch to the bright (B), hazy (H), or dull (D)
positions. The camera is not implemented in this simulation.


Rocket select switch
This switch selects automatic or manual firing of the 2.75-inch FFAR rockets. In AUTO, the
armament control computer controls rocket firing after trigger activation; in MANUAL, the
computer is bypassed and the rockets fire immediately when the trigger is pressed. Normally,
AUTO (not implemented in this simulation) is used for radar-assisted air-to-air attacks, while
MANUAL is used for air-to-ground attacks with the manually adjusted optical sight display.


Bomb release light
Located to the right of the optical sight, the bomb release light indicates weapon release by
extinguishing at the end of a maneuver.


Dual timer
The dual timer installation comprises a run-in timer and a release timer. For missions using this
system, the attack maneuver must be fully programmed, as accuracy depends on the calculated
timer settings and the pilot's ability to fly the programmed maneuver.

## Source page 78

The run-in timer is preset to the calculated time required to fly from the selected initial point to
the planned pullup point. Upon completion of its cycle, the optical sight reticle extinguishes, the
bomb release light illuminates, and the pilot initiates the pullup maneuver. The release timer
starts automatically at this point and is preset to release the weapon at the calculated point
during the programmed pullup to hit the target. Upon completion of its cycle, the optical sight
reticle illuminates, the bomb release light extinguishes, and the weapon is released.

Dual timer operation is initiated by pressing the bomb button. If the pilot aborts the attack,
releasing the button prevents weapon release and automatically recycles the timers to the set-
in time. The system operates only with the bomb release switch in AUTO RELEASE.


Audio Warning Signal
The pilot also receives an audio warning signal in the headset, generated by the bombing
computer and controlled by the run-in and release timers. The signal starts one second before
the run-in timer expires and stops one second before the release timer expires.



    Dual timer panel
Run-in and release timers
Each timer can be set from 0.1 to 30.0 seconds in 0.1 second increments.


Extra run-in timer
Identical to the existing timer, the extra run-in timer extends the run-in time from 30 to 60
seconds. A switch placarded EXTRA TIMER, located on the right forward panel, enables or
disables its operation.


Power-on light
The power-on light indicates when the timers are energized and ready for operation. The dual
timers receive power when the bomb release switch is set to AUTO RELEASE.



    Emergency Release
Emergency release of all external stores, except the pylon racks, centerline stores, and fuselage
mounted missiles, is provided by the external stores jettison button on the left forward panel.

Emergency release of centerline bombs, and special stores is provided by the emergency jettison
button located on the weapons selector panel, the button will also jettison centerline-mounted
missiles.

The guarded pylon jettison switch is the only way to jettison the pylon racks when desired. It is
powered by the No. 2 battery bus.

## Source page 79

Optical sight
The optical sight consists of an optical display sight (sighthead), servoamplifier, armament
control computer, missile in-range computer, and missile in-range computer accelerometer. In
gun mode, it provides director-type steering after lock-on, as well as visual aiming and range
references for rapid, accurate assessment of the aircraft's armament position relative to the
target. It also indicates radar lock-on, maximum firing range (the range at which the selected
armament mode becomes effective), minimum firing range, and rate of closure. The system
receives variable-frequency AC power from the No. 2 AC bus, fixed-frequency AC power from
the radar system, and DC power from the primary DC bus.




                            Figure 3-28-1 Optical Sight Reticle Display

## Source page 80

Figure 3-28-2 Optical Sight Gun and Missile Mode Displays

## Source page 81

Optical sight servoamplifier test button
This button is used to test the operation of the optical sight system.


Optical boresight test switch
This switch tests the angle tracking accuracy of the radar and optical sight systems in GUN mode.




                    16                                                       1

                                                                            2
                    15                                                      3

                    14                                                      4
                                                                             5
                    13

                                                                             6

                    12                                                      7


                                 11    10     9          8
                              Figure 3-28-3 Armament Control Panel
 1 OPTICAL SIGHT SWITCH                          9 MISSILE SIGNAL VOLUME CONTROL
 2 MANUAL RETICLE DEPRESSION CONTROL             10 BOMB RELEASE SWITCH
 INDICATOR                                       11 BOMB ARMING SWITCH
 3 MANUAL RETICLE DEPRESSION CONTROL KNOB 12 OPTICAL BORESIGHT TEST SWITCH
 4 MECHANICAL CAGE KNOB                          13 ARMAMENT MODE SELECTOR SWITCH
 5 OPTICAL SIGHT RETICLE LIGHT CONTROL KNOB      14 EXTERNAL STORES SELECTOR BUTTONS AND
 6 INFRARED BRIGHTNESS CONTROL KNOB              INDICATOR LIGHTS
 7 INFRARED SIGHT SWITCH                         15 AMMUNITION ROUNDS COUNTER
 8 FORWARD FIRING MASTER ARMING SWITCH           16 AMMUNITION ROUNDS COUNTER RESET
                                                 SWITCH

## Source page 82

1 EXTERNAL STORES ROTARY SELECTOR
                                                         SWITCH
                                                    1    2 BOMB TOSS SELECTOR SWITCH
 4
                                                         3 SPECIAL WEAPONS EMERGENCY JETTISON
                                                    2    BUTTON
 3                                                       4 DROP LOCK SWITCH

     Figure 3-28-4 Special Weapons Selector Panel


 4
                                                         1 SELECTOR SWITCH
                                                         2 SELECTOR SWITCH LOCK
                                                    1    3 LAMP TEST SWITCH
                                                         4 WARNING LIGHT
 3
                                                    2

       Figure 3-28-5 Special Store Monitor Panel


                                                         Figure 3-28-6 Gun Firing Override Ground Test
                                                         Switch




                                                         Figure 3-28-7 Camera Shutter Selector Switch




                                                         Figure 3-28-8 Rocket Select Switch




                                                         Figure 3-28-9 Bomb Release Light

## Source page 83

1 RUN-IN TIMER KNOB
 3                                              1    2 POWER-ON LIGHT
                                                     3 RELEASE TIMER KNOB

                                                2

            Figure 3-28-10 Dual Timer Panel




                                                     Figure 3-28-11 Extra Run-In Timer




                                                     Figure 3-28-12 Emergency Jettison Button




                                                     Figure 3-28-13 Optical Sight Servoamplifier Test
                                                     Button




                                                     Figure 3-28-14 Pylon Jettison Switch




     3.29 RADAR
     Description
The F-104 is equipped with the APG 502 radar (NASARR, North American Search And Range
Radar).

It provides air-to-air search and tracking for gun attacks, ground mapping for navigation and blind
bombing, and air-to-ground ranging. The radar uses the vertical reference of the inertial
navigator to stabilize the antenna in roll and pitch and to draw the artificial horizon on the radar
indicator.

The antenna sweeps a single bar of ±45° in azimuth. Its elevation (tilt) can be set between -40°
and +40°

## Source page 84

Radar functions

    •    AIR-AIR (A/A)
             o search, in a PPI sector display of 10, 20 or 40 NM
             o acquisition, visual (automatic lock on a target in the aircraft axis out to about
                4,000 m) or blind (manual lock at any azimuth and elevation, up to 20 NM)
             o track, with a steering display for a pursuit curve gun attack
    •    GROUND MAP PENCIL (GMP) and GROUND MAP SPOILED (GMS)
             o PPI map of the terrain ahead of the aircraft, with range and azimuth cursors for
                blind bombing
    •    AIR-GROUND RANGING (A/G)
             o slant range to the ground along the aircraft axis
    •    GROUND MAP EMERGENCY (GME)
             o Degraded ground mapping mode without any stabilization
    •    GROUND CONTROL (GCG)
             o not implemented, this mode displays radio transmitted GCI information




    Cockpit controls
Radar control panel
It is located on the left console, aft of the throttle.

              Control                                              Function
                                  Powers the radar and selects the function: OFF, STBY, GCG, A/A, GMP,
MODE SELECT switch
                                  GMS, A/G
RANGE SWEEP switch                Selects the range represented by the sweep: 40, 20 or 10 NM
                                  In detent: visual acquisition in A/A, slant range display in ground map.
                                  Out of detent: positions the range gate marker (0 to 20 NM) in A/A,
ALT SET / RANGE GATE control
                                  sets the aircraft altitude (0 to 5,000 m) for the ground range display in
                                  GMP and GMS
ANT TILT control                  Sets the antenna elevation, from -40° (fully down) to +40° (fully up)
IF GAIN control                   Receiver gain, over a 40 dB range
                                  Sets the clearance plane height shown on the drum. Not installed,
CL PL SET switch
                                  CM and TA are not implemented in this aircraft variant
                                  TT is not active on this variant. The radar always uses single target
TT / ST switch
                                  track (ST)
                                  Sets the range cursor slant range, 0 to 40,000 ft. The value is shown
RANGE CURSOR control
                                  on the digital drum in hundreds of feet
                                  Sets the azimuth cursor offset, 0 to 40,000 ft, shown on the digital
AZIMUTH CURSOR control
                                  drum
OFFSET switch                     Places the azimuth cursor LEFT, CTR or RIGHT of the aircraft track

## Source page 85

Radar scope
        Control                                                 Function
MEMORY                     Persistence of the display. Fully clockwise gives the longest persistence
ERASE / INTENSITY          Brightness of the video. Keep fully clockwise when not used
                           Brightness of all symbols: range and azimuth cursors, artificial horizon, track
CURSOR
                           symbols
VIDEO PED                  Video pedestal. Raises the black level until the range sweep becomes visible
HOR LINE CTR               Moves the artificial horizon up or down by up to 10° of pitch
                           In A/A search, removes weak returns and extended echoes (ground, sea,
Clutter removal switch
                           weather), leaving point targets
Red filter                 Removable red filter in front of the scope


Action/reject button
It is located on the control stick grip. In A/A it starts the acquisition, or returns the radar to search
(see AIR-AIR).


Antenna tilt indicator
It is located on the lower right instrument panel and shows the actual antenna elevation in all
modes except OFF. The needle stays at zero when the radar is off.

## Source page 86

13                                                                                      1




                                                                                         2




                                                                                         3
 12


                                                                                         4
 11


 10
                                                                                         5


                                                                                         6




                  9               8                      7
                               Figure 3-29-1 Radar Indicator
 1 ATTACK LIGHT                                8 HORIZON LINE CENTER DIAL
 2 RADAR SCREEN                                9 CLUTTER ELIMINATION SWITCH
 3 TIME-TO-GO - MINUTE LIGHT                   10 MEMORY DIAL
 4 ERASE INTENSITY DIAL                        11 VIDEO PEDESTAL DIAL
 5 CURSOR DIAL                                 12 NIGHT VISOR RED POLAROID FILTER KNOB
 6 TRANSMITTER TUNE SWITCH                     13 COMMAND LIGHT
 7 LIGHT DIM DIAL

## Source page 87

9                                                 1 RANGE CURSOR KNOB
                                              1
                                                   2 IF GAIN THUMBWHEEL
 8
                                              2    3 OFFSET CURSOR KNOB
 7                                                 4 OFFSET SWITCH
                                              3    5 ALTITUDE SET AND RANGE GATE KNOB
 6                                                 6 MODE SELECTOR
                                                   7 TT-ST SWITCH
 5                                            4    8 ANTENNA TILT THUMBWHEEL
                                                   9 RANGE SWITCH

          Figure 3-29-2 Radar Control Panel




                                                   Figure 3-29-3 Antenna Tilt Indicator

## Source page 88

Operation

1- Getting started

The radar is energized with the MODE SELECT switch:

    •    OFF: radar power cut out.
    •    STBY: no emission. Once warm, the radar stays in standby until an operating function is
         selected.
    •    A/A, GMP, GMS, A/G: the radar transmits, provided the 3-minute warm-up is complete.
         Selecting a function earlier does no harm: the radar starts as soon as it is warm.

The radar needs 3 minutes of heating after a cold start, in STBY or any operating function. Until
the radar is warm, the antenna stays on the boresight and nothing is displayed.

NOTE: On the real aircraft, a 5 to 10 second pause in STBY is required before selecting OFF, to let
the antenna cage.

2- Adjusting the scope

The recommended sequence is:

    1. Set VIDEO PED, MEMORY, CURSOR and IF GAIN fully counter-clockwise,
       ERASE/INTENSITY fully clockwise.
    2. Select the 20 NM range and set the antenna tilt indicator to zero.
    3. Turn VIDEO PED clockwise until the range sweep can barely be seen.
    4. Increase IF GAIN until targets appear.
    5. Adjust MEMORY for the desired persistence.
    6. Turn CURSOR clockwise until the artificial horizon and the cursors appear.
    7. Adjust HOR LINE CTR so that the artificial horizon is centered in level flight.

3- Antenna tilt

The antenna elevation is set by the ANT TILT control, from -40° to +40°. The tilt is referenced to
the horizon: the antenna is stabilized in roll and pitch by the inertial navigator in every function
except GME.

4- Scanning

In A/A search and in ground map, the antenna sweeps one bar of ±45° in azimuth at about 80°/s

The radar indicator presents a PPI display: the apex at the bottom of the scope represents the
aircraft, range increases upward and the sweep line follows the antenna azimuth.

The artificial horizon is drawn as two-line segments on each side of the scope. It shows the
aircraft roll and pitch, the scope edge representing 45° pitch. It is not displayed in GME.

NOTE: On the real radar, A/A search uses a 2-bar scan, 2° below then 2° above the selected
elevation. In DCS, A/A search uses a single bar at the selected elevation.

## Source page 89

5- AIR-AIR

The A/A function locks on an airborne target and presents a steering solution for a gun attack.
Two acquisition methods are available, selected by the ALT SET / RANGE GATE control:

    •    in detent: visual acquisition, on a target in the aircraft axis
    •    out of detent: blind acquisition, on a target displayed on the scope

A. Search

The antenna sweeps ±45° in azimuth at the elevation set by ANT TILT. Echoes are displayed in
range and bearing on the PPI. The range sweep is 10, 20 or 40 NM.

The clutter eliminator switch removes returns below a threshold, and every echo longer than a
few range cells. Ground, sea and weather returns disappear while aircraft remain visible.

B. Visual acquisition

Settings:

    •    MODE SELECT: A/A
    •    ALT SET / RANGE GATE: in detent
    •    IF GAIN: as required for best contrast
    •    Range: 10 NM

The target must be visually acquired along the aircraft axis, within about 4,000 m. Press the
action/reject button.

The antenna leaves the ±45° sweep and searches a small area of 10° in azimuth and 2° in
elevation, centered on the aircraft axis. The range gate moves outward in 400 m steps, one step
per antenna pass, covering about 0 to 4,300 m, then starts again. Close ground returns are
attenuated.

The radar locks automatically on the first target found in range, usually the nearest one, once it
has been detected on two of the last three antenna passes.

C. Blind acquisition

Settings:

    •    MODE SELECT: A/A
    •    ALT SET / RANGE GATE: out of detent, the range gate marker is visible
    •    IF GAIN: as required, near maximum for distant targets
    •    Elevation and range: as required

The target must be displayed on the scope and be within 20 NM. Adjust the elevation until the
target is painted on every sweep.

Using the RANGE GATE control, place the range gate marker just below the target, closer to the
apex of the scope. The marker is the bright dot travelling along the sweep line.

## Source page 90

When the sweep approaches the target azimuth, press the action/reject button. The antenna
stops sweeping and searches an area of 10° in azimuth and 2° in elevation, centered within 5° of
the azimuth where the button was pressed (limited to ±40°) and on the elevation set by ANT
TILT.

Move the range gate marker over the target. The radar locks when the target is within about 500
m of the marker on two antenna passes.

In acquisition, pressing the action/reject button again returns the radar to search.

D. Track

Once locked, the antenna tracks the target in azimuth, elevation and range, at any scope azimuth
and elevation.

The lock is broken, and the radar returns to search, when:

    •    the target is not detected for 5 seconds
    •    the antenna reaches its gimbal limit
    •    the action/reject button is pressed

The locked-up display includes:

    •    Collapsed PPI: the sweep line stays on the target azimuth, with the target video at its
         range.
    •    Range circle: its radius represents the target range, zero at 4,000 ft, largest at 20 NM.
    •    Range rate gap: a gap in the range circle. At 12 o'clock the range is constant. Closing
         moves the gap clockwise, reaching 3 o'clock at about 900 kt. Opening moves it counter-
         clockwise.
    •    Steering circle: the target direction relative to the aircraft, rotated with the aircraft roll.
         The scope edge represents 45°.
    •    Steering dot: offset from the steering circle by the lead required for a pursuit curve
         attack. Fly the dot into the steering circle.
    •    Artificial horizon.

At a range below 800 ft, the range circle, steering circle and dot are replaced by a large X: break
away.

6- GROUND MAP

In the ground map functions, the indicator presents a PPI map of the terrain ahead of the aircraft
over ±45°. The range sweep is 10, 20 or 40 NM.

A. Ground map pencil, “GMP”

The antenna uses its narrow (pencil) beam. The map is sharp, but covers only the ground band
illuminated at the selected tilt: use ANT TILT to bring the area of interest into the beam. Close
returns are attenuated so that the brightness of the map is even with range.

## Source page 91

B. Ground map spoiled, “GMS”

A spoiler widens the beam in elevation. The map covers a large range band without tilt
adjustment, with less detail than GMP.

C. Ground range and cursors

With the ALT SET / RANGE GATE control out of detent, the map is displayed in true ground range.
Adjust ALT SET so that ground returns begin at the apex of the scope. In detent, the map is
displayed in slant range.

The range cursor is a horizontal line at the slant range set on the radar bombing control panel.
The azimuth cursor is a vertical line, offset left or right of the aircraft track by the distance set on
the AZIMUTH CURSOR control, or centered when OFFSET is on CTR.

Radar bombing procedure:

    1. Convert the true ground range of the release point to slant range for the planned attack
       altitude, and set it on the RANGE CURSOR control.
    2. Adjust ALT SET so that ground returns begin at the apex of the scope.
    3. If an offset identification point is used, set the azimuth cursor offset and the OFFSET
       switch.
    4. Steer so that the identification point tracks down the azimuth cursor. Reduce the range
       sweep through 20 and 10 NM as required.
    5. When the identification point and the range cursor merge, perform your bomb release
       maneuver

D. Ground map emergency, “GME”

GME is used when the inertial navigator data is lost. The signals are the same as in GMP, but the
antenna is referenced to the aircraft axis and is not compensated for pitch or roll. The artificial
horizon is not displayed. The map is only accurate with zero roll; pitch changes can be
compensated with ANT TILT.

7- AIR-GROUND RANGING, “A/G”

The antenna is fixed along the aircraft axis. The radar measures the slant range of the first ground
return along this axis, up to 10 NM, and only this return is displayed on the scope.

8- CONTOUR MAPPING, “CM”

Not active in this variant.

9- TERRAIN AVOIDANCE, “TA”

Not active in this variant.

## Source page 92

10- GROUND CONTROL, “GCG”

This position is intended to display ground-controlled interception (GCI) director data instead of
radar data. It is not implemented: the transmitter is silent and only the artificial horizon is
displayed.


                           TYPICAL RADAR OPERATION SEQUENCE




                                                  Figure 3-28-4 Radar Sweep




                                                  Figure 3-28-5 Altitude Set and Range Gate Over
                                                  the Target




                                                  Figure 3-28-6 Target Locked




                                                  Figure 3-28-7 Ground Mapping

## Source page 93

3.30 EL-70/EL-73
    Description
The EL-70/EL-73 is the electronic warfare system (Electronic Countermeasures – ECM) installed
in the aircraft. It consists of two antenna mounts with associated filters, aircraft wiring, circuit
breakers, a control panel and three ALERT and FAILURE lights, which are mounted on the plate
installed on top of the upper instrument panel and are, from left to right, the EL-70 ALERT, FAIL
and EL-73 ALERT lights.



    Controls
Volume control knob
This knob controls EL-70/EL-73 audio signals in the pilot's headset.


Failure light
The PRESS-TO-TEST FAILURE light illuminates orange in case of failure or either the EL-70 or EL-
73, which can be cleared and the system reset by pressing the light. It may also glow or fade to
varying degrees, indicating system saturation.


Test/lamp test switch
This three-position, spring-loaded toggle switch returns to neutral when released. In TEST, it
initiates the BITE, which can only be performed with the mode selector in ACTV. A successful test
illuminates the RDY, ALM and RAD indicator lights, whereas a failure illuminates the FAIL light. In
LAMP TEST, all lights are checked for illumination.

Power switch
This switch powers the system.


Mode selector switches
These two-position toggle switches, marked ACTV and WRNG, independently control the EL-70
(left) and EL-73 (right). In WRNG, only the receivers/analysers are energized; in ACTV, both
receivers/analysers and transmitters are energized.


Ready lights
The ready lights illuminate green if the transmitters are activated, the left indicating EL-70 and
the right EL-73.


Alert lights
The ALM alert lights illuminate red when their respective systems generate a warning,
accompanied by an audible signal. The left light indicates an EL-70 warning and the right an EL-
73 warning.

## Source page 94

Radiation lights
The green RAD lights illuminate when the systems emit radar signals, the left indicating EL-70
emissions and the right EL-73 emissions.




                                                 Figure 3-30-1 EL-70/EL-73 Alert and Failure Lights




                                        1



                                       2         1 VOLUME CONTROL KNOB
                                                 2 FAIL LIGHT/RESET BUTTON
                                                 3 TEST/LAMP TEST SWITCH
                                       3         4 POWER SWITCH
                                                 5 EL-73 MODE SELECTOR SWITCH
                                                 6 EL-70 MODE SELECTOR SWITCH
                                       4         7 EL-73 READY LIGHT
                                                 8 EL-73 ALERT LIGHT
                                        5        9 EL-73 RADIATION LIGHT
                                                 10 EL-70 RADIATION LIGHT
                                        6
                                                 11 EL-70 ALERT LIGHT
        12                             7         12 EL-70 READY LIGHT

        11                             8
        10                             9


      Figure 3-30-2 EL-70/EL-73 Control Panel


    3.31 ZELL
    Description
The zero-length launch system (ZELL) enabled the F-104 to be launched near-vertically using
rocket boosters for rapid acceleration and altitude gain. Powered typically by solid-fuel, these
single-use boosters had a short burn time and were designed to be jettisoned once expended.

To set the platform in the Mission Editor, select “Point Take Off” category and “F104 ZELL
Platform” type in the static object window.




                                                 Figure 3-31-1 ZELL Platform in Mission Editor

## Source page 95

Controls and indicators
The system includes a control panel located on the left wall, a ready light on the left forward
panel, above the landing-taxi light switch, and a launch button on the throttle.



    Operation
    •    Booster release arming switch – ON
    •    Booster release light – Check
    •    ZELL arming switch – ON
    •    ZELL ready light – Check
    •    Throttle – Full afterburner
    •    ZELL launch button – Press
         If needed to release the booster:
    •    Booster release switch – ON

                             1            2         3         4       5



          7                                                                          6




                                   Figure 3-31-2 ZELL Control Panel
 1 BOOSTER RELEASE SWITCH                           5 BOOSTER EMERGENCY RELEASE ARMING
 2 BOOSTER RELEASE LIGHT                            SWITCH
 3 ZELL ARMING CIRCUIT BREAKER                      6 BOOSTER RELEASE ARMING SWITCH
 4 ZELL ARMING SWITCH                               7 BOOSTER EMERGENCY RELEASE SWITCH




                                                    Figure 3-31-3 ZELL Ready Light




                                               1




                                                    1 ZELL LAUNCH BUTTON




    Figure 3-31-4 ZELL Launch Button on Throttle
