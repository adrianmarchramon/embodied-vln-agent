# Roadmap: Navigation Robot with Vision and LLM

> A robot (in simulation) that follows natural language instructions to navigate an environment: it uses **vision** to perceive its surroundings, an **LLM** to reason and plan based on the instruction, and a **navigation** layer to move safely. It is embodied AI, the frontier where perception, reasoning, and action converge, and it serves as a strong capstone for your portfolio: a project that synthesizes vision, LLMs, and agents into a system acting within a (simulated) world.

**Estimated Duration:** 8-10 weeks (part-time)  
**Level:** Advanced  
**Final Outcome:** An agent in a 3D simulator that follows natural language instructions to navigate to a target, perceiving the environment through vision, reasoning through steps using an LLM grounded in what it sees, and moving via a navigation layer that ensures safety.

> **The defining approach of the project, from the start:** It is tempting to think that the challenge lies in making the LLM "reason" or the robot "move." However, both things already exist and work independently: LLMs reason, and classical navigation (path planning, obstacle avoidance) is reliable. The true challenge of embodied AI, and the heart of this project, is **grounding abstract language reasoning in real perception and real action**: closing the perception-reasoning-action loop. The LLM must reason about the world that the robot *actually perceives* (not an imagined one), and its plans must translate into actions that the robot *actually can execute*. The gap between language and the physical world is the central problem. Along with this comes an architectural corollary: **the LLM does the reasoning (high-level planning), not the driving**; moving the robot safely is the job of the navigation layer. Understanding this distinction is what separates a functioning embodied system from a fragile demo.

> **A note on safety:** A robot acts in a world (simulated here, but the logic points to the real world), so **safety** is paramount. The LLM can make mistakes or hallucinate, which means it *must not* be the layer that guarantees safety: the navigation layer (obstacle avoidance, collision prevention) must prevent dangerous actions no matter what, even if proposed by the LLM. The LLM proposes; navigation disposes (and protects). Additionally, honesty regarding *sim-to-real* is crucial: a simulator is not reality, and transferring this to a physical robot is a massive leap—one that this project acknowledges without pretending to have solved.

---

## 1. What Exactly You Will Build

A vision-language navigation agent, structured as follows:

```
   Natural language instruction ("go to the kitchen and look for the red cup")
        │
        ▼
   ┌──────────────────────────────────────────────────────────────┐
   │  CLOSED PERCEPTION-REASONING-ACTION LOOP                     │
   │                                                              │
   │  [ Perception (vision) ]  ──►  what is around, and where     │
   │         │                                                    │
   │         ▼                                                    │
   │  [ Planner LLM ]          ──►  reasons the next sub-goal     │
   │         │  (grounded in what is perceived, not imagined)     │
   │         ▼                                                    │
   │  [ Navigation ]           ──►  moves the robot to the sub-goal│
   │         │               avoiding obstacles (SAFETY here)     │
   │         └──────────────► (perceives again, and re-plans)     │
   └──────────────────────────────────────────────────────────────┘
        │
        ▼
   [ The robot reaches the goal ]
```

The core idea, and what brings value to the project, is a closed loop grounded in reality. A high-level instruction is converted, via the LLM, into navigation sub-goals—but only if the LLM reasons based on what the vision *actually perceives*. These sub-goals are then executed through the navigation layer, which moves the robot safely. The loop closes: the robot perceives, reasons, acts, and perceives again, re-planning as it moves forward. What you are building is not an LLM that simply "controls a robot," but rather a layered system where each layer does what it does best (vision perceives, the LLM reasons, navigation moves), united by grounding language in the physical world.

---

## 2. The Use Case and Why It Is Compelling

The project addresses the frontier of AI and combines several elements that make it a compelling conclusion to your portfolio.

**It is on the cutting edge of AI.** Combining vision, LLMs, and action in an embodied agent is one of the most active and promising areas of AI in 2026 (vision-language-action models, robotics with LLMs). Demonstrating that you can build such a system showcases your ability to work on advanced concepts.

**It is the major synthesis of your portfolio.** This project weaves together threads from almost all previous ones: **vision** (from your multimodal disinformation project), **LLMs** and reasoning (from your RAG), **grounding** (from your RAG and forensics), sequential **agent** logic (from your RL defense), and **responsibility** (from all of them). It is the project that combines what you have learned into a system that perceives, reasons, and acts.

**It features a highly visual demo.** A robot following a natural language instruction and navigating a 3D environment is an intuitive demonstration: anyone, technical or not, can immediately see it work. Visually, it is the most striking of all your projects, making for a memorable conclusion.

