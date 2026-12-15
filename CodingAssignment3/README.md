# Coding Assignment #3: UR5e World Model + IK

UR5e arm from MuJoCo Menagerie running in Unity with the MuJoCo plugin. I collect random joint-goal rollouts, train an MLP world model, train a linear controller with CMA-ES inside that model, and use DLS IK so the arm follows a target sphere you can drag around.

- **Report (setup, numbers, design question):** [REPORT.md](REPORT.md)
- **Step 5 reflection:** [REFLECTION.md](REFLECTION.md)
- **Demo video (36 s):** [media/demo_ik_tracking.mp4](media/demo_ik_tracking.mp4)

![demo](media/demo_ik_tracking.gif)

Dragging `TrackingTarget` in the Scene view: IK solves a joint goal, the CMA-ES controller drives the arm there, the cyan ghost arm is the world model's imagined pose, and the yellow line is its 100-step end-effector forecast. The status bar in the video shows the live log (`EE-target dist` ≈ 0.6 cm at rest).

## Use of AI tools
I used AI tools on this assignment, mainly Claude Code (Anthropic). Before that, I used Claude in another chat to plan the work. The commits are marked with Claude as co-author.

**What Claude Code did:** filled in the TODOs in the skeleton scripts in `Assets/CA3/` (C# and Python) and fixed two bugs in them; set up the Unity project, the MuJoCo plugin and the Python environment from the terminal; ran `train.py` and `train_controller.py`; added the Verify Random Goals switch; wrote the README and REFLECTION; rewrote my first draft of the REPORT for the submission; and cut the demo video and GIF.

**What I did in Unity:** imported the UR5e scene from MuJoCo Menagerie; added the six CA3 scripts to `base` and set which ones were on for each step; set up the camera; made the ghost arm prefab and the GhostMat and LineMat materials and wired them in; collected the 70,000-step rollout dataset; built the `TrackingTarget` sphere and connected it to the IK; ran the random-goal check and the tracking tests, and reported problems I saw (for example, tracking got worse after moving the target far away and back); recorded the demo; wrote the first draft of the REPORT; and reviewed the video and the reflection.

## Results at a glance
| | |
|---|---|
| World model one-step joint RMSE | 0.045 rad |
| Open-loop RMSE 10 / 50 / 100 steps | 0.23 / 0.47 / 0.64 rad |
| CMA-ES imagined return | −422 → −342 |
| Live joint tracking error | ≈ 0.01 rad |
| Tool point to target at rest | ≈ 1 cm |

## Files
- `Assets/CA3/`: all scripts
  - `ArmAgent.cs`, `ArmJointController.cs`, `RolloutRecorder.cs`, `WorldModelController.cs`, `WorldModelDriver.cs`, `IkGoalProvider.cs`
  - `train.py` (world model), `train_controller.py` (CMA-ES controller)
  - `Data/`: `rollout.csv`, `dynamics.onnx`, `dynamics.pt`, `norm.json`, `controller.json`
- `Assets/CA3.unity`: the scene, with the scripts on the `base` body
- `Assets/base.prefab`: ghost arm prefab

## How to run
1. Unity 6000.3.24f1. Clone MuJoCo and check out `3.17.0`. Point `org.mujoco` in `Packages/manifest.json` at your `mujoco/unity` folder (it currently uses my local path). `Assets/mujoco.dylib` is the macOS 3.17.0 library.
2. Open `Assets/CA3.unity`. The components are on `base`.
3. **Collect data:** enable ArmAgent, ArmJointController (Emit Actions on) and RolloutRecorder, then Play. Time Scale 5 takes about 5 minutes.
4. **Train:** `cd Assets/CA3 && pip install torch numpy cma onnx && python train.py && python train_controller.py`
5. **Verify with random goals:** enable WorldModelController and WorldModelDriver, then tick Emit Actions off and Verify Random Goals on.
6. **Track the target:** Verify Random Goals off, enable IkGoalProvider, Play, and drag `TrackingTarget` in the Scene view.

## Changes from the skeleton worth knowing
- ArmAgent searches the whole scene for actuators, because the importer puts them next to `base`, not under it.
- The ghost arm is posed per body from MuJoCo FK, and CA3 scripts are stripped from the ghost copy.
- The policy is `goal + W·[q − goal, qd]` with no bias (see REPORT.md for why).
- IK aims at `attachment_site` and stays inside the joint range of the training data.
- ArmJointController has a `verifyRandomGoals` switch for Step 3.3.
