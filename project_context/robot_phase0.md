# Phase 0 — Setup, Foundations, and Approach

> This phase lays the foundations, and in this project, it has a double particularity that must be kept crystal clear: **the approach and safety come before any code**. There are two easy temptations, and the most important decision of the project is to avoid falling into them: letting the LLM "drive" the robot (fragile and unsafe), and letting the LLM reason without grounding (planning based on an imagined world). The correct approach avoids both: reasoning is grounded in real perception and action, and the LLM reasons while navigation drives. Additionally, there is a dimension that is not optional in a system acting in the real world: safety (which must be guaranteed by navigation, not the LLM) and honesty regarding sim-to-real. If you do not establish these two things now (the approach and safety), it is easy to build a system that is fragile, unsafe, or self-deceptive about what it has achieved. That is why this phase is not just about "preparing the environment," but about "getting the approach and safety right."

**Phase Objective:** Ready environment, understanding embodied AI and vision-language navigation, and establishing the approach.  
**Duration:** First days of Week 1.  
**Upon completion, you will have:** A well-structured repository, a solid understanding of embodied AI and vision-language navigation, and, most importantly, the project's approach established (grounding language in the world; the LLM reasons, navigation drives) and the safety dimension documented.

---

## The Big Picture

This phase is about getting the foundations right across four fronts—and notice that no navigation happens yet (that begins in Phase 1): here, you prepare and make decisions.

```
   [ 1. Repository and environment ] ──► the engineering foundation
   [ 2. Understanding the problem ]  ──► embodied AI, VLN, the perception-reasoning-action loop
   [ 3. Establishing the approach ]  ──► grounding language; the LLM reasons, navigation drives
   [ 4. Establishing safety ]        ──► guaranteed by navigation; sim-to-real honesty
```

---

## Step 1 — The Repository and the Environment

You begin by setting up the engineering foundation you already master and reuse: the repository with the foundational structure, the environment with `uv`, code quality with `ruff`, and a `Makefile`.

```bash
uv init vln-robot
cd vln-robot
uv add --dev pytest ruff
mkdir -p src/{perception,planner,navigation,agent,evaluation} envs results docs notebooks tests
```

Configure `.gitignore` so that the `results/` folder (where you will store navigation episode results, which can be numerous and heavy) is not tracked by the repository.

Regarding the project-specific dependencies: you will install the simulator (AI2-THOR or Habitat) in Phase 1 (when you launch it), the vision tools in the perception phase, and the LLM (Ollama) in the planning phase. In this phase, a lightweight Python base is sufficient, avoiding installing everything you don't use yet all at once. It is advisable, however, to start thinking about which simulator you will use (AI2-THOR is an excellent option due to its photorealistic scenes, its Python API, and its focus on sim-to-real), as this will influence everything else.

---

## Step 2 — Understanding the Problem: Embodied AI and Vision-Language Navigation

Before touching anything, take the time to thoroughly understand the domain, as there is a difference here compared to all your previous projects: although you bring in vision (from the disinformation project), LLMs (from RAG), and agent logic (from RL defense), *embodied AI* is a new synthesis with its own distinct character. Document your findings in `docs/context.md`, which will also serve as material for the README.

Make sure you are clear on the concepts we covered in the foundations. What **embodied AI** is (agents that perceive, reason, and act within an environment using a "body"—sensors and actuators—as opposed to processing data in the abstract). What **vision-language navigation** is (following a natural language instruction by combining language comprehension and visual perception) and its object-navigation variant. And, above all, the **perception-reasoning-action loop** and the challenge of **grounding**: that the LLM must reason about what the robot *actually perceives*, and that its plans must translate into actions it *actually can execute*, because the chasm between language and the physical world lies at the heart of the problem.

Gaining a solid understanding of this domain now is what will allow you, in subsequent phases, to build each layer with sound judgment and understand how they fit together. It is the investment that makes everything else possible.

---

## Step 3 — Establishing the Approach

This is one of the two most important steps of this phase, and the intellectual heart of the project. It is where you commit, in writing, to the correct approach to avoid falling into the two temptations. And it is highly recommended to make the reasoning very clear, because knowing how to explain it is what demonstrates maturity. The approach has two intertwined parts.

The first is **grounding**: the LLM's reasoning must be grounded in real perception and action. The reason, as you already saw in the foundations, is that the LLM reasons using language and abstraction, while the robot lives in a physical world. An LLM that plans based on an imagined world (without verifying what the robot perceives or whether its plans can be executed) is useless, or worse. Therefore, reasoning is always built upon what is perceived.

