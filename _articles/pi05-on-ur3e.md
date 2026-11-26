---
title: "From demonstrations to deployment: fine-tuning π0.5 on a UR3e"
subtitle: "A practical walkthrough of data collection, model adaptation, and real-robot integration."
summary: "How demonstrations, LeRobot conversion, LoRA fine-tuning, and policy serving connect in a UR3e manipulation workflow—and where the interfaces can fail."
category: "VLA · Real robot · Technical note"
order: 1
toc:
  - title: "The task and the system"
    anchor: "the-task-and-the-system"
  - title: "Demonstration data"
    anchor: "1-from-teleoperation-to-episodes"
  - title: "Data conversion"
    anchor: "2-convert-data-without-changing-its-meaning"
  - title: "Fine-tuning"
    anchor: "3-pair-the-dataset-with-the-right-training-configuration"
  - title: "Policy serving"
    anchor: "4-serve-the-policy-and-execute-action-chunks"
  - title: "Integration challenges"
    anchor: "5-integration-failures-that-were-easy-to-miss"
  - title: "Results and limitations"
    anchor: "6-what-the-demonstrations-showand-what-they-do-not"
  - title: "Next steps"
    anchor: "what-i-would-investigate-next"
  - title: "References"
    anchor: "references-and-project-materials"
---

A robot policy can look convincing in a training log and still fail as soon as it reaches the robot. A reversed gripper convention, mismatched units, the wrong normalization statistics, or a timing assumption can turn an otherwise reasonable action into the wrong physical behavior.

