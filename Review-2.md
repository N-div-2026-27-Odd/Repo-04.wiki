## 1. Component dimensions

| # | Part | Dimensions (mm) | Notes |
|---|------|-----------------|-------|
| 1 | Base board | 300 x 200 x 12 | Plywood / MDF |
| 2 | Plastic container (drum) | Ø100 x 110 tall | Tilted about 15° on the board |
| 3 | Wooden stand | Post 20x20x150; arm 20x20x100; brace 20x20x~70 @45°; foot 60x40x12 | Holds sticks and cam |
| 4 | Drumsticks (2 pcs) | Ø5 x 150 | Mounted 30 apart on the arm |
| 5 | DC motor | Body Ø24 x 30; shaft Ø2 x 10 | 3-6 V hobby motor; measure yours |
| 6 | Battery holder | 58 x 50 x 15 | 3 x AA, stacked |
| 7 | Belt / rubber band | Inner Ø40 x 3 wide | |
| 8 | Switch | Cutout 21 x 15 | SPST rocker |
| 9 | Wires | 22 AWG, ~300 long | Sweep in 3D (optional) |
| 10 | Cam disc (added) | Ø50 x 5 | Converts rotation to stick motion |
| 11 | Motor pulley (added) | Ø10 x 8 | Drives the belt |

## 2. 2D Sketches


<img width="611" height="807" alt="image" src="https://github.com/user-attachments/assets/9e94ab36-254f-48c6-9563-0e8786d7e8fe" />



<img width="581" height="723" alt="image" src="https://github.com/user-attachments/assets/7b15e21f-eb60-4318-b789-bff358ce358b" />




<img width="573" height="791" alt="image" src="https://github.com/user-attachments/assets/d9f6f53f-1200-4483-bf25-081f04dc6d2c" />








## 3. Flowcharts

<img width="966" height="971" alt="image" src="https://github.com/user-attachments/assets/bc839149-12db-488f-8b16-05b93cc1d2d8" />


## 4. Circuit Diagram

<img width="1137" height="601" alt="image" src="https://github.com/user-attachments/assets/cddf5c7d-3174-4023-8990-225f8c0cb641" />





<img width="1320" height="817" alt="image" src="https://github.com/user-attachments/assets/4b4691be-26fc-438e-8ec3-555b7c81307c" />



## Electronic components required

| Component | Spec | Qty |
|-----------|------|-----|
| DC motor | 3-6 V hobby motor | 1 |
| Battery holder + AA cells | 3 x AA, series, 4.5 V | 1 + 3 |
| Switch | SPST rocker | 1 |
| Diode | 1N4007 | 1 |
| Capacitor (optional) | 100 nF ceramic | 1 |
| Wires | 22 AWG | ~300 mm |


## 7. Bill of Materials

| # | Part | Qty | Material / specification | Key size / dimensions (mm) | Est. cost (Rs.) |
|---|------|-----|--------------------------|----------------------------|-----------------|
| 1 | Base board | 1 | Plywood / MDF | 300 x 200 x 12 | 200 |
| 2 |  (drum) | 1 | Plywood | Ø100 x 110 tall | 150 |
| 3 | Wooden stand | 1 set | Pine / plywood, 20 x 20 section | Post 150, arm 100, brace ~70, foot 60x40x12 | 120 |
| 4 | Drumsticks | 2 | Wooden dowel | Ø5 x 150 | 50 |
| 5 | DC motor | 1 | 3-6 V hobby motor | Body Ø24 x 30, shaft Ø2 x 10 | 150 |
| 6 | Battery Pack| 1 | 3  | 58 x 50 x 15 | 80 |
| 7 | AA cells | 3 | 1.5 V alkaline | Ø14.5 x 50 | 45 |
| 8 | Rubber band / belt | 1 | Rubber | Inner Ø40 x 3 wide | 60 |
| 9 | Cam disc | 1 | Acrylic / plywood | Ø50 x 5 | 20 |
| 10 | Motor pulley | 1 | steel / aluminium | Ø10 x 8, bore Ø2 | 130 |
| 11 | SPST rocker switch | 1 | Plastic, 3 A rating | Cutout 21 x 15 | 50 |
| 12 | Wire | 1 set | 22 AWG, copper, insulated | ~300 long | 50 |
| 13 | Screws / glue | as needed | M3 screws, wood glue | Various | 30 |
| | **Total (approx.)** | | | | **1200(approx)** |





## 8. System integration (criterion 4)

```mermaid
flowchart TB
    subgraph elec["ELECTRICAL"]
        B["Battery pack<br/>4.5 V"] --> S["Switch<br/>(on/off control)"] --> M["DC motor<br/>+ diode"]
    end

    subgraph mech["MECHANICAL"]
        P["Pulley + belt"] --> C["Cam disc"] --> D["Drumsticks"]
    end

    M --> P
    D --> DR["Plastic drum<br/>= SOUND output"]

    OS1["OTHER SUBSYSTEM<br/>controller: relay /<br/>transistor drives motor"] -.-> M
    IF["Interfaces:<br/>4.5 V power rails<br/>ON/OFF signal<br/>mounting holes"]
    OS2["OTHER SUBSYSTEM<br/>frame / mounting holes"] -.-> BB["BASE BOARD 300 × 200 × 12<br/>(carries stand, motor, battery, drum, switch)"]

    classDef electrical fill:#cfe2f3,stroke:#222,color:#000
    classDef mechanical fill:#fff2cc,stroke:#222,color:#000
    classDef output fill:#d9ead3,stroke:#222,color:#000
    classDef base fill:#e6d5b8,stroke:#222,color:#000
    classDef other fill:#fff,stroke:#222,stroke-dasharray:5 5,color:#000

    class B,S,M electrical
    class P,C,D mechanical
    class DR output
    class BB base
    class OS1,OS2,IF other
```

- **Mechanical:** the base board carries the drum, stand, motor and battery. The belt links pulley to cam, and the cam drives the sticks.
