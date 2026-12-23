# ML-Enhanced Dynamic MAC Protocol Optimization

A continuous-time, physics-aware Discrete-Event Simulation (DES) framework that models MAC-layer protocols (Slotted ALOHA, CSMA/CA) and uses a Random Forest classifier to select the protocol for the rest of a run.

**Team:** Mayank Malik (Lead) · Kanusha Sharma · Rajat Sharma · Aadya Vaid · Ananya Alagh  
**Course:** Data Communication & Networks (DCN)

---

## 📌 What This Does

Running a static MAC protocol regardless of traffic conditions is highly inefficient. Under light traffic, the carrier-sensing overhead of CSMA adds unnecessary latency. Under heavy, bursty traffic, ALOHA's random access mechanism collapses into a catastrophic broadcast storm of collisions.

This project solves this by treating protocol selection as an AI classification problem. We built a custom **SimPy-based Discrete-Event Simulator** that models physical RF propagation delay, spatial node distribution, and bursty traffic (Markov Modulated Poisson Process). 

Each run starts with a short probe on Slotted ALOHA (0.1 s). Then a **Random Forest Classifier** reads the network metrics (node count, arrival rate, collision rate) and selects a protocol. All nodes use that protocol for the rest of the run. The model decides once in each run.

### Results

Average of 10 runs (seeds 0 to 9), 2 simulated seconds each, with `run_single_simulation` from `generate_dataset.py`:

| Network | Delivered per second: ALOHA | Delivered per second: CSMA/CA | Collisions per 100 packets: ALOHA | Collisions per 100 packets: CSMA/CA |
|---|---|---|---|---|
| 10 nodes, 1 packet/s each | 7.5 | 7.8 | 0.3 | 0.4 |
| 30 nodes, 1 packet/s each | 21.6 | 25.0 | 3.6 | 0.4 |
| 30 nodes, 5 packets/s each | 75.5 | 132.1 | 16.8 | 3.8 |

On a quiet network, both protocols are almost equal. On a busy network, CSMA/CA delivers more and collides less.

### Known limits

- **The saved model always selects CSMA/CA.** CSMA/CA is the best protocol in all 150 rows of `real_network_data.csv`, so the model has only one answer to learn.
- **The saved dataset is older than the current simulator.** With the current code, ALOHA is best in 2 of the 25 network settings, both at 1 packet/s for each node (one is a tie). Run steps 2 and 3 below to build a new dataset and a new model.
- **Two model inputs are placeholders.** `delay` and `queue_variance` are random numbers in `generate_dataset.py` and fixed numbers in `main.py`.
- **The channel carries about 500 packets per second** (1 Mbps, 250-byte packets). Above that load, most packets are not delivered.
- **An earlier version of this README gave a 0.29% collision rate at 17,465 packets per second.** That figure divided the collisions by all generated packets, and most of those packets were never delivered. We removed it.

---

## 🏗️ Architecture & Code Structure

The monolithic time-stepped loop has been entirely replaced by a modular, continuous-time DES architecture.

```text
.
├── core_engine.py       # SimPy physics engine, physical RF propagation delay (d/c), receiver collision logic
├── protocols.py         # MAC state machines (Slotted ALOHA synchronisation, CSMA/CA with Binary Exponential Backoff)
├── generate_dataset.py  # Automated offline data generation for 25 network settings, 2 protocols and 3 seeds (150 runs)
├── ml_pipeline.py       # Random Forest classifier training, feature extraction and inference
├── main.py              # The master simulation loop with the probe, the model decision and the protocol change
├── plot_results.py      # Seaborn visualization module (95% CI graphs, Decision Boundary Heatmaps)
└── README.md
```

### The Physics Engine (`core_engine.py`)
Unlike basic simulators that assume instant communication, this engine assigns `(X, Y)` coordinates to nodes and calculates exact propagation delays using the speed of light. Receiver antennas dynamically track overlapping RF waves to find collisions. Every node can hear every other node, so the simulator does not model hidden terminals.

### The ML Pipeline (`ml_pipeline.py`)
Upgraded from basic Linear Regression to a **Random Forest Classifier**. Instead of calculating continuous throughput values, the model classifies the `optimal_protocol_id` for a network setting and saves itself as a `.pkl` file.

---

## 📊 Protocol Summary

| Protocol | Transmission Logic | Ideal Use Case |
|---|---|---|
| **Slotted ALOHA** | Synchronizes to strict time boundaries. No carrier sensing. | Highly efficient for sparse networks with low traffic load. |
| **CSMA/CA** | Listens before transmitting (DIFS). Uses Binary Exponential Backoff on collision. | Mandatory for dense networks and bursty traffic to prevent storms. |

---

## 🚀 Running It

**1. Install Dependencies**
```bash
pip install numpy pandas scikit-learn simpy matplotlib seaborn
```

**2. Generate the Physics Dataset (Offline Phase)**
Runs 150 simulations to generate `real_network_data.csv`.
```bash
python generate_dataset.py
```

**3. Train the AI Model**
Consumes the CSV, trains the Random Forest classifier, and exports `mac_protocol_selector.pkl`.
```bash
python ml_pipeline.py
```

**4. Run the Live Simulation**
Runs two scenarios. Each one starts on Slotted ALOHA, lets the model select a protocol, continues with it and prints the result.
```bash
python main.py
```

**5. Generate Research Graphs**
Creates publication-ready IEEE-formatted graphs (Throughput vs. Load, Collision Rate, and AI Decision Heatmaps) with 95% Confidence Intervals.
```bash
python plot_results.py
```

---

## 📚 References

1. Abramson, N. — *The ALOHA System: Another Alternative for Computer Communications* (1970)
2. Metcalfe, R. M. & Boggs, D. R. — *Ethernet: Distributed Packet Switching for Local Computer Networks* (1976)
3. *Automatic MAC Protocol Selection in Wireless Networks Based on Reinforcement Learning* — ResearchGate (2020)
4. [georgevangelou/aloha_protocol_simulator](https://github.com/georgevangelou/aloha_protocol_simulator)
5. [yokaiAG/ALOHA-course](https://github.com/yokaiAG/ALOHA-course)
6. [mindt102/csma-ca-simulation](https://github.com/mindt102/csma-ca-simulation)
