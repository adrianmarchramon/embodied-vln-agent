# Phase 6 — Rigorous Evaluation

> In Phase 5, you developed an agent that follows instructions, but having it work in a few cases does not prove much: you need to measure, with rigor and honesty, *how successfully* it complies. This phase applies standard embodied AI evaluation metrics (success rate and path efficiency) to answer that question without self-deception. There are two things to keep in mind from the beginning. First, true to the honesty that runs through your entire portfolio: embodied AI is *difficult*, so a modest and honest result is worth far more (and is much more credible) than an inflated figure. Second, the most valuable analysis will be that of **grounding** failures: when the agent fails because the LLM's reasoning did not align with what the robot actually perceived, you are witnessing, in real-time, the core challenge of the project. Evaluating well is not just about getting a score; it is about understanding what your agent does and why it fails.

**Phase objective:** To evaluate the agent honestly.  
**Duration:** Weeks 8-9.  
**Upon completion, you will have:** A rigorous evaluation of your agent, showing how successfully and efficiently it follows instructions, how it generalizes, and where and why it fails.

---

## The Big Picture

The workflow of this phase measures and understands the agent:

```
   The agent (Phase 5) over many episodes
        │
        ├──► [ 1. Metrics ]  ──►  success rate, path efficiency (SPL), and collisions (≈0)
        │
        ├──► [ 2. Generalization ]  ──►  unseen scenes and instructions (the true test)
        │
        └──► [ 3. Honest failure analysis ]  ──►  failure types, especially grounding
        │
        ▼
   [ 4. Honest verdict: how successfully it complies, and where and why it fails ]
```

---

## Step 1 — Metrics: Success and Efficiency

The first step is to measure the essentials using standard metrics for embodied navigation. There are two main metrics, and it is useful to understand why both are needed. The first is the **success rate**: in what fraction of episodes does the agent reach the goal? For an object-navigation task, the standard success criterion is clear: the target object must actually be close (within approximately one meter) and visible to the robot upon termination. It answers the fundamental question: does it follow the instruction?

The second is **path efficiency**, which is measured using the **SPL** (Success weighted by Path Length) metric. This demonstrates that you understand what truly matters. Simply arriving is not enough: an agent that reaches the target but wanders through half the house is worse than one that goes almost directly. SPL compares the path traveled by the agent with the optimal path, penalizing detours. Therefore, a high SPL means "it arrives, and it does so efficiently." AI2-THOR provides the tools to calculate this:

```python
from ai2thor.util.metrics import compute_single_spl, get_shortest_path_to_object_type

def evaluate_episode(controller, instruction, target_object, initial_position):
    result, path = execute_and_record(controller, instruction)   # the Phase 5 agent
    success = object_reached(controller, target_object)         # within ~1m and visible?
    optimal = get_shortest_path_to_object_type(controller, target_object, initial_position)
    spl = compute_single_spl(path, optimal, success)            # success weighted by efficiency
    return {"success": success, "spl": spl}
```

There is also a third metric worth tracking to remain consistent with the safety you took so much care to ensure: the **collision rate**. Given the safety guarantees implemented in your navigation (Phase 4), this should be practically *zero*, and checking this validates that your safety mechanism works. Measure all three metrics over many episodes (not just one) to obtain representative figures.

---

## Step 2 — Generalization: The True Test

Here lies a distinction that separates a serious evaluation from a self-deceiving one. Evaluating the agent on the same scenes and instructions you used during development and tuning does not prove much; it might simply have "gotten used" to them. The true test is **generalization**: does it work in *unseen* scenes with *new* instructions? An agent that successfully navigates a new house given a new command is one that truly *knows how to navigate*; one that only works in familiar environments does not.

This is why embodied AI always splits scenes into "seen" and "unseen" (AI2-THOR and RoboTHOR come prepared with distinct training and validation sets). Evaluate your agent on unseen scenes and instructions, and compare this with its performance on seen ones: the gap tells you how well it generalizes. It is common (and honest to admit) for performance to drop on unseen environments. The important thing is to measure this gap, as it indicates whether your agent has actually learned to navigate or has merely learned to move around familiar places. This is the metric that truly measures its capability.

---

## Step 3 — Honest Failure Analysis

