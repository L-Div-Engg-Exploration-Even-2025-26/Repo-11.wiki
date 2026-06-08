# MOTOR SIZING CALCULATIONS

# 7.1 MOTOR SIZING CALCULATIONS

## WHEEL MOTOR CALCULATIONS

Mass of foam sheet chassis = 0.05 kg

Mass of 2 DC gear motors = 0.40 kg

Mass of 2 BO motors = 0.12 kg

Mass of MG995 servo motor = 0.055 kg

Mass of ESP32 = 0.03 kg

Mass of 2 L293D motor drivers = 0.04 kg

Mass of nuts and bolts = 0.01 kg

### Total Mass

M = 0.05 + 0.40 + 0.12 + 0.055 + 0.03 + 0.04 + 0.01

M = 0.705 kg

### Total Force

F = M × g

F = 0.705 × 9.81

F = 6.92 N

Coefficient of rolling friction

μ = 0.3

### Net Force Required

Fn = μ × F

Fn = 0.3 × 6.92

Fn = 2.08 N

Wheel Diameter = 65 mm

Wheel Radius

r = 32.5 mm

r = 0.0325 m

### Required Torque

T = Fn × r

T = 2.08 × 0.0325

T = 0.0676 N-m

### Total Torque (Including F.O.S = 1.5)

Ttotal = 0.0676 × 1.5

Ttotal = 0.1014 N-m

### Therefore

The selected 100 RPM DC geared motors provide sufficient torque and are suitable for driving the floor cleaning robot.

---

## SERVO MOTOR CALCULATIONS

Mass of paint roller = 0.25 kg

### Force on Roller

F = m × g

F = 0.25 × 9.81

F = 2.45 N

Distance from servo shaft to roller center = 0.10 m

### Required Torque

T = F × r

T = 2.45 × 0.10

T = 0.245 N-m

### Total Torque (Including F.O.S = 1.5)

Ttotal = 0.245 × 1.5

Ttotal = 0.3675 N-m

### Therefore

The selected MG995 servo motor produces approximately 10 kg-cm torque and is suitable for lifting and lowering the paint roller.

# 7.2 ADAPTER CALCULATIONS

## 12V ADAPTER CALCULATIONS

Current required by one 100 RPM motor = 0.3 A

Current required by two motors

I = 2 × 0.3

I = 0.6 A

Current required by one 75 RPM BO motor = 0.15 A

Current required by two BO motors

I = 2 × 0.15

I = 0.3 A

### Total Current

Itotal = 0.6 + 0.3

Itotal = 0.9 A

Including Factor of Safety = 1.5

Irequired = 0.9 × 1.5

Irequired = 1.35 A

### Power Required

P = V × I

P = 12 × 1.35

P = 16.2 W

### Therefore

A 12V, 2A adapter is selected to power the wheel motors and mop motors.

---

## 5V ADAPTER CALCULATIONS

ESP32 Current = 0.24 A

MG995 Servo Current = 0.5 A

### Total Current

Itotal = 0.24 + 0.5

Itotal = 0.74 A

Including Factor of Safety = 1.5

I required = 0.74 × 1.5

 I required = 1.11 A

### Power Required

P = V × I

P = 5 × 1.11

P = 5.55 W

### Therefore

A 5V, 2A adapter is selected to power the ESP32 and MG995 servo motor.