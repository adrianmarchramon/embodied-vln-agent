# Phase 3 — The LLM Planner: Reasoning the Task

> **This is the most distinctive AI part of the project.** It is the brain of the system: the component that takes the natural language instruction ("go to the kitchen and look for the red cup") and the description of what the robot perceives (from Phase 2), and reasons the *next navigation sub-goal*. It is the most valuable AI contribution because it connects language with action: it converts an abstract command into a sequence of concrete navigation goals. However, two disciplines run through this phase and lie at the heart of the project's approach: **grounding**, which you reuse from your RAG (the LLM reasons about what the robot *actually perceives*, not about an imagined world), and **layered architecture** (the LLM reasons and decides high-level sub-goals, but *does not drive*: moving the robot is navigation's job).

**Phase objective:** Have the LLM reason the steps based on the instruction and what is perceived.
**Duration:** weeks 4-6.
**By the end, you will have:** a planner that, based on the instruction and perception, reasons and produces the next navigation sub-goal, grounded in what the robot sees.

---

## The Big Picture

The flow of this phase converts the instruction and the perception into a sub-goal:

```
   Instruction ("find the red cup")  +  Perception (Phase 2: "I see a countertop, a door on the left")
        │
        ▼
   [ LLM planner, with grounding ]  ──►  reasons the NEXT sub-goal
        │  (about what is perceived, not what is imagined)
        ▼
   [ High-level sub-goal ]  ──►  "go to the door on the left" (NOT "turn 30°")
        │
        ▼
   (Phase 4 navigation will execute it; the LLM does not drive)
```

Add the LLM dependency (the same one from your RAG):

```bash
uv add llama-index-llms-ollama
```

---

## Step 1 — The LLM as a High-Level Brain

It is important to understand the role the LLM plays, as it is what gives meaning to the project. The system already has perception (it knows what is around it) and will have navigation (it will know how to move), but it lacks the *brain* to decide what to do to fulfill the instruction: the one that understands "find the red cup" and reasons "there is no cup here; cups are usually in kitchens; I see a door on the left, I will try that way." That is the LLM planner, and it is the piece that provides what neither perception nor navigation can: the *high-level reasoning* that connects language with action.

This is exactly what cutting-edge research does: using the LLM as a high-level planner, grounded in perception (sistemas like LLM-Planner or NavGPT). And it directly reuses your RAG: the same local LLM via Ollama, the same disciplined approach to grounded reasoning. The difference is that here, the LLM is not answering questions about documents; instead, it decides the robot's steps based on what it perceives. It is the missing brain.

---

## Step 2 — Reasoning the Next Sub-Goal, Grounded in Perception

The core of this phase is the prompt that provides the LLM with the instruction and the perception, and asks for the next sub-goal, applying the grounding discipline. Create `src/planner/plan.py`:

```python
from llama_index.llms.ollama import Ollama

llm = Ollama(model="llama3", request_timeout=120.0)   # reused from your RAG

PLANNER_PROMPT = """You are the brain of a robot navigating based on instructions. Decide the \
NEXT navigation sub-goal, based ONLY on what the robot currently perceives.

Instruction: {instruction}
What the robot perceives now: {perception}
What has been done so far: {history}

Strict instructions:
- Reason based ONLY on what is perceived. DO NOT invent objects or places that are not perceived.
- Decide on ONE HIGH-LEVEL sub-goal (e.g., "go to the door on the left", "approach the countertop"), \
NOT low-level actions (no "turn 30 degrees" or "move forward 1 meter").
- If the instruction is already completed (you perceive the target and you are next to it), indicate so.

Respond in JSON with:
- "reasoning": why you choose this sub-goal.
- "subgoal": the next high-level sub-goal (or "TASK_COMPLETED" if it is already done).
"""


def plan(instruction: str, perception: str, history: str):
    prompt = PLANNER_PROMPT.format(
        instruction=instruction, perception=perception, history=history
    )
    return parse_json_safe(llm.complete(prompt).text)   # {reasoning, subgoal}, reused from RAG
```

Notice how the prompt embodies grounding—reused from your RAG, and here in its embodied version. The instruction is explicit and strict: "reason based ONLY on what is perceived; DO NOT invent objects or places that are not perceived." This is crucial, because the LLM's temptation is to reason based on its general knowledge of the world ("a typical kitchen has...") instead of what the robot *actually sees*. If it plans for an imagined world, its plans will fail upon colliding with reality. Providing it with the perception (from Phase 2) and forcing it to reason about it is what anchors the reasoning to the world. This is the same discipline that in RAG prevented the LLM from hallucinating answers; here, it prevents it from hallucinating the world.

---

## Step 3 — Planning Step-by-Step

A design detail that demonstrates your understanding of the problem: the LLM decides the *next* sub-goal, not a complete plan all at once. The reason connects to what you saw in Phase 1: perception is *partial* (the robot only sees what is in front of it). This makes it impossible to plan the entire route in advance, because the robot does not know what is in the kitchen until it arrives and looks. The sensible approach is to plan *iteratively*: decide the next step with the current information, execute it, perceive the newly revealed environment, and decide again.

