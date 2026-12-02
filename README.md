# Language-Guided Humanoid Bin Picking

A robotics project using a simulated Unitree G1 to pick and place objects in cluttered bins. The long-term goal is for the robot to ground instructions such as “Pick up the red cylinder from Bin A and place it in Bin C” in camera observations, then plan and execute the transfer.

The initial scope is stationary manipulation with one arm and a fixed pelvis. The first demo will use the object's known pose to establish a baseline for motion and grasping before adding perception and language.

## Run the stock G1 scene

The setup below assumes Ubuntu in WSL 2, WSLg for the graphical viewer, and Python 3 and Git installed. Open the repository in VS Code with the WSL extension and run these commands from its integrated terminal at the repository root.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install mujoco
git clone --depth 1 https://github.com/google-deepmind/mujoco_menagerie.git
.venv/bin/python -m mujoco.viewer --mjcf=mujoco_menagerie/unitree_g1/scene.xml
```

Run the clone command once. If Ubuntu reports that it cannot create the virtual environment, install `python3-venv` and retry. The G1 should appear in the viewer. The stock scene uses a free base, so the robot may fall when physics runs.

The setup uses the upstream model and meshes from [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie/tree/main/unitree_g1). Keep the local Menagerie checkout and `.venv/` in `.gitignore`.

## Roadmap

| Milestone | What to demonstrate |
| --- | --- |
| Joint control | Fix the pelvis and compare commanded and measured elbow angles over time. |
| Kinematics and trajectories | Check forward kinematics against MuJoCo, then use inverse kinematics to reach approach, grasp, and place poses. |
| Known-pose pick and place | Use a parallel-jaw gripper to lift a cylinder through contact and release it into a second shallow bin. Record success across several starting poses. |
| RGB-D perception | Estimate the target pose from camera data and compare grasp success with the known-pose baseline. |
| Language and clutter | Identify the requested object and bins from an instruction, execute the transfer, and handle failed or ambiguous picks. |
