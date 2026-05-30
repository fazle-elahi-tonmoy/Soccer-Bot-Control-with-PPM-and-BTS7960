# Soccer Robot Control using FlySky FS-i6X PPM Receiver and BTS7960 Motor Driver

A custom differential drive control system developed for high-speed soccer robots using a FlySky FS-i6X radio transmitter, PPM receiver interface, and BTS7960 high-current motor drivers.

The project converts radio control commands into smooth differential drive motor outputs while maintaining predictable handling characteristics during aggressive forward, reverse, and turning maneuvers commonly required in robot soccer competitions.

Unlike many beginner RC robot implementations that directly map joystick values to motor speeds, this controller implements a custom discrete mixing algorithm that improves low-speed control, reduces motor jitter, and provides consistent turning behavior throughout the entire throttle range.

---

# Why This Project?

Robot soccer competitions require:

- Fast acceleration
- Precise steering
- Smooth low-speed control
- Reliable wireless operation
- High current motor driving

Most beginner implementations suffer from:

- Twitchy steering
- Uneven turning
- Motor jitter near joystick center
- Excessive PWM fluctuations

This controller was designed specifically to provide predictable handling for competitive soccer robots while keeping the software lightweight enough to run on an Arduino Nano.

---

# Features

- FlySky FS-i6X Radio Control
- PPM Signal Decoding
- Differential Drive Mixing
- Adjustable Speed Scaling
- Forward and Reverse Steering Compensation
- BTS7960 High Current Motor Driver Support
- Dead Zone Processing
- Motor Saturation Protection
- Real-Time Motor Mixing

---

# Hardware Used

| Component | Purpose |
|------------|----------|
| Arduino Nano | Main Controller |
| FlySky FS-i6X | Radio Transmitter |
| PPM Receiver | Radio Signal Input |
| BTS7960 Driver (x2) | Motor Driver |
| DC Gear Motors | Robot Propulsion |
| Battery Pack | Power Supply |

---

# System Architecture

```text
         FlySky FS-i6X
                │
          PPM Receiver
                │
                ▼

          Arduino Nano
                │

     ┌──────────┴──────────┐
     │                     │

     ▼                     ▼

 BTS7960 Left       BTS7960 Right
 Motor Driver       Motor Driver

     │                     │

     ▼                     ▼

 Left Motor         Right Motor
```

---

# Control Channels

The controller reads three channels from the transmitter.

| Channel | Function |
|----------|-----------|
| CH1 | Steering (Roll) |
| CH2 | Throttle |
| CH3 | Speed Scaling |

From the code:

```cpp
short throttle = ppm.read_channel(2);
short roll = ppm.read_channel(1);
short speed = map(ppm.read_channel(3),1050,1950,0,10);
```

---

# PPM Signal Processing

The FlySky receiver outputs standard RC pulse widths:

```text
1000 µs → Full Negative
1500 µs → Center
2000 µs → Full Positive
```

The controller uses:

```cpp
#define mid_val 1500
```

as the joystick center reference.

---

# Discrete Control Algorithm

Instead of directly using raw joystick values, the controller converts joystick movement into discrete motion levels.

From the code:

```cpp
forward =
min(((abs(throttle-mid_val))/35),10)
```

This converts the joystick into:

```text
-10 to +10
```

movement levels.

---

# Why Use Discrete Levels?

A raw RC signal contains noise.

Typical values:

```text
1498
1502
1497
1503
```

can cause motor jitter.

By converting movement into:

```text
0
1
2
3
...
10
```

the robot becomes much smoother and easier to control.

---

# Forward / Reverse Processing

The controller calculates:

```cpp
forward
```

from the throttle channel.

Result:

```text
Forward  = +10
Neutral  = 0
Reverse  = -10
```

---

# Steering Processing

Similarly:

```cpp
sideways
```

is calculated from the steering channel.

Result:

```text
Left  = -10
Right = +10
```

---

# Differential Drive Mixing

The robot uses custom motor mixing.

Forward motion:

```cpp
lmotor = forward + sideways;
rmotor = forward - sideways;
```

---

Example:

```text
Forward = 10
Sideways = 0
```

Results:

```text
Left Motor  = 10
Right Motor = 10
```

Robot moves straight forward.

---

Example:

```text
Forward = 10
Sideways = 5
```

Results:

