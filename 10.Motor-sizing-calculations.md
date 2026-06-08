Markdown
# Motor and Adapter Selection

## 10.1 MOTOR SIZING CALCULATIONS

### CONVEYOR MOTOR CALCULATIONS

Mass of load (box) = 0.1 kg

Acceleration due to gravity = 9.81 m/s²

Coefficient of friction = 0.5

Inclination angle = 35°

Roller diameter = 15 mm = 0.015 m

Efficiency = 0.9

Factor of Safety (FOS) = 1.5

Force required to move the box on inclined conveyor:

F = mg(sinθ + μcosθ)

F = 0.1 × 9.81 × (sin35° + 0.5cos35°)

F = 0.1 × 9.81 × (0.574 + 0.409)

F = 0.983 N

Torque required:

T = (F × D)/(2η)

T = (0.983 × 0.015)/(2 × 0.9)

T = 0.00819 N·m

Convert into kg·cm:

T = 0.00819 × 10.197

T = 0.0835 kg·cm

TOTAL TORQUE (INCLUDING F.O.S = 1.5)

Ttotal = 0.0835 × 1.5

Ttotal = 0.125 kg·cm

THEREFORE:

THE MOTOR SELECTED IS 12V DC GEARED MOTOR (60 RPM)

AVAILABLE TORQUE = 3.6 kg·cm

3.6 > 0.125

THEREFORE THE MOTOR IS SAFE FOR OPERATION.

---

## SERVO 1 CALCULATIONS (BASE ROTATION)

Mass supported by base servo = 0.25 kg

Arm length = 0.18 m

Force:

F = mg

F = 0.25 × 9.81

F = 2.4525 N

Torque:

T = F × r

T = 2.4525 × 0.18

T = 0.441 N·m

Convert into kg·cm:

T = 0.441 × 10.197

T = 4.49 kg·cm

TOTAL TORQUE (INCLUDING F.O.S = 1.5)

Ttotal = 4.49 × 1.5

Ttotal = 6.74 kg·cm

THEREFORE:

THE MOTOR SELECTED IS MG996R SERVO MOTOR

AVAILABLE TORQUE = 10 kg·cm

10 > 6.74

THEREFORE THE MOTOR IS SAFE FOR OPERATION.

---

## SERVO 2 CALCULATIONS (SHOULDER JOINT)

Mass supported = 0.20 kg

Arm length = 0.10 m

Force:

F = mg

F = 0.20 × 9.81

F = 1.962 N

Torque:

T = F × r

T = 1.962 × 0.10

T = 0.1962 N·m

Convert into kg·cm:

T = 0.1962 × 10.197

T = 2.0 kg·cm

TOTAL TORQUE (INCLUDING F.O.S = 1.5)

Ttotal = 2.0 × 1.5

Ttotal = 3.0 kg·cm

THEREFORE:

THE MOTOR SELECTED IS MG995 SERVO MOTOR

AVAILABLE TORQUE = 10 kg·cm

10 > 3.0

THEREFORE THE MOTOR IS SAFE FOR OPERATION.

---

## SERVO 3 CALCULATIONS (ELBOW JOINT)

Mass supported = 0.10 kg

Arm length = 0.08 m

Force:

F = mg

F = 0.10 × 9.81

F = 0.981 N

Torque:

T = F × r

T = 0.981 × 0.08

T = 0.0784 N·m

Convert into kg·cm:

T = 0.0784 × 10.197

T = 0.80 kg·cm

TOTAL TORQUE (INCLUDING F.O.S = 1.5)

Ttotal = 0.80 × 1.5

Ttotal = 1.20 kg·cm

THEREFORE:

THE MOTOR SELECTED IS MG995 SERVO MOTOR

AVAILABLE TORQUE = 10 kg·cm

10 > 1.20

THEREFORE THE MOTOR IS SAFE FOR OPERATION.

---

## SERVO 4 CALCULATIONS (HOOK MECHANISM)

Mass lifted = 0.10 kg

Hook length = 0.02 m

Force:

F = mg

F = 0.10 × 9.81

F = 0.981 N

Torque:

T = F × r

T = 0.981 × 0.02

T = 0.0196 N·m

Convert into kg·cm:

T = 0.0196 × 10.197

T = 0.20 kg·cm

TOTAL TORQUE (INCLUDING F.O.S = 1.5)

Ttotal = 0.20 × 1.5

Ttotal = 0.30 kg·cm

THEREFORE:

THE MOTOR SELECTED IS MG90S SERVO MOTOR

AVAILABLE TORQUE = 2.2 kg·cm

2.2 > 0.30

THEREFORE THE MOTOR IS SAFE FOR OPERATION.

---

# 10.2 ADAPTER CALCULATIONS

## 12V ADAPTER CALCULATION (CONVEYOR)

DC Geared Motor Current = 500 mA

Including F.O.S = 1.2

I = 500 × 1.2

I = 600 mA

THEREFORE:

THE ADAPTER SELECTED IS 12V, 5A ADAPTER

WHICH IS SUFFICIENT TO DRIVE THE CONVEYOR MOTOR SAFELY.

---

## 5V ADAPTER CALCULATION (ESP32 AND SERVO MOTORS)

MG996R Servo Current = 900 mA

MG995 Servo Current = 900 mA

MG995 Servo Current = 900 mA

MG90S Servo Current = 650 mA

ESP32 + IR Sensor Current = 100 mA

Total Current:

I = 900 + 900 + 900 + 650 + 100

I = 3450 mA

Including F.O.S = 1.2

Ifinal = 3450 × 1.2

Ifinal = 4140 mA

Ifinal = 4.14 A

THEREFORE:

THE ADAPTER SELECTED IS 5V, 5A ADAPTER

WHICH IS SUFFICIENT TO POWER THE ESP32, IR SENSOR AND ALL SERVO MOTORS SAFELY.

---

## CONCLUSION

Selected Components:

- Conveyor Motor : 12V DC Geared Motor (60 RPM)
- Base Servo : MG996R
- Shoulder Servo : MG995
- Elbow Servo : MG995
- Hook Servo : MG90S
- Conveyor Power Supply : 12V, 5A Adapter
- Control Power Supply : 5V, 5A Adapter

The selected motors and adapters satisfy the torque and current requirements of the automated pick-and-place robotic arm with conveyor system.