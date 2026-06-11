7.1 MOTOR SIZING CALCULATIONS
SCISSOR DOOR MOTOR CALCULATIONS

Mass of one acrylic door = 28.7 g

Mass of two doors

= 28.7 × 2

= 57.4 g

Total force acting on one door

= 0.0287 × 9.81

= 0.281 N

Distance from hinge to center of gravity

= 13.5 / 2

= 6.75 cm

= 0.0675 m

Torque required to lift one door

= Force × Distance

= 0.281 × 0.0675

= 0.019 N-m

Factor of Safety = 5

Design Torque

= 0.019 × 5

= 0.095 N-m

= 95 N-mm

Available torque of SG90 Servo

= 0.176 N-m

= 176 N-mm

Therefore,

176 N-mm > 95 N-mm

THEREFORE:- THE MOTOR SELECTED IS SG90 SERVO MOTOR WHICH PRODUCES A TORQUE OF 0.176 N-m AND HAS A CURRENT RATING OF 250 mA.

REAR LEFT WHEEL MOTOR CALCULATIONS

Vehicle mass = 1 kg

Coefficient of rolling resistance = 0.05

Force required

= 0.05 × 1 × 9.81

= 0.49 N

Wheel radius

= 2.5 cm

= 0.025 m

Torque required

= 0.49 × 0.025

= 0.0123 N-m

Factor of Safety = 3

Design Torque

= 0.0123 × 3

= 0.0369 N-m

= 36.9 N-mm

Available torque of DC geared motor

= 0.05 N-m

= 50 N-mm

Since,

50 N-mm > 36.9 N-mm

THEREFORE:- THE MOTOR SELECTED IS 6V DC GEARED MOTOR WHICH PRODUCES A TORQUE OF 0.05 N-m AND HAS A CURRENT RATING OF 300 mA.

REAR RIGHT WHEEL MOTOR CALCULATIONS

Vehicle mass = 1 kg

Coefficient of rolling resistance = 0.05

Force required

= 0.05 × 1 × 9.81

= 0.49 N

Wheel radius

= 2.5 cm

= 0.025 m

Torque required

= 0.49 × 0.025

= 0.0123 N-m

Factor of Safety = 3

Design Torque

= 0.0123 × 3

= 0.0369 N-m

= 36.9 N-mm

Available torque of DC geared motor

= 0.05 N-m

= 50 N-mm

Since,

50 N-mm > 36.9 N-mm

THEREFORE:- THE MOTOR SELECTED IS 6V DC GEARED MOTOR WHICH PRODUCES A TORQUE OF 0.05 N-m AND HAS A CURRENT RATING OF 300 mA.

7.2 ADAPTER CALCULATIONS
5V ADAPTER CALCULATIONS

Current consumed by ESP32

= 0.25 A

Current consumed by 2 SG90 Servo Motors

= 2 × 0.25

= 0.50 A

Miscellaneous Components

= 0.15 A

Total Current

= 0.25 + 0.50 + 0.15

= 0.90 A

Factor of Safety = 1.5

Required Current

= 0.90 × 1.5

= 1.35 A

ADAPTER SELECTION

THEREFORE:- THE ADAPTER SELECTED IS A 5V-2A DC ADAPTER FOR POWERING THE ESP32 AND TWO SG90 SERVO MOTORS.

12V ADAPTER CALCULATIONS

Current consumed by Left DC Motor

= 0.30 A

Current consumed by Right DC Motor

= 0.30 A

Total Current

= 0.60 A

Factor of Safety = 1.5

Required Current

= 0.60 × 1.5

= 0.90 A

ADAPTER SELECTION

THEREFORE:- THE ADAPTER SELECTED IS A 12V-2A DC ADAPTER FOR POWERING THE TWO REAR WHEEL DC MOTORS THROUGH THE MOTOR DRIVER.