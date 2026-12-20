# Learning-Based MPC on the RoboRacer Platform

**Bachelor's Thesis** — Gil Jiménez Canellas  
Department of Information Technology and Electrical Engineering (D-ITET), Center for Project-Based Learning (PBL), **ETH Zürich** · February 2026

📄 **[Read the full thesis (PDF)](Learning_Based_MPC_on_the_RoboRacer_Platform_Bachelor_Thesis.pdf)**

## Abstract

Autonomous racing is a demanding benchmark for control in autonomous driving because it requires operating close to handling limits while enforcing hard safety constraints such as track feasibility. Model Predictive Control (MPC) is well suited to this setting, but its performance degrades under model mismatch, and stochastic extensions often become overly conservative due to open-loop uncertainty propagation. This thesis develops a real-time, tracking-oriented Learning-Based Stochastic Model Predictive Control (LB-SMPC) for scaled racing in the RoboRacer ecosystem and integrates it into the ForzaETH racing stack.

The controller builds on a Nonlinear MPC (NMPC), and model mismatch is mitigated through online Gaussian Process (GP) residual learning that augments a nominal bicycle model and provides state-dependent uncertainty estimates. Uncertainty is handled via Zero-Order Robust Optimization (ZORO)-style external chance-constraint tightenings, with covariance propagated either in open-loop or in a closed-loop-aware form using trajectory-dependent internal feedback gains computed online through a finite-horizon Riccati recursion.

The approach is evaluated in the F1TENTH Gym under an imposed friction mismatch and measurement noise, and validated on the physical ForzaETH F1TENTH vehicle under comparable mismatch conditions. Results show that online residual learning substantially improves one-step prediction accuracy and reduces tracking error relative to nominal MPC in simulation, while incurring a significant computational overhead. Stochastic tightening markedly reduces crash rate; incorporating internal feedback gains reduces conservatism and yields a more balanced safety–performance trade-off. On hardware, the same qualitative behaviors are observed, with improved one-step predictions and smaller, less consistent tracking gains, indicating non-negligible state estimation inaccuracies and sim-to-real gap. Overall, the proposed LB-SMPC framework enables real-time deployment of learning- and uncertainty-aware tracking control for aggressive driving, and demonstrates that closed-loop-aware uncertainty propagation is critical to retain performance while improving safety under mismatch.

## Code

- **LBMPC implementation (ForzaETH):** https://github.com/ForzaETH/forzaeth_mpc/tree/main/forzaeth_mpc/lbmpc
- **Commit history:** https://github.com/search?q=org%3AForzaETH+author-email%3Agjimenez%40student.ethz.ch&type=commits

> *Note:* The code was contributed to the ForzaETH organization using my ETH Zürich academic account (`gjimenez@student.ethz.ch`), so those commits do not appear under my personal GitHub profile.

## Acknowledgements

I would like to express my sincere gratitude to **Prof. Dr. Luca Benini** and **Dr. Michele Magno** for giving me the opportunity to carry out this Bachelor's thesis at the Center for Project-Based Learning (ETH Zürich), and to my supervisors **Edoardo Ghignone**, **Sven Goblirsch**, and **Maurice Brunner** for their continuous technical guidance, constructive feedback, and support throughout the project.
