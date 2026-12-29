# Build instructions

Read [safety.md](safety.md) first. All welding is done by a qualified welder and all electrical work by an electrician. Have a mechanical engineer and an electrician review the design before you start.

Tools: welding fixture or table with clamps, hoist rated for at least 500 kg, four stands rated for at least 500 kg each, platform jack, torque wrench, 10, 13, 16, 17 and 18 mm wrenches, rivet gun, 4.9, 5 and 10 mm drills, M6 and M8 taps, 40 H7 reamer.

## 0. Buy and measure

1. Buy the wheel motors, battery and controller box first. In the model their sizes are assumed.
2. Measure the motor flange, bolt pattern, battery and boxes. The motor cable must leave through the centre of the flange. The battery is at most 442 x 400 x 133 mm.
3. If anything differs from the model, change the model before ordering steel. Minimum values are in the [shopping list](shopping-list.md).

## 1. Cut the material

Follow the [cut list](cut-list.md). Order laser-cut and bent parts from the files in [`cad`](../cad).

## 2. Make the parts

1. **Chassis.** Lay the rails and cross members flat, tack them and measure the diagonals. Weld the M12 and M10 bushes into the tubes before closing the frame. Weld the three braces into the corners between the cross members. Align the pin hangers on one common 35 mm bar so that their holes share an axis. The tow eyes pass through the bumper; weld them on both sides.
2. **Chassis finish.** Chase the M12 and M10 threads after welding and plug them. Prime, then paint.
3. **Front axle.** The hub tube passes right through the beam. The wheel flanges must be parallel. Ream the bore to 40 H7 only after welding. Mask the bore and flange faces, then paint.
4. **Rear axle.** Bolt the upper flanges to a straight plate while welding. Paint.
5. **Belly cradle.** Lay the runners level, join them with the stops and weld on the 6 posts, flush with the ends of the runners.
6. **Hoop.** Check that the legs slide into the chassis sockets before final welding. Paint the legs thinly.
7. **Tailgate.** Tack the hinges on an 8 mm pin held in the chassis. Paint.
8. **Rocker pin and bushings.** Turn the pin to 35 mm, smooth over its full length, with a 56 mm head and an M12 thread 30 mm deep in its end. Turn the bushings to 40 mm outside for a press fit and 35.3 mm inside.
9. **Starlink plate and clamps.** Order from the STEP file for your terminal, including bends. Tap four M8 holes for the knobs and the M6 holes for the clamps. Glue 0.5 mm of rubber under each clamp lip.
10. **Tilting head.** Cut a 170 x 170 x 6 mm plate and two 6 mm arms. Hold the arms on a common M8 bolt and weld. Paint.
11. **Deck, headboard, side boards, battery box lid.** Order from the DXF files and break the edges.
12. **Skid plate and cradle feet.** Bend the ends of the skid plate up. Grind the edges.
13. **Battery box.** Weld with continuous seams. Flatten the top rim, because the gasket sits on it. Plug the holes, fill the box with water for an hour and repair every spot that sweats. Paint inside and outside.
14. **Lid gasket.** Cut it from one piece, using the lid as a template.
15. **Mudguards.** Roll the sheet to a 419 mm radius and weld it to its two arms. Blunt all edges. Paint.
16. **Sensing bumper beams.** Bolt the flanges to the chassis bumper while tacking. Cap the beam ends. Paint.
17. **Breather pipes.** Bend the two pipes with the outlet pointing down.
18. **Sensor brackets and side arms.** Bolt the arm flanges to the chassis while tacking so that the arms sit level. Paint.
19. **Printed parts.** Print the navigation module housing in ASA and the rear camera bracket in PETG with 4 walls and 40% infill. Files are in [`print`](../print).

## 3. Running gear

1. Put the chassis upside down on four stable trestles with a hoist. It weighs about 95 kg.
2. Screw in the two rubber bump stops with threadlocker.
3. Press the bushings into the front axle until the collar meets the tube.
4. Grease the pin and push it through from the front. Clamp the collar behind it, then fit the retaining washer with an M12 bolt and threadlocker. The axle must rock freely without end play. Keep your hands out of the gap between axle and frame.
5. Bolt on the rear axle with 8 M12 bolts and washers, tightened crosswise to about 80 Nm.
6. Turn the chassis over with a hoist, never by hand. Put the stands under the main rails so that the wheels can turn freely.
7. Have a tyre shop mount the tyres, at the pressure on the sidewall. Insert 4 M12 bolts into each flange from the wheel side before mounting it.
8. Mount the wheels with two people and a jack; each weighs about 41 kg. Slide the mudguard foot onto the axle beam behind the flange. The wheel bolts pass through both. Tighten the nuts from inside, crosswise, to about 80 Nm.
9. Pull each motor cable through the flange hole and the inside of the axle beam, with a grommet in every hole. Never route it past the tyre.

