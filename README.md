# CEN455-Project

# Securing Smart Home Communication using MQTT and Cryptography
CEN455 – Final Project  
Secure Door Sensor → MQTT Broker → Actuator System

This project demonstrates a smart home communication system in two phases:
1. **Insecure MQTT system** (plaintext, no protection)
2. **Secure MQTT system** using AES-GCM encryption, DSA signatures, replay protection, and broker ACLs

An attacker demonstrates eavesdropping, message injection, replay, tampering, and timing attacks.

---

# 📁 Project Folder Structure

CEN455_Project/
│
├── insecure/
│   ├── sensor_insecure.py
│   ├── actuator_insecure.py
│   ├── measure_latency.py
│   └── attacker/
│        ├── eavesdrop.py
│        ├── inject_fake.py
│        ├── replay_attack.py
│        ├── tamper_attack.py
│        └── timing_attack.py
│
├── secure/
│   ├── secure_sensor.py
│   ├── secure_actuator.py
│   ├── measure_latency_secure.py 
│   ├── timing_compare.py
│   ├── generate_aes_key
│   └── utils/
│        ├── aes_utils.py
│        ├── dsa_utils.py
│        ├── rsa_utils.py
│        └── replay_utils.py
│
├── keys/
│   ├── aes_key.bin
│   ├── dsa_private.pem
│   └── dsa_public.pem
│   └── sensor_public.pem
│   └── sensor_public.pem
│
├── mosquitto.conf
├── mosquitto_passwd
├── mosquitto.acl
└── README.md

---

# 🛠 Requirements & Installation

### 1. Install Python 3.10+  
macOS recommended setup using Homebrew.

### 2. Create a virtual environment

cd CEN455_Project
python3 -m venv venv
source venv/bin/activate


### 3. Install dependencies


pip install paho-mqtt cryptography numpy matplotlib


### 4. Install Mosquitto Broker

Mac:


brew install mosquitto


---

# 🚀 How to Run the Insecure System

Open **3 terminals**, activate venv in each:


cd CEN455_Project
source venv/bin/activate


### Terminal 1 — Run insecure actuator


cd insecure
python3 actuator_insecure.py


### Terminal 2 — Run insecure sensor

cd insecure
python3 sensor_insecure.py

### Terminal 3 — Optional: Run insecure attacker

Examples:

**Eavesdrop:**

cd insecure/attacker
python3 eavesdrop.py

**Fake Injection:**

python3 inject_fake.py

**Replay:**

python3 replay_attack.py

**Tampering:**

python3 tamper_attack.py

**Timing Attack:**

python3 timing_attack.py

---

# 🔐 How to Run the Secure System

## 1. Start Mosquitto with security


mosquitto -c ~/Documents/CEN455_Project/mosquitto.conf


## 2. Open two new terminals and activate venv

### Terminal 2 — Run secure actuator


cd CEN455_Project
source venv/bin/activate
cd secure
python3 secure_actuator.py


### Terminal 3 — Run secure sensor


cd CEN455_Project
source venv/bin/activate
cd secure
python3 secure_sensor.py


You should now see encrypted messages and successful verification.

---

# 🧨 How to Run Attacks on Secure System

> Note: These attacks **should fail** after security is applied.

### Eavesdropping (will show unreadable ciphertext)


python3 insecure/attacker/eavesdrop.py


### Fake Injection (will be blocked)


python3 insecure/attacker/inject_fake.py


### Replay Attack (will show REPLAY DETECTED)


python3 insecure/attacker/replay_attack.py


### Tampering (will cause ERROR / INVALID signature)


python3 insecure/attacker/tamper_attack.py


### Timing Attack Comparison


cd secure
python3 timing_compare.py


---

# 📊 Evaluation Scripts

### Measure insecure latency


cd insecure
python3 measure_latency.py


### Measure secure latency


cd secure
python3 measure_latency_secure.py


---

# ✔️ Summary

This project demonstrates:

* MQTT insecurity in plaintext mode
* Real attacks on IoT communication
* AES-GCM encrypted secure system
* DSA authenticated messaging
* Replay protection with counters
* Hardened MQTT broker (password + ACLs)
* Full comparison of insecure vs secure performance

Everything needed for demo, video, and report is included.


