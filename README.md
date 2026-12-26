# VEX Spin Up

Embedded C++ autonomous firmware for a 2022–23 VEX Robotics Competition robot, built with **PROS (RTOS)** and **OkapiLib**.

## Hardware Overview

| Subsystem | Components |
| --- | --- |
| **Drivetrain** | 6-motor differential drive |
| **Localization** | 3 unpowered tracking ("dead") wheels with encoders + IMU |
| **Mechanisms** | Disc intake, motorized catapult with pneumatic boost, limit switch (auto-reload), optical sensor |

## Software Architecture

| Path | Responsibility |
| --- | --- |
| [`Robot/src/main.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/main.cpp) | Entry points and RTOS task setup |
| [`Robot/src/systems/`](https://github.com/franklin-yuan/VEX-Spin-Up/tree/main/Robot/src/systems) | Odometry, PID, Pure Pursuit, and mechanism control |
| [`Robot/src/autons/`](https://github.com/franklin-yuan/VEX-Spin-Up/tree/main/Robot/src/autons) | 15s match and 60s solo autonomous routines |
| [`Robot/src/path.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/path.cpp) | Waypoints exported from the [Path Generator](https://github.com/franklin-yuan/path-generator) |

**RTOS Concurrency ([`main.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/main.cpp#L58-L65)):**
* **Odometry task:** Updates global `(x, y, heading)` every 30 ms.
* **Catapult task:** Auto-reloads the launcher via limit switch in the background while driving.

## Motion Control

### Odometry ([`odom.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/odom.cpp))
* Uses 3 unpowered tracking wheels (2 parallel, 1 lateral) to prevent drive-wheel slip from corrupting position estimates.
* Fuses wheel-derived heading with the IMU every 30 ms to reduce drift.

<img src="https://lemlib.readthedocs.io/en/v0.5.1/_images/tracking_wheel_distance.png" width="360" alt="Two parallel tracking wheels and a lateral tracking wheel relative to the tracking centre">

Tracking wheel layout from [LemLib](https://lemlib.readthedocs.io/en/v0.5.1/tutorials/2_configuration.html). Dimensions are illustrative.

```cpp
dtheta = (dR - dL) / (d1 + d2);
dx = (dR + dL) / 2.0;
```

### Pure Pursuit ([`pp.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pp.cpp))
* Follows curved paths continuously by steering toward the lookahead circle intersection.
* **Reverse support:** [`lookAhead_f()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pp.cpp#L76-L123) advances strictly in waypoint order.
* **Differential kinematics:** [`findMotorVel()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pp.cpp#L151-L158) maps arc curvature to left/right wheel velocities.
* **External tooling:** Routes are drawn in [Path Generator](https://github.com/franklin-yuan/path-generator) and exported to [`path.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/path.cpp#L4).

<img src="https://drive.google.com/uc?export=view&amp;id=1jmdqr-PTy_d3cYwSzLCHyDsnREXv7anS" width="400" alt="Pure Pursuit geometry">

Diagram from [Basic Pure Pursuit](https://wiki.purduesigbots.com/software/control-algorithms/basic-pure-pursuit) by Sarah Xiang, Purdue SIGBots Wiki.

```cpp
double l = v * (2 + pp::signedCurv * pp::robotWidth) / 2;
double r = v * (2 - pp::signedCurv * pp::robotWidth) / 2;
```

### PID Control & Recovery ([`pid.cpp`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pid.cpp))

| Routine | Function | Feedback |
| --- | --- | --- |
| [`pidDrive()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pid.cpp#L180-L220) | Linear distance + heading hold | Odometry + IMU |
| [`pidTurn()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pid.cpp#L29-L49) | Fixed-angle turn | IMU |
| [`pidTurnToPoint()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/pid.cpp#L74-L103) | Dynamic aiming at field `(x, y)` | Odometry bearing + IMU |

* Runs on a 20 ms loop with heading error [wrapped to `[-180°, 180°]`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/util.cpp#L8-L10) for shortest-path turns.
* **Drift recovery:** `pidTurnToPoint()` calculates the goal bearing from live odometry after each path so stopping drift doesn't affect shots.
* **Noise filtering:** [`driveUntilRoller()`](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/src/systems/drive.cpp#L31-L54) requires 3 consecutive optical proximity readings above threshold, with a timeout fallback.

## Build

Requires the PROS CLI with [PROS 3.7.3 and OkapiLib 4.8.0](https://github.com/franklin-yuan/VEX-Spin-Up/blob/main/Robot/project.pros):

```bash
cd Robot
pros make
```