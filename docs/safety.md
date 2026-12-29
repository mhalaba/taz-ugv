# Safety

TAZ weighs about 800 kg loaded and has a 5 kWh battery. Have a mechanical engineer and an electrician review the design before building it and the finished vehicle before using it. Check which rules apply to such a machine where you use it. The safety features below are meant to reduce risk; their effect depends on the parts you buy, the wiring and the settings.

## Limits

| Item | Limit |
|---|---|
| Payload | 300 kg, strapped to the lashing tabs, low and central |
| Speed | 0.3 m/s; up to 1 m/s only with the enable button held and nobody within 3 m |
| Slope, any direction | 20 degrees |
| Water without the leak test | 30 cm |
| Water after the leak test | 70 cm loaded, 50 cm empty, still water, firm bottom |
| People on the vehicle | none |

Mark these limits on the vehicle. The simulated maximum values in [testing.md](testing.md) are not limits for use.

## Remaining hazards

- **People near the wheels.** There is a blind spot of about 35 cm right beside the wheels (estimate). The sensor fields were not simulated.
- **People lying down.** The bumper starts about 43 cm above the ground and does not detect them. Only the presence sensors can, so test them with a dummy on the ground.
- **The bumper is a last resort** at 0.3 m/s. At higher speed the vehicle does not stop within its depth.
- **Tall grass** can trigger false stops. Never switch the sensors off because of it.
- **Crushing at the rocking axle.** Hands can be caught between tyre, frame and axle. Fit the warning label and work there only with the main disconnect locked.
- **Reaching the stops.** The side emergency stops sit about 34 cm in from the outer edge, so you reach over a wheel. The main disconnect is between the two left wheels.
- **Tipping.** In simulation the loaded vehicle stood at 32 degrees and tipped over at 36 degrees. High or loose cargo tips earlier.
- **Runaway on a slope.** If a brake fails on a steep slope, the vehicle can roll. Nobody stands below it.
- **Water.** Current can carry the vehicle away. On a slippery bottom it can lose traction and fail to climb out.
- **Battery.** A flooded, crushed or shorted battery can burn and release toxic, flammable gas. The relief valve must match the battery you buy and point away from people.
- **Loss of GNSS.** Odometry and IMU drift, mostly in turns. The vehicle has to slow down and stop.
- **Loss of the link.** The independent watchdog must stop it. Test this before every use.
- **Lifting during the build.** The chassis weighs about 95 kg, a wheel 41 kg, the battery 44 kg and the loaded cradle about 100 kg.

## Before every use

1. Test every emergency stop, both bumpers, all presence sensors and the wireless stop.
2. Switch off the transmitter: the vehicle must stop.
3. Release a stop: nothing may move until the relay is reset by hand.
4. Check straps, wheel bolts, the retaining washer of the rocker pin and the lanyard of the Starlink plate.
5. Before water, repeat the pressure test of both boxes.

## Never

- Ride on the deck or stand in front of, behind or below the vehicle on a slope.
- Bypass a stop, bumper, sensor or the drive lock of the charging socket.
- Charge below 0 C or after the battery box has let in water.
- Join the two breather hoses.
- Open the battery box without an electrician.