This is the most valuable part of this phase, and where engineering maturity becomes evident, because understanding *why* an agent fails is worth far more than just knowing how often it fails. Not all failures are equal, and distinguishing between types is what turns an evaluation into insight. In an agent like yours, failures typically fall into four categories:

- **Perception:** The agent failed to see the object that was there, or mistook it for something else. The vision layer failed.
- **Reasoning:** The perception was correct, but the LLM planned poorly (it chose a bad sub-goal).
- **Navigation:** The plan was solid, but the robot failed to reach the destination (e.g., it got stuck).
- **Grounding:** The LLM's reasoning *did not align* with what the robot actually perceived.

This last type—grounding—is the most revealing because it makes the central challenge of the project visible. It occurs when the LLM reasons about a world that does not correspond to the perceived one: it plans to go to an imagined kitchen (which perception does not report), ignores an object that was indeed perceived, or decides "TASK_COMPLETE" when it actually is not. Every grounding failure is an instance where the gap between language and the physical world was not successfully bridged, and analyzing them tells you exactly where your system struggles with the most difficult challenge. Review the failed episodes, classify their failures by type, and pay special attention to grounding: these are the ones that teach you the most about your agent and the problem. Take advantage here of a design benefit you set up in Phase 3: because the LLM verbalizes its reasoning, you can *read* why it made its decisions, making the diagnosis of reasoning and grounding failures much clearer.

---

## Step 4 — The Honest Verdict

Armed with metrics and analysis, you formulate your verdict, and this is where the honesty of your portfolio proves its value. The reality to keep in mind is that embodied AI is *hard*: following language instructions while navigating an environment is an open problem, and even cutting-edge research systems achieve modest success rates, especially in unseen scenes. This means a modest result on your part is not a failure: it is to be expected, and presenting it honestly is both correct and credible.

Therefore, report what you actually found: the success rate and efficiency, how performance drops (or doesn't) on unseen data, and where and why the agent fails, with a breakdown by failure type. If the agent follows simple instructions well but gets lost with complex ones, say so. If it generalizes worse than you would like, say so. And if grounding failures are frequent, this is not something to hide: it is an honest acknowledgment of how difficult the central challenge is, and it proves that you understand it. An honest verdict that acknowledges limitations and connects them to the difficulty of the problem is worth far more than an inflated figure that no one with experience would believe. Your honesty, once again, is your greatest asset.

---

## Verification: Definition of "Done"

The phase is complete when the following conditions are met:

- [ ] You have measured the success rate and path efficiency (SPL) over many episodes, as well as the collision rate (which validates safety).
- [ ] You have evaluated generalization on unseen scenes and instructions, comparing them against seen ones.
- [ ] You have honestly analyzed failures, distinguishing between types and paying special attention to grounding errors.
- [ ] You have formulated an honest verdict that acknowledges limits and links them to the difficulty of the problem.
- [ ] **The key test:** You know how successfully and efficiently the agent follows instructions, and where and why it fails.

The key test has two sides that reflect the dual objective of this phase: knowing *how successfully and efficiently* it performs (the metrics, especially on unseen data) and knowing *where and why it fails* (the honest analysis, especially of grounding failures). The fact that the second side matters so much is characteristic of a mature evaluation: the number tells you *how much*, but the analysis tells you *what* and *why*, which is what truly demonstrates that you understand your system. Conducting this with honesty, without exaggerating results in a notoriously difficult problem space, is what makes your evaluation credible.

---

## Deliverables and Next Steps

Upon closing Phase 6, you will have a rigorous and honest evaluation of your agent: you will know how successfully and efficiently it follows instructions, how well it generalizes to unseen environments, that it does not collide (thanks to the safety guarantee), and where and why it fails, complete with a careful analysis of the grounding failures that constitute the central challenge. You have measured it using standard metrics in the field and reported it honestly, acknowledging the difficulty of the problem. You now have a truthful picture of what your agent can and cannot do.

The next and final step, **Phase 7**, showcases the value of the project and completes your portfolio: **packaging and presentation**. You will containerize the system, write the final README (covering the approach, layered architecture, safety, and honest results), record the most impressive video of all your projects (the robot following an instruction and navigating the environment), and write a post about embodied AI.
