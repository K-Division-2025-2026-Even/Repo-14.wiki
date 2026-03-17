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

| Design No. | Objective       | Score Allocated | Justification for the Score |
|------------|----------------|-----------------|-----------------------------|
| 1 | Safety | Datum | Datum design used for comparison |
| 1 | Ease of use | Datum | Datum design used for comparison |
| 1 | Portability | Datum | Datum design used for comparison |
| 1 | Use of standard | Datum | Datum design used for comparison |
| 1 | Cost | Datum | Datum design used for comparison |
| 2 | Safety | 9 | Safer than design 1 because of better stability |
| 2 | Ease of use | 7 | Easier to use than design 1 due to improved crushing mechanism |
| 2 | Portability | 5 | Similar portability as design 1 |
| 2 | Use of standard | 6 | Uses more standard components than design 1 |
| 2 | Cost | 8 | Slightly higher cost compared to design 1 |
| 3 | Safety | 9 | Safer than design 1 because machine area is more enclosed |
| 3 | Ease of use | 7 | Requires less effort compared to design 1 |
| 3 | Portability | 5 | Less portable due to larger structure |
| 3 | Use of standard | 6 | Uses fewer standard parts compared to design 1 |
| 3 | Cost | 8 | Higher cost compared to design 1 due to more materials |
| 4 | Safety | 9 | Safer due to lever action keeping hands away |
| 4 | Ease of use | 7 | Much easier to operate |
| 4 | Portability | 5 | Slightly less portable |
| 4 | Use of standard | 6 | Uses similar standard components |
| 4 | Cost | 8 | Lower cost compared to design 1 |
| 5 | Safety | 9 | Less safe due to complex mechanism |
| 5 | Ease of use | 7 | Harder to operate compared to design 1 |
| 5 | Portability | 5 | Less portable due to larger structure |
| 5 | Use of standard | 6 | Uses fewer standard components compared to design 1 |
| 5 | Cost | 8 | Higher cost compared to design 1 due to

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