# Tesla Model S Rear Small Drive Unit — Creep and Regenerative Braking Experiments

An original Tesla Model S rear Small Drive Unit is running on a stationary test bench. The brake switch gives the inverter an electrical indication. In the car, the vehicle network (CAN) would also carry brake-pressure information. We wanted to see how that information affects low-speed rotation and regenerative braking.

Both experiments used the same basic simulator settings, including the equivalents of **Creep Off** and **Standard regeneration**. In Experiment 1 the simulator reported a constant brake-pressure value regardless of the switch position. In Experiment 2 it changed the reported value in response to the switch. Both values were simulated. We had no hydraulic pressure measurement.

| Observation | Experiment 1 — Constant pressure | Experiment 2 — Brake-dependent pressure |
|---|---|---|
| Brake-pressure information | Fixed | Followed the switch |
| Drive selected with brake applied | Motor stationary | Motor stationary |
| Brake released without touching the accelerator | Remained stationary | Began turning |
| Settled motor speed without accelerator input | 0 RPM | About 337 RPM |
| Brake reapplied during creep | No sustained creep to test | Motor slowed towards rest |
| Brake released again during rundown | No equivalent test | Motor sped up again without accelerator input |
| Accelerator pressed | Motor accelerated | Motor accelerated |
| Accelerator released at speed | Opposing torque requested twice | Opposing torque requested |
| Low speed after lift-off | Both runs eventually reached zero | Speed returned to about 337 RPM |
| Final brake application | Unnecessary to reach zero in these runs | Motor slowed to reported zero RPM |
| Calculated generating capability | Retained during the exercises | Retained during the exercises |

The most revealing moment came partway through Experiment 2. The motor was slowing when the brake switch was released again. With the accelerator still untouched, the motor picked up speed and settled close to its earlier speed. It behaved much like an automatic car that creeps forward, even with the Creep Off setting equivalent.

Around 340 motor revolutions per minute (RPM), the low-speed behaviour became especially clear. Both experiments showed a brief rise in speed during at least one rundown. Only Experiment 2 sustained rotation afterwards. The exact speed depends on the conditions on this unloaded bench.

Reapplying the switch at low speed mainly appeared to remove the small contribution keeping the motor turning. The subsequent slowing resembled coasting. Lifting off the accelerator at higher speed produced a much clearer braking request and negative calculated motor power. The recordings cannot tell us how much energy, if any, returned to the battery.

Overall, brake-pressure information appears to influence whether the inverter sustains a small positive torque at low speed. The switch position alone did not explain the difference between the experiments. The last recording ended very shortly after the motor first reported zero speed, so it tells us little about remaining stationary.

> [!WARNING]
> This is experimental bench research involving high voltage and potentially dangerous currents. The motor can produce torque and rotate without accelerator input. Earlier experiments showed rotation even with the electrical brake switch applied. The switch does not physically stop or restrain the motor on this fixture. These observations do not establish safe operation in a vehicle.
