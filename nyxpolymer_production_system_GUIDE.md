## Tools
- 3D printer (PETG/PLA capable)
- M3 and M8 Hex key set
- Soldering iron and flux
- Wire strippers and crimping tool
- Digital Multimeter
- Heat gun
- Drill with metal-capable bits
- Phillips and Flathead screwdrivers

## Assumptions
- Access to a 24V/48V electrical safety enclosure
- Basic proficiency in micro-controller firmware flashing
- Ability to install heat-set inserts into 3D prints
- Understanding of high-voltage DC safety protocols

## 1. Fabrication
### 1.1 Print enclosure and interface components
**3D print the primary housing and control panels using PETG and PLA.**
1. Print Main Logic Housing in PETG with 30% infill and supports for cable ports.
2. Print SSR DIN Rail Mount in PETG using 4 perimeters for structural rigidity.
3. Print Batch Status Interface Panel in black PLA at 15% infill for aesthetics.
4. Clear all support material from the Raspberry Pi and display mounting holes.
5. Test fit M3 Brass Standoffs into the pre-modeled holes in the housing.
6. Deburr the bezel edges to ensure a flush fit with the 7 inch display.
  > Tip: Using black PETG for the internal mounts helps maintain the obsidian finish aesthetic while providing superior heat resistance for the SSR.

### 1.2 Print sensor and module mounting brackets
**3D print the auxiliary brackets for the weight, moisture, and environment sensors.**
1. Print Weight/Force ADC Mount in PETG using 30% infill and 4 perimeters for rigidity.
2. Print Cure Chamber Sensor Housing in PETG at 20% infill with vents facing up.
3. Print Mix Moisture Meter Mount in PETG using 30% infill to ensure chemical resistance.
4. Remove all support material from the snap-fit clips and M3 mounting holes.
5. Test fit the Mix Moisture Meter into its mount to verify the snap-fit tension.
6. Deburr the inner surfaces of the Cure Chamber Sensor Housing to allow airflow.
  > Tip: Orient the Mix Moisture Meter Mount so the layer lines run perpendicular to the probe insertion force to prevent delamination during use.

### 1.3 Prepare T-slot mounting points on aluminum frame
**Install mounting nuts into the aluminum T-slot extrusion channels for sensor integration.**
1. Deburr the ends of the 1000x20x20mm Aluminum Extrusions using a metal file.
2. Slide the Zinc Plated Steel T-Slot Nuts into the top and side channels of the curing rack.
3. Position the nuts to match the mounting spacing of the Cure Chamber Sensor Housing.
4. Pre-thread a single M3x12mm fastener into one nut to verify smooth travel within the slot.
5. Wipe the extrusion channels with isopropyl alcohol to remove manufacturing oils and aluminum dust.
  > Tip: Insert a few extra T-Slot Nuts into each channel before capping the ends, as it is difficult to add them once the Environmental Curing Rack is fully assembled.

### 1.4 Install heat-set inserts into enclosure and mounts
**Install M3 heat-set inserts into the PETG housing and sensor mounts.**
1. Set soldering iron temperature to 250°C for PETG and PLA parts.
2. Place M3 threaded inserts onto the mounting holes of the Main Logic Housing.
3. Press the iron tip vertically into the inserts until they sit flush with the PETG surface.
4. Repeat the process for the four M3 mounting points on the Weight/Force ADC Mount.
5. Install the remaining M3 inserts into the Batch Status Interface Panel mounting bosses.
6. Allow the plastic to cool completely before test-fitting any M3x12mm Enclosure Fasteners.
  > Tip: Avoid over-heating the PETG parts to prevent deformation of the 3D-printed walls around the insert.

### 1.5 Drill and tap mounting holes for indexer base
**Drill and tap heavy-duty mounting points on the vibration table for the rotary indexer.**
1. Mark four mounting hole centers on the Steel Vibration Compaction Table using the Rotary Indexing Table base as a template.
2. Center punch the marks to prevent drill bit walking on the steel surface.
3. Drill pilot holes through the steel plate using a 5mm cobalt drill bit.
4. Enlarge the holes to 10.2mm for M12 thread clearance.
5. Tap the holes using an M12x1.75 hand tap with ample cutting fluid.
6. Clear steel shavings and deburr the underside of the holes to ensure a flat mating surface.
  > Tip: Use a low drill speed and high pressure when drilling the steel plate to avoid work-hardening the material.

