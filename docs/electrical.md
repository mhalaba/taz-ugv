# Electrical system

This is a functional description for the electrician who designs the wiring, not a finished wiring diagram. Cable sections, fuse current, relay type and connectors are for the electrician to choose.

## Power path

```mermaid
flowchart LR
  BAT["Battery 51.2 V 100 Ah with BMS"] --> FUSE["Class T fuse inside the battery box"]
  FUSE --> DISC["Lockable main disconnect"]
  DISC --> K1["Contactor K1"]
  K1 --> K2["Contactor K2"]
  K2 --> CTRL["Four motor controllers"]
  PRE["Precharge resistor"] -.-> CTRL
  CTRL --> M["Four wheel motors"]
  CHG["Charging socket with fuse and drive lock"] --> BAT
  DISC --> DC["DC/DC and 12-48 V loads: Starlink, GNSS, computer, LTE, radio, cameras, lamps"]
```

## Safety chain

```mermaid
flowchart LR
  ES["Six emergency stops, NC"] --> SR["Safety relay with manual reset"]
  BU["Two sensing bumpers"] --> SR
  PS["Six presence sensors, stop output"] --> SR
  WE["Wireless emergency stop"] --> SR
  WD["Independent watchdog, 0.5 s"] --> SR
  FL["Flood sensors and drive lock of the socket"] --> SR
  SR --> K["Contactors K1 and K2, monitored"]
  K --> BR["Spring brakes engage when power is removed"]
  PS2["Presence sensors, slow output"] --> SP["Speed limit 0.3 m/s in the controllers"]
```

## Requirements

- The class T fuse sits as close as possible to the battery positive, inside the battery box.
- Two contactors in series, both monitored by the safety relay, so that one welded contact is detected.
- Precharge before the contactors close, to limit inrush into the controllers.
- After any stop the vehicle stays still until someone resets the relay by hand and the drive command has returned to zero. Releasing a button or bumper must not restart it.
- Spring brakes release only when powered.
- The watchdog is independent of the on-board computer. After 0.5 s without a valid command the vehicle stops and brakes.
- Fixed speed limit of 0.3 m/s in the controllers. Up to 1 m/s only while the operator holds the enable button and nobody is within 3 m.
- Presence sensors: slow to 0.3 m/s for a person closer than 3 m, stop for a person closer than 1 m. The electrician sets and verifies this with a dummy lying on the ground.
- The charging socket blocks driving while connected. The BMS blocks charging below 0 C.
- A flood sensor in either box stops the vehicle.

## Enclosures and cable routing

- Battery box, controller box and contactor box are separate. Each of the first two has its own breather; they must never be joined.
- The battery box has a relief valve that opens at 10-20 kPa and points down. Its size depends on the battery you buy; ask the battery maker.
- Three M25 glands at the back of the battery box carry power and signals, one at the front carries the breather hose. 82 mm are left for bending the cables.
- Motor cables run inside the axle beams, with a grommet in every hole. Leave a slack loop at the rocking front axle, clamped on both the axle and the frame. All cables run in conduit.
