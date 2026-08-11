"command centres" of industrial operations
## Components of a SCADA System
- sensor & actuators: 
- **PLCs (Programmable Logic Controllers)**
- Monitoring system
- Historians

## **What is a PLC?**
industrial computer designed to control machinery and procces in real-world environment
## What is Modbus?
communication protocol industery devices use to talk to each other ,Easy to implement with no security 

| Type                  | Purpose                    | Values  | Example Use Cases                                 |
| --------------------- | -------------------------- | ------- | ------------------------------------------------- |
| **Coils**             | Digital outputs (on/off)   | 0 or 1  | Motor running? Valve open? Alarm active?          |
| **Discrete Inputs**   | Digital inputs (on/off)    | 0 or 1  | Button pressed? Door closed? Sensor triggered?    |
| **Holding Registers** | Analogue outputs (numbers) | 0-65535 | Temperature setpoint, motor speed, zone selection |
| **Input Registers**   | Analogue inputs (numbers)  | 0-65535 | Current temperature, pressure reading, flow rate  |
## Modbus Reconnaissance
**Step 1: Install PyModbus**
**Step 2: Establish Connection** `with python code`
**Step 3: Reading Holding Registers**