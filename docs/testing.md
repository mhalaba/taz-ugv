# Testing

All figures come from simulation or hand calculation. They are estimates, not measurements. Test the finished vehicle step by step as described in the [build instructions](build-instructions.md#6-commissioning).

## Driving simulations

Rigid-body simulation at 0.9 m/s. The motors were limited to 650 Nm per wheel, the vehicle weighed about 503 kg empty and carried 300 kg.

Terrain, friction 0.7 unless stated:

| Obstacle | Load | Passed | Failed |
|---|---|---|---|
| Alternating rocks 12-18 cm high | 300 kg | yes, axle rocked | |
| Slope, dry | 300 kg | 28 degrees | 30 degrees, stopped |
| Slope, dry | empty | 32 degrees | steeper not tested |
| Slope, wet, friction 0.4 | 300 kg | 15 degrees | 20 degrees |
| Vertical step | 300 kg | 25 cm | 28 cm |
| Ditch with vertical walls | 300 kg | 55 cm | 60 cm |
| Side slope, standing | 300 kg | 32 degrees | 36 degrees, tipped over |

Water, still, with sealed electronics, firm bottom at friction 0.5 and slippery bottom at 0.3, exit bank about 14 degrees:

| Depth | 300 kg, firm | 300 kg, slippery | Empty, firm | Empty, slippery |
|---|---|---|---|---|
| 50 cm | not tested | not tested | crossed | crossed |
| 60 cm | not tested | not tested | crossed | crossed |
| 70 cm | crossed | crossed | not tested | not tested |
| 75 cm | crossed | not tested | reached the top of the exit bank as the run ended, pushed 1.3 m sideways | not tested |
| 90 cm | crossed | still on the exit bank when the run ended | did not climb the exit bank | not tested |
| 110 cm | crossed | not tested | not tested | not tested |
| 130 cm | crossed | not tested | not tested | not tested |

These depths are simulation results, not permitted depths. The limits are in [safety.md](safety.md).

### Assumptions

- Tyres are smooth cylinders and the ground does not sink or give way.
- The cargo is strapped down rigidly. In water it is watertight.
- There is no current. Water carries much of the vehicle's weight, so even slow current can push it away.
- The simulated enclosures do not leak. Sealing cannot be checked in a model.
- 650 Nm is a peak value. Long climbs depend on the continuous torque of the motors you buy.
- Turning on the spot was not simulated.

## Strength

Finite element estimates in S355 steel, target safety factor 1.5, with strength reduced to 70% everywhere to allow for welds.

| Case | Part | Load | Safety factor | Quality |
|---|---|---|---|---|
| Wheel hits a kerb | front axle | 5 kN backward and 5 kN upward at one wheel | 2.02 | estimated pass |
| Cargo on rough ground | chassis | 300 kg at 2.5 g, plus the battery cradle | 2.28 | approximation only |
| Pulled out of mud | chassis | 7.1 kN on a tow eye at 45 degrees | 1.92 | approximation only |

In both chassis cases the mesh was too coarse for a firm result, so real stresses can be higher.

## Hand calculation

- Brakes: with 500 Nm per wheel, three working brakes should hold the loaded vehicle on 28 degrees. The limit for use stays at 20 degrees.

## Not checked

- Welds, bolts, fatigue and vibration
- Mast, sensor arms and lashing tabs under load
- Leak tightness, corrosion and heat of motors and controllers
- Field of view and settings of the presence sensors
- Collisions over the full movement of all parts; only a series of positions was checked
- Electromagnetic interference between Starlink, LTE, radio and GNSS
- Range and battery life