**It demonstrates architectural and safety maturity.** Understanding that the LLM is what reasons (not what drives), and that safety must be guaranteed by the navigation layer (not the LLM, which can fail), demonstrates the systems thinking required of a rigorous robotics and AI engineer. It is not just "plugging an LLM into a robot"; it is designing a layered, safe, and robust system.

Additionally, this project serves as the capstone of your portfolio: after covering the major families of AI and demonstrating integration, responsibility, and rigor, this project unites them all at the frontier of embodied AI, offering a highly visual demonstration.

---

## 3. Technology Stack (Updated for 2026)

| Layer | Tool | Why This Tool |
|------|-------------|--------------|
| Language | Python with **uv** | Standard; reuse your existing base |
| Simulator | **AI2-THOR** (or **Habitat**) | The standard for embodied AI: interactive 3D scenes, focus on sim-to-real |
| Perception | Object detection / VLM | Perceive the environment (reused from your disinformation project) |
| Reasoning | **Local LLM** (Ollama) | The high-level planner (reused from your RAG) |
| Navigation | Path planning + obstacle avoidance | Move the robot safely |
| Evaluation | VLN/ObjectNav benchmarks | Success rate and path efficiency (SPL) |
| Quality | pytest, Docker | Leverage your best practices |

A few notes on these choices, as the reasoning behind them demonstrates clear technical criteria:

**AI2-THOR (or Habitat) as the simulator.** A physical robot is expensive, slow, and fragile for a portfolio project; a simulator allows you to build and *demonstrate* the entire system. AI2-THOR (from the Allen Institute for AI) is an excellent choice: it offers dozens of photorealistic, interactive indoor scenes, is Python-native, and explicitly focuses on *sim-to-real* (with RoboTHOR, which pairs simulated scenes with physical rooms). Alternatively, Habitat (by Meta) is highly efficient and navigation-centric. Either option is a standard environment in embodied AI research.

**Perception: Reusing your vision skills.** The perception layer (identifying what objects are present and where) leverages the computer vision skills from your disinformation project. You can use a pre-trained object detector, a vision-language model (VLM) to describe the scene, or the simulator's built-in semantic sensors. What matters is that this layer *grounds* the LLM's reasoning in the physical world.

**The local LLM as a planner: Reusing your RAG skills.** The LLM (via Ollama, for cost-efficiency and control) acts as the high-level planner: it takes the instruction and the description of the perceived surroundings, then reasons the next sub-goal. This aligns closely with cutting-edge research in 2026 (systems like LLM-Planner, NavGPT, or LM-Nav use LLMs for high-level, perception-anchored planning) and directly reuses your RAG framework. Crucially, the LLM reasons about the actually perceived scene—using the grounding principles you have already mastered—to avoid planning for an imagined world.

**Navigation: The safety layer.** Navigation (path planning, obstacle avoidance) translates the LLM's sub-goals into physical movement and is the layer that *guarantees safety*: it must never drive the robot into an obstacle, regardless of what the LLM outputs. This separation of concerns (the LLM proposes, navigation protects) is the key to a robust embodied system.

---

## 4. Repository Architecture

```
vln-robot/
├── src/
│   ├── perception/         # perception (vision: what is where)
│   ├── planner/            # LLM planner (reasons sub-goals)
│   ├── navigation/         # navigation (movement, obstacle avoidance: SAFETY)
│   ├── agent/              # perception-reasoning-action loop
│   ├── evaluation/         # evaluation (success, path efficiency)
│   └── config.py
├── envs/                   # simulator environment configurations
├── results/                # episode results (gitignored)
├── docs/
│   ├── context.md          # embodied AI, VLN, layered architecture
│   └── safety.md           # safety (guaranteed by navigation), sim-to-real
├── notebooks/
├── tests/
├── pyproject.toml
├── Makefile
└── README.md
```

The structure follows the project's layered architecture: `perception` (vision), `planner` (LLM), `navigation` (safe movement), and `agent` (the loop linking them), with `evaluation` separated. The `docs/safety.md` file dedicated to safety and *sim-to-real* is a key highlight: documenting that navigation (not the LLM) guarantees safety, and acknowledging that a simulator is not reality, demonstrates the maturity demanded by this domain. The `results/` folder is included in `.gitignore`.

---

## 5. Phase-by-Phase Roadmap

Each phase contains an objective, tasks, a deliverable, and a "definition of done."

---

### 🔹 Phase 0 — Setup, Fundamentals, and Approach (Week 1, initial days)

**Objective:** Environment set up, understanding embodied AI and vision-language navigation, and establishing the overall approach.