## 4. Battery and electronics

1. Weld the skid plate and feet to the cradle with short alternating seams before the box goes in. Paint.
2. **Leak test, without battery or electronics.** Fit plugged glands, valve, gasket, lid and hose. Close the empty controller box and contactor box too. Weigh each box down and submerge it for an hour with 30 cm of water above its lid. It must stay dry inside. Alternatively apply 5 kPa through the hose and check with soapy water; the pressure must hold for 10 minutes. Without this test, do not drive into more than 30 cm of water.
3. With the main disconnect open and the poles taped, lift the battery into its box with two people or a hoist. It weighs about 44 kg.
4. Mount the class T fuse behind the battery and connect it to the positive pole with the shortest possible cable. Bring the cables out through the three rear glands. The breather hose goes to the front gland. The relief valve points down.
5. Grease the gasket thinly. Tighten the 20 M6 lid screws crosswise to about 6 Nm in three passes. Glue the thicker rubber pad on the lid; it bears on the frame.
6. Bolt the controller box to the cradle with four M8 bolts through its own feet. There are 82 mm between glands and box: bend the cables in a gentle arc, clear of the sheet metal.
7. Raise the cradle with a platform jack. The set weighs about 100 kg. Keep hands and head out until all 6 M12 bolts are tight (about 80 Nm).
8. Fit the main disconnect and charging socket on the middle posts and the contactor box on the left rail, with M6 screws in rivet nuts. The left breather pipe serves the battery, the right one the controllers. Never join them with a hose or tee. Clamp each hose and fit a tee for the pressure test.
9. Wire the vehicle as described in [electrical.md](electrical.md).

## 5. Body, sensors and mast

1. Lay the deck, drill the cross members 5 mm through its holes, tap M6 and fit the 27 screws with threadlocker. The heads must sit flush.
2. Rivet the side boards and headboard with 4.8 mm rivets about every 150 mm. Seal the holes with paint.
3. Fit lamps, cameras and the six emergency stops (two front, two rear, one on each side). The rear camera sits on its bracket on the right rear post and looks 15 degrees down.
4. Bolt on each sensing bumper with 8 M10 bolts and threadlocker, about 45 Nm. Fit the foam as its maker says and connect it to the safety relay.
5. Fit the six presence sensors: two front, two rear, one on each side. Settings are in [electrical.md](electrical.md).
6. Hang the tailgate on its hinge pins and secure them with split pins. Fit the latches from inside.
7. Hang the navigation module on two U-bolts under the lower hoop bar. Mount both GNSS antennas at the same height and hand-tighten the whip antennas. Leave the ball tips on; they are meant to protect eyes. Put the beacon on the lower bar.
8. Fit the tilting head with M8 bolts and lock nuts. Hold the plate with the 4 knobs and clip the steel lanyard through the holes in head and plate. Clamp the terminal with the four clamps and M6 screws with threadlocker.
9. With two people, slide the hoop into the sockets and lock it with M10 bolts on both sides. It can be lowered by 140 mm for transport.

## 6. Commissioning

1. Set up navigation and links as in [navigation-and-communication.md](navigation-and-communication.md).
2. **On stands**, wheels in the air, nobody near, low power: check the direction of each wheel. Press every emergency stop, press each bumper in several places, stand in front of each sensor, then switch off the transmitter. The wheels must stop every time. Release the stop or bumper: nothing may move. Do not go on if anything fails.
3. **Water.** Up to 30 cm is allowed from the start; deeper only after the empty boxes passed the leak test. Before every ford apply 5 kPa through the tee in each hose; it must hold for 10 minutes. Then at most 70 cm loaded and 50 cm empty, still water and firm bottom only. Mark these depths on the vehicle. Repeat the test after opening a lid or gland.
4. **First drives.** Closed area, at most 1 m/s, everyone more than 3 m away, nobody on the deck. Test the brakes loaded on a ramp with nobody below. Then drive with 100, 200 and 300 kg, strapped to the lashing tabs, low and central.
5. After the first hour, retighten all M12 bolts and inspect the welds.
