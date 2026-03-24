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

| Design No. | Objective | Score Allocated | Justification for the Score |
|------------|----------|-----------------|-----------------------------|
| 1 | safety | datum | datum design used for comparison |
| 1 | ease of use | datum | datum design used for comparison |
| 1 | portability | datum | datum design used for comparison |
| 1 | use of standard | datum | datum design used for comparison |
| 1 | cost | datum | datum design used for comparison |
| 2 | safety | 9 | safer than design 1 because of better stability and control system |
| 2 | ease of use | 7 | easier to use than design 1 due to smoother conveyor mechanism |
| 2 | portability | 5 | similar portability as design 1 |
| 2 | use of standard | 6 | uses more standard components than design 1 |
| 2 | cost | 8 | slightly higher cost compared to design 1 |
| 3 | safety | 9 | safer than design 1 because robotic hook reduces human involvement |
| 3 | ease of use | 7 | requires less effort compared to design 1 due to automation |
| 3 | portability | 5 | less portable than design 1 because of larger structure |
| 3 | use of standard | 6 | uses fewer standard parts compared to design 1 |
| 3 | cost | 8 | higher cost compared to design 1 due to robotic components |
| 4 | safety | 9 | safer than design 1 due to braking system and controlled motion |
| 4 | ease of use | 7 | much easier to operate due to smooth motion |
| 4 | portability | 5 | slightly less portable |
| 4 | use of standard | 6 | uses similar standard components |
| 4 | cost | 8 | lower cost compared to design 1 |
| 5 | safety | 9 | less safe than design 1 because system is more complex |
| 5 | ease of use | 7 | harder to operate than design 1 due to complex mechanism |
| 5 | portability | 5 | less portable than design 1 because of larger structure |
| 5 | use of standard | 6 | uses fewer standard components compared to design 1 |
| 5 | cost | 8 | higher cost compared to design 1 due to additional parts |
---

## 5.2 Concept Generation (Your Concepts)

### Concept 1
<p align="center">
  
<img width="360" height="328" alt="Concept 1" src="https://github.com/user-attachments/assets/47edaf4a-ff16-447a-ad42-660e6d73d361" />

</p>

### Concept 2
<p align="center">
<img width="176" height="159" alt="concept 2" src="https://github.com/user-attachments/assets/afb8b9ca-4669-4daf-b218-6939046bb2a0" />

</p>

### Concept 3
<p align="center">
 
<img width="385" height="305" alt="Concept 3" src="https://github.com/user-attachments/assets/a711587c-aea5-418b-a86c-214cca0f74a6" />

</p>

### Concept 4
<p align="center">
<img width="150" height="252" alt="concept 4" src="https://github.com/user-attachments/assets/fd8c81be-29af-4cab-a5d8-240ff1017004" />

</p>

### Concept 5
<p align="center">
<img width="403" height="314" alt="Concept 5" src="https://github.com/user-attachments/assets/a12f1f3c-c3c7-4afc-9fd8-4b6f07356ad7" />

</p>

---

## 5.3 Product Architecture

### Activity 5.4: Functional Clustering

| Safety Cluster        | Control System Cluster | Loading Cluster            | Movement Cluster        |
|----------------------|----------------------|----------------------------|--------------------------|
| Mechanical guards    | Motor control system | Robotic hook / crane       | DC motor                 |
| Emergency stop       | Start/Stop switch    | Gripper mechanism          | Gearbox                  |
| Overload protection  | Sensors              | Loading tray/platform      | Conveyor (belt/roller)   |
| Anti-vibration mounts| Control wiring       | Material placement         | Bearings & shafts        |

---

## Subsystem Identified

### 1. Safety Subsystem
**Purpose:** Protect the operator and machine  

**Components:**
- Mechanical guards  
- Emergency stop button  
- Overload protection  
- Anti-vibration mounts  

---

### 2. Control System Subsystem
**Purpose:** Control and coordinate operations  

**Components:**
- Motor driver  
- Start/Stop buttons  
- Sensors  
- Control wiring  

---

### 3. Movement (Drive) Subsystem
**Purpose:** Provide motion for transport  

**Components:**
- DC motor  
- Gearbox  
- Conveyor (belt/roller)  
- Bearings  

---

### 4. Loading Subsystem
**Purpose:** Load and handle materials  

**Components:**
- Robotic hook / crane  
- Gripper  
- Loading platform  

---