**Tasks:**
- [ ] Create the repository with the correct structure, environment, code quality standards, and Makefile (reusing patterns from previous projects).
- [ ] Understand embodied AI, vision-language navigation (VLN), and the perception-reasoning-action loop.
- [ ] Document the core approach (grounding language in perception and action; the LLM reasons, navigation drives) and its rationale.
- [ ] Document the safety dimension (navigation guarantees safety) and maintain transparency regarding sim-to-real limitations.

**Deliverable:** Ready environment + solid understanding of the problem + documented approach and safety principles.  
**Definition of Done:** You understand vision-language navigation and why the challenge lies in grounding language in the physical world, with the LLM conducting reasoning and the navigation layer ensuring safety.

---

### 🔹 Phase 1 — Simulator and Environment (Weeks 1-2)

**Objective:** Get the simulator running and understand the embodied environment.

**Tasks:**
- [ ] Install and configure the simulator (AI2-THOR or Habitat).
- [ ] Understand the environment: scenes, the agent, sensors (RGB camera), and action space.
- [ ] Implement basic navigation: move the agent through the environment using direct actions.

**Deliverable:** A functioning simulator with the agent moving through the environment.  
**Definition of Done:** The simulator is running, and you understand how the agent perceives (sensors) and acts (actions).

---

### 🔹 Phase 2 — Perception: Seeing the World (Weeks 2-4)

**Objective:** Enable the robot to perceive its environment through vision.

**Tasks:**
- [ ] Build the perception layer: detect which objects are nearby and where they are located (reusing your computer vision skills).
- [ ] Convert camera images into a structured description of the environment suitable for the LLM.
- [ ] Ensure perception acts as the foundation that grounds reasoning (relying strictly on what the robot actually sees).

**Deliverable:** A perception layer that describes the environment based on camera input.  
**Definition of Done:** The robot successfully perceives its surroundings in a format the LLM can use for reasoning.

---

### 🔹 Phase 3 — The LLM Planner: Reasoning the Task (Weeks 4-6)

**Objective:** Have the LLM reason through the steps based on the instruction and perception. **This is the core AI component.**

**Tasks:**
- [ ] Build the planner using a local LLM (Ollama, leveraging your RAG work): it takes the instruction + current perception and reasons the next sub-goal.
- [ ] Apply grounding: ensure the LLM reasons only about what the robot actually perceives, not an imagined world.
- [ ] Handle step-by-step reasoning (decomposing high-level instructions into sub-goals).

**Deliverable:** A planner that converts instructions and perception into navigation sub-goals.  
**Definition of Done:** The LLM reasons the next step based strictly on what the robot currently perceives.

---

### 🔹 Phase 4 — Navigation: Moving Safely (Weeks 6-7)

**Objective:** Translate sub-goals into safe movement.

**Tasks:**
- [ ] Build the navigation layer: move the robot to a sub-goal (path planning).
- [ ] Implement obstacle avoidance, ensuring safety is guaranteed in this layer (not by the LLM).
- [ ] Ensure the navigation layer never executes a dangerous action, even if suggested by the LLM.

**Deliverable:** A navigation layer that safely moves the robot to specified sub-goals.  
**Definition of Done:** The robot moves to a sub-goal while avoiding obstacles, with safety strictly guaranteed by the navigation layer.

---

### 🔹 Phase 5 — Closing the Loop: The Embodied Agent (Weeks 7-8)

**Objective:** Connect perception, reasoning, and navigation in a closed loop.

**Tasks:**
- [ ] Integrate the three layers into the perception-reasoning-action loop.
- [ ] Enable the agent to follow an instruction end-to-end, re-planning as it perceives new information and moves forward.
- [ ] Manage loop dynamics (when to re-plan, when a sub-goal is reached, and when the main task is complete).

**Deliverable:** An embodied agent that follows instructions end-to-end.  
**Definition of Done:** The robot successfully completes instructions by continuously perceiving, reasoning, and acting in a loop.

---

### 🔹 Phase 6 — Rigorous Evaluation (Weeks 8-9)

**Objective:** Evaluate the agent with objectivity and transparency.

**Tasks:**
- [ ] Evaluate on a VLN/ObjectNav task: success rate (does it reach the goal?) and path efficiency (SPL).
- [ ] Evaluate generalization using unseen scenes and instructions.
- [ ] Analyze failure modes transparently, especially grounding errors (where reasoning did not match perception).

**Deliverable:** A rigorous evaluation report of the agent.  
**Definition of Done:** You have clear metrics on how successfully and efficiently the agent completes instructions, alongside a detailed understanding of where and why it fails.

---

### 🔹 Phase 7 — Packaging and Presentation (Weeks 9-10)

**Objective:** Highlight the value of the project (and your portfolio).

