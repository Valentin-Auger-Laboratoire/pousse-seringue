# Medical devices: syringe pump, insulin pump and blood donation mixer

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/dispositifs-medicaux/

> Teaching tool: simplified models and plausible values. **Not a medical device.** It must never be used to set up a device or dose a drug.

## Why this project
In CPGE TSI (engineering preparatory class) lab sessions, I studied the control loop of a syringe pump and a blood donation mixer (a device that rocks and weighs the blood bag during a donation). I rebuilt both devices from scratch, without reusing anything from the lab subjects. I added a third device, the closed-loop insulin pump, which takes the same idea further: a machine that decides the dose on its own. The simulator follows each device from the mechanics to the patient, in plain JavaScript, with no library.

## 1. Syringe pump
- **Mechanical chain**: stepper motor (microstepping) or speed-controlled DC motor, gearbox, lead screw and plunger. The tool computes plunger speed, motor speed, volume per step, plunger force and remaining time.
- **Hydraulics**: Poiseuille pressure losses in the catheter (18 to 24 G) and tubing. The syringe and line are elastic (compliance C).
- **Safety**:
  - mechanical slack at start-up;
  - occlusion alarm at a pressure threshold;
  - anti-bolus (the plunger backs off on alarm);
  - near-empty syringe alarm.
- **Patient**: blood concentration (one-compartment model) for a fictitious drug with a short or long half-life.
- Animated chain and instantaneous flow over 20 s, showing the "packets" delivered by the stepper motor.

At 2 mL/h with a 50 mL syringe, the occlusion alarm goes off **27 minutes** after the blockage (t = C·P/Q). When the line is cleared, without anti-bolus, about 0.9 mL rushes into the vein at once.

## 2. Closed-loop insulin pump
- Virtual type 1 diabetic patient:
  - Bergman minimal model;
  - subcutaneous insulin absorption and carbohydrate digestion, two compartments each;
  - simple counter-regulation when glucose is low.
- Glucose sensor: one reading every 5 min, with a 10 min lag and noise.
- The pump delivers 0.05 U pulses; the remainder is carried over to the next decision.
- **Three modes**:
  - manual (basal + meal boluses);
  - closed loop only;
  - hybrid closed loop (loop + announced boluses).
- **Controller**: PID on sensor glucose, insulin-on-board limit, maximum rate, predictive suspend if glucose forecast 30 min ahead drops below 80 mg/dL.
- **Scenarios**: normal day, missed bolus, late bolus, unannounced snack, exercise (higher sensitivity), illness (insulin resistance).
- Metrics: time in range 70–180 mg/dL, time below 70, above 180, total insulin. A table compares the three modes on the same scenario.

The hybrid mode beats manual mode when the patient forgets a bolus or eats without announcing it. The exercise afternoon also shows the reverse: as sensitivity rises, the loop causes mild hypoglycaemia. The simulator shows it instead of hiding it.

## 3. Blood donation mixer
A blood mixer weighs the bag during the donation, rocks it to mix the blood with the anticoagulant, and clamps the tubing at the right volume. I handled one in a CPGE lab; the simulator follows its logic (controller, motors, weighing signals) with my own models.

- **7-state controller**, drawn as a graph and followed during the animation, with a timestamped log:
  E1 power off → E2 initialisation (clamp open, sensor test) → E4 waiting → E5 preparation and tare of the empty bag → E6 collection → E7 end (clamp closed) → E4 when the bag is removed. From E2, E5 or E6, a fault leads to E3 (rocking stopped, clamp closed).
