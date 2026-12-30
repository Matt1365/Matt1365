# Mahdi Asqarian

Aerospace engineer in Bremen, Germany. I have worked for more than ten years with CFD simulation,
aerodynamics and numerical fluid mechanics, and I hold a data science qualification. Here I keep
projects where simulation and machine learning meet, mostly in wind energy and robotics. Each
repository contains the code, the results and the limits of the method.

Tools: Python, OpenFOAM, OpenFAST, MuJoCo, Drake, PyTorch, TensorFlow, scikit-learn, pandas, NumPy, Matplotlib, Docker, FastAPI, Git

LinkedIn: [Mahdi Asqarian](https://www.linkedin.com/in/mahdi-asqarian-8751aa299/)

## Aerodynamics and CFD

- [cfd-surrogate-airfoil](https://github.com/Matt1365/cfd-surrogate-airfoil): OpenFOAM sweep of 40 RANS
  runs over angle of attack and Reynolds number, with a Gaussian-process surrogate that predicts lift
  and drag. The lift error on held-out cases is below 0.001.
  ![machine learning](https://img.shields.io/badge/machine_learning-Gaussian_process-2b6cb0)
- [wind-blade-erosion-aep](https://github.com/Matt1365/wind-blade-erosion-aep): Leading-edge erosion on
  the IEA 15 MW blade. My own O-grid mesh generator, OpenFOAM polars (k-omega SST and a transition
  model), a BEM rotor model and the annual energy production. Erosion costs 0.7 to 1.5 % of the
  annual energy. Includes a 12-page report.
- [wake-steering-cfd](https://github.com/Matt1365/wake-steering-cfd): Wake steering of two IEA 15 MW
  turbines 7 D apart, OpenFOAM actuator disk compared with the FLORIS engineering model. Published in steps:
  - [Part 1, uniform inflow](https://github.com/Matt1365/wake-steering-cfd/blob/3bbe624/README.md): mesh study (121k to 674k cells) and yaw sweep from 0 to 30 degrees. Both
    models find the best yaw angle at 24 to 25 degrees, with a total power gain of 5.2 % (CFD) and
    6.1 % (FLORIS).
  - [Part 2, atmospheric boundary layer](https://github.com/Matt1365/wake-steering-cfd/blob/9471366/README.md): log-law inflow over the sea surface. The yawed wake tilts,
    the best yaw angle drops to 20 degrees and the gain to 0.5 %. A sensitivity run shows that the
    3.6 times higher eddy viscosity near the ground is the main reason.
  - [Part 3, report](https://github.com/Matt1365/wake-steering-cfd/blob/main/report/wake_steering_iea15mw_report.pdf): a thesis-style write-up of both parts, about 55 pages with a literature review,
    theory, verification, discussion and 50 references.
- [wind-turbine-digital-twin](https://github.com/Matt1365/wind-turbine-digital-twin): Digital twin of
  the IEA 15 MW offshore turbine with OpenFAST and the ROSCO controller, extended in steps:
  - [Part 1, physics twin](https://github.com/Matt1365/wind-turbine-digital-twin/blob/5ec39f3/README.md): steady wind from 3 to 25 m/s, wind steps and 600 s of turbulence. The twin
    holds rated power at 15.00 MW, with a rated rotor speed of 7.56 rpm against 7.52 rpm in the
    reference. In turbulence at 18 m/s the rotor overspeeds by 14 %, the target of the controller
    tuning in a later part.
  - [Part 2, simulation database](https://github.com/Matt1365/wind-turbine-digital-twin/blob/dfa9988/README.md): 79 turbulent
    simulations over wind speed, turbulence, shear and yaw, with rainflow fatigue loads. Turbulence intensity
    drives the fatigue loads above rated (rank correlation up to +0.87), 20 % of the cases take the rotor above
    110 % of rated speed, and the power of a misaligned rotor falls with cos^2.87 of the yaw angle, 24 % less at 25 degrees.
  - [Part 3, surrogate models](https://github.com/Matt1365/wind-turbine-digital-twin/blob/4b576e7/README.md): Gaussian process, neural-network ensemble, quadratic
    surface and a wind-speed table, trained on the database and tested on 16 new simulations. The Gaussian
    process is best for 11 of 12 outputs, with a mean-power error of 2.5 % on the new cases against a noise
    floor of 5.5 %, and one evaluation takes about 2 microseconds instead of 244 s.
    ![machine learning](https://img.shields.io/badge/machine_learning-Gaussian_process,_neural--network_ensemble-2b6cb0)
  - [Part 4, controller tuning](https://github.com/Matt1365/wind-turbine-digital-twin/blob/289eda6/README.md): multi-objective
    tuning of the ROSCO controller with Optuna (36 trials of 3 OpenFAST runs each), checked on new turbulence
    seeds, the IEC extreme operating gust and the wind steps of Part 1. On the new seeds the tuned controller
    lowers the tower fore-aft fatigue load by 2.6 % and the pitch travel by 20 %, with energy within 0.03 %.
    The speed-filter frequency, not a larger gain, explains 55 % of the overspeed variation.

- [automotive-aero-cfd](https://github.com/Matt1365/automotive-aero-cfd): Automotive aerodynamics with OpenFOAM
  on the Ahmed body, from a validated baseline towards active flow control. Published in steps:
  - [Part 1, set-up and mesh study](https://github.com/Matt1365/automotive-aero-cfd/blob/f4ceea1/README.md): four meshes up to 2.2 million cells
    at 25 and 35 degree slant. At 35 degrees the drag converges with an observed order of 2.8; without the
    stilts it is 1.4 % above the experiment, at 25 degrees 3.1 %.
  - [Part 2, turbulence models and wake](https://github.com/Matt1365/automotive-aero-cfd/blob/89e8f92/README.md): six models compared without stilts. Realizable
    k-epsilon and SA-IDDES come within 3 % of the experiment at 35 degrees; the Reynolds-stress model diverged there.
    Flow fields, the mesh-generation steps and an animation of the unsteady wake.
  - [Part 3, 3D vortices and drag surrogate](https://github.com/Matt1365/automotive-aero-cfd/blob/85df5a7/README.md): Q-criterion animations of the wake, and drag
    models trained on 500 shapes of the open AhmedML dataset (Gaussian process R2 0.88). Near the critical slant
    angle the data hold two flow regimes, which a smooth regression cannot separate.
    ![machine learning](https://img.shields.io/badge/machine_learning-Gaussian_process,_LightGBM-2b6cb0)
  - [Part 4, full report and regime-aware surrogate](https://github.com/Matt1365/automotive-aero-cfd/blob/main/report/automotive_aero_cfd_ahmed_body_report.pdf):
    a 128-page report of the whole phase. The lift separates two flow states in the AhmedML data; a
    state classifier plus one Gaussian process per state cuts the drag error by 26 % (R2 0.90).
    ![machine learning](https://img.shields.io/badge/machine_learning-Gaussian_process_classifier-2b6cb0)

## Language models and retrieval

- [wind-energy-rag](https://github.com/Matt1365/wind-energy-rag): Question answering in German and
  English over wind energy laws and technical reports. Dense, BM25, hybrid and late-interaction
  retrieval compared on 48 test questions. A local language model answers with citations: 88 % of the
  answers are correct, and all 6 questions that the documents cannot answer were declined. REST API,
  Docker and CI.
  ![machine learning](https://img.shields.io/badge/machine_learning-dense_and_late--interaction_retrieval,_language_model-2b6cb0)

## Robotics and dynamics

Optimal control, in three parts:

- [pendulum-swingup-dp](https://github.com/Matt1365/pendulum-swingup-dp): Torque-limited pendulum
  swing-up with value iteration and DDP with TVLQR. An extended Kalman filter raises the success rate
  under uncertainty from 77.5 % to 99.5 %.
- [acromonk-brachiation-trajopt](https://github.com/Matt1365/acromonk-brachiation-trajopt): Two-link
  brachiating robot (AcroMonk). The swing is planned by direct collocation. Open loop it misses the
  next rod by 318 mm; with TVLQR and delay compensation it catches the rod in all 150 Monte Carlo trials.
- [quadrotor-nmpc-acados](https://github.com/Matt1365/quadrotor-nmpc-acados): Planar quadrotor with
  nonlinear MPC in acados at 50 Hz. Disturbance estimation reduces the error in a 1 N gust from 23 cm
  to 0.5 cm, and the Monte Carlo success rate rises from 5 % to 95 %.

Legged robots and dynamics:

- [quadruped-leg-dynamics](https://github.com/Matt1365/quadruped-leg-dynamics): Unitree Go2 in MuJoCo,
  from one leg to the full robot. Kinematics and Newton-Euler dynamics checked against the official
  model, a 25 cm jump, and a model-based trot at 1 m/s with turning and push recovery. Includes a
  42-page report.
- [humanoid-footstep-miqp](https://github.com/Matt1365/humanoid-footstep-miqp): Footstep planning for the
  Unitree G1 humanoid as a mixed-integer quadratic program, solved to global optimality, and the whole-body
  walk of the G1 in MuJoCo (pendulum walking, ZMP, inverse kinematics). Built in stages:
  - [Stage 1, planner and walking](https://github.com/Matt1365/humanoid-footstep-miqp/blob/f2e335c/README.md): stepping-stone planner with branch and bound, a study of
    step length, solve time and big-M, and a stance-width model that stops the feet from crossing
    (6 of 11 stances crossed with the usual square reach model).
  - [Stage 2, whole sole on the stone](https://github.com/Matt1365/humanoid-footstep-miqp/blob/28751e6/README.md): with a point foot, 16 of 22 soles hung partly over
    a stone edge; a linear sole constraint and a course sized for the G1 put every sole fully on a stone.
  - [Stage 3, heights, stairs, obstacles and turns](https://github.com/Matt1365/humanoid-footstep-miqp/blob/76fff9b/README.md): stairs, a bar to step over, a 90 degree
    turn and a random stone field, with foot yaw and a rotation-aware reach model that stay linear.
    SCIP solves these problems in 2 to 20 s, and every swing foot clears the terrain by 5 cm.
    Includes a 46-page report.
- [lipm-footstep-planner](https://github.com/Matt1365/lipm-footstep-planner): Humanoid walking with the
  Linear Inverted Pendulum Model and capture-point planning, with a push-recovery study.
- [rimless-wheel-walking](https://github.com/Matt1365/rimless-wheel-walking): Passive dynamic walking as
  a hybrid system, with a Poincaré map and a stability analysis. It also shows that the explicit Euler
  method converges to a wrong gait.
- [double-pendulum-dynamics](https://github.com/Matt1365/double-pendulum-dynamics): Double pendulum
  derived from the Euler-Lagrange equations in SymPy, with my own RK4 integrator, checked by energy
  conservation and against SciPy.
