
# n.Tec‑5 Back-End: Wiki & FAQ

**n.Tec‑5** is an AI-based engine tuning system. It acts like a custom ECU that reads sensor data and automatically updates tuning maps like fuel, boost, and lambda. Inspired by MoTeC, it’s designed for motorsport, simulation, or embedded automotive use.

---

## 1. What It Does

- Automatically updates engine tuning in real time
- Uses AI to decide how to adjust maps
- Supports fuel, boost, lambda, DRS, and brake stability
- Can be used with simulators, real cars, or as a backend to a GUI
- Works headlessly or with logging/APIs

---

## 2. Main Features

- **AI Tuner**: Predicts whether to increase, decrease, or keep tuning parameters.
- **Tuner**: Makes the actual changes to fuel or boost maps.
- **Detuner**: Safely reduces performance when parts degrade.
- **Lambda Controller**: Keeps air–fuel ratio (AFR) within target.
- **Aero Controller**: Adjusts DRS and braking control.
- **BaseMap**: Saves current calibration data in a YAML file.

---

## 3. Workflow Overview

```
[ Sensor Inputs ]
       |
+------+------+
|             |
AI Tuner    Detuner
   |           |
   +-----+-----+
         |
      Tuner
         |
+--------+--------+
|                 |
Aero Controller  Lambda Controller
         |
     Update BaseMap
```

---

## 4. Example YAML Configs

### `configs/base_map.yaml`

```yaml
fuel_map: 1.0
boost_map: 1.0
```

### `configs/tuning_config.yaml`

```yaml
gradient_step: 0.01
detune_gradient_step: 0.01
lambda_target: 1.0
lambda_adjustment_step: 0.01
tolerance: 0.05
```

---

## 5. Code Snippets

### Gradient Update

```python
tuner.apply_gradient_increment("fuel_map", +1)
```

### Lambda Correction

```python
lam_ctrl.update_lambda(sensor_lambda=1.1)
```

### Detune Example

```python
detuner.check_part_degradation({'turbo': True})
```

### Predict With AI

```python
ai.predict_adjustment([steering, throttle, lambda_error])
```

---

## 6. Input and Sensors

You can simulate sensors or read from real sources like CAN bus.

### Example Simulated Data

```python
{
  'steering': 0.3,
  'throttle': 0.7,
  'lambda': 1.05,
  'vehicle_speed': 100,
  'wheel_speeds': [90, 92, 91, 89]
}
```

---

## 7. DRS & Braking

### Enable DRS

```python
aero.update_drs(vehicle_speed=120, lap_time=90)
```

### Brake Stability

```python
aero.update_braking_stability([90, 88, 91, 89])
```

---

## 8. Logging Output

Log samples:

```
[Tuning] fuel_map → 1.01
[Detune] boost_map → 0.95
[Lambda] target lambda → 0.99
[Aero] DRS=On, Brake=0.98
```

---

## 9. How to Run

### Dev Setup

```bash
git clone https://github.com/MykeHaunt/n.Tec-5---BACK-END.git
cd n.Tec-5---BACK-END
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m src.main
```

### Docker

```bash
docker build -t ntec-backend .
docker run --rm ntec-backend
```

### PyInstaller (Make Executable)

```bash
pip install pyinstaller
pyinstaller --onefile --name ntec_backend src/main.py
./dist/ntec_backend
```

---

## 10. Integration & Use

You can connect this backend to:

- MoTeC ECU/dash
- Python GUI frontend
- Simulation software
- Car logging system

It runs headlessly and logs all decisions.

---

## 11. Frequently Asked Questions (FAQ)

**Q: Can I use this with a MoTeC ECU?**  
Yes, with proper CAN or serial input/output integration.

**Q: Can I simulate sensor input for testing?**  
Yes. You can feed it dummy data using Python dictionaries.

**Q: Does it support real-time updates?**  
Yes. It runs in a loop and updates the map every cycle.

**Q: Can it run on Raspberry Pi?**  
Yes. It's written in Python and lightweight enough for Pi.

**Q: How do I add a new parameter like ignition_map?**  
Add it to `base_map.yaml`, modify the Tuner and AI Tuner to support it.

**Q: Can I use custom models in AI Tuner?**  
Yes. You can plug in any Keras-compatible model inside `ai_tuner.py`.

---

## 12. Project Structure

```
n.Tec-5---BACK-END/
├── src/
│   ├── main.py
│   ├── ai_tuner.py
│   ├── tuning.py
│   ├── detuner.py
│   ├── base_map.py
│   ├── aero_controller.py
│   └── lambda_controller.py
├── configs/
│   ├── base_map.yaml
│   └── tuning_config.yaml
├── tests/
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## 13. Credits

**WORK IN PROGRESS BY: H. Pandit**  
Part of the **n.Tec‑5 Performance AI Tuning Suite**.

---
