# Network Traffic QoS Prioritizer

Classifies regular and VPN-encrypted network traffic from flow statistics with tabular deep learning models and maps each class to a QoS (Quality of Service) priority, validated on a Cisco Packet Tracer topology.

> **BLM2006 – Introduction to Computer Networks** · Marmara University, Department of Computer Engineering

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Highlights

- **Real-world data.** Uses the **CIC-VPN2016 (ISCX)** dataset with ~60,000 network flows.
- **VPN resilience.** Classifies 14 traffic types, including VPN-encrypted flows, without relying on payload inspection.
- **Tabular models.** An MLP baseline and an FT-Transformer for flow-based tabular classification.
- **Training enhancements.** Focal loss, class weighting, EMA, OneCycle scheduling, and optional confusion penalty and MixUp.
- **Threshold calibration.** Per-class threshold scaling on validation to improve class balance.
- **QoS mapping.** DSCP-based priority assignment that groups VPN and non-VPN counterparts.
- **Network simulation.** Enterprise topology implementing CBWFQ in Cisco Packet Tracer.

## Overview

Modern networks simultaneously carry diverse types of traffic: VoIP, video streaming, web browsing, P2P and file transfers. Traditional QoS configurations rely on static, manually defined port/protocol rules, which fall short in dynamic environments. In addition, the widespread use of **VPN tunneling** encrypts packet payloads, rendering traditional Deep Packet Inspection (DPI) obsolete.

This project trains **tabular deep learning models** in PyTorch, an **MLP baseline** and an **FT-Transformer**, to classify **14 traffic categories** (VPN and non-VPN variants) from statistical flow features. The pipeline separates data processing, model training and evaluation logic, maps each class to a QoS priority and DSCP value, and validates the enforcement on a network topology simulated in Cisco Packet Tracer.

Since Cisco Packet Tracer cannot run PyTorch models natively, the AI decision is represented by injecting the predicted DSCP markings at the endpoints. This mirrors a real-world pipeline where the model decides and the network enforces QoS, and lets the router validate CBWFQ behavior based on those AI-generated tags.

## Tech Stack

| Tool | Purpose |
|---|---|
| **PyTorch** | FT-Transformer and MLP model design, training loops |
| **pandas** | Dataset management and label encoding |
| **scikit-learn** | `StandardScaler` normalization, stratified train/test splitting |
| **Matplotlib / Seaborn** | Confusion matrix heatmaps and training curve visualizations |
| **Cisco Packet Tracer** | Enterprise network simulation demonstrating Class-Based Weighted Fair Queuing (CBWFQ) |

## Dataset