The second is **layered architecture**: the LLM reasons (high-level planning), vision perceives, and navigation drives (low-level execution). The reason is that while LLMs are excellent at reasoning, they are poor at precise control (and prone to hallucination), whereas classical navigation is precise and reliable but incapable of reasoning; separating them makes the system robust. The summarizing phrase: **the LLM reasons, navigation drives**.

Document both aspects, along with their reasoning. This is not a minor detail: it is the decision that will guide all subsequent ones (the perception layer that will ground reasoning, the planning LLM that will not drive, the navigation that will guarantee safety), and the one that, when well-explained, distinguishes someone who understands embodied AI from someone who simply "plugs an LLM into a robot."

---

## Step 4 — Establishing Safety and Sim-to-Real

The other decisive step of this phase is documenting the safety dimension, which is not optional in a system acting in the real world. Record this in `docs/safety.md`. There are two points that should be made clear.

First, **safety is guaranteed by navigation, not the LLM**. A robot acts physically, so a wrong decision can cause a collision, and the LLM (which can hallucinate) is not reliable for avoiding it. Therefore, the navigation layer (obstacle avoidance, collision prevention) must block any dangerous action, regardless of what the LLM proposes: if the LLM suggests moving toward an obstacle, navigation rejects it. The LLM proposes; navigation disposes and protects. This separation of safety responsibility is a fundamental design decision and materializes the layered architecture in a safe manner.

Second, **the honesty of sim-to-real**. The project operates in a simulator, which is practical and correct, but a simulator is not reality: real sensors have noise, real dynamics are more complex, and the real world is unpredictable. Transferring a system from simulation to a physical robot (the "sim-to-real" gap) is a massive leap, full of unsolved challenges. Documenting that you recognize this (that your system works in simulation, and that the leap to the physical world is an open problem you do not pretend to have solved) is a sign of maturity and honesty that distinguishes someone who truly understands robotics from someone who oversells a demo.

---

## Step 5 — Recording Decisions

Just as in your other projects, keep a record of key decisions in the documentation: the approach (grounding, and the layered architecture: the LLM reasons, navigation drives) along with its reasoning, the safety dimension (guaranteed by navigation), the honesty of sim-to-real, the chosen simulator and why, and the reuse of your skills (vision from the disinformation project, LLM and grounding from RAG). Having this in writing will serve as material for the README, help you maintain consistency, and show that you have made well-thought-out decisions.

---

## Verification: The "Done" Criteria

The phase is complete when the following is met:

- [ ] The repository has the layered structure, the environment configured with `uv`, code quality, the `Makefile`, and `results/` is in `.gitignore`.
- [ ] You understand embodied AI, vision-language navigation, and the perception-reasoning-action loop, and you have documented this in `docs/context.md`.
- [ ] The approach is established and documented: language grounding, and the layered architecture (the LLM reasons, navigation drives), along with its reasoning.
- [ ] The safety dimension is documented in `docs/safety.md` (guaranteed by navigation) along with sim-to-real honesty.
- [ ] **The key test:** you understand vision-language navigation and why the challenge lies in grounding language in the world, with the LLM reasoning and navigation guaranteeing safety.

The key test has two halves reflecting the dual character of this phase: comprehension (understanding vision-language navigation) and judgment (having established the approach to grounding, the layered architecture, and safety). That the second half is so important is what characterizes this project: *getting the approach and safety right* is just as decisive as understanding the technical aspects, because a system where the LLM drives, or where it reasons without grounding, or one that does not guarantee safety, would be fragile or dangerous, no matter how well-built its individual components might be.

---

## Deliverables and What Comes Next

By closing Phase 0, you have laid solid foundations: the engineering base is ready, you have a firm grasp of embodied AI and vision-language navigation, and, most importantly, the project's approach is thoughtfully established (grounding language in the world; the LLM reasons, navigation drives) and the safety dimension is documented. You have started the project exactly where a strong professional would: by ensuring you understand the problem and setting it up with the correct architecture and safety measures before writing a single line of code.

The next step, **Phase 1**, leads you to get your hands dirty with the robot's world: **the simulator and the environment**. You will install the simulator (AI2-THOR or Habitat), understand the environment (scenes, the agent, sensors such as the RGB camera, and the action space), and perform basic navigation, moving the agent through the environment using actions. This is your first contact with embodiment: seeing how the robot perceives (through sensors) and acts (through actions). You have gone from "I understand the domain and have established the approach and safety" to being on the verge of "I have the simulator running and I understand how the robot perceives and acts."
