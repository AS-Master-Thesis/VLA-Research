# Physical AI Tutorial Notes

## End-to-End Physical AI With the Unitree G1

Introduction Tutorial to the GR00T reference workflow for a validates sim-first to deployment workflow for G1 manipulation policy learning with Jetson Thor.

**TLDR**:
- Teleoperation in simulation/on the real robot
- Demonstration data collection
- GR00T Vision-Language-Action post-training
- Evaluation in Isaac Lab-Arena
- Deployment back to the G1

Learning happens through teleop-demonstration and fine-tuning of GR00T VLA to obtain a valid policy. GR00T whole body control (WBC) supports multiple controller options, with AGILE being the currently recommended default one for GR00T end-to-end workflows. In this tutorial, the WBC is used for standing and balance only, so the learned policy can focus on upper-body task execution only.

### A Brief Overview

The **environment** setup involves configuring Isaac Lab-Arena, defining the evaluation task, registering the robot embodiment, adding objects and setting up observation and action spaces. Isaac Lab-Arena is an open source framework building on Isaac Lab for rapid creation of tasks from reusable pieces, instead of creating each environment from scratch.
The goal is not to make simulation and reality identical, but rather to make each path explicit, inspectable and repeatable so you can debug failures at the right level.

In this workflow we use **three primary tools**: 
- Isaac Teleop for teleoperation and recording
- Isaac Lab-Arena for simulation-side task execution
- AGILE as the recommended default GR00T WBC controller for standing and balance.

In this course, the key architectural idea is **decoupled whole-body control** (will apply to thesis project similarly): AGILE provides the standing and balance baseline, while upper-body degrees of freedom remain available for VLA manipulation policies.

**Data conversion** also plays a crucial role: at teleop time, the system requires fast recording, data recovery and efficiency, e.g. as offered by MCAP or HDF5. At a later stage, LeRobot dataset format is used as a standardized, machine-learning optimized format for training robot learning models.

The next step involves **post-training a policy**, in this case starting from pretrained GR00T 1.7, adapting it to the target task and robot embodiment through imitation learning. 
GR00T 1.7 is a vision-language-action model. It takes visual information, language instructions, and robot state as inputs, then outputs actions for the robot to execute. GR00T uses action chunking, i.e. it predicts a short horizon of future actions at once instea of a single next action, to improve temporal consistency and make the outcome smoother.

GR00T 1.7 was pretrained on specific robot hardware, wherefore adapting it to a new embodiment requires describing the physical configuration layout of the robot as well as the action space (for the joints) and observation space.

In simulation, Isaac Lab-Arena can evaluate a trained policy directly, but such a checkpoint first needs to be packaged for deployment (e.g. with LEAPP - Lightweight Export Annotations for Policy Pipelines) in order to remove unnecessary overhead for deployment and make the policy run with low-latency. The policy inference must run at the frequency required to control the robot in real time, on hardware with limited memory and compute compared to a training machine.

A policy's success is then determined with **inference**, i.e. running it in a specific environment. **Evaluation** is the process of combining inference with measurement in multiple trials. 

---

## Simulation Workflow

The robot stands (using WBC to balance the pose, without locomotion) in front of a shelf and uses its arms to pick up an apple and place it into a shelf. Traning and evaluation both use a standalone clone of Isaac-GR00T repo, rather than the Arena-pinned submodule. More precisely, evaluation uses a server client approach with the fine-tuned checkpoint hosted in an own virtual environment and the client running the simulation in a standard Arena container, with queries to the server over ZeroMQ.

1. **Sim Setup: Isaac Lab-Arena**
   
    This section comprises Isaac Lab-Arena installation (using Docker; requires Isaac Sim and Lab), directory and workspace setup, verification tests and GR00T configuration for post training.

    The tutorial uses the [Isaac Lab-Arena repo](https://github.com/isaac-sim/IsaacLab-Arena) branch *release/0.2.1* and its official Dockerfile. A dedicated testing module covers environment testing (task does not terminate when apple is at its initial pose and correct success firing observed), which runs headlessly.

    Next, clone [Isaac GR00T](https://github.com/NVIDIA/Isaac-GR00T) outside the container environment and create a new venv.

2. **Sim Environment Code Review**
    
    This workflow uses its own `GalileoG1StaticPickAndPlaceEnvironment` (note that there exists also a loco-manipulation apple-to-plate environment worth looking at for the thesis).

    Teleoperation uses the default `g1_wbc_agile_pink` embodiment, which uses PinkIK plus AGILE, whereas in the evaluation step applies `g1_wbc_agile_joint`, which uses direct joint control plus AGILE.

    Both share the same AGILE lower-body backend. The *_joint* twin bypasses PinkIK at inference because the policy trains on the joint-space targets that PinkIK produced during recording.

    In short, the environment is defined by composing a scene using objects, assets and devices from Isaac Lab and combining and aligning them with property-tuning and helper methods.

3. **Sim Teleop and WBC**

    In this part, a XR device (or web-extension) is used to control the robot. First, CloudXR traffic needs to be allowed through the firewall, then its runtime can be started inside the Arena container. 

    The next steps involve starting Arena Teleop and starting the CloudXR session, as well as connecting from the headset device by url and IP. If the simulation runs at too low FPS and teleoperation feels laggy, you can reduce the XR resolution.

    Teleop can be done with and without data recording (e.g. to practice). Recordings can the later be merged and combined as well as replayed for higher quality data.

4. **Sim Data Export**

    In simulation, data is collected through teleoperation in HDF5 format. For fine-tuning of GR00T, this data needs to be converted into the LeRobot format. This conversion happens directly within the Arena container through a ready-to-use converter script.

5. **Fine-Tuning on Sim Data**

    The GR00T 1.7 policy has 3 billion parameters, so post-training requires substantial compute. Training takes approximately 2-3 hours for 20,000 steps on a single NVIDIA RTX 6000 Ada GPU, whereas on out RTX 4000 ....

    The backbone LLM stays frozen, the visual backbone, diffusion model and projector, however, adapt their weights. Note that the action horizon must match between training and serving as it is baked into the diffusion head at training time and cannot be changed at inference. 

6. **Sim Evaluation**

    This section runs the fine-tuned GR00T policy and evaluates it on the task inside Isaac Lab-Arena. The first step involves running the GR00T policy server outside the Arena container. Next, the Arena environment needs to be started again inside the container and runs the policy through a GUI, querying the server over ZeroMQ. At evaluation end, the console should show metrics like these:

    ```
    [Rank 0/1] Metrics: {'success_rate': 1.0, 'object_moved_rate': 1.0, 'num_episodes': 1}
    ```