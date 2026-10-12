### Activity 2.1 : Functional Clustering




<img width="917" height="727" alt="image" src="https://github.com/user-attachments/assets/b997780b-7813-45d5-af5e-9034d0297dd4" />



### Activity 2.2: Subsystem List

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