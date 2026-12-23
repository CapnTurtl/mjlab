# Rocky V2

Rocky is my five-legged robot. I designed the robot and made the URDF; this project brings that model into MuJoCo and gives me a place to work on its walking policy.

## What is here

- The Rocky V2 MJCF and mesh assets, with separate visual and collision geometry.
- An mjlab velocity-tracking task for the five-leg layout.
- A PPO actor-critic configuration and reward terms for forward movement, foot lift, claw contact, and keeping the body reasonably stable.

The policy is still a work in progress. It learned to move forward in simulation, but the legs did not all contribute evenly to the gait. I’m using the simulation to catch issues like inward knees, claws dragging or landing on their sides, and protected worm gear parts touching the floor before trying anything on the physical robot.

## Run it

From the repository root, with the mjlab dependencies installed:

```bash
uv run list-envs
uv run train Mjlab-Velocity-Flat-Rocky-V2
```

Training uses the task and PPO settings in `src/mjlab/tasks/velocity/config/rocky_v2/`. Checkpoints and machine-specific logs are intentionally kept out of this repository.

## Hardware and limits

Training was run on a laptop with an NVIDIA RTX 3060. The simulated position-actuator values are provisional; they are not measured MG996R specifications. A successful simulation run does not establish that the policy is safe for the real robot, so the real servos and mechanical limits still need to be checked before hardware testing.

## Credit

The robot design and URDF are mine. The simulator is [mjlab](https://github.com/mujocolab/mjlab), an upstream project this repository is forked from.