```text
Left Motor  = 15
Right Motor = 5
```

Robot turns right while moving forward.

---

# Reverse Steering Compensation

One clever feature in the code is:

```cpp
(forward >= 0)
```

which changes the mixing equation when moving backward.

Forward:

```cpp
lmotor = forward + sideways;
rmotor = forward - sideways;
```

Reverse:

```cpp
lmotor = forward - sideways;
rmotor = forward + sideways;
```

---

# Why Reverse Mixing?

Without this correction:

```text
Push Left
```

while reversing would feel inverted.

The robot would appear to steer incorrectly.

This compensation ensures:

```text
Left Stick = Left Turn
```

regardless of whether the robot is moving forward or backward.

This makes the robot much easier to drive during fast soccer matches.

---

# Motor Saturation Protection

Motor commands are limited:

```cpp
if(lmotor > 10) lmotor = 10;
if(lmotor < -10) lmotor = -10;

if(rmotor > 10) rmotor = 10;
if(rmotor < -10) rmotor = -10;
```

This prevents:

- PWM Overflow
- Excessive Motor Commands
- Driver Saturation

---

# Speed Scaling System

Channel 3 acts as a speed multiplier.

From the code:

```cpp
speed =
map(CH3,1050,1950,0,10);
```

Motor output:

```cpp
motor(
lmotor*(spl+speed),
rmotor*(spr+speed)
);
```

where:

```cpp
spl = 15;
spr = 15;
```

---

## Speed Examples

### Minimum Speed

```text
speed = 0
```

Motor Gain:

```text
15
```

---

### Maximum Speed

```text
speed = 10
```

Motor Gain:

```text
25
```

This effectively creates a "gear selector" for the robot.

---

# Initial Safety Lock

The controller includes a safety feature.

From the code:

```cpp
if(forward == 0 && sideways == 0)
initial = 1;
```

The motors remain disabled until the operator first returns both sticks to neutral.

---

# Why This Matters

When powering the robot:

- Transmitter may not yet be connected
- Receiver may contain random values
- Sticks may not be centered

This prevents sudden unexpected movement immediately after startup.

---

# BTS7960 Motor Driver Interface

Motor direction:

```cpp
digitalWrite(...)
```

Motor speed:

```cpp
analogWrite(...)
```

Direction pins:

```cpp
Left Forward
Left Reverse

Right Forward
Right Reverse
```

PWM pins:

```cpp
Left PWM
Right PWM
```

---

# Motor Control Function

```cpp
motor(int a, int b)
```

receives:

```text
a = Left Motor Command
b = Right Motor Command
```

Positive:

```text
Forward
```

Negative:

```text
Reverse
```

Magnitude:

```text
Motor Speed
```

---

# Control Flow

```text
Radio Transmitter
          │
          ▼

      PPM Input
          │
          ▼

 Channel Decode
          │
          ▼

 Forward Calculation
 Steering Calculation
 Speed Calculation
          │
          ▼

 Differential Mixing
          │
          ▼

 Saturation Limit
          │
          ▼

 BTS7960 Output
          │
          ▼

 Robot Movement
```

---

# Applications

- Soccer Robots
- Combat Robots
- RC Robotics
- Differential Drive Platforms
- Autonomous Robot Base Testing
- Robotics Competitions
- Educational Robotics

---

# Repository Structure

```text
Soccer_Bot_Control_with_PPM_BTS7960/

├── Soccer_Bot_Control_with_PPM_BTS7960.ino
├── ppm.h
├── README.md
└── LICENSE
```

---

# Future Improvements

Potential future upgrades include:

- Exponential Steering Curves
- Adjustable Dead Zone
- PID Assisted Straight Driving
- ESP32 Migration
- OLED Telemetry Display
- Battery Monitoring
- Radio Failsafe System
- Brushless Motor Support
- Omnidirectional Drive Support

---

# Developer

**Developed by:**  
Fazle Elahi Tonmoy

Robotics Engineer  
Founder, Robodemy

Specializing in:

- Competitive Robotics
- Embedded Systems
- Motion Control Systems
- Industrial Automation
- STEM Education

---

# License

This project is released for educational, research, and robotics competition purposes.

You are welcome to study, modify, and adapt the project for learning, research, and non-commercial applications.

Attribution is appreciated when using this project as a reference for robotics development.