For this reason, the planner also receives the *history* (what has been done so far) and produces a single sub-goal at a time. Faced with "find the red cup," it might first decide to "go to the kitchen" (because it sees no cup, and cups are typically there); upon arriving and perceiving the kitchen, it will decide to "approach the countertop where I see a cup"; and so on. The plan *emerges* step-by-step, anchored in what is being perceived, rather than being blindly fixed from the start. This is what will connect with the closed loop in Phase 5 (perceive, plan the next step, act, repeat), and it is the natural way to plan when you cannot see the entire world at once. Planning step-by-step is not a limitation: it is the correct approach under partial observability.

---

## Step 4 — The LLM Reasons, It Does Not Drive

Here, the architectural decision you established in Phase 0 materializes, and it is useful to see it reflected in the code. The LLM produces a **high-level** sub-goal ("go to the door on the left"), *not* low-level commands ("turn 30 degrees, advance 1 meter"). This separation is deliberate and fundamental: the LLM is good at reasoning about what to do, but bad (and unreliable) at calculating precise movements. Therefore, it decides the *what* (the sub-goal) and leaves the *how* (the movements to get there) to the navigation layer in Phase 4. This is why the prompt insists on "high-level sub-goals, not low-level actions": if you let the LLM output movement commands, the system would be fragile and unsafe.

This is also why the output is **structured** (a JSON with the reasoning and the sub-goal), reusing the structured output handling from your RAG (along with its parsing that is tolerant of markdown fences): navigation needs a clear, actionable sub-goal, not free text. An extra benefit of having the LLM reason at a high level is that it can *verbalizar* (verbalize) its reasoning (the "reasoning" field), making the system explainable ("I am going to the kitchen because cups are usually there"). This is highly valuable for understanding and debugging behavior, and it provides a foundation for explainability that you could exploit later on. The LLM reasons and explains; navigation, which comes next, drives.

---

## Step 5 — Tests

Verify the logic that does not require the model (that the prompt enforces the disciplines, and the parsing). Complete `tests/test_planner.py`:

```python
from src.planner.plan import PLANNER_PROMPT, parse_json_safe


def test_prompt_enforces_grounding_and_high_level():
    prompt = PLANNER_PROMPT.format(instruction="find the cup", perception="I see a door", history="-")
    assert "ONLY on what is perceived" in prompt              # grounding
    assert "DO NOT invent" in prompt                       # no imagining the world
    assert "HIGH-LEVEL" in prompt and "low-level" in prompt   # the LLM reasons, it does not drive


def test_perception_enters_prompt():
    prompt = PLANNER_PROMPT.format(instruction="X", perception="I see a fridge on the left", history="-")
    assert "fridge on the left" in prompt             # reasons about what is perceived


def test_parsing_extracts_subgoal():
    r = parse_json_safe('{"reasoning": "I do not see a cup", "subgoal": "go to the kitchen"}')
    assert r["subgoal"] == "go to the kitchen"
```

The tests verify that the prompt enforces grounding and high-level decisions (the two disciplines), that perception enters the reasoning process, and that parsing extracts the sub-goal. Run them with `make test`.

---

## Verification: The "Done" Criteria

The phase is complete when the following are met:

- [ ] You have built the planner with a local LLM (Ollama, reusing your RAG).
- [ ] The LLM reasons the next sub-goal from the instruction and perception.
- [ ] You apply grounding: the LLM reasons about what is perceived, not an imagined world.
- [ ] The LLM plans step-by-step (one sub-goal at a time), not a fixed plan in advance.
- [ ] The LLM produces high-level sub-goals (not low-level commands): it reasons, it does not drive.
- [ ] **The key test:** the LLM reasons the next step grounded in what the robot perceives.

The key test is grounded reasoning: if the LLM decides the next sub-goal based on what the robot actually perceives (not what it imagines), you have built the system's brain correctly. The keyword is *grounded*: an LLM that reasons brilliantly but about an imagined world is useless; one that reasons, perhaps more humbly, but on what the robot actually sees, is what actually works. Having reasoning anchored in perception is what distinguishes an embodied planner from an LLM talking to itself.

---

## Deliverables and Next Steps

By wrapping up Phase 3, you have the most distinctive AI component of the project: the brain that takes the instruction and perception, and reasons the next sub-goal, grounded in what the robot sees. You have reused your RAG (the local LLM, grounding, structured output) on a new problem, doing so while respecting the two key disciplines: reasoning about what is perceived (not imagined) and making high-level decisions (without driving). You now have the system's reasoning anchored in reality.

The next step, **Phase 4**, builds the component that executes these sub-goals: **navigation**. You will translate the LLM's high-level sub-goals ("go to the door on the left") into actual movement (path planning, obstacle avoidance), and, crucially, you will ensure this layer *guarantees safety*: never executing a dangerous action, even if proposed by the LLM. This is the materialization of "the LLM reasons, navigation drives," and the safety guidelines you established in Phase 0. You have progressed from "the robot reasons about what to do" to being on the verge of "the robot moves safely to where reasoning points it."
