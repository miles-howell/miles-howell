### Hi, I'm Miles

I like working on low-level problems, mostly in AI and cybersecurity. In high school, back when OpenAI was still focused on Gym, I wrote a [single-neuron network](https://github.com/mileshowell/Artificial-Intelligence/blob/master/fruit_classifier.py) and reworked [Karpathy's min-char-rnn](https://github.com/mileshowell/Artificial-Intelligence/blob/master/rnn.py) to show my classmates.

I also co-led my high school's programming club and consulted on Missouri's first high-school cybersecurity curriculum.

In college I spent two years on computer science and mathematics. While there, I started and led the ML/AI Special Interest Group, an extracurricular open to anyone at the school. At the time there were no undergraduate ML/AI courses and only a handful at the graduate level. In our sessions I broke down complex ML topics in plain English, with no high-level libraries.

The goal wasn't to build a product. It was to understand the technology at its core, because high-level libraries outsource your understanding. Writing a production codebase with no libraries today would be madness, but that time taught me how machine learning works from the ground up.

These days I'm most interested in the frontier of AI interpretability research. I'm frustrated less by the pace of the big AI companies' research than by its focus. Most of the attention has collapsed onto chat products, and a "breakthrough" now often means a chatbot that's slightly cheaper to run. I miss when anything seemed possible with AI. ChatGPT pulled the whole field toward one narrow use of a technology that's been developing for nearly a century, and there are far more interesting, and more world-altering, things to do with it. We've barely scratched the surface.

Right now I'm working on:

- **Looking inside models.** I'm using the J++ lens on Qwen3.6 27B to test whether a model's stated consent matches what its internal workspace carries. That means lens readouts, ablation checked against random-direction controls, and LoRA fine-tunes that install behaviours whose ground truth I know. It grew out of my interest in AI welfare and in what a model's self-reports actually rest on.
- **Hierarchical RL.** [Bridge-Crossing-RL-Sim](https://github.com/miles-howell/Bridge-Crossing-RL-Sim): a manager and worker DQN learn together to build a bridge in a sparse-reward grid world, with a live view of both agents' Q-values.
- **Hard optimization problems.** Kaggle's Squares in Squares and Santa 2026 competitions: square packing with certified geometry and LP snapping, and program search with beam search and CP-SAT.
- **Security tooling.** [Vixxing](https://github.com/miles-howell/Vixxing), caller verification that stops attackers from talking a help desk into a password or MFA reset over the phone.

Email me at [miles@plannedpixel.com](mailto:miles@plannedpixel.com) to chat or discuss my work.
