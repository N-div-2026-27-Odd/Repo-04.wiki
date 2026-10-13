
### 5.1: Justification for the scores given:

| Design No. | Objective | Score Allocated | Justification for the Score |
|:---:|---|:---:|---|
| 1 | Safety | Datum | Used as the reference design for comparison. |
| 1 | Ease of use | Datum | Provides the basic operation of the Poojari Bot. |
| 1 | Portability | Datum | Considered the standard for portability comparison. |
| 1 | Use of standard parts | Datum | Serves as the reference for component selection. |
| 1 | Cost | Datum | Used as the baseline for cost comparison. |
| 2 | Safety | 6 | Obstacle detection can improve safety when it works reliably. |
| 2 | Ease of use | 8 | Automated operation reduces manual effort. |
| 2 | Portability | 7 | Portability is similar to the datum design. |
| 2 | Use of standard parts | 9 | Uses readily available standard components. |
| 2 | Cost | 8 | The overall cost is assumed to be similar to the datum. |
| 3 | Safety | 8 | A controlled mechanism can improve safe operation. |
| 3 | Ease of use | 9 | Simple controls make operation easier. |
| 3 | Portability | 7 | Its compact design makes it easier to transport. |
| 3 | Use of standard parts | 8 | Standard components simplify assembly and maintenance. |
| 3 | Cost | 9 | A simple mechanism may reduce manufacturing costs. |
| 4 | Safety | 8 | The design may have fewer safety features than the datum. |
| 4 | Ease of use | 8 | Ease of operation is assumed to be similar to the datum. |
| 4 | Portability | 6 | Additional components may make transportation difficult. |
| 4 | Use of standard parts | 8 | Standard-part usage is assumed to be similar to the datum. |
| 4 | Cost | 6 | Additional components may increase the overall cost. |
| 5 | Safety | 9 | Temperature sensor improves safety monitoring. |
| 5 | Ease of use | 8 | Touch sensor enables simple operation. |
| 5 | Portability | 7 | Compact components make transportation easier. |
| 5 | Use of standard parts | 8 | Arduino Nano and standard components are readily available. |
| 5 | Cost | 6 | Multiple features may increase the overall cost. |



### 5.3 PRODUCT ARCHITECTURE 

### Task 1: Assign weights to the objectives

| Objectives | Weights |
|------------|:-------:|
| Safety | 9 |
| Ease of use | 7 |
| Portability | 5 |
| Use of standard | 6 |
| Cost | 6 |




### Task 2: Write Pugh chart for the 4 alternative designs shown in figures

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Safety | 9 | Datum | + | + | - | + |
| Ease of use | 7 | Datum | + | + | 0 | 0 |
| Portability | 5 | Datum | 0 | + | - | + |
| Use of standard parts | 6 | Datum | + | + | 0 | + |
| Cost | 6 | Datum | 0 | + | - | + |
| *Score (+)* | | 0 | 5 | 7 | 4 | 6 |
| *Score (-)* | | 0 | 0 | 0 | 0 | 0 |
| *Total* | | 0 | 5 | 7 | 4 | 6 |



### 5.4 FUNCTION CLUSTERING:

<img width="917" height="727" alt="image" src="https://github.com/user-attachments/assets/b997780b-7813-45d5-af5e-9034d0297dd4" />



### 5.5 INTERACTION BETWEEN SUBSYSTEMS:

| SL. No. | Subsystem                     |
|:-------:|-------------------------------|
| 1       | Aarti Plate Rotation Mechanism |
| 2       | Control and Sensor System      |
| 3       | Bell Operating Mechanism       |



### Subsystem 1

| Subsystem 1 | Subsystem 2                | Subsystem 3                   | Interaction Details         |
|-------------|----------------------------|-------------------------------|-----------------------------|
| Spatial     | Mounted on the same frame  | Placed near the bell mechanism | Shared frame                |
| Data        | Receives control signals   | Synchronizes bell operation   | Synchronized control signals |
| Material    | Shares wiring and support frame | No direct material transfer | No material transfer        |

### Subsystem 2

| Subsystem 2 | Subsystem 1                        | Subsystem 3                    | Interaction Details     |
|-------------|------------------------------------|--------------------------------|-------------------------|
| Spatial     | Connected to the rotation mechanism | Connected to the bell mechanism | Connected at a distance |
| Data        | Sends motor commands               | Sends bell activation signals  | Bell activation signals |
| Material    | Connected through wires            | Connected through wires        | Connected by wires      |

### Subsystem 3

| Subsystem 3 | Subsystem 1                   | Subsystem 2                  | Interaction Details                          |
|-------------|-------------------------------|------------------------------|----------------------------------------------|
| Spatial     | Positioned near the aarti plate | Connected to the controller | Bell is positioned near the aarti plate.     |
| Data        | Synchronizes with plate rotation | Receives activation signals | Controller sends signals to activate the bell. |
| Material    | Shares the supporting frame   | Uses electrical wiring       | Bell rings in sync with plate rotation       |







