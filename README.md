<img width="864" height="960" alt="(a) Adjacent vehicle cut-in" src="https://github.com/user-attachments/assets/22cb3337-b64f-4c95-89f2-3cefbb591900" /><img width="864" height="960" alt="(c) Hard-braking car-following scenario II" src="https://github.com/user-attachments/assets/8e9a43d9-b595-430d-8f98-babdec5b9426" /># Decision-making

## Table of Contents

- [1. Overview](#1-overview)
- [2. Driving Scenario and Evaluation Setup](#2-driving-scenario-and-evaluation-setup)
- [3. Proposed PReCAL Framework](#3-proposed-precal-framework)
- [4. Experimental Results](#4-experimental-results)
- [5. CARLA Sequential Conflict Case Study](#5-carla-sequential-conflict-case-study)

---

## 1. Overview

<img width="12991" height="5284" alt="PReCAL_Graphical_Abstract" src="https://github.com/user-attachments/assets/b3b872d7-f736-4db8-be9c-49d9044ab7b0" />


Graphical abstract of PReCAL.

PReCAL addresses unpredictable highway cut-ins by combining action-conditioned risk prediction with safe reinforcement learning. The framework connects short-horizon risk screening, long-term safety-cost learning, and temporally consistent driving decisions.

The paper’s main contributions are:

- A dual-view dynamic interaction risk field that represents anisotropic vehicle risk and decomposes relative motion into radial and rotational components.
- A predictive risk evaluation method that compares all five candidate driving actions over a shared short-term horizon.
- A constrained discrete-SAC policy that combines risk-based action masking, counterfactual safety-cost learning, and risk-adaptive goal-preservation regularization.

---

## 2. Driving Scenario and Evaluation Setup

### 2.1 Scenario Configuration

| **Component**                   | **Description**                                              |
| ------------------------------- | ------------------------------------------------------------ |
| **Naturalistic data**           | highD is used to evaluate risk-field characteristics and risk identification. |
| **Training simulator**          | A modified highway-env environment with a four-lane highway. |
| **Traffic composition**         | One ego vehicle and ten surrounding vehicles.                |
| **Background traffic**          | IDM longitudinal control and MOBIL lane changing.            |
| **Ego action set**              | LEFT, KEEP, RIGHT, FASTER, and SLOWER.                       |
| **Decision and control rates**  | The actor selects an action at 5 Hz. The low-level controller runs at 15 Hz. |
| **Episode and training budget** | An episode ends after a collision or 200 decisions. Training uses 6,000 episodes. |
| **CARLA validation**            | A driver-in-the-loop setup uses two human-controlled surrounding vehicles and one policy-controlled ego vehicle. |

### 2.2 Evaluation Scope

Risk-field experiments use representative highD cut-in and hard-braking interactions. Policy experiments compare PReCAL with reinforcement-learning baselines in highway-env, evaluate component ablations, and increase traffic density or cut-in frequency to examine performance in unfamiliar scenarios. The CARLA case study examines successive cut-in and cut-out conflicts with human-driven traffic.

---

## 3. Proposed PReCAL Framework

### 3.1 Dual-View Dynamic Interaction Risk Field

The risk field models vehicle risk from both traffic-management and driving perspectives. A bounded piecewise decay law limits the spatial influence of each vehicle, while direction-dependent distance shaping represents front-rear asymmetry and lane geometry. Relative motion is decomposed into radial and rotational components to capture longitudinal closing and lateral intrusion.

<img width="7330" height="5447" alt="Fig06_Dual_View_Risk_Field_Construction_and_Spatial_Characteristics" src="https://github.com/user-attachments/assets/913ab2fc-d908-411f-bedf-b92df4321d61" />

Fig. 6. Construction and spatial characteristics of the dual-view risk field.

### 3.2 All-Action Spatiotemporal Risk Evaluation

PReCAL evaluates LEFT, KEEP, RIGHT, FASTER, and SLOWER over a common three-second prediction horizon. Predicted ego states are generated for each candidate action, and surrounding-vehicle motion is estimated with a constant-acceleration model. The cumulative predicted risk is used to mask actions above the screening threshold. If every rule-feasible action is masked, the minimum-risk rule-feasible action is retained.

### 3.3 Risk-Constrained Decision Learning

The decision policy uses constrained discrete soft actor-critic learning. A risk mask limits short-term exposure, while a cumulative safety-cost constraint guides long-term policy learning. Twin cost critics receive factual and counterfactual supervision across rule-feasible actions, including actions excluded from execution by the risk mask. A risk-adaptive KL-divergence term adjusts preference for continuing the current driving goal according to its predicted risk.

<img width="12282" height="8141" alt="Fig13_Architecture_of_the_Proposed_PReCAL_Framework" src="https://github.com/user-attachments/assets/03f7db30-814b-426a-81bf-4caa4c14c4c7" />


Fig. 13. Architecture of the proposed PReCAL framework for risk-guided safe reinforcement learning.

---

## 4. Experimental Results

### 4.1 Risk Quantification on highD

The paper evaluates directional, spatial, and temporal risk behavior using naturalistic driving data. The proposed interaction-risk measure reports a true-positive rate of 0.872, a false-positive rate of 0.097, a warning time of 1.486 s, and a temporal-continuity rate of 0.791 under the paper’s risk-identification evaluation.

#### Interaction-Risk Field Animation

<img width="1200" height="624" alt="06_interaction_risk_animation" src="https://github.com/user-attachments/assets/751a7542-a36e-42fd-bf0d-6c8c941a521e" />


Dynamic interaction-risk field for a cut-in in highD recording 26.

#### Spatial Risk-Field Case Visualizations

The following GIFs show spatial risk-field changes in the supplied circular case visualizations.


<img width="864" height="960" alt="(c) Hard-braking car-following scenario II" src="https://github.com/user-attachments/assets/8b040ce7-a1df-44c4-bd9c-c85b9d55a152" />
<img width="864" height="960" alt="(b) Hard-braking car-following scenario I" src="https://github.com/user-attachments/assets/eacfe886-cfb8-4816-b01b-36204a02af57" />
<img width="864" height="960" alt="(a) Adjacent vehicle cut-in" src="https://github.com/user-attachments/assets/39dc0497-3272-49b1-afac-bab8e41b20ca" />


### 4.2 Policy Performance in highway-env

PReCAL is trained with five independent random seeds for the baseline comparison. The paper reports the following mean and standard-deviation results.

<img width="13237" height="2526" alt="Fig23c_Visualization_of_a_PReCAL_Training_Episode" src="https://github.com/user-attachments/assets/76fa0278-cb81-45c5-82ac-a19a80e869f2" />

Fig. 23(c). Sequential snapshots of a representative PReCAL training episode.

## 5. CARLA Sequential Conflict Case Study

The driver-in-the-loop platform places two human-controlled vehicles around the policy-controlled ego vehicle. The case study evaluates successive cut-in and cut-out interactions.

<img width="10378" height="3281" alt="Fig25_CARLA_Based_Driver_in_the_Loop_Experimental_Platform" src="https://github.com/user-attachments/assets/aeeb5d7e-ee9f-448c-bd74-1dcb1ad3dda9" />


Fig. 25. CARLA-based driver-in-the-loop experimental platform.

### Collision-Free Run

The paper describes the ego vehicle avoiding the first conflict with a lane change, then slowing down early during the second interaction before changing lanes again. The risk and trajectory animations below show the supplied successful-run media.

#### Main Run

https://github.com/user-attachments/assets/5193a122-3cf0-49e3-bdc2-7a97f2bf8973

#### Bird's-Eye View

https://github.com/user-attachments/assets/502bcfad-2fdc-42e3-8efd-75d74a500c5f

#### Driver's View

https://github.com/user-attachments/assets/3149050f-55c5-4ba6-95fa-9839773cb8da

<img width="3222" height="850" alt="risk_2d_no_titles" src="https://github.com/user-attachments/assets/20d0c2e7-541e-4607-9855-ee4dd7c49158" />
<img width="3222" height="850" alt="tracks_2d_no_titles" src="https://github.com/user-attachments/assets/8cad86f0-d3c0-46be-9959-da5794b85f78" />


### Collision Run

The paper’s comparison shows the collision run maintaining nearly constant speed through the second conflict, without the early braking response observed in the collision-free run.

#### Main Run

https://github.com/user-attachments/assets/1f20f070-a634-4e00-a31e-f12371142fa5

#### Bird's-Eye View

https://github.com/user-attachments/assets/47deae26-7a07-43d3-8fdd-9924cd100074

#### Driver's View

https://github.com/user-attachments/assets/1588f4fc-1c4e-4d35-8585-87de0f7258e6

<img width="2148" height="567" alt="tracks_2d_no_titles" src="https://github.com/user-attachments/assets/5bf306a3-67d3-4c52-af39-8cb6b5f72686" />
<img width="2148" height="567" alt="risk_2d_no_titles" src="https://github.com/user-attachments/assets/9a399888-183b-4670-870f-2510e05aa36e" />

The bird-view and driver-view MP4 files are identical across the success and failure folders. Both supplied paths are listed above.
