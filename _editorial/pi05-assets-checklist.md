# π0.5 / UR3e article: materials to prepare

This is an editorial checklist, not publication-ready evidence. Review rights, employer permissions and sensitive details before adding any asset to the public website. Record source, date, and permission for each item. Do not add private recordings, credentials, IP addresses, serial numbers or customer information to the public repository.

## Images and video

1. **Hero / setup:** one clear landscape photograph showing UR3e, gripper, workspace and both camera positions. Supply a clean original, caption, capture date and permission. Suggested crop 16:9; keep an uncropped original.
2. **Demonstration:** one short leader–follower teleoperation clip, with an explanation of task, recording conditions and playback speed. Record whether footage is from training or evaluation.
3. **Inputs:** synchronized exterior and wrist camera frames from the same timestep, with camera names and crop/resize notes. Confirm permission and redact visible personal or confidential material.
4. **Data flow:** a diagram of collection → HDF5 → conversion → LeRobot → statistics → training → server → robot, with the actual component versions and boundaries confirmed.
5. **Qualitative outcomes:** representative success AND failure clips, task and checkpoint per clip, playback rate, and whether a human intervened. Do not present a selected success as a success rate.
6. **Timing visualization:** an actual timestamp trace or diagram for observation capture, inference request/response, action chunk execution, and re-query. Label measured versus conceptual values.
7. **Optional results plots:** checkpoint comparison and failure categories only after collecting the evaluation data described below; include raw counts and uncertainty.

## Experiment and dataset facts

- Hardware and software: robot model, gripper, cameras, GPU, OS, OpenPI and LeRobot versions/commit, control interface, actual setup photos and publication permissions. Repo README says UR3e; another document says UR5e: identify which hardware was used for each run.
- Dataset: tasks, language instructions, number of episodes and frames, duration, operators, collection rate, training/validation split, filtering, recording dates, camera view and synchronization. Specify whether tasks share a dataset or checkpoint.
- State and action contract: array shapes, actual measured/commanded quantities, degrees/radians at every boundary, camera key order, gripper open/closed encoding, normalization method, and exact transform order. Confirm both directions with recorded samples.
- Training: base checkpoint, LoRA targets/rank, batch size, learning-rate schedule, number of steps, hardware, memory, training time and checkpoint selection per run, plus loss logs. Resolve the repository's conflicting reported training times before publishing them.
- Runtime: model action horizon vs actions executed per query, command frequency vs request frequency, measured end-to-end latency distribution, warm-up method, video playback speed, network topology, and sync/async execution. Repo notes conflict about horizon and timing; use code, logs and run configuration to resolve.
- Evaluation: task definition, success and termination criteria, number of successes/attempts, independent trials and initial-condition distribution, trials per checkpoint/task, splits, failure categories, human interventions, and confidence intervals. Separate curated demonstrations from measured evaluation.
- Baselines or ablations: compare configurations only when task, data, budget and evaluation are documented. Do not transfer Dream Machines or LeRobot results into this project's own results.
- Publication: authorship and permissions for code, images, third-party material, affiliations and datasets; verify that no identifying customer or workplace details are visible.

## Source-access limitations

- PrismaX X post supplied by the user returned HTTP 403 during research. Review the post's actual content and obtain permission before drawing on or reusing its media.
- QAI OpenPI page was only available through an indexed summary; verify its detailed content before attributing any technical claims to it.