**Tasks:**
- [ ] Containerize the system (reusing your established patterns).
- [ ] Write the final README: the problem, approach, layered architecture, safety, and results.
- [ ] Record a video demonstrating the robot following an instruction and navigating the environment.
- [ ] Write a post detailing the project and what you learned about embodied AI.

**Deliverable:** Containerized system + clear README + video demo + post.  
**Definition of Done:** An observer can understand the project in two minutes, capture its architectural approach (vision + LLM + action), and see the robot execute an instruction.

---

## 6. The Ideal README (Brief Checklist)

The README should include: an engaging title and description; the problem and why it matters; a layered architecture diagram; a GIF or video of the robot navigating based on an instruction; the tech stack with badges; setup instructions; an **approach** section (grounding language in the physical world; LLM reasons, navigation drives); a **safety** section (navigation guarantees safety, sim-to-real discussion); a **design decisions** section (why layered architecture, why the simulator, why the LLM as a planner); and **objective results** (success rate, path efficiency, failure modes). (This section can be expanded in detail later.)

---

## 7. Common Pitfalls to Avoid

| Pitfall | Impact | What to Do |
|-------|-----------------|-----------|
| Letting the LLM "drive" the robot | LLMs can fail; they are neither safe nor reliable for control | The LLM reasons; navigation drives and protects |
| Reasoning without grounding | The LLM plans based on an imagined world, not the actual one | Ground the reasoning in the perceived environment |
| Relying on the LLM for safety | A hallucination could lead to a collision | The navigation layer guarantees safety, regardless of the LLM's output |
| Failing to close the loop | A static plan does not adapt to dynamic changes or obstacles | Perceive, reason, and act in a loop, re-planning as needed |
| Pretending the simulator is reality | The sim-to-real gap remains a massive, open challenge | Be transparent about simulator limitations |
| Evaluating only on seen scenes | It fails to demonstrate whether the agent can generalize | Evaluate on unseen scenes and instructions |

---

## 8. Stretch Goals (Going Further)

- **Manipulation in addition to navigation:** Enable the robot to not only navigate but also interact with objects (picking them up, opening things), expanding to more complex tasks (as in ALFRED).
- **Spatial memory:** Enable the agent to build and use a map of the environment (remembering what it saw and where) for longer tasks.
- **Dialogue and clarification:** Enable the agent to ask questions when instructions are ambiguous, rather than guessing (vision-dialogue navigation).
- **Vision-Language-Action (VLA) models:** Explore end-to-end VLA models—the latest frontier—and compare them with your modular architecture.
- **Sim-to-real:** Transition to a real physical robot (using RoboTHOR or an accessible robotic platform), the ultimate challenge.
- **Explainable reasoning:** Have the agent explain its reasoning ("I am going to the kitchen because cups are usually located there"), leveraging the LLM's ability to verbalize plans.

---

## 9. Learning Resources

- **AI2-THOR (or Habitat) documentation:** For understanding the simulator, sensors, actions, and environments.
- **Literature on Vision-Language Navigation (VLN) and Embodied LLM Agents:** Key papers (LLM-Planner, NavGPT, LM-Nav, and VLN surveys in the foundational model era) provide the state of the art and the architecture of grounded LLM-as-a-planner systems.
- **Robotics navigation resources:** Guides on path planning and obstacle avoidance for the navigation layer.
- **Computer vision resources:** The resources used in your disinformation project, adapted for perception.
- **Embodied AI benchmarks:** R2R, ALFRED, ObjectNav, and similar benchmarks to understand standard evaluation metrics (success rate, SPL).
- **Concepts to master:** Embodied AI and the perception-reasoning-action loop; vision-language navigation; language grounding in perception; layered architecture (LLM reasons, navigation drives); safety and sim-to-real; and embodied agent evaluation.

---

## 10. Milestone Summary

| Week | Milestone | Status |
|--------|------|--------|
| 1 | Environment + Fundamentals + Approach | ⬜ |
| 1-2 | Simulator and Environment | ⬜ |
| 2-4 | Perception: Seeing the World | ⬜ |
| 4-6 | The LLM Planner: Reasoning the Task | ⬜ |
| 6-7 | Navigation: Moving Safely | ⬜ |
| 7-8 | Closing the Loop: The Embodied Agent | ⬜ |
| 8-9 | Rigorous Evaluation | ⬜ |
| 9-10 | Packaging, README, Video, Post | ⬜ |

---

**The final goal:** For anyone reviewing this project to recognize that you can build systems on the frontier of AI—an agent that perceives, reasons, and acts, designed with clear architectural and safety standards. It is not an LLM plugged into a robot; it is a layered, embodied system where vision perceives, the LLM reasons grounded in its observations, and navigation moves the robot safely, all working in a closed loop.
