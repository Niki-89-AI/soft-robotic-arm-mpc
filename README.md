# Model-Based Precision Control of a Soft Robotic Manipulator

RAS 556 (Arizona State University) final course project — Nikoletta Biri and Muhammad Ibraheem.

## Overview

We control a pneumatically actuated soft robotic manipulator (MuJoCo simulation) for accurate planar tip-position
tracking under a 0.5 s actuator dead time, 0–9 psi pressure limits, and a limited number of drivable pressure
columns. We identify the arm's dynamics directly from pressure-excitation experiments, then design a closed-form
Model Predictive Controller (MPC) around the identified model and compare it against a nonlinear disturbance
observer sliding-mode controller (NDOSMC) and the course's template PID controller.

## Key results

- Identified two system models from the same pressure-excitation data: a first-order model (**M2**) and a
  second-order model (**M3**) that captures a real underdamped resonance the first-order model misses — M3 cuts
  open-loop prediction error by 58–67% on held-out validation data.
- Final controller: closed-form MPC on **M3**, reading the reference ahead of time and predicting across the
  actuator's dead time.
- On the instructor's assessment plant, after the initial transient, the final MPC tracks the four scoreboard
  paths with **0.024–0.049 mm RMSE**, against 0.05–0.47 mm for the NDOSMC and 0.79–1.27 mm for the template PID
  controller.
- Switching the MPC's underlying model from M2 to M3 (no retuning) cut whole-run RMSE by ~8% and post-transient
  RMSE by 67%, at no measurable extra computational cost — model fidelity was a bigger lever than controller
  retuning.
- Compared constrained and pressure-penalized variants of the MPC against the submitted unconstrained design:
  neither improved tracking accuracy by more than 1%, and both cost substantially more compute per step, so the
  simpler unconstrained, clipped controller was kept as final.
- Both model-based controllers (NDOSMC, MPC) recover from an external disturbance several times faster than the
  PID baseline; the final MPC has the lowest error after settling in three of four tested disturbance/tracking
  cases.

See the full derivation, identification methodology, and results tables in the [report](report/RAS556_Final_Report.pdf).

## Repository contents

| Path | Description |
|---|---|
| [`report/RAS556_Final_Report.pdf`](report/RAS556_Final_Report.pdf) | Final IEEE-format project report: problem statement, literature review, system identification (M2/M3), MPC derivation, NDOSMC comparison controller, full results tables, and lessons learned. |
| [`presentation/RAS556_Final_Presentation.pptx`](presentation/RAS556_Final_Presentation.pptx) | Final project presentation slides. |
| [`notebook/Soft_robotic_arm_Final_Group5.ipynb`](notebook/Soft_robotic_arm_Final_Group5.ipynb) | Submission notebook: system identification, the final MPC (M3) controller, the NDOSMC comparison controller, and the evaluation/comparison code against the template PID. Built on the course-provided template and the [`soft-robotic-arm`](https://pypi.org/project/soft-robotic-arm/) MuJoCo simulation package. |
| [`media/soft_arm_pd_tracking.mp4`](media/soft_arm_pd_tracking.mp4) | Simulation video of the template PD baseline controller tracking a reference trajectory. |

## Running the notebook

The notebook is designed to run top to bottom in Google Colab:

1. Open it in Colab and run all cells in order.
2. Section 1 installs the `soft-robotic-arm` simulation package (MuJoCo, NumPy, SciPy, OSQP).
3. The controller cell defines `student_controller(reference, obs)` and `reset_controller()`; the following section
   runs the instructor's evaluation harness unchanged.
4. Later sections reproduce the midterm comparison (MPC on M2, NDOSMC) and the final results against the template
   PID.