## 2. Wiring
### 2.1 Connect main AC input and power supply outputs
**Wire the AC mains and DC distribution across the three industrial power supplies.**
1. Connect the AC Live, Neutral, and Ground wires to the L, N, and G terminals on all three power supplies.
2. Wire the +V and -V terminals of the Main DC Power to provide 5V to the Process Monitoring Station.
3. Connect the V- and +V terminals of the Industrial 24V Supply to the Stepper Driver and Piston Relay.
4. Route the 48V output from the Secondary Industrial Power to the Piston Relay and Slurry Feeder Motor.
5. Verify that all terminal screws are tightened and no stray wire strands are bridging the terminals.
6. Perform a continuity check between the Ground terminal (G) and the metal chassis of each power supply.
  > Tip: Use 14 AWG wire for the 48V and 24V high-power rails to handle the surge currents from the piston and indexing motors.

### 2.2 Wire process controller power and DSI interface
**Connect 5V power and the DSI ribbon cable to the process controller.**
1. Connect the +V and -V terminals of the Main DC Power to the 5V and GND pins of the Process Monitoring Station.
2. Insert the DSI Ribbon cable into the MIPI-DSI port on the Process Monitoring Station and lock the connector.
3. Attach the other end of the ribbon cable to the input port of the Production Interface.
4. Jumper the 5V and GND pins from the Process Monitoring Station to the power input pins on the Production Interface.
5. Verify that the ribbon cable is seated straight and the locking tabs are fully engaged.
6. Confirm the Main DC Power is adjusted to exactly 5.1V using a multimeter before powering the controller.
  > Tip: Ensure the DSI ribbon cable is not twisted or pinched against the Main Logic Housing during installation to prevent signal interference.

### 2.3 Solder and route sensor signals to GPIO pins
**Connect the weight, moisture, and environment sensors to the process controller GPIO pins.**
1. Solder jumper wires to the Weight/Force ADC pins DT and SCK, then connect to GPIO_4 and GPIO_5.
2. Wire the Cure Chamber Monitor Data pin to GPIO_17 and provide 3.3V from the controller rail.
3. Connect the Mix Moisture Meter analog signal pin AUO to the controller pin GPIO_26_ADC0.
4. Twist the VCC and GND wire pairs for all three sensors and terminate them at the controller power rail.
5. Apply heat shrink to all solder joints on the sensor modules to prevent shorts against the metal frame.
6. Route the sensor cables through the 3D-printed wire channels, securing them with small zip ties.
  > Tip: Use shielded twisted-pair cabling for the Weight/Force ADC signals to minimize electromagnetic interference from the nearby vibration table motor.

### 2.4 Wire industrial stepper driver and indexing motor
**Wire the high-voltage stepper driver to the indexing motor and 24V supply.**
1. Connect the V- and V+ terminals of the Industrial 24V Supply to the VDC and GND ports on the Stepper Driver.
2. Wire the Rotary Drive Motor phases A+, A-, B+, and B- to the corresponding terminals on the Stepper Driver.
3. Connect Process Monitoring Station GPIO 12 to the PUL- port and GPIO 13 to the DIR- port on the Stepper Driver.
4. Jumper the PUL+ and DIR+ ports together and connect them to a 3.3V supply pin on the Process Monitoring Station.
5. Set the Stepper Driver DIP switches to the correct current rating for the NEMA 34 motor to prevent overheating.
6. Verify all screw terminal connections are tight and no copper strands are exposed.
  > Tip: Twist the motor phase wires together to reduce electromagnetic interference with the nearby sensor signal lines.

### 2.5 Connect high-power actuators via SSR and relay modules
**Wire the high-power vibration and press actuators through their respective switching modules.**
1. Connect the Vibration Compaction Table motor lead to the Output+ terminal of the Vibration Modulation SSR.
2. Wire the 24V supply from the Main DC Power to the Output- terminal of the SSR.
3. Connect the Direct-Drive Press Piston positive lead to the NO1 terminal of the Piston Controller Relay.
4. Wire the 48V output from the Secondary Industrial Power to the COM1 terminal of the Relay Module.
5. Run jumper wires from Process Monitoring Station GPIO 18 and GPIO 23 to the SSR and Relay signal inputs.
6. Verify all 24V and 48V high-current connections are secured with crimped ferrules to prevent arcing.
  > Tip: Mount the Vibration Modulation SSR to its 3D-printed DIN rail mount to ensure adequate separation between high-voltage DC lines and sensitive logic wiring.

