# PUGH CHART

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

# JUSTIFICATIONS FOR SCORE GIVEN

## Task 3 : Justification for the Scores Given

| Design No. | Objective | Score Allocated | Justification for the Score |
|------------|-----------|----------------|-----------------------------|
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

# SELECTED DESIGN

<img width="1600" height="1179" alt="image" src="https://github.com/user-attachments/assets/688e5149-434d-4bca-a276-3251e99cfb4f" />


# PRODUCT ARCHITECTURE

## FUNCTION CLUSTERING
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0fa1c700-4c0a-4189-924d-ea12b0074e6b" />

# SUBSYSTEM LIST

## Activity 2.2 : Subsystem List

## Activity 2.2 : Subsystem List

| SL. No. | Subsystem |
|----------|-----------|
| 1 | Wire Communication Unit |
| 2 | Motion Generation Unit |
| 3 | Energy Storage Unit |
| 4 | User Interface Unit |
| 5 | Direction Control Unit |
| 6 | Structure Support Unit |
| 7 | Scissor Door Unit |

# INTERACTION BETWEEN SUBSYSTEMS

## Wire Communication Unit

| Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Scissor Door Unit |
|-------------------------|------------------------|---------------------|---------------------|------------------------|------------------------|-------------------|
| Spatial |  |  |  |  | ✓ | ✓ |
| Data | ✓ | ✓ | ✓ | ✓ |  | ✓ |
| Material |  |  |  |  |  |  |

## Motion Generation Unit

| Motion Generation Unit | Wire Communication Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Scissor Door Unit |
|------------------------|-------------------------|---------------------|---------------------|------------------------|------------------------|-------------------|
| Spatial | ✓ | ✓ | ✓ | ✓ |  |  |
| Data | ✓ |  | ✓ | ✓ |  |  |
| Material | ✓ |  |  | ✓ |  |  |

## Energy Storage Unit

| Energy Storage Unit | Wire Communication Unit | Motion Generation Unit | User Interface Unit | Direction Control Unit | Structure Support Unit | Scissor Door Unit |
|---------------------|-------------------------|------------------------|---------------------|------------------------|------------------------|-------------------|
| Spatial | ✓ |  |  | ✓ | ✓ |  |
| Data | ✓ |  | ✓ | ✓ |  | ✓ |
| Material | ✓ | ✓ |  |  |  | ✓ |

## User Interface Unit

| User Interface Unit | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | Direction Control Unit | Structure Support Unit | Scissor Door Unit |
|---------------------|-------------------------|------------------------|---------------------|------------------------|------------------------|-------------------|
| Spatial |  |  | ✓ |  | ✓ |  |
| Data | ✓ | ✓ | ✓ | ✓ |  | ✓ |
| Material |  |  |  |  |  |  |

## Direction Control Unit

| Direction Control Unit | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Structure Support Unit | Scissor Door Unit |
|------------------------|-------------------------|------------------------|---------------------|---------------------|------------------------|-------------------|
| Spatial |  | ✓ |  | ✓ | ✓ |  |
| Data | ✓ | ✓ | ✓ | ✓ |  |  |
| Material |  |  |  |  | ✓ |  |

## Structure Support Unit

| Structure Support Unit | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Scissor Door Unit |
|------------------------|-------------------------|------------------------|---------------------|---------------------|------------------------|-------------------|
| Spatial | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data |  |  |  |  |  |  |
| Material | ✓ | ✓ | ✓ |  | ✓ | ✓ |

## Scissor Door Unit

| Scissor Door Unit | Wire Communication Unit | Motion Generation Unit | Energy Storage Unit | User Interface Unit | Direction Control Unit | Structure Support Unit |
|-------------------|-------------------------|------------------------|---------------------|---------------------|------------------------|------------------------|
| Spatial | ✓ |  | ✓ | ✓ |  | ✓ |
| Data | ✓ |  | ✓ | ✓ |  |  |
| Material |  | ✓ |  |  | ✓ |  |