This article follows my workflow for adapting [π0.5](https://www.pi.website/blog/pi05) to manipulation with a UR3e: collecting demonstrations, converting the data to LeRobot format, fine-tuning with LoRA, and connecting a policy server to the robot. The focus is the integration work between those stages and the checks that made failures easier to diagnose.

<div class="callout"><p><strong>Scope:</strong> This is an engineering account of a particular setup. The project includes real-robot demonstrations, but the available material does not establish a controlled success rate or generalization benchmark. Configuration details can vary between runs and repository revisions.</p></div>

## The task and the system

The public [project repository](https://github.com/YahuanShi/fine-tuning-openpi) documents a UR3e setup with an external Intel RealSense D415 camera, a wrist-mounted D405 camera, a Weiss Robotics gripper, and a Uarm leader arm for teleoperation. Its demonstrations include pick-and-place with several objects and a board-wiping example. The recordings show examples of behavior, not repeated-trial measurements.

A typical path through the system is:

```text
Uarm leader → UR3e demonstrations → HDF5 episodes
    → preprocessing and LeRobot conversion → normalization statistics
    → π0.5 LoRA fine-tuning → checkpoint and matching assets
    → policy server ↔ robot-side client → UR3e execution
```

The system is easier to reason about when the data and deployment interfaces are explicit. At each boundary, the question is the same: **does the next component interpret this observation or action in the same way as the previous one?**

| Stage | What crosses the boundary | What to verify |
| --- | --- | --- |
| Collection | Camera frames, robot state, actions, and task context | Camera identities, timestamps, units, and episode boundaries |
| Conversion | HDF5 records into a LeRobot dataset | Field mapping, action semantics, gripper convention, and episode completeness |
| Training | Examples and normalization assets into a model configuration | Dataset identity, data transforms, and checkpoint provenance |
| Deployment | Observations to the policy; action chunks back to the client | Matching transforms, action interpretation, control timing, and safe execution |

## 1. From teleoperation to episodes

Demonstrations are collected on the physical robot using a leader–follower teleoperation setup. The repository describes raw episodes as HDF5 files, with joint/gripper observations, actions, and images from the exterior and wrist cameras. Its example conversion documentation represents each recorded state and action as six arm values plus one gripper value; the exact meanings and synchronization should be checked against the run being reproduced.

The project README reports collection at approximately 20 Hz. That rate describes the recorded data; it does not, by itself, establish the policy query rate or the rate at which commands reach the robot. Those are separate quantities.

A useful first inspection is to replay a few episodes alongside their signals: do the images belong to the expected cameras, do joint and gripper traces align with the visible motion, and does each episode have the intended start and end? Inconsistent demonstrations can be hard to distinguish from model failures later.

## 2. Convert data without changing its meaning

The recorded episodes are converted into LeRobot format before training. The important work is not simply changing the file container; it is preserving the semantics of each field. The project's documented conversion expects arrays containing arm joints and a gripper value, plus the two camera streams.

Two differences mattered in this setup:

- **Joint units:** the recorded HDF5 values are documented in degrees, while the model-side representation uses radians. Conversion must occur at the correct boundary. This is a property of this recording pipeline; it should not be generalized to every UR controller or dataset.
- **Gripper convention:** the project describes raw data as `0 = closed, 1 = open`, with the model-side representation inverted. The conversion and deployment path must agree about where that inversion happens.

For example, this small mapping describes the convention reported in the project—not a universal π0.5 or gripper rule:

```python
model_joint_angles = deg2rad(recorded_joint_angles)
model_gripper = 1.0 - recorded_gripper
```

A practical check is to compare a handful of raw and converted samples, including an open and a closed gripper, rather than relying on a plausible-looking tensor shape. Keep original recordings separate from generated datasets and verify episode counts and outputs after conversion. The project documentation notes that an interrupted conversion can leave incomplete output.

## 3. Pair the dataset with the right training configuration

The converted dataset is associated with a π0.5 configuration and normalization statistics. The repository's example pipeline then fine-tunes with LoRA using the JAX implementation. LoRA updates a smaller set of adapter parameters instead of updating every model weight, which can make experiments feasible under a limited GPU memory budget.

For one configuration, the project README reports a batch size of 32, EMA disabled, and approximately 41 GB of GPU memory on an RTX 6000 with 48 GB. These are **reported setup-specific observations**, not a universal memory requirement. The repository gives conflicting wall-clock training times across its documents, so I do not report a single training duration here without checking the original run logs.

Normalization statistics are part of the deployment contract. A checkpoint needs the statistics and transforms associated with its training setup. The project records dataset metadata alongside checkpoints to help resolve the relevant configuration. Dataset identity, transform order, checkpoint version, and statistics should be recorded together; a tensor can have the right shape while still being normalized incorrectly.

Training loss is useful for monitoring optimization, but it does not establish task success. A trained checkpoint still needs a defined evaluation protocol and physical rollouts.

## 4. Serve the policy and execute action chunks

The policy runs behind a server, while a robot-side client collects observations and sends requests. The repository's client implementation uses a WebSocket policy client. It receives a sequence of predicted actions and executes a configured number before requesting another chunk.

The distinction between **model output horizon**, **actions executed per request**, **robot control rate**, **policy request rate**, and **inference latency** matters. For example, executing ten actions at 10 Hz represents one second of commanded actions; it does not mean a server with 300–500 ms latency can be queried at 10 Hz. The project's README and supporting documentation use these terms inconsistently, and the client code describes ten as its execution setting rather than a universal π0.5 limit. The exact configuration and timings should therefore be verified for each run.

The repository reports an initial JAX compilation delay and subsequent per-chunk inference times of roughly 300–500 ms in its setup. Treat these as approximate observations, not a latency benchmark: hardware, warm-up, network, batch, and measurement boundaries all matter. Synchronous re-querying can create pauses between chunks. Asynchronous execution or chunk blending is a possible area for future evaluation, not a result established by these demonstrations.

## 5. Integration failures that were easy to miss

### A gripper that does the opposite

A policy may appear to understand the task while opening when it should close. In this project, the first things to inspect are the recorded convention, conversion, output mapping, and physical gripper command. An inversion applied at two stages can cancel the intended mapping. Validate both directions with known samples before interpreting a failed manipulation as a learning problem.

### Plausible training, wrong behavior

A stable loss does not guarantee that the robot sees the same state representation used during training. Dataset conversion, checkpoint selection, normalization assets, and the state/action transforms all deserve inspection. Likewise, the project notes a data-type issue in one setup; that observation is not evidence that a particular numeric type universally causes invalid actions.

### Pauses and stale observations

A policy can predict reasonable actions while the full loop feels hesitant. Measure capture, request, inference, command execution, and re-query timing separately. Look for frame drops, blocking operations, and whether an action chunk is still appropriate for the newest observation.

### Robot state after an interruption

The project's integration notes describe re-reading the measured robot state after a control exception to avoid continuing from a stale software estimate. The appropriate recovery and safety procedure depends on the robot and control stack; real-robot testing needs the operator's validated safety procedures and limits.

## 6. What the demonstrations show—and what they do not

The public repository shows real UR3e demonstrations of pick-and-place and wiping, with example objects including a cube, cylinder, and box. Its demo videos are presented at **4× playback speed**, so they should not be used to infer execution speed or latency from the video alone.

The material available for this article does not specify the number of evaluation attempts, success criteria, task splits, or a baseline for these examples. I therefore cannot claim a success rate or compare LoRA with full fine-tuning on this setup. Reported training loss, memory use, and latency are engineering observations rather than measures of manipulation reliability.

For a stronger evaluation, I would fix the task and initial-condition distribution, specify what counts as success, report successes and attempts for each condition, and categorize failures. A useful comparison would include the checkpoint and dataset used, camera and scene changes, and the precise execution settings. Small numbers of trials should be accompanied by uncertainty rather than an isolated percentage.

## What I would investigate next

1. **Data quality and coverage:** inspect failed rollouts and collect examples targeted at missing states or recovery behavior.
2. **Evaluation beyond training loss:** compare checkpoints using the same initial conditions and task-level success criteria.
3. **Execution timing:** measure the complete loop and compare synchronous execution with an explicitly implemented asynchronous alternative.
4. **Robustness:** vary object pose, lighting, and camera placement one factor at a time, and report the tested ranges.

These questions are motivated by, but do not reproduce, other teams' experiments. For example, [Dream Machines' manufacturing study](https://dream-machines.eu/blog/pi05-fine-tuning) reports task-specific comparisons of data, fine-tuning, and execution settings; its results should not be transferred directly to this UR3e setup. The [LeRobot shirt-folding project](https://huggingface.co/spaces/lerobot/robot-folding) is another useful example of presenting the path from data collection to deployment.

## References and project materials

- [UR3e π0.5 fine-tuning repository and demonstrations](https://github.com/YahuanShi/fine-tuning-openpi)
- [π0.5: a VLA with open-world generalization](https://www.pi.website/blog/pi05)
- [OpenPI](https://github.com/Physical-Intelligence/openpi)
- [Dream Machines: empirical results fine-tuning π0.5](https://dream-machines.eu/blog/pi05-fine-tuning)
- [LeRobot: open-source shirt folding](https://huggingface.co/spaces/lerobot/robot-folding)
- [OpenPI fine-tuning and serving overview](https://qai.io/skills/orchestra-research/ai-research-skills/openpi)
