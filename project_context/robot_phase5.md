# Phase 5 — Closing the Loop: The Embodied Agent

> So far you have built three separate pieces: perception (sees the world), the planner (reasons about what to do), and navigation (moves safely). In this phase, you bring them together into the **perception-reasoning-action loop**. This is where the system transitions from being three individual components to becoming a *live agent*: a robot that receives an instruction and fulfills it on its own, perceiving, reasoning, and acting in a cycle. The guiding idea behind this phase, which is the key to making the loop work, is **replanning**: the agent does not map out a perfect plan in advance and follow it blindly. Instead, it acts based on what it currently knows, perceives again, and *replans* in light of its new discoveries. This ability to react to a partial, imperfect, and noisy world (everything you have encountered in the previous phases) is what makes the agent robust, and what truly closes the loop. This is the moment where the gap between language and the physical world is continuously crossed: perceiving, reasoning about what is perceived, acting, and starting over.

**Phase objective:** To integrate perception, reasoning, and navigation into a closed loop.  
**Duration:** Weeks 7-8.  
**By the end, you will have:** An embodied agent that follows an instruction from end to end, perceiving, reasoning, and acting in a loop.

---

## The Big Picture

The flow of this phase is the loop that brings the agent to life:

```
   Instruction ("find the red mug")
        │
        ▼
   ┌──────────────────────────────────────────────────────────┐
   │  REPEAT until the task is complete (or steps exhausted): │
   │                                                          │
   │   1. PERCEIVE (Phase 2) ──►  what is currently around    │
   │   2. REASON (Phase 3)   ──►  LLM decides the subgoal     │
   │        │                     (task completed? → end)     │
   │   3. ACT (Phase 4)      ──►  navigation safely executes  │
   │   4. (perceive again, and REPLAN with new info)          │
   └──────────────────────────────────────────────────────────┘
        │
        ▼
   [ The robot has completed the instruction ]
```

---

## Step 1 — The Loop That Brings the Agent to Life

It is important to understand what changes in this phase, because it represents a qualitative leap. You have three excellent layers, but they do nothing in isolation: perception describes a scene but does not make decisions; the LLM reasons out a subgoal but does not move; navigation reaches a destination but does not know which one or why. What turns them into an *agent* is connecting them in a cycle where they feed into one another: what perception sees feeds the LLM's reasoning, what the LLM decides feeds the navigation, and what navigation does changes the world, which perception then reads again. This cycle is the perception-reasoning-action loop, and it is the heart of any embodied agent.

This is also the culmination of the project's approach. Each layer does what it knows best (perception anchors, the LLM reasons, navigation drives safely), and the loop is what orchestrates them so that the system, as a whole, bridges the gap between language and the physical world: an abstract instruction is converted, cycle by cycle, into real movement anchored in what the robot actually perceives. Closing the loop is, therefore, what makes everything you have built make sense as a whole.

---

## Step 2 — The Loop, Step by Step

The core of this phase is the loop that integrates the three layers. Create `src/agent/agent.py`:

```python
from src.perception.perceive import percibir
from src.planner.plan import planificar
from src.navigation.navigate import navegar_a_subobjetivo


def ejecutar_instruccion(controller, instruccion, max_pasos=50):
    historial = []
    for paso in range(max_pasos):                      # safeguard: do not loop forever
        # 1. PERCEIVE (Phase 2): what is currently around
        event = controller.step(action="Pass")
        percepcion = percibir(event.frame)

        # 2. REASON (Phase 3): the LLM decides the next subgoal, anchored in what is perceived
        plan = planificar(instruccion, percepcion, resumir(historial))
        if plan["subobjetivo"] == "TAREA_CUMPLIDA":     # task completed?
            return {"exito": True, "pasos": paso, "razon": plan["razonamiento"]}

        # 3. ACT (Phase 4): navigation executes the subgoal, safely
        resultado = navegar_a_subobjetivo(controller, plan["subobjetivo"], percepcion)

        # 4. record what happened; in the next iteration, it PERCEIVES again and REPLANS
        historial.append({"subobjetivo": plan["subobjetivo"], "resultado": resultado})

    return {"exito": False, "motivo": "se agotaron los pasos"}
```

Notice how each step reuses a layer you have already built: `percibir` (Phase 2), `planificar` (Phase 3), and `navegar_a_subobjetivo` (Phase 4). The loop does not add new intelligence; it *orchestrates* what you already have. And observe the flow: it perceives, reasons out the next subgoal based on what it perceived, checks if the task is already completed, executes it safely if not, records what happened, and starts over (perceiving again). The magic is in that last loop: by perceiving again, the robot sees a world that has changed (since it moved), and the LLM replans with this new information.

---

## Step 3 — Replanning Closes the Loop

Here lies the most important concept of this phase, and it is worth understanding why the loop is a *loop* and not a sequence. It might be tempting to consider an alternative design: having the LLM map out the entire plan at once ("go to the kitchen, then to the counter, then pick up the mug") and having navigation execute it from start to finish. But that would fail, and the reason brings together everything you have learned in the previous phases. Perception is *partial* (Phase 1): the robot does not know what is in the kitchen until it gets there, so it cannot plan for the kitchen beforehand. Perception is *imperfect* (Phase 2): it can make mistakes, and the plan must be able to adapt and correct itself. And movement is *noisy* (Phase 4): the robot does not end up exactly where it expected. A fixed plan, drafted blindly at the start, would clash with all these realities.

