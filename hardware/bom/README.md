# Bill of materials

Complete build list for the arm in [docs/mechanical-design.md](../../docs/mechanical-design.md). Machine-readable version with pack sizes, links and price status: [bom.csv](bom.csv).

| Group | Cost |
|---|---|
| To buy (items 1-27) | $366.49 |
| Check the lab first, buy if missing (items 28-33) | $53.48 |
| Already in the lab | $138.00 |
| Already owned | $321.00 |
| **To buy, before tax and shipping** | **about $366**, or $420 if items 28-33 are missing |

**Where to buy:** order all four steppers (items 1-4) from [StepperOnline](https://www.omc-stepperonline.com) in one order. The 15 mm wide closed belts and pulleys (items 15-17, 21-22) are the hardest to find; search AliExpress or Amazon by the exact name. Everything else is common Amazon stock.

**Price status:** most prices are October-November 2026 estimates, and only a few were read from a live listing. Check the cart before ordering.

## Check before ordering

- **17HS19-1684S-PG5 and PG14:** confirmed from the datasheets: 36 mm gearbox, 22 mm pilot, 4 x M3 on a 28 mm circle, 8 mm D shaft, PG14 rated 3 N·m. The real gearboxes and shafts are shorter than the CAD assumed (PG5 27.3 mm, PG14 35 mm, shaft about 20 mm), so the motor mounts get updated once the motors arrive.
- **Item 22, J3 16-tooth pulley with an 8 mm bore:** may not exist for a 15 mm belt. If not, buy a 20-tooth pulley and update `j3_elbow.py`.
- **AS5600:** confirm the modules run at 5 V and whether diametric magnets are included. Item 8 is only needed if they are not.
- **TMC2209:** confirm the UART pin and whether the module needs a solder bridge. Test one first.
- **K1:** the relay coil must be 24 V. Many similar automotive relays are 12 V.
- **SW1:** check whether the E-stop comes with an enclosure.

## To buy

| # | Part | Used in | Qty | Est. | Notes |
|---|---|---|---|---|---|
| 1 | [STEPPERONLINE 17HS19-1684S-PG5 NEMA 17, 5.18:1 planetary](https://www.omc-stepperonline.com/nema-17-stepper-motor-bipolar-l-48mm-w-gear-ratio-5-1-planetary-gearbox-17hs19-1684s-pg5) | J1, J3 | 2 | $64.00 | Datasheet: ratio 57/11, 8 mm D shaft, 4 x M3 on a 28 mm circle, 22 mm pilot. Order with the other motors |
| 2 | STEPPERONLINE 17HS19-1684S-PG14 NEMA 17, 13.73:1 planetary | J2 | 1 | $35.00 | Datasheet: 3 N·m permissible torque, same flange and shaft as the PG5 |
| 3 | [STEPPERONLINE 17HS08-1004S short NEMA 17, 16 N·cm](https://www.amazon.com/STEPPERONLINE-Bipolar-Stepper-22-6oz-Extruder/dp/B00PNEQ79Q) | J4 | 1 | $11.00 | Short body to keep the forearm light. 5 mm shaft |
| 4 | STEPPERONLINE 11HS12-0674S NEMA 11, 6 N·cm, 31.5 mm long | J5 | 1 | $15.00 | Fits inside the wrist. Face screws are M2.5 |
| 5 | [MG996R servo, 4-pack](https://www.amazon.com/MG996R-Copper-Digital-Helicopter-Control/dp/B0DK1V5ZSM) | J6 | 1 | $22.99 | Opens and closes the gripper. 3 spares |
| 6 | [BIGTREETECH TMC2209 V1.3, 5-pack with heatsinks](https://www.amazon.com/BIGTREETECH-DIRECT-TMC2209-Stepsticks-Motherboard/dp/B07ZQ3C1XW) | J1, J2, J3, J4, J5 | 5 (1 pack of 5) | $33.00 | One per stepper, no spare. Prove UART on one first |
| 7 | [AS5600 encoder modules, 10-pack](https://www.amazon.com/AS5600-Magnetic-Encoder-Induction-Measurement/dp/B0D3WMK5MT) | J1, J2, J3, J4, J5 | 5 (1 pack of 10) | $15.00 | Confirm 5 V operation. 5 spares |
| 8 | Diametric magnets, 6 x 2.5 mm | J1, J2, J3, J4, J5 | 5 (1 pack of 10) | $8.00 | Only if the AS5600 pack has no magnets. Must be diametrically magnetised. CAD pockets are 6.2 x 2.5 mm |
| 9 | 6813-2RS thin bearing, 65 x 85 x 10 mm | J1 | 2 | $20.00 | Turntable bearings |
| 10 | 6806-2RS thin bearing, 30 x 42 x 7 mm | J2 | 2 | $8.00 |  |
| 11 | 6804-2RS thin bearing, 20 x 32 x 7 mm | J3 | 2 | $8.00 |  |
| 12 | 6802-2RS bearing, 15 x 24 x 5 mm | J4 | 2 | $6.00 |  |
| 13 | 625-2RS bearing, 5 x 16 x 5 mm | J4 | 2 (1 pack of 2) | $3.50 | For the printed compound pulley, on an M5 bolt from the screw kit |
| 14 | 6803-2RS bearing, 17 x 26 x 5 mm | J5 | 2 | $6.00 |  |
| 15 | GT2 closed belt, 360 mm, 15 mm wide (360-2GT-15) | J1 | 1 | $10.00 | Exact length: the CAD is built for 360 mm |
| 16 | GT2 closed belt, 280 mm, 15 mm wide (280-2GT-15) | J2 | 1 | $10.00 | Exact length: the CAD is built for 280 mm |
| 17 | GT2 closed belt, 380 mm, 15 mm wide (380-2GT-15) | J3 | 1 | $10.00 | Exact length: the CAD is built for 380 mm |
| 18 | GT2 closed belt, 160 mm, 6 mm wide | J4 | 1 | $4.00 | Stage 1. Exact length |
| 19 | GT2 closed belt, 300 mm, 6 mm wide | J4 | 1 | $4.00 | Stage 2. Exact length |
| 20 | GT2 closed belt, 180 mm, 6 mm wide | J5 | 1 | $4.00 | Exact length |
| 21 | GT2 20-tooth pulley, 8 mm bore, for 15 mm belt | J1, J2 | 2 | $16.00 | On the gearbox shafts. Large pulleys are printed |
| 22 | GT2 16-tooth pulley, 8 mm bore, for 15 mm belt | J3 | 1 | $8.00 | May not be made with an 8 mm bore. If not found, use a 20-tooth pulley and update j3_elbow.py |
| 23 | GT2 16-tooth pulley, 5 mm bore, for 6 mm belt | J4, J5 | 2 | $7.00 | Motor pulleys. Large pulleys are printed |
| 24 | Extension springs for counterbalance, assortment | J2 | 1 | $12.00 | Choose the rate after weighing the real arm |
| 25 | 4 mm steel rod, 110 mm (gripper guides) | J6 | 2 (1 pack of 2) | $6.00 |  |
| 26 | TPU filament or rubber pads for jaws | J6 | 1 | $10.00 |  |
| 27 | GX12 6-pin connector pair (tool plug) | J5, J6 | 1 | $10.00 | Tool plug on the J5 flange, so tools can be swapped |
| | **Subtotal** | | | **$366.49** | |

## Check the lab first

These are needed for the build and for safety. Buy any the lab does not have.

| # | Part | Used in | Qty | Est. | Notes |
|---|---|---|---|---|---|
| 28 | [XL4015 5 A buck module, 3-pack (set to 6.0 V)](https://www.amazon.com/HiLetgo-1-25-36V-Converter-Adjustable-Step-down/dp/B00LOG4XC0) | J6, base | 1 | $9.49 | Powers the gripper servo. Set to 6.0 V before connecting |
| 29 | [E-stop, 22 mm latching mushroom, 1 NC](https://www.amazon.com/COMOK-Emergency-Self-Locking-Push-Button-ZB2-BE102C/dp/B07MJPRMRL) | Base | 1 | $9.99 | Check whether an enclosure is included; if not, add a 22 mm button box |
| 30 | [24 V 30 A relay, normally open, wired socket](https://www.amazon.com/Normally-Automotive-Relay-18AWG-Socket/dp/B0CQFG7WZV) | Base | 1 | $8.00 | The COIL must be 24 V, not 12 V. The E-stop switches the coil; the contacts carry motor power |
| 31 | 1N4007 diode, flyback across the K1 coil | Base | 1 | $6.00 |  |
| 32 | [Inline ATO fuse holders with 5-30 A fuses, 5-pack](https://www.amazon.com/Inline-Holder-Blade-3-2Ft-Electric/dp/B0B4JTWJDT) | Base | 3 (1 pack of 5) | $12.00 | Holders for F0-F2, and the 10 A main fuse |
| 33 | ATO fuses, low-amp assortment including 2 A and 3 A | Base | 2 (1 pack of 10) | $8.00 |  |
| | **Subtotal** | | | **$53.48** | |

## Already in the lab

| # | Part | Used in | Qty | Est. | Notes |
|---|---|---|---|---|---|
| 34 | Double-sided perfboard, 7 x 9 cm, 24 x 30 holes | Base | 1 | $8.00 | Driver carrier board |
| 35 | 2-pin screw terminals, 5.08 mm pitch | Base | 2 | $6.00 | 24 V in, and the feed to the buck module |
| 36 | [2.54 mm female headers (driver sockets)](https://www.amazon.com/Glarks-Straight-Connector-Assortment-Prototype/dp/B076GZXW3Z) | Base | 1 | $8.00 |  |
| 37 | 2.54 mm male headers and Dupont jumper wires | Base | 1 | $8.00 | Carrier board TO MEGA plug to the Mega pins |
| 38 | [Electrolytics: 1000 uF 16 V x1, 100 uF 35 V x5](https://www.amazon.com/OQATNXUR-Electrolytic-Capacitor-Assortment-1000uf/dp/B0DDCB76H9) | Base | 6 | $12.00 |  |
| 39 | [Ceramic capacitors, 100 nF](https://www.amazon.com/BOJACK-Ceramic-Capacitor-Assortment-Capacitors/dp/B07P8N8BW9) | Base | 6 | $10.00 |  |
| 40 | [Metal film resistors: 1k x8, 10k x5](https://www.amazon.com/Elegoo-Values-Resistor-Assortment-Compliant/dp/B072BL2VX1) | Base | 13 (1 pack of 525) | $10.00 |  |
| 41 | [40 mm 5 V fan](https://www.amazon.com/WINSINN-Bearings-Brushless-Cooling-40mm10mm/dp/B08R9JJDYP) | Base | 1 | $9.00 | Powered from the carrier FAN terminal (Mega 5 V) |
| 42 | M3/M4/M5 screw, nut and washer assortment | All | 1 | $30.00 | Gearbox flanges are M3 |
| 43 | M2.5 screw assortment | J5, base, encoders | 1 | $8.00 | NEMA 11 face, and self-tapping into the Pi, Mega, carrier and AS5600 mounting holes |
| 44 | M3/M4 brass heat-set inserts | All | 1 | $12.00 |  |
| 45 | M6 x 25 mm bolts and nuts, 4 each | Base | 4 | $5.00 | Base to mounting plate |
| 46 | C-clamps or table bolts, set of 2 | Base | 2 (1 pack of 2) | $12.00 | The arm can tip when extended, so always fix it down |
| | **Subtotal** | | | **$138.00** | |

## Already owned

| # | Part | Used in | Qty | Est. | Notes |
|---|---|---|---|---|---|
| 47 | Arduino Mega 2560 R3 | Base | 1 | $22.00 |  |
| 48 | Raspberry Pi 5 8 GB | Base | 1 | $95.00 |  |
| 49 | Official Raspberry Pi 27 W USB-C supply | Base | 1 | $12.00 |  |
| 50 | Raspberry Pi 5 Active Cooler | Base | 1 | $10.00 | Needed in the closed base |
| 51 | microSD card, 64 GB (Ubuntu 24.04, ROS 2) | Base | 1 | $12.00 |  |
| 52 | 24 V bench supply with adjustable current limit, 5 A or more | Base | 1 | $70.00 | Set a 3 A limit for first tests |
| 53 | [USB-A to USB-B cable](https://www.amazon.com/amazonbasics-usb-2-0-cable-male/dp/b00nh11kik) | Base | 1 | $5.00 | Pi to Mega |
| 54 | [18 AWG silicone wire kit (24 V, motors)](https://www.amazon.com/CBAZY-Stranded-Flexible-Silicone-Electric/dp/B073RDBW7L) | All | 1 | $15.00 |  |
| 55 | [22 AWG silicone wire kit (signals)](https://www.amazon.com/CBAZY-Flexible-Silicone-Stranded-Electric/dp/B073RF4YY4) | All | 1 | $13.00 |  |
| 56 | JST-XH connector kit, pre-crimped leads | All | 1 | $15.00 | Per-joint harness connectors |
| 57 | Heat shrink and braided sleeve | All | 1 | $12.00 |  |
| 58 | Filament, PLA and PETG | All | 2 | $40.00 | About 1.5-2 kg total. PETG for everything except the base |
| | **Subtotal** | | | **$321.00** | |

Tools are not included: soldering iron, multimeter, 3D printer with a bed of at least 256 mm, hex keys.