- **Rocking linkage**: motor MA drives a crank, and a connecting rod tilts the plate. The plate angle comes from the geometric loop closure |AB| = L, solved with Newton's method. With a 10 mm crank and an attachment point 40 mm from the axis, the plate tilts by ±14.5°, and the motion is not quite sinusoidal.
- **DC rocking motor**: speed depends on voltage, and current follows the torque reflected through the gearbox (inertia and bag weight). The current ripple grows as the bag fills; an overcurrent signals a jammed plate.
- **Motorised clamp MC** with a travel time: the slower it is, the more blood flows after the decision.
- **Weighing chain**:
  - load cell and conditioner (S1: 1.70 V + 2.65 mV/g, slightly non-linear);
  - 0.8 s analogue RC filter (S2);
  - 12-bit conversion at 40 Hz;
  - linearisation (S3, 3-point calibration) or 2-point linear calibration;
  - tare of the empty bag.
- **Donation flow**: venous pressure under tourniquet, bag height, 16 G needle and tubing (Poiseuille), vein resistance. A 450 mL donation takes about 7.5 minutes.
- **Five ways to estimate the mass**, compared in a table:

  | Method | Result (target 450 mL) |
  |---|---|
  | Raw signal S1 | The clamp closes on a peak: −1.4 mL |
  | RC filter S2 | The mean of cos θ is less than 1: +7 mL |
  | Average over one oscillation | Same bias: +9 mL |
  | Encoder-angle correction | +0.5 mL |
  | Weighing when the plate crosses horizontal | +0.4 mL |

- **Faults to trigger** 2 minutes after the start:
  - unplugged sensor → E3;
  - jammed plate (overcurrent) → E3;
  - blocked vein (low flow for 60 s) → E3;
  - operator stop → E7 with an incomplete bag.
- Charts: S1 and S2 voltages over the whole donation, zoom on the last 30 seconds, currents of both motors, flow.

## Files
| File | Role |
|---|---|
| `dispositifs.js` | Simulation engine, including the blood mixer controller (testable with Node) |
| `index.html` | Interface, animations and charts, French / English |
| `tests/test.js` | Tests |

## Running the tests
```bash
node tests/test.js
```
328 checks. They cover:
- **Syringe pump, chain**:
  - cross-section πd²/4 and Q = S·v;
  - motor speed, step frequency, volume per step;
  - remaining time;
  - Poiseuille (proportional to L and to 1/d⁴).
- **Syringe pump, simulation**:
  - volume received equals Q·t in steady state;
  - delay caused by slack equals slack/Q;
  - occlusion delay equals C·P/Q for 5 syringe/flow pairs;
  - anti-bolus volume equals C·P, and C·P more in the patient without anti-bolus;
  - steady-state concentration;
  - near-empty alarm.
- **Insulin pump**:
  - stable equilibrium at 120 mg/dL with basal only;
  - no severe hypoglycaemia in any mode or scenario;
  - hybrid mode beats manual mode when a bolus is missed, when a snack is not announced and when the patient is ill;
  - 0.05 U pulses.
- **Blood mixer**:
  - J₀ compared with tabulated values;
  - plausible, decreasing flow;
  - linkage: closure |AB| = L within 10⁻¹² over a full turn, amplitude close to asin(r/b), periodic and non-symmetric motion;
  - sensor: linearisation exactly inverts the characteristic, 2-point calibration is wrong between its points;
  - controller: sequence E1 → E2 → E4 → E5 → E6 → E7 → E4, tare correct within 1 g, samples quantised on 12 bits, S2 smoother than S1;
  - volume within ±3 mL with angle correction and with horizontal weighing; positive bias of the RC filter and of the average;
  - rocking current increasing with mass and below the threshold; overcurrent if the plate is jammed;
  - each of the 4 faults leads to the right state, with an incomplete bag and the clamp closed.

## Limitations
- Plausible values, not those of a specific device. Linkage dimensions and motor and sensor constants are realistic choices, not those of the lab bench. The virtual patient is a simple model, far from the validated simulators used to approve real closed loops.
- The controller is a deliberately simple PID. Real pumps use more advanced algorithms (model predictive control, fuzzy logic), clinically validated.
- **Teaching tool, not a medical device.**

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
