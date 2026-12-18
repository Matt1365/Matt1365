# Mahdi Asqarian

**Aerospace engineer · CFD & aerodynamics · machine learning** — Bremen, Germany

More than ten years in CFD simulation, aerodynamics and numerical fluid mechanics, combined with a
data science qualification. I build tools that connect physics-based simulation with machine learning
and language models, and I measure them: every project below reports its results and its limitations.

**Tools:** Python · OpenFOAM · PyTorch · TensorFlow · scikit-learn · pandas · NumPy · Matplotlib · Docker · FastAPI · Git

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mahdi%20Asqarian-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mahdi-asqarian-8751aa299/)

---

### ✈️ Aerodynamics & CFD
| Project | What it shows |
| --- | --- |
| [**cfd-surrogate-airfoil**](https://github.com/Matt1365/cfd-surrogate-airfoil) | Automated OpenFOAM sweep (40 RANS runs, angle of attack × Reynolds number) and a Gaussian-process surrogate that predicts lift and drag in milliseconds; validated on held-out Reynolds numbers and angles (Cl error < 0.001) |
| [**wind-blade-erosion-aep**](https://github.com/Matt1365/wind-blade-erosion-aep) | Leading-edge erosion of the IEA 15 MW turbine: own structured O-grid generator, OpenFOAM RANS polars (k-ω SST and γ-Re_θ transition, mesh study, validated against the reference polar), BEM rotor model and Weibull AEP; roughness costs 0.7–1.5 % of annual energy; flow animations and a 12-page paper-style report |
| [**wake-steering-cfd**](https://github.com/Matt1365/wake-steering-cfd) | **Wake-steering series, part 1 · uniform inflow** · Wake steering of two IEA 15 MW turbines 7 D apart: calibrated OpenFOAM actuator-disk RANS (k-ω SST, mesh study 121k–674k cells) against the FLORIS engineering model; yaw sweep 0–30°, both find the best yaw at 24–25° and a total power gain of +5.2 % (CFD) vs +6.1 % (FLORIS); Fluent mesh and setup, wake animations |
| [**wake-steering-cfd**](https://github.com/Matt1365/wake-steering-cfd) | **Wake-steering series, part 2 · atmospheric boundary layer** · The same two turbines in a neutral log-law boundary layer over rough sea surface (Richards–Hoxey inflow, rough-wall function): the yawed wake becomes tilted, deflection at 7 D drops from 0.33 D to 0.23 D, the best yaw angle from 25° to 20° and the total power gain from +5.2 % to +0.5 %; a sensitivity run traces this to the 3.6× higher surface-layer eddy viscosity, so RANS wake steering is highly sensitive to the ambient turbulence model; ABL cross-section animation |

### 🤖 AI · LLM & Retrieval-Augmented Generation
| Project | What it shows |
| --- | --- |
| [**wind-energy-rag**](https://github.com/Matt1365/wind-energy-rag) | Bilingual (de/en) question answering over wind energy laws and technical reports: dense, BM25, hybrid and late-interaction retrieval compared on a 48-question test set; cited answers from a local LLM (88 % correct, 6/6 unanswerable questions declined); guardrails, REST API, Docker, CI |

### 🦿 Robotics & Dynamics
| Project | What it shows |
| --- | --- |
| [**pendulum-swingup-dp**](https://github.com/Matt1365/pendulum-swingup-dp) | **Optimal-control series, part 1 of 3** · Torque-limited pendulum swing-up: value iteration (global policy in 0.08 s) vs. control-limited DDP with TVLQR; an EKF lifts robust success from 77.5 % to 99.5 %; swing-up to both sides and recovery from ±3 N m s pushes; verified against written requirements; 3D animations and report |
| [**acromonk-brachiation-trajopt**](https://github.com/Matt1365/acromonk-brachiation-trajopt) | **Optimal-control series, part 2 of 3** · Two-link brachiating robot (AcroMonk): swing to the next rod by direct collocation with a clearance constraint from the hook mesh; open loop misses by 318 mm, TVLQR with delay compensation catches the rod in 100 % of 150 Monte Carlo trials; mesh-based 3D animations and report |
| [**quadrotor-nmpc-acados**](https://github.com/Matt1365/quadrotor-nmpc-acados) | **Optimal-control series, part 3 of 3** · Planar quadrotor with nonlinear MPC in acados (real-time iteration, 50 Hz, < 5 ms per solve): thrust and pitch limits, offset-free control in wind by disturbance estimation (1 N gust: 23 cm → 0.5 cm), obstacle avoidance; Monte Carlo success 5 % → 95 %; 3D animations and report |
| [**quadruped-leg-dynamics**](https://github.com/Matt1365/quadruped-leg-dynamics) | Unitree Go2 from one leg to the full quadruped in MuJoCo: closed-form kinematics and Newton–Euler dynamics verified against the official model to round-off; 25 cm single-leg jump and regulated hopping under real motor limits; model-based trot at 1 m/s, turning and push recovery (260 N trotting vs. 120 N standing); slow-motion 3D animations and a 42-page report |
| [**double-pendulum-dynamics**](https://github.com/Matt1365/double-pendulum-dynamics) | Double pendulum from the Euler–Lagrange equations (SymPy) with a hand-written RK4 integrator, validated by energy conservation and against SciPy |
| [**lipm-footstep-planner**](https://github.com/Matt1365/lipm-footstep-planner) | Humanoid walking with the Linear Inverted Pendulum Model: closed-form DCM / capture-point planning with double support, start and stop at rest; DCM feedback with the ZMP limited to the feet and a push-recovery study (lateral pushes up to 0.18–0.29 m/s survived); 3D animation |
| [**rimless-wheel-walking**](https://github.com/Matt1365/rimless-wheel-walking) | Passive dynamic walking as a hybrid system: event-based simulation, closed-form Poincaré return map and stability (error × 0.5 per step, simulation matches theory to 10⁻⁹); shows that explicit Euler converges to a wrong gait; animation and parameter study |

<sub>Browse by area: [aerodynamics](https://github.com/search?q=user%3AMatt1365+topic%3Aaerodynamics&type=repositories) · [RAG / LLM](https://github.com/search?q=user%3AMatt1365+topic%3Arag&type=repositories) · [robotics](https://github.com/search?q=user%3AMatt1365+topic%3Arobotics&type=repositories)</sub>