This project uses the [**CIC-VPN2016**](https://www.unb.ca/cic/datasets/vpn.html) dataset created by the Canadian Institute for Cybersecurity (University of New Brunswick).

- **Size.** 59,706 flow records.
- **Features.** Base flow statistics plus engineered ratios and log transforms (see the feature engineering notebook).
- **Advantage.** Features are based on flow statistics rather than packet payloads, which makes the model resilient against VPN encryption.

### Citation

The flow data in `data/` comes from CIC-VPN2016. Any use or redistribution of it should cite the original paper:

> Gerard Draper-Gil, Arash Habibi Lashkari, Mohammad Saiful Islam Mamun and Ali A. Ghorbani. "Characterization of Encrypted and VPN Traffic using Time-related Features." In *Proceedings of the 2nd International Conference on Information Systems Security and Privacy (ICISSP)*, pp. 407–414, 2016. [doi:10.5220/0005740704070414](https://doi.org/10.5220/0005740704070414)

### Traffic Classes

The model classifies traffic into 14 application types, distinguishing between regular and VPN-tunneled flows:

`BROWSING`, `VPN-BROWSING`, `VOIP`, `VPN-VOIP`, `STREAMING`, `VPN-STREAMING`, `FT` (file transfer), `VPN-FT`, `CHAT`, `VPN-CHAT`, `MAIL`, `VPN-MAIL`, `P2P`, `VPN-P2P`.

## Models

### FT-Transformer

The FT-Transformer is implemented in PyTorch (`models/ft_transformer.py`) and is the default model used by `models/train.py`.

- **Embedding and transformer.** Tabular feature embedding with multi-head attention.
- **Default configuration.** `dim=256`, `depth=8`, `heads=8`, with attention, feed-forward and dropout regularization.

### MLP Baseline

The MLP baseline is implemented in PyTorch (`models/model.py`).

```text
Input (flow features)
      ↓
Linear → BN → ReLU → Dropout
      ↓
Linear → BN → ReLU → Dropout
      ↓
Linear → ReLU → Dropout
      ↓
Linear → Output (num_classes)
```

### Training Configuration

Defined in `models/train.py`:

- **Optimizer.** AdamW (`lr = 1e-3`, `weight_decay = 1e-4`)
- **Loss.** FocalLoss (`gamma = 2.0`) or CrossEntropy with label smoothing
- **Class imbalance.** Automatic class weights, optional weighted sampler
- **Regularization.** EMA, optional confusion penalty, optional MixUp
- **Scheduler.** OneCycleLR (default) or ReduceLROnPlateau
- **Threshold calibration.** Per-class scaling fitted on validation
- **Artifacts.** `saved_models/dnn_model.pt`, `.meta.json`, `metrics.json`, `thresholds.json`

### Notebooks

| Notebook | Content |
|---|---|
| `01_exploratory_data_analysis.ipynb` | Class distribution, feature summaries and outlier checks |
| `02_feature_engineering.ipynb` | Derived ratios and log transforms, validation plots |
| `03_data_splitting.ipynb` | Train/validation/test split and `StandardScaler` fitted on train only |

## Metrics and Artifacts

The latest run metrics are logged to `saved_models/metrics.json` (training history and raw and calibrated test scores). Per-class threshold scales are saved in `saved_models/thresholds.json`.

## QoS Priority Mapping

After classification, flows are mapped to QoS queues (`models/evaluate.py`). **VPN traffic receives the same QoS priority as its non-VPN equivalent**; for example, `VPN-VOIP` is treated the same as regular `VOIP`.

| Traffic class (regular and VPN) | QoS priority | DSCP marking | Rationale |
|---|---|---|---|
| **VOIP** | 1 (highest) | EF (46) | Extremely sensitive to delay and jitter (<20 ms) |
| **STREAMING** | 2 | AF41 (34) | High bandwidth demand, moderate delay tolerance |
| **BROWSING** | 3 | AF21 (18) | Interactive, requires short wait times |
| **CHAT** | 4 | AF11 (10) | Low-bandwidth, low-latency text and media |
| **MAIL** | 5 | CS1 (8) | Time-insensitive, easily queued |
| **FT** (file transfer) | 6 | BE (0) | Best effort, purely throughput focused |
| **P2P** | 7 (lowest) | BE (0) | Resource-heavy, restricted priority |

## Network Topology

The project includes a simulated enterprise topology in Cisco Packet Tracer to demonstrate how the model's decisions are enforced.

| Device | Role | Quantity |
|---|---|---:|
| **Router-Core** (Cisco 2911) | Central router enforcing CBWFQ policies | 1 |
| **Switch-LAN** (Cisco 2960) | Access-layer switches for endpoints | 2 |
| **Generic PCs** | Generating Browsing, FT, Mail and P2P traffic | 6 |
| **Cisco IP Phones** | Generating VoIP traffic | 2 |

**CBWFQ** is configured on `Router-Core`. Traffic is matched with `class-map` based on the DSCP values predicted by the model (EF, AF41, AF21 and so on), and `policy-map` guarantees specific bandwidth allocations before traffic exits the WAN interface.

## Getting Started

### Installation

```bash
git clone https://github.com/yunussgultekiin/traffic-qos-classifier.git
cd traffic-qos-classifier
pip install -r requirements.txt
```

### Packet Tracer Simulation

This section shows how to simulate and validate the model's QoS decisions in Cisco Packet Tracer. The topology assumes that endpoints receive their IP addresses via DHCP.

#### 1. Router QoS Configuration

To recognize the DSCP tags (EF, AF41, AF21 and so on) assigned by the model and place them in the correct CBWFQ queues, apply the following configuration to `Router-Core` (Cisco 2911):

```text
enable
configure terminal
no ip domain-lookup

! Define Traffic Classes (Based on AI-Predicted DSCP Markings)
class-map match-any CLASS-VOIP
 match ip dscp ef
class-map match-any CLASS-STREAMING
 match ip dscp af41
class-map match-any CLASS-BROWSING
 match ip dscp af21
class-map match-any CLASS-CHAT
 match ip dscp af11
class-map match-any CLASS-MAIL
 match ip dscp cs1
class-map match-any CLASS-FT
 match ip dscp default
class-map match-any CLASS-P2P
 match ip dscp default

! Create Policy Map and Assign Bandwidth Percentages
policy-map QOS-OUT
 class CLASS-VOIP
  priority percent 20
 class CLASS-STREAMING
  bandwidth percent 20
 class CLASS-BROWSING
  bandwidth percent 15
 class CLASS-CHAT
  bandwidth percent 5
 class CLASS-MAIL
  bandwidth percent 5
 class CLASS-FT
  bandwidth percent 5
 class CLASS-P2P
  bandwidth percent 5
 class class-default
  fair-queue

! Apply Policy to the WAN Interface
interface GigabitEthernet0/0
 service-policy output QOS-OUT
end
```

#### 2. Traffic Generation

Since the PyTorch model cannot run natively inside Packet Tracer, the model's decision is simulated by manually marking packets with specific **ToS (Type of Service)** values. This mimics a real-world pipeline where the model labels the flow and the network enforces QoS.

Run these commands from the Command Prompt of the Generic PCs in the topology:

| Traffic type (model class) | DSCP label | ToS decimal value | Example command |
|---|---|---:|---|
| **VOIP** | EF | 184 | *(start an IP Phone call)* |
| **STREAMING** | AF41 | 136 | `ping <target_ip> -v 136 -n 100` |
| **BROWSING** | AF21 | 72 | `ping <target_ip> -v 72 -n 100` |
| **CHAT** | AF11 | 40 | `ping <target_ip> -v 40 -n 100` |
| **MAIL** | CS1 | 32 | `ping <target_ip> -v 32 -n 100` |
| **FT / P2P** | Default | 0 | `ping <target_ip> -v 0 -n 100` |

#### 3. Verification

After starting the traffic, verify that the router classifies the packets correctly and enforces the QoS policy:

1. **Simulation mode.** Switch to Simulation mode in the bottom-right corner. Click an outgoing packet and open **Outbound PDU Details**. Verify that the DSCP field matches the expected value (for example, AF21 is DSCP 18 = `0x12`, sent as ToS 72 = `0x48`).
2. **CLI statistics.** Run the following command on the `Router-Core` terminal to monitor queue usage in real time:

   ```text
   show policy-map interface GigabitEthernet0/0
   ```

   If the configuration is correct, the "packets matched" counter increases for the class that corresponds to the ToS value you sent.

## License

Released under the [MIT License](LICENSE). The CIC-VPN2016 data is provided by the Canadian Institute for Cybersecurity and is not covered by this license.