The solution is **replanning**: in each iteration of the loop, the LLM decides the next subgoal again using *current* information (what it perceives now, and what has been done so far). If it sees the mug upon reaching the kitchen, it replans to go towards it; if perception fails and it sees nothing useful, it replans to move and look again; if navigation cannot reach a subgoal (due to an obstacle), it replans an alternative. Replanning is what makes the agent *robust* in a partial, imperfect, and noisy world, and it is, quite literally, what *closes* the loop: the outcome of the action feeds back into the reasoning. It is the difference between a robot that follows a script (and breaks at the first unexpected event) and an agent that reacts (and adapts)—just like a person navigating an unfamiliar building does not memorize the entire route beforehand, but instead moves forward, looks around, and decides on the next step.

---

## Step 4 — Loop Dynamics: Completed, Finished, and Preventing Infinite Loops

For the loop to truly work, you need control logic to decide when things happen, and this must be handled carefully. There are three questions to resolve.

First: when is a **subgoal completed**? When navigation reports that it arrived (or that it couldn't, due to an obstacle). This response (the `resultado` from Phase 4) is what the loop records and passes to the LLM for the next decision, whether it was a success or a failure to recover from.

Second, and the most delicate: when is the **task completed**? The LLM signals this with "TAREA_CUMPLIDA" when it judges that the instruction has been satisfied (it perceives the goal and is right next to it). However, since the LLM can make mistakes, it is wise to *verify* this objectively as well: in an object-navigation task, the standard criterion is that the target object is actually close (approximately within one meter) and within the robot's line of sight, which you can check using `metadata`. Combining the LLM's judgment with objective verification is more robust than relying entirely on the LLM, and it aligns with the project's commitment to honesty.

Third: how do we avoid **looping forever**? If the robot does not find the target, the loop could run indefinitely. Hence the safeguard of a maximum number of steps: if this limit is reached, the episode ends unsuccessfully. This is a simple yet essential protection. It also provides an honest signal (if many episodes time out, the agent is not performing the tasks well), which you will leverage in the Phase 6 evaluation.

---

## Step 5 — Tests

Verify the loop's control logic, which is the core focus of this phase (using mock layers to test orchestration without actually running physical movements). Complete `tests/test_agent.py`:

```python
from src.agent.agent import ejecutar_instruccion


def test_el_bucle_termina_cuando_la_tarea_se_cumple():
    # Mock planner that says "TAREA_CUMPLIDA" on the 3rd step
    ctrl = ControladorFalso(); planif = PlanificadorFalso(cumple_en=3)
    r = ejecutar_instruccion(ctrl, "busca la taza", planificador=planif)
    assert r["exito"] is True and r["pasos"] == 3


def test_el_bucle_no_bucle_para_siempre():
    # Planner that never completes: must stop at max_pasos
    ctrl = ControladorFalso(); planif = PlanificadorFalso(cumple_en=None)
    r = ejecutar_instruccion(ctrl, "busca lo imposible", planificador=planif, max_pasos=10)
    assert r["exito"] is False and r["pasos"] == 10    # the safeguard works


def test_el_bucle_re_planifica_cada_vuelta():
    # The planner is called at each iteration (replanning), not just once
    ctrl = ControladorFalso(); planif = PlanificadorFalso(cumple_en=4)
    ejecutar_instruccion(ctrl, "X", planificador=planif)
    assert planif.veces_llamado == 4     # replans at each iteration
```

The tests check the essentials of the loop: that it terminates when the task is completed, that it does not loop forever (the safeguard), and that it replans at each iteration (rather than just once). Run them using `make test`.

---

## Verification: The "Done" Criterion

The phase is complete when the following criteria are met:

- [ ] You have integrated the three layers (perception, planner, navigation) into the perception-reasoning-action loop.
- [ ] The agent follows an instruction from end to end, replanning as it perceives and moves forward.
- [ ] You handle the dynamics: when a subgoal is completed, when the task is completed (with objective verification), and the maximum step safeguard.
- [ ] **The key test:** The robot receives an instruction and fulfills it by perceiving, reasoning, and acting in a loop.

The key test is that of a live agent: if the robot receives an instruction and fulfills it on its own—perceiving, reasoning, and acting in a cycle—you have closed the loop and built a truly embodied agent. What makes it work is not any single layer in isolation, but their orchestration within a replanning loop: the agent acts on what it knows, discovers more, and adapts. Being able to react to a partial, imperfect, and noisy world, rather than following a rigid script, is what distinguishes a robust embodied agent from a demo that only works in perfect conditions.

---

## Deliverables and What Comes Next

By closing Phase 5, you have achieved the primary goal of the entire project: an embodied agent that follows an instruction from end to end, perceiving, reasoning, and acting in a closed loop. You have combined the three layers into a live system, and you have ensured that replanning makes it robust to a world that cannot be seen fully, is not perceived perfectly, and cannot be navigated with exact precision. You have fully and continuously realized the guiding concept of the project: anchoring language-based reasoning in actual perception and action. You now have a working agent.

The next step, **Phase 6**, subjects it to the ultimate test: **rigorous evaluation**. Simply having the agent work in a few scenarios is not enough; you must measure *how successfully* it fulfills instructions. You will evaluate it on a vision-language navigation or object-navigation task, measuring the success rate (does it reach the target?) and path efficiency (the SPL metric), and you will verify how well it generalizes to unseen scenes and instructions. And, in keeping with the honesty of your portfolio, you will analyze failure modes, especially grounding errors (when reasoning failed to match perception). You have gone from saying "I have an agent that follows instructions" to being on the verge of saying "I know, with rigor, how successfully it fulfills them, and where and why it fails."
