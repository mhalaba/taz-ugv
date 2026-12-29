# Navigation and communication

## Starlink mount

The hoop at the front carries a tilting head with a quick-change plate. Each terminal has its own plate and set of clamps, held by four M8 knobs and a steel lanyard.

| Terminal | Size in the model, mm | Plate and clamp |
|---|---|---|
| Mini | 298.5 x 259 x 38.5 | `plate-mini`, `clamp-mini` |
| Standard | 383 x 594 x 39.7 | `plate-standard`, `clamp-standard` |
| Performance | 396 x 609 x 40 | `plate-performance`, `clamp-performance` |

- Measure your terminal before ordering its plate.
- The model is drawn with the Mini. The two larger terminals were checked for collisions only.
- Four clamps hold the terminal from above; the folded edges of the plate stop it front and back.
- The hoop slides down by 140 mm for transport.
- Mini runs from 12-48 V. Power the other terminals as their maker says.

## Positioning

- **Dual-antenna GNSS.** Two multi-band antennas (L1/L2/L5) stand 640 mm apart on the hoop, at the same height. Two antennas give heading even when the vehicle stands still. Measure the distance and enter it in the receiver.
- **Wheel odometry.** A speed sensor in every wheel motor. The vehicle turns by skidding, so odometry drifts most in turns.
- **IMU.** In the navigation module on the lower hoop bar.
- **GNSS loss.** The vehicle slows down and continues on odometry and IMU for a short time only, then stops.
- **Cameras.** One faces forward from the headboard, one backward from the right rear post, tilted 15 degrees down. Show the image that matches the driving direction.

There is no lidar and no obstacle avoidance. The presence sensors only slow or stop the vehicle.

## Links

1. Starlink
2. LTE
3. Radio

Use them in this order, with automatic fallback. If all are lost, the watchdog stops the vehicle and the brakes engage. The wireless emergency stop is a separate system and does not depend on any of these links.

## Navigation module

The printed housing on the hoop takes a dual-antenna GNSS receiver, IMU, on-board computer, LTE modem and radio within 260 x 96 x 78 mm. Two whip antennas serve LTE and radio. Software is not part of this project.
