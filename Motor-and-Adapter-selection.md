## 1. Hitting Mechanism – Joystick Controlled Arm

### Components Used
- 3 × MG995 Servo Motors  
- 1 × NEMA 17 Stepper Motor  

---

## A) MG995 Servo Motor (Arm Movement)

### Known / Assumed
- Operating Voltage = 6 V  
- Rated Torque (MG995) ≈ 10 kg-cm  
- Length of arm link (r) = 0.12 m  
- Mass handled by one servo (m) = 0.5 kg  
- Acceleration due to gravity (g) = 9.8 m/s²  

### Force Calculation
F = m × g  
F = 0.5 × 9.8  
F = 4.9 N  

### Torque Required
T = F × r  
T = 4.9 × 0.12  
T = 0.588 N·m  

### Torque in kg-cm
1 N·m = 10.2 kg-cm  

T = 0.588 × 10.2  
T = 5.99 kg-cm  

### Conclusion
- Required torque ≈ 6 kg-cm  
- Available torque (MG995) ≈ 10 kg-cm  

✅ MG995 servo motor is sufficient  

### Power Consumption (One Servo)
P = V × I  
Current ≈ 1 A (peak)  

P = 6 × 1  
P = 6 W  

### Total Power (3 Servos)
P = 3 × 6  
P = 18 W  

---

## B) NEMA 17 Stepper Motor (Base / Rotation)

### Known
- Rated Voltage = 12 V  
- Rated Current = 1.5 A  
- Holding Torque ≈ 4.2 kg-cm  
- Speed ≈ 200 RPM  

### Torque Check
4.2 kg-cm = 0.41 N·m  

This is sufficient for base rotation and positioning, not direct impact.

### Power Consumption
P = V × I  

P = 12 × 1.5  
P = 18 W  

---

## 2. Launching Mechanism – DC Motor

### Assumptions
- Ball mass = 2.7 g = 0.0027 kg  
- Launch wheel radius = 0.03 m  
- Target ball velocity ≈ 8 m/s  
- Motor voltage = 12 V  
- Motor current = 3 A  

### Force Required (Approx.)
F = m × a  

(assuming rapid acceleration)

F ≈ 0.5 N  

### Torque Required
T = F × r  
T = 0.5 × 0.03  
T = 0.015 N·m  

### Torque in kg-cm
T = 0.015 × 10.2  
T = 0.153 kg-cm  

### Conclusion
- Required torque ≈ 0.15 kg-cm  
- Typical DC motor torque ≈ 1–2 kg-cm  

✅ DC motor is more than sufficient  

### Power Consumption
P = V × I  

P = 12 × 3  
P = 36 W  

---

## 3. Total Power Consumption (Maximum)

| Component                  | Power |
|----------------------------|-------|
| 3 × MG995 Servo Motors     | 18 W  |
| NEMA 17 Stepper Motor      | 18 W  |
| DC Launch Motor            | 36 W  |
| Controller + Sensors       | ~3 W  |

### Total Maximum Power
≈ 75 W  

---

## Adapter Calculations

POWER VALUE = 2 × 5 × 1.2 = 12 V  

Based on the power value calculations, a **12 V – 2 A adapter** is suitable to run the motors.
