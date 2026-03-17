PUGH CHART
## Task 2 : Write Pugh Chart for the 4 Alternative Designs Shown in Figures

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-------------------|--------|---------|---------|---------|---------|
| Safety | 9 | Datum | + | - | + |
| Ease of use | 7 | Datum | + | - | + |
| Portability | 5 | Datum | + | - | - |
| Use of standard | 6 | Datum | 0 | - | + |
| Cost | 6 | Datum | - | + | + |
| **Score (+)** |  | **0** | **21** | **6** | **28** |
| **Score (-)** |  | **0** | **6** | **27** | **5** |
| **Total** |  | **0** | **15** | **-21** | **23** |

JUSTIFICATIONS FOR SCORE GIVEN
## Task 3 : Justification for the Scores Given

| Design No. | Objective        | Score Allocated | Justification for the Score |
|-------------|-----------------|-----------------|-----------------------------|
| 1 | Safety | 0 | Used as datum reference design for comparison. |
| 1 | Ease of use | 0 | Baseline design; other designs compared relative to it. |
| 1 | Portability | 0 | Standard reference for portability comparison. |
| 1 | Use of standard | 0 | Uses standard components similar to baseline. |
| 1 | Cost | 0 | Considered baseline manufacturing cost. |
| 2 | Safety | + | Foot-operated mechanism keeps hands away from crushing area. |
| 2 | Ease of use | + | Simple foot operation makes the crusher easy to operate. |
| 2 | Portability | + | Compact structure allows easier movement than datum. |
| 2 | Use of standard | 0 | Uses standard mechanical components similar to datum. |
| 2 | Cost | - | Additional mechanism increases manufacturing cost slightly. |
| 3 | Safety | - | Manual reloading and exposed crushing area increase risk of injury. |
| 3 | Ease of use | - | Requires manual effort and resetting, making operation difficult. |
| 3 | Portability | - | Heavy frame structure reduces portability. |
| 3 | Use of standard | - | Requires additional guide bars and components. |
| 3 | Cost | + | Simple gravity-based mechanism reduces manufacturing cost. |
| 4 | Safety | + | Lever mechanism keeps hands away from crushing zone. |
| 4 | Ease of use | + | Lever action provides easy crushing with less effort. |
| 4 | Portability | - | Long lever arm reduces compactness and portability. |
| 4 | Use of standard | + | Uses commonly available mechanical parts. |
| 4 | Cost | + | Simple lever system makes it economical to manufacture. |

SELECTED DESIGN
![github 1](https://github.com/user-attachments/assets/0e9fca58-2dcf-4909-8e2e-220a9f453b48)

PRODUCT ARCHITECTURE

FUNCTION CLUSTERING
![FC](https://github.com/user-attachments/assets/a34cc788-26bd-44d5-bbc3-f76d0e0b4878)

SUBSYSTEM LIST
## Activity 2.2 : Subsystem List

| SL. No. | Subsystem                    |
|---------|------------------------------|
| 1       | Wire Communication Unit      |
| 2       | Motion Generation Unit       |
| 3       | Energy Storage Unit          |
| 4       | User Interface Unit          |
| 5       | Direction Control Unit       |
| 6       | Structure Support Unit       |
| 7       | Suspension Unit              |

INTERACTION BETWEEN SUBSYSTEMS
1)
| Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Suspension Unit |
|-------------------------|-----------------------|--------------------|--------------------|-----------------------|-----------------------|----------------|
| Spatial |  |  |  |  | ✓ | ✓ |
| Data | ✓ | ✓ | ✓ | ✓ |  |  |
| Material |  | ✓ |  |  |  |  |

2)
## Motion Generation Unit – Interaction Details

|                | Wire Communication Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Suspension Unit |
|----------------|------------------------|---------------------|----------------------|------------------------|------------------------|-----------------|
| **Spatial**    |                        |                     |                      | ✓                      | ✓                      | ✓               |
| **Data**       | ✓                      |                     | ✓                    | ✓                      |                        |                 |
| **Material**   |                        | ✓                   |                      |                        | ✓                      | ✓               |

3)
## Energy Storage Unit – Interaction Details

|                | Wire Communication Unit | Motion Generation Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Suspension Unit |
|----------------|------------------------|------------------------|----------------------|------------------------|------------------------|-----------------|
| **Spatial**    |                        |                        |                      |                        | ✓                      | ✓               |
| **Data**       | ✓                      |                        | ✓                    | ✓                      |                        |                 |
| **Material**   | ✓                      | ✓                      |                      |                        |                        |                 |

4)
## User Interface Unit – Interaction Details

|                | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | Direction Control Unit | Structure Support Unit | Suspension Unit |
|----------------|------------------------|------------------------|---------------------|------------------------|------------------------|-----------------|
| **Spatial**    |                        |                        |                     | ✓                      | ✓                      |                 |
| **Data**       | ✓                      | ✓                      | ✓                   | ✓                      |                        |                 |
| **Material**   |                        |                        |                     |                        |                        |                 |

5)
## Direction Control Unit – Interaction Details

|                | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Structure Support Unit | Suspension Unit |
|----------------|------------------------|------------------------|---------------------|----------------------|------------------------|-----------------|
| **Spatial**    |                        | ✓                      |                     | ✓                    | ✓                      | ✓               |
| **Data**       | ✓                      | ✓                      | ✓                   | ✓                    |                        |                 |
| **Material**   |                        |                        |                     |                      | ✓                      | ✓               |

6)
## Structure Support Unit – Interaction Details

|                | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Suspension Unit |
|----------------|------------------------|------------------------|---------------------|----------------------|------------------------|-----------------|
| **Spatial**    | ✓                      | ✓                      | ✓                   | ✓                    | ✓                      | ✓               |
| **Data**       |                        |                        |                     |                      |                        |                 |
| **Material**   | ✓                      | ✓                      | ✓                   |                      | ✓                      | ✓               |

7)
## Suspension Unit – Interaction Details

|                | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit |
|----------------|------------------------|------------------------|---------------------|----------------------|------------------------|------------------------|
| **Spatial**    | ✓                      | ✓                      | ✓                   |                      | ✓                      | ✓                      |
| **Data**       |                        |                        |                     |                      |                        |                        |
| **Material**   |                        | ✓                      |                     |                      | ✓                      | ✓                      |


