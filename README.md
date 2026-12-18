# Decision-making
# XXXX

## Table of Contents

- [1. Overview](#1-overview)
- [2. Driving Scenario and Evaluation Setup](#2-driving-scenario-and-evaluation-setup)
- [3. Proposed PReCAL Framework](#3-proposed-precal-framework)
- [4. Experimental Results](#4-experimental-results)
- [5. CARLA Sequential Conflict Case Study](#5-carla-sequential-conflict-case-study)

---

## 1. Overview

<img width="1000" alt="PReCAL graphical abstract" src="./PReCAL_Graphical_Abstract.jpg" />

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

<img width="1000" alt="Construction and spatial characteristics of the dual-view risk field" src="./Fig06_Dual_View_Risk_Field_Construction_and_Spatial_Characteristics.jpg" />

Fig. 6. Construction and spatial characteristics of the dual-view risk field.

### 3.2 All-Action Spatiotemporal Risk Evaluation

PReCAL evaluates LEFT, KEEP, RIGHT, FASTER, and SLOWER over a common three-second prediction horizon. Predicted ego states are generated for each candidate action, and surrounding-vehicle motion is estimated with a constant-acceleration model. The cumulative predicted risk is used to mask actions above the screening threshold. If every rule-feasible action is masked, the minimum-risk rule-feasible action is retained.

### 3.3 Risk-Constrained Decision Learning

The decision policy uses constrained discrete soft actor-critic learning. A risk mask limits short-term exposure, while a cumulative safety-cost constraint guides long-term policy learning. Twin cost critics receive factual and counterfactual supervision across rule-feasible actions, including actions excluded from execution by the risk mask. A risk-adaptive KL-divergence term adjusts preference for continuing the current driving goal according to its predicted risk.

<img width="1000" alt="Architecture of the proposed PReCAL framework" src="./Fig13_Architecture_of_the_Proposed_PReCAL_Framework.jpg" />

Fig. 13. Architecture of the proposed PReCAL framework for risk-guided safe reinforcement learning.

---

## 4. Experimental Results

### 4.1 Risk Quantification on highD

The paper evaluates directional, spatial, and temporal risk behavior using naturalistic driving data. The proposed interaction-risk measure reports a true-positive rate of 0.872, a false-positive rate of 0.097, a warning time of 1.486 s, and a temporal-continuity rate of 0.791 under the paper’s risk-identification evaluation.

#### Interaction-Risk Field Animation

![Dynamic interaction-risk field during a highD cut-in](./06_interaction_risk_animation.gif)

Dynamic interaction-risk field for a cut-in in highD recording 26.

#### Spatial Risk-Field Case Visualizations

The following GIFs show spatial risk-field changes in the supplied circular case visualizations.

![01_all_frames](01_all_frames.gif)

![01_all_frames2](01_all_frames2.gif)

![01_all_frames3](01_all_frames3.gif)



### 4.2 Policy Performance in highway-env

PReCAL is trained with five independent random seeds for the baseline comparison. The paper reports the following mean and standard-deviation results.

<img width="1000" alt="PReCAL training episode risk fields" src="./Fig23c_Visualization_of_a_PReCAL_Training_Episode.jpg" />

Fig. 23(c). Sequential snapshots of a representative PReCAL training episode.

## 5. CARLA Sequential Conflict Case Study

The driver-in-the-loop platform places two human-controlled vehicles around the policy-controlled ego vehicle. The case study evaluates successive cut-in and cut-out interactions.

<img width="1000" alt="CARLA-based driver-in-the-loop experimental platform" src="./Fig25_CARLA_Based_Driver_in_the_Loop_Experimental_Platform.jpg" />

Fig. 25. CARLA-based driver-in-the-loop experimental platform.

### Collision-Free Run

The paper describes the ego vehicle avoiding the first conflict with a lane change, then slowing down early during the second interaction before changing lanes again. The risk and trajectory animations below show the supplied successful-run media.

Main run

<video src="D:\浏览器下载\009github\009github\carla单个案例\成功\成功.mp4" controls=""></video>

Bird view

<video src="D:\浏览器下载\009github\009github\carla单个案例\成功\bird.mp4" controls=""></video>

Driver view

<video src="D:\浏览器下载\009github\009github\carla单个案例\成功\driver.mp4" controls=""></video>

![Risk field during the collision-free run](./carla单个案例/成功/risk_2d_no_titles.gif)

![Vehicle tracks during the collision-free run](./carla单个案例/成功/tracks_2d_no_titles.gif)

### Collision Run

The paper’s comparison shows the collision run maintaining nearly constant speed through the second conflict, without the early braking response observed in the collision-free run.

Main run

<video src="D:\浏览器下载\009github\009github\carla单个案例\失败\失败.mp4" controls=""></video>

Bird view

<video src="D:\浏览器下载\009github\009github\carla单个案例\失败\bird.mp4" controls=""></video>

Driver view

<video src="D:\浏览器下载\009github\009github\carla单个案例\失败\driver.mp4" controls=""></video>

![Risk field during the collision run](./carla单个案例/失败/risk_2d_no_titles.gif)

![Vehicle tracks during the collision run](./carla单个案例/失败/tracks_2d_no_titles.gif)

The bird-view and driver-view MP4 files are identical across the success and failure folders. Both supplied paths are listed above.