### 2.6 Wire conveyor and slurry feeder control circuits
**Wire the conveyor drive, slurry screw motor, and inductive home position sensor.**
1. Connect Tunnel Belt Drive Positive lead to Industrial 24V Supply V- and Negative lead to GPIO 20 via SSR.
2. Wire Automated Feed Screw PWM input to GPIO 27 and VCC to Secondary Industrial Power 48V rail.
3. Connect Home Position Sensor VCC to Industrial 24V Supply and Signal pin to GPIO 16.
4. Install a 10k ohm resistor divider to step down the 24V sensor signal to 3.3V for the controller.
5. Secure all power and ground terminations for the brushless feeder motor gearhead.
6. Verify continuity between the Home Position Sensor GND and the main system common ground.
  > Tip: Keep high-current conveyor motor leads separate from the 3.3V home sensor signal wire to prevent false triggering from inductive kickback.

## 3. Bring-up
### 3.1 Flash OS and initialize GPIO pin assignments
**Flash the operating system and configure the GPIO logic for the process controller.**
1. Flash the latest 64-bit OS image onto a high-speed SD card for the Process Monitoring Station.
2. Enable the MIPI-DSI interface in the config.txt file to initialize the Production Interface.
3. Configure GPIO 12 and GPIO 13 as PWM and Direction outputs for the Stepper Driver.
4. Map GPIO 4 and GPIO 5 for the Weight ADC serial communication protocol.
5. Set GPIO 16 as an input with an internal pull-down resistor for the Home Position Sensor.
6. Initialize GPIO 18, 20, 23, and 27 as high-speed logic outputs for actuator control.
  > Tip: Enable I2C and 1-Wire in the interface settings to ensure the Moisture Meter and Cure Chamber Monitor are detected on boot.

### 3.2 Calibrate weight ADC and moisture probe scaling
**Calibrate the weight and moisture sensors to ensure accurate batch mixing ratios.**
1. Run the calibration script to tare the Weight/Force ADC with the empty Phase Fusion Trough.
2. Place a known 5kg reference weight in the trough and record the raw ADC value.
3. Update the scaling factor in the firmware to map the raw ADC delta to the known weight.
4. Record the Mix Moisture Meter analog output in open air for the 0% reference value.
5. Submerge the probe in a controlled NyxPolymer slurry sample to set the 100% saturation point.
6. Verify the linear scaling between voltage and moisture percentage in the process controller logs.
  > Tip: Perform weight calibration twice to check for hysteresis in the load cell mounts before finalizing the multi-phase matrix mixing parameters.

### 3.3 Test stepper indexer steps and home sensor trigger
**Verify rotary indexing precision and home position sensor detection.**
1. Verify the Home Position Sensor signal state on GPIO 16 changes when a metal object is present.
2. Jog the Rotary Drive Motor using low-frequency pulses on GPIO 12 to check rotation direction.
3. Command a full 360-degree rotation and verify the step count matches the Stepper Driver DIP switch settings.
4. Execute a 'Homing' command and confirm the motor stops exactly when the Home Position Sensor triggers.
5. Measure the physical displacement of the rotary table to ensure zero-backlash alignment for mold positioning.
6. Monitor the Industrial Stepper Driver status LEDs for over-current or stall faults during continuous motion.
  > Tip: If the motor vibrates without spinning, check that the A and B phase pairs from the Rotary Drive Motor are not swapped at the driver terminals.

### 3.4 Verify PWM frequency for slurry feed motor control
**Initialize and verify the PWM speed control signal for the slurry auger motor.**
1. Set the PWM carrier frequency to 20kHz on GPIO 27 of the Process Monitoring Station.
2. Connect an oscilloscope or logic analyzer probe to the PWM input on the Automated Feed Screw.
3. Command a 50% duty cycle through the controller terminal and verify the signal timing.
4. Measure the peak-to-peak voltage at the motor controller input to ensure it reaches 3.3V logic high.
5. Sweep the duty cycle from 0% to 100% and observe if the motor gearbox rotates smoothly without humming.
6. Verify that the motor stops completely when the PWM signal is set to a 0% duty cycle.
  > Tip: If the motor produces a high-pitched whine, increase the PWM frequency beyond the audible range of 20kHz to improve acoustic comfort during production.

