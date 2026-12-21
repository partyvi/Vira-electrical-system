# Vira electrical system

Documentation of the electrical system on **Vira**, a 1978 Irwin Citation 34.
The work is shared for other Irwin owners and DIY sailors. The build story is at https://sailingvira.com.

## Documents

| Document | Release | Files |
|---|---|---|
| Power distribution cabling diagram 12 and 120V | Release 3, December 2026 | [PDF](Power%20distribution%20cabling%20diagram%2012%20and%20120V.pdf) · [JPG](Power%20distribution%20cabling%20diagram%2012%20and%20120V.jpg) |
| Main panel wiring 12V DC | Release 1, December 2026 | [PDF](Main%20panel%20wiring%2012V%20DC.pdf) · [JPG](Main%20panel%20wiring%2012V%20DC.jpg) |
| Main panel wiring 110V AC | Release 1, December 2026 | [PDF](Main%20panel%20wiring%20110V%20AC.pdf) · [JPG](Main%20panel%20wiring%20110V%20AC.jpg) |
| Nav table wiring | Release 1, December 2026 | [PDF](Nav%20table%20wiring.pdf) · [JPG](Nav%20table%20wiring.jpg) |
| Electronics and automation (callouts) | Release 2, December 2026 | [PDF](Electronics%20and%20automation%20(callouts).pdf) · [JPG](Electronics%20and%20automation%20(callouts).jpg) |
| Electronics and automation (numbered list) | Release 2, December 2026 | [PDF](Electronics%20and%20automation%20(numbered%20list).pdf) · [JPG](Electronics%20and%20automation%20(numbered%20list).jpg) |
| RasPiHub2 functional diagram | Release 1, December 2026 | [PDF](RasPiHub2%20functional%20diagram.pdf) · [JPG](RasPiHub2%20functional%20diagram.jpg) |
| Vira network level 1 physical devices | Release 1, December 2026 | [PDF](Vira%20network%20level%201%20physical%20devices.pdf) · [JPG](Vira%20network%20level%201%20physical%20devices.jpg) |
| Vira network level 2 logical data flow | Release 1, December 2026 | [PDF](Vira%20network%20level%202%20logical%20data%20flow.pdf) · [JPG](Vira%20network%20level%202%20logical%20data%20flow.jpg) |

### Power distribution cabling diagram 12 and 120V

This diagram goes from the main panel to every load, on both the 12V DC side and the 120V AC side.
It is drawn on an 11x17 in sheet (tabloid, landscape).

- It is a schematic: the stern is on the left, the bow on the right, and the port side is up.
- Loads are drawn where they are on the boat. Cables run in bundles that follow the hull.
- The colour of each cable shows its wire gauge and how many wires it has. Black is Cat5 (data).
- Each port on the panel is named. Breakers and switches are in the two main panel diagrams below.
- Release 2 adds two small fuse boxes away from the panel: one in the head (toilet, holding tank gauge,
  shower controller) and one in the V-berth cabinet (12V outlet, water fill controller, air control).
- Release 3 corrects three circuits: the nav desk and autopilot cables are AWG 10 (on 30A breakers),
  and the toilet fuse in the head is 10A.

### Main panel wiring 12V DC

The inside of the main panel on the 12V side: the breakers seen from the front, the terminal blocks and
negative bars on the back wall, and every wire between them, numbered. Load cables leave the blocks upward.

### Main panel wiring 110V AC

The 110V side of the same panel: the shore/inverter selector, the 30A main breaker, the breaker groups,
the line, neutral and ground bars, and a wire list. Wire numbers on this side start with H (H1 to H17).

Both panel diagrams are 11x17 in sheets. Wire routes are drawn for clarity, not their real paths.

### Nav table wiring

Everything at the nav table, fed by the NAV DESK cable from the main panel:

- the 12-fuse box (F1 to F12) with its negative bar
- the switch panel and its wires (W1 to W24)
- the load terminal block (A1 to A8)
- the open plotter computer and its ports
- the MikroTik router, the PoE injector and the LTE modem
- the radar, the displays, the gauges, the lights and the 12V outlet
- the main GPS and the Maiana AIS outside the table

Orange wires are switched +12V, black are ground, blue Ethernet, violet USB and green HDMI.
The red dashed line separates what is inside the nav table from what is outside it. It is an 11x17 in sheet.

### Electronics and automation

Where each electronics and automation module is installed on the boat, on a top view of the accommodation plan.
Red modules are designed, built and installed; blue ones are planned. Each module has a number, counted from the
stern to the bow. There are two versions of the same sheet:

- **callouts:** each number is linked to its name by a thin line
- **numbered list:** the names are in a list below the boat

The boat layout is redrawn from the Irwin Citation 34 accommodation plan and is not to scale. It is an 11x17 in sheet.
Release 2 adds the navigation receivers: the Maiana AIS/GPS and the main GPS on the stern, and the spare GPS
inside by the nav table.

### RasPiHub2 functional diagram

The RasPiHub2 is the carrier board inside the open plotter computer at the nav table. It sits under a Raspberry Pi 5
and turns the boat's 12 V into protected power for the Pi, a USB hub and the instruments. This sheet shows how it works:

- the Raspberry Pi 5 at the top, with the header pin and UART number of every connection
- power distribution on the left: input protection, the buck converters and the power on/off logic
- every board connector and every port on the clear box as its own box, with its own line
- the galvanic isolation band: digital isolators and the NMEA optocouplers
- the two USB hubs: one feeds four box ports, the other serves devices inside the box
- the HDMI splitter that sends the Pi's picture to both displays

Items marked * are read from the schematic and still to be confirmed. It is a large sheet; the PDF zooms best.

### Vira network level 1 physical devices

Every networked device on the boat, drawn where it is installed, with the physical link that joins it to the rest:

- two hubs carry everything: the open plotter computer (Signal K, pypilot) takes every cable, the displays and
  Bluetooth LE from the battery monitors; the MikroTik router takes Ethernet and WiFi and reaches the internet
  through the LTE modem
- each link names its medium and port: UART number, USB, HDMI, router ETH port, WiFi with its TCP or MQTT port, BLE
- the line style shows the link type; the key is at the top
- tables beside the instruments and controllers list the values or NMEA sentences each one publishes
- screenshots show the three NavPod screens, a radar image frame and the two camera views

Internal addresses are on the 10.10.x network. It is a large sheet; the PDF zooms best.

### Vira network level 2 logical data flow

How data moves between the programs on the boat, from each sensor to the screens that show it.
It is drawn on an 11x17 in sheet (tabloid, landscape).

- the open plotter computer is drawn with the programs it runs: Signal K with its providers and plugins,
  pypilot, OpenCPN, openplotter-maiana, Mosquitto MQTT and the apps used on it
- colour shows the kind of data (navigation, autopilot, batteries, engine, anchor, refrigerator), the same from
  the sensor, through its port, into Signal K
- bright yellow square boxes are TCP server ports; every TCP arrow starts at the client and ends at the port
- bright turquoise boxes are the apps people look at; navpod_manager on the NavPod starts and watches the others
- tables list each device's values with the Signal K path they land on
- the Halo20 radar box gives its UDP multicast groups; screenshots show the NavPod screens

Internal addresses are on the 10.10.x network. The PDF zooms best for the small text.

## Pictures

The `pictures` folder holds pictures for the blog story about how the system was planned:
the first cabling diagram (April 2023) and the harness plan for the starboard side.

## Coming later

- Comfort automation
