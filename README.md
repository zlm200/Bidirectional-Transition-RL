# Bidirectional co-optimization of transition and subtask policies for long-horizon robotic tasks

⚠️ **Status: Under Review** *This repository contains the official implementation for the manuscript submitted to the Journal of Artificial Intelligence Research (JAIR).* **The complete source code, pre-trained weights, and detailed environment configurations will be made fully public under the MIT License immediately upon the acceptance of the paper.**

---

## 📖 Method Overview

Deep reinforcement learning (DRL) excels at single robotic skills but struggles with long-horizon tasks due to the distributional mismatch at skill-switching handoff states. 

Our proposed **Joint Co-optimization Framework** bridges sub-policies via a dedicated transition policy while actively driving the next policy to adapt to the resulting transition distribution. 

### Key Contributions:
* **Two-Phase Training Protocol:** Systematically overcomes the static-boundary assumption without destroying skill modularity.
* **Dual-Discriminator Reward Shaping:** Optimizes the transition policy via an adversarial distribution matching process.
* **Localized Basin Expansion:** Fine-tunes the next policy to actively absorb distribution shifts, ensuring smooth physical handoffs.
* **Robust Performance:** Achieves theoretical limits of 100% reliability in complex continuous control sequences (e.g., Repetitive catching and Serve tasks).

---

## 💻 Technologies & Environments

The upcoming code release is built upon standard and accessible frameworks to ensure easy reproducibility. The primary technologies and simulation environments used in this work include:

* **Programming Language:** Python 3.8+
* **Deep Learning Framework:** PyTorch
* **Physics Engine & Simulation:** * **MuJoCo** (Multi-Joint dynamics with Contact) for high-fidelity continuous control physics simulation.
  * Custom Reinforcement Learning environments built on top of the standard **Gym/Gymnasium API**, tailored for complex bipedal locomotion and robotic arm manipulation tasks.

---

## 📝 Citation

If you find our methodology useful, please consider citing our work once published:

```bibtex
@article{zhang2026bidirectional,
  title={Your Paper Title Here},
  author={Zhang, Liming and Liu, Yong and others},
  journal={Submitted to Journal of Artificial Intelligence Research (JAIR)},
  year={2026}
}