### 3.5 Run thermal monitor and DSI display test suite
**Initialize the environmental sensor and verify the graphical touch interface.**
1. Boot the Process Monitoring Station and verify the Production Interface initializes via the DSI Ribbon.
2. Run a touch-calibration routine on the display to ensure accurate coordinate mapping.
3. Execute the DHT22 test script to poll live data from the Cure Chamber Monitor on GPIO 17.
4. Verify that temperature and humidity readings update on the UI dashboard in real-time.
5. Simulate a humidity spike to confirm the display color-coding reflects the conditioning state.
6. Log the thermal data for five minutes to ensure signal stability without frame drops or sensor timeouts.
  > Tip: If the display appears flipped, adjust the 'lcd_rotate' parameter in the boot config file rather than re-mounting the hardware.

## 4. Assembly
### 4.1 Mount controller and interface to enclosure
**Secure the controller and touchscreen display into the primary 3D-printed housing.**
1. Screw four M3x10mm Brass Standoffs into the heat-set inserts of the Main Logic Housing.
2. Secure the Process Monitoring Station onto the standoffs using four M3x12mm Enclosure Fasteners.
3. Align the 7 inch display with the Batch Status Interface Panel and click into the internal retaining clips.
4. Connect the DSI Ribbon between the display and the Process Monitoring Station, ensuring a flat seating.
5. Mate the Interface Panel to the Main Logic Housing and fasten using four M3x12mm Enclosure Fasteners.
6. Verify that the USB-C and Ethernet ports align perfectly with the housing cutouts for external access.
  > Tip: Check that the DSI Ribbon is folded gently with no sharp creases before final closure to avoid signal degradation on the Production Interface.

### 4.2 Attach indexing table and piston to base frame
**Mount the rotary indexing stage and high-speed press piston to the vibration table.**
1. Lower the Rotary Indexing Table onto the Vibration Compaction Table surface.
2. Fasten the indexer base using four M12 heavy-duty structural bolts into the pre-tapped holes.
3. Position the Direct-Drive Press Piston vertically above the indexing table's compression station.
4. Secure the piston mounting flange to the main chassis frame using M12 structural fasteners.
5. Check the perpendicular alignment of the piston shaft to the rotary table surface with a machinist square.
6. Torque all M12 fasteners to 85Nm to withstand the high-frequency vibration during the compaction phase.
  > Tip: Apply medium-strength thread locker to all M12 bolts to prevent them from backing out during extended vibration compaction cycles.

### 4.3 Install slurry feeder and hopper to indexer
**Mount the slurry hopper and screw conveyor assembly onto the indexing table.**
1. Secure the Screw Auger Housing to the Rotary Indexing Table using the structural bracket and M8 bolts.
2. Slide the Automated Feed Screw shaft into the housing and align with the motor gearbox flange.
3. Bolt the Automated Feed Screw motor to the housing flange using four M6 machine screws.
4. Place the Continuous Slurry Hopper over the housing inlet and tighten the clamping flange.
5. Check the clearance between the auger blade and the housing wall by hand-rotating the motor shaft.
6. Confirm the hopper outlet is centered precisely over the mold loading station on the indexing table.
  > Tip: Apply a thin layer of food-grade lubricant to the auger shaft seals to prevent geopolymer slurry from entering the motor gearbox.

### 4.4 Secure conveyor tunnel and misting assembly
**Assemble the hydration tunnel chassis and integrate the phosphate misting nozzles.**
1. Align the Hydration Tunnel Chassis with the Environmental Curing Rack coupling brackets.
2. Secure the chassis to the rack using M5 T-Slot Nuts and corresponding button head bolts.
3. Mount the Phosphate Mist Nozzle array to the top rail of the tunnel chassis.
4. Space the nozzles equally at 250mm intervals to ensure uniform chemical conditioning coverage.
5. Tighten the brass nozzle compression fittings by hand, then a quarter-turn with a wrench.
6. Verify the conveyor belt path is clear of any nozzle overhang or structural interference.
  > Tip: Ensure the misting nozzles are angled slightly inward to contain the phosphate spray within the biomimetic urban framework's processing zone.

### 4.5 Integrate mold cavity and final cable management
**Secure the HDPE mold and finalize internal wire routing within the logic enclosure.**
1. Slide the Standard Brick Mold into the indexing station and lock using the M8 locating pins.
2. Bundle all 5V and logic sensor wires inside the enclosure using miniature zip ties.
3. Verify that the PCB Standoffs are tight and the main board is level within the housing.
4. Apply final tension to the M3x12mm Enclosure Fasteners to seal the primary logic housing.
5. Route the 24V motor cables through the strain-relief glands to prevent vibration fatigue.
6. Verify that all cable loops remain clear of the rotary table's path during manual rotation.
  > Tip: Leave a service loop on the DSI ribbon cable to allow the Interface Panel to be opened without disconnecting the display.
