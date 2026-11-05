# XR Emergency Response

**A workplace fire-safety simulation in WebXR.** The smoke detector starts to beep. You have to identify the emergency, raise the alarm, deal with the fire safely, choose the right exit, help a colleague and reach the assembly point.

**Run the drill:** `https://lindiwed-collab.github.io/AR-VR-Portfolio/XR-Emergency-Response/`

Plays on a laptop, on a phone, or in a VR headset. No install, no account.

![XR Emergency Response](screenshots/02-fire.png)

> **Please note:** this is a training demo built for learning and for a portfolio. It is not a substitute for official fire safety training. Always follow your own workplace's procedures.

## The scenario

| Stage | What you do |
| --- | --- |
| Identify | Find the smoking extension lead and decide what the emergency is |
| Raise the alarm | Make the right first choice, then press the red call point on the wall |
| Deal with the fire | Pick the correct extinguisher for an electrical fire (CO2), then use it with P.A.S.S. |
| Leave safely | Choose between four exits: a smoke-filled stairwell, a blocked exit, a lift and the clear fire exit |
| Help a colleague | Sam has hurt an ankle. Decide how to help, and Sam follows you out |
| Assembly point | Reach the car park, report to the fire warden and answer three safety questions |

Ten decisions are scored. Wrong choices cost points, and the smoke keeps spreading while the clock runs.

## The emergency report

At the end you get a report with **response time**, **safety decisions** (accuracy across every choice you made), **correct actions** (decisions right first time, out of 10), **evacuation route**, **team assistance**, a **final score** and a level: *Safety Ready*, *Safety Aware* or *Needs Practice*. Anything you got wrong is listed with the correct safety lesson.

## Controls

| Device | Move | Look | Interact |
| --- | --- | --- | --- |
| Laptop or desktop | `W A S D` or arrow keys | Drag the mouse | Click |
| Phone or tablet | On-screen thumb stick | Drag, or move the phone | Tap |
| VR headset | Left stick | Turn your head, right stick snap-turns | Trigger |

## Screenshots

| | |
| --- | --- |
| ![Identify](screenshots/03-identify.png) | ![Extinguishers](screenshots/04-extinguishers.png) |
| ![PASS](screenshots/05-pass.png) | ![Exits](screenshots/06-exits.png) |
| ![Assembly](screenshots/07-assembly.png) | ![Report](screenshots/08-report.png) |

## What it demonstrates

- **Scenario and simulation design:** a branching, consequence-driven training scenario with a clear learning goal at every step
- **Spatial interaction:** objects you find, choose and use in 3D, not just menus
- **Decision-making and scoring:** two different metrics (accuracy and first-time-right), a time score and a leveled result
- **Real-time feedback:** rising smoke, a clock, alarms and a plain-language explanation whenever you choose wrongly
- **Accessibility:** works in a normal browser first, with VR as an upgrade

## Built with

- [A-Frame](https://aframe.io) 1.7.0 (MIT licence), bundled in `assets/aframe.min.js`
- WebXR, JavaScript, HTML Canvas and the Web Audio API
- No image, model or sound files: the building, the fire and every sound are generated in code

## Tweak it

Near the top of the script in `index.html` there is a **Settings** block:

```js
const SMOKE_FULL_SECONDS = 240;   // seconds until the office is full of smoke
const TIME_TARGET = 180;          // finish within this many seconds for a full time score
const TIME_ZERO = 480;            // the time at which the time score reaches zero
```

## Author

Lindiwe Dlomo, Johannesburg, South Africa
[LinkedIn](https://linkedin.com/in/lindiwedlomo-b50050b8) | [GitHub](https://github.com/LindiweD-Collab)
