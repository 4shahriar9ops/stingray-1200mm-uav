# stingray-1200mm-uav


This is a rear-pusher, single-propeller UAV drone designed for long endurance and wide-area aerial surveillance. Choosing a rear pusher setup—putting the motor and propeller at the back—keeps the front camera view completely clean with zero propeller blur.

## 3D CAD Design (OpenVSP & Autodesk Fusion 360)

### Airfoil & Wing Lofting
I modeled and cleaned up the swept blended-wing-body airfoil geometry in **OpenVSP**, exported it as a `.STEP` file in millimeters, and imported it into **Autodesk Fusion 360** to build the solid airframe.

### Nose Camera Pod
The front camera pod has a 14.7° downward angle and a 19.8 × 19.8 mm inner pocket (giving ~0.3–0.4 mm clearance) so the **CADDX ANT** camera (with its 19 × 19 mm adapter bracket) fits snugly inside the open chamber. There is a front groove so the lens sticks out slightly without falling off, ensuring no obstacle blocks the camera view while looking forward and slightly down during flight.

### Internal Electronics Bays & Hatches
I hollowed out separate front and rear compartments—one bay for the flight controller, receiver, and GPS, and a separate bay for the battery and camera—connected by a square pass-through hole for clean internal wiring. There are two separate removable hatches (a front battery/camera hatch and a rear electronics hatch), each 2.5 mm thick and held down with 5 × 2 mm magnets and corner alignment tabs.

### Structural Spars & Split Parts for 3D Printing
I added two 4.22 mm spar tunnels across the fuselage and wings (for 4.0 × 1000 mm carbon fiber rods), carved belly servo pockets with 6.0 mm wire tunnels, and split the airframe into 7 printable `.STEP` parts so everything fits on standard 3D printer beds:
1. Central Fuselage
2. Left Wing
3. Right Wing
4. Front Hatch (Battery & Camera)
5. Rear Hatch (Electronics)
6. Left Elevon
7. Right Elevon

### Rear Motor Firewall
I built a flat rear firewall with a 16.0 × 19.0 mm bolt pattern and an 8.0 mm center shaft relief hole, designed for M3 brass heat-set inserts in 4.0 mm holes for direct motor mounting.

![3D CAD Isometric View](Screenshot%202026-12-13%20212329.png)
![3D CAD View 2](Screenshot%202026-12-12%20200710.png)
![3D CAD View 3](Screenshot%202026-12-12%20194712.png)

## Electronics & Power System

### Propulsion (Motor, ESC & Prop)
* **Motor:** EMAX XA2212 980KV outrunner motor (56 g, ~880 g max thrust)
* **Propeller:** 10 × 4.5 pusher propeller
* **ESC:** Hobbywing Skywalker 40A V2 ESC for efficient cruising

### Flight Controller & Navigation
* **Flight Controller:** SpeedyBee F405 WING MINI flight controller
* **GPS & Compass:** HGLRC M100-5883 GPS and compass module for speed, altitude, and Return-to-Home (RTH)

### Radio & Controls
* **Receiver:** RadioMaster RP1 V2 2.4GHz ELRS nano receiver
* **Servos:** Two MG90S metal-gear micro servos driving the left and right elevons

### FPV Video & Battery
* **FPV System:** CADDX ANT nano FPV camera wired through the flight controller's OSD into a 5.8GHz analog VTX with an RHCP lollipop antenna
* **Battery:** 3S 11.1V 4200mAh 25C LiPo battery
* **Estimated All-Up Weight (AUW):** ~950 g

![Wiring Diagram](wiring_diagram.png)

## Bill of Materials (BOM)

See [bom.csv](bom.csv) for the full list of components, purchase links, and total estimated build cost ($292.12 USD).

## Safety & Airspace Compliance

All test flights will be conducted safely in open rural areas away from people, buildings, and airports, following local Civil Aviation Authority of Bangladesh (CAAB) drone regulations.

See bom.csv for the full list of components, purchase links, and total estimated build cost ($292.12 USD).

Safety & Airspace Compliance

All test flights will be conducted safely in open rural areas away from people, buildings, and airports, following local Civil Aviation Authority of Bangladesh (CAAB) drone regulations.
