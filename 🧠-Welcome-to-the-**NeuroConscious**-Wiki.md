## 🚀 About the Project

**NeuroConscious** is a comprehensive artificial intelligence simulation designed to model the internal states, emotions, memory, learning capabilities, and goals of autonomous agents. Within a dynamic grid-based world, agents can perceive their environment, make decisions, and adapt over time.

The project presents the core components of a cognitive architecture in a **modular** and **extensible** structure — making it ideal for experimentation, extension, and future research.

---

## 🛠️ Setup

To set up and run the project locally:

### 1. Clone the Repository

```bash
git clone https://github.com/EfekanSalman/NeuroConscious.git
cd NeuroConscious
```

2. **Create a Virtual Environment (Recommended)**

```bash
python3 -m venv .venv
source .venv/bin/activate  # On Linux/macOS
# .venv\Scripts\activate   # On Windows
```
3. Install Required Libraries
```bash
pip install torch matplotlib numpy
```
* torch: Deep Q-Learning (DQN) support

* matplotlib: Visualization tools

* numpy: Numerical computations

**🧪 Running the Simulation**
Start the simulation by executing:
```bash
python main.py
```
* Agents' behavior and decision-making will be printed in the console.
* After completion, results (e.g., internal state graphs, action statistics, DQN model) are saved under the plots/ and root directories.

**🧩 Architecture Overview**
NeuroConscious is built using a modular architecture. Key components include:

**Simulation Control**
* `main.py`
Initializes agents and the world, runs the simulation loop, and manages output.

**Agent Logic**
* `agent/base_agent.py`
Central agent class integrating perception, action, emotion, motivation, memory, attention, and learning modules.

**Environment**
* `environment/world.py`
A grid-based environment featuring:
* Renewable resources (e.g., food)
* Day/night cycles
* Dynamic weather

**Core Cognitive Modules (`core/`)**

* `state.py`: Manages hunger, fatigue, mood.

* `mood/`: Mood computation (e.g., BasicMoodStrategy).

* `motivation/`: Action selection based on needs and emotions.

* `emotion/`: Joy, fear, frustration, curiosity modeling.

* `memory/episodic.py`: Episodic memory with emotional context.

* `learning/dqn_learner.py`: Deep Q-Learning with replay buffer and target net.

* `learning/reward_learner.py`: Reward adjustment based on mood.

**Visualization**
* `visualization/`

Tools for plotting and analyzing agent behavior and internal state changes.

**✨ Features**

* **Multi-Agent Simulation**
Multiple agents coexist and interact in the same world.

* **Dynamic Environment**
With weather, day/night cycles, and resource regeneration.

* **Internal States**
Tracks hunger, fatigue, mood.

* **Emotion System**
Emotions influence decisions (joy, fear, frustration, curiosity).

* **Episodic & Working Memory**
Enables learning from past and short-term memory use.

* **Attention System**
Focuses on important stimuli based on internal conditions.

* **Goal System**
Defines and prioritizes long-term behavioral objectives.

* **Deep Q-Learning (DQN)**
Reinforcement learning in complex environments.

* **Mood-Based Reward Adjustment**
Perceived rewards are influenced by agent mood.

* **Sensory Noise**
Simulates realistic perception imperfections.

* **Behavioral Visualization**
Time-based graphs of hunger, fatigue, mood, and more.

**🔮 Future Plans**
* **Semantic & Procedural Memory**
Knowledge and skills memory integration.

* **Hierarchical Goal Structures**
Advanced goal planning with sub-goals.

* **Communication & Reasoning**
Agent-to-agent messaging and internal reasoning trace logs.

* **Advanced Visualizations**
Live emotional/mood charts, Q-value heatmaps, and simulation video export.

* **States of Consciousness**
Simulations of wakefulness, sleep, and attention modes.

* **Plug-and-Play Modules**
Easy-to-integrate modular cognitive components.

* **Environmental Interaction Enhancements**
Agents will manipulate their environment (e.g., building, moving objects).
