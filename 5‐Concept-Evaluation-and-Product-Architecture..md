# 5. Concept Evaluation and Product Architecture

---

## Pugh Chart – Concept Selection

| Criteria               | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|-----------------------|---------|----------|----------|----------|----------|----------|
| Safety                | 9       | 0        | -        | +        | +        | -        |
| Ease of use           | 7       | 0        | -        | +        | -        | -        |
| Portability           | 5       | 0        | +        | +        | -        | -        |
| Use of standard parts | 6       | 0        | +        | +        | +        | -        |
| Cost                  | 8       | 0        | +        | -        | -        | -        |
| **Score (+)**         |         | 0        | 13       | 27       | 15       | 0        |
| **Score (-)**         |         | 0        | 22       | 8        | 20       | 52       |
| **Total**             |         | 0        | -9       | 19       | -5       | -52      |

---

## 5.1 Justifications for Score Given

| Design | Objective       | Score | Justification |
|--------|----------------|-------|--------------|
| 1 | Safety | Datum | Reference design used for comparison |
|   | Ease of use | Datum | Reference design used for comparison |
|   | Portability | Datum | Reference design used for comparison |
|   | Standard parts | Datum | Reference design used for comparison |
|   | Cost | Datum | Reference design used for comparison |

| 2 | Safety | 9 | Safer due to better stability |
|   | Ease of use | 7 | Easier operation |
|   | Portability | 5 | Similar portability |
|   | Standard parts | 6 | Uses more standard components |
|   | Cost | 8 | Slightly higher cost |

| 3 | Safety | 9 | Enclosed design improves safety |
|   | Ease of use | 7 | Requires less effort |
|   | Portability | 5 | Less portable |
|   | Standard parts | 6 | Uses fewer standard parts |
|   | Cost | 8 | Higher cost |

| 4 | Safety | 9 | Lever mechanism improves safety |
|   | Ease of use | 7 | Easy to operate |
|   | Portability | 5 | Slightly less portable |
|   | Standard parts | 6 | Uses similar parts |
|   | Cost | 8 | Lower cost |

| 5 | Safety | 9 | Less safe due to complexity |
|   | Ease of use | 7 | Harder to operate |
|   | Portability | 5 | Less portable |
|   | Standard parts | 6 | Fewer standard components |
|   | Cost | 8 | Higher cost |

---

## 5.2 Concept Generation (Your Concepts)

### Concept 1
<p align="center">
  <img src="YOUR_IMAGE_LINK_1" width="500"/>
</p>

### Concept 2
<p align="center">
  <img src="YOUR_IMAGE_LINK_2" width="500"/>
</p>

### Concept 3
<p align="center">
  <img src="YOUR_IMAGE_LINK_3" width="500"/>
</p>

### Concept 4
<p align="center">
  <img src="YOUR_IMAGE_LINK_4" width="500"/>
</p>

### Concept 5
<p align="center">
  <img src="YOUR_IMAGE_LINK_5" width="500"/>
</p>

---

## 5.3 Product Architecture

### Activity 5.4: Functional Clustering

| Safety Cluster       | Control System Cluster | Stacking Cluster       | Movement Cluster        |
|---------------------|----------------------|------------------------|--------------------------|
| Chain guard         | Motor driven         | Tray holding platform  | DC motor                 |
| Emergency stop      | PLC / Microcontroller| Star wheel             | Chain drive              |
| Overload protection | Start/Stop buttons   | Alignment guides       | Sprockets                |
| Anti-slip surface   | Sensors              | Item stopper / gate    | Conveyor chain           |

---

## Subsystem Identified

### 1. Safety Subsystem
**Purpose:** Protect the operator and machine  

**Components:**
- Chain guard  
- Emergency stop button  
- Overload protection  
- Anti-slip surface  

---

### 2. Control System Subsystem
**Purpose:** Control and coordinate operations  

**Components:**
- PLC / Microcontroller  
- Start/Stop buttons  
- Motor driver  
- Sensors  

---

### 3. Movement (Drive) Subsystem
**Purpose:** Provide motion for transport  

**Components:**
- DC motor  
- Chain drive  
- Sprockets  
- Conveyor chain  

---

### 4. Stacking Subsystem
**Purpose:** Arrange and position materials  

**Components:**
- Tray holding platform  
- Star wheel  
- Alignment guides  
- Item stopper / gate  

---