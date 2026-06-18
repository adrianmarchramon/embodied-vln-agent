# Phase 4 — Navigation: Moving Safely

> In Phase 3, the LLM reasoned about *what* to do (a high-level sub-goal: "go to the left door"). In this phase, you build the layer that makes it happen: navigation, which translates that sub-goal into actual movement and, above all, **guarantees safety**. This is the realization of the two decisions you established in Phase 0: "the LLM reasons, navigation drives," and "safety is guaranteed by navigation, not the LLM." The guiding idea of this phase is precisely that: safety lives *here*, in a reliable and deterministic layer (path planning, collision checking), not in the LLM, which can hallucinate. If the LLM were to mistakenly propose moving toward a wall, this layer simply would not do it. It is the piece that makes the system robust and safe, and the one that completes the crossing of the chasm between language and the world: it converts intent into movement, without putting the robot or its environment at risk.

**Phase objective:** Translate sub-goals into safe movement.
**Duration:** Weeks 6–7.
**Upon completion, you will have:** A navigation layer that moves the robot to the LLM's high-level sub-goals, with safety guaranteed by the layer itself.

---

## The Big Picture

The flow of this phase converts a sub-goal into safe movement:

```
   LLM sub-goal ("go to the left door")
        │
        ▼
   [ 1. Determine the specific goal ]  ──►  a position / a perceived object
        │
        ▼
   [ 2. Plan the path ]  ──►  through the navigable space (GetReachablePositions)
        │
        ▼
   [ 3. Move along the path ]  ──►  with actions, in a NOISY world, verifying
        │
        ▼
   [ 4. SAFETY: never a dangerous action ]  ──►  even if the LLM proposed it
```

---

## Step 1 — Navigation Drives and Guarantees Safety

It is best to start by understanding the role of this layer, as it embodies the most mature aspects of the project. The LLM is good at reasoning, but poor and unreliable at precise control, and, most importantly, *it can make mistakes*: an LLM hallucination must not be able to cause the robot to crash or do something dangerous. Therefore, the responsibility of moving the robot, and doing so safely, lies with navigation—a classic, deterministic layer that does not hallucinate: it plans paths, checks collisions, and never executes an unsafe action.

This is the deeper reason behind the layered architecture you have been building. The LLM decides the *what* (the sub-goal); navigation decides the *how* (the movements to get there) and guarantees that this "how" is safe. Safety is not "requested" from the LLM (which is unreliable for it) but is instead *guaranteed* in a layer that, by its very nature, cannot fail in the same way. Building this layer well is, therefore, what makes the entire system safe, regardless of how brilliant or erratic the LLM may be. This also connects with the project's integrity: separating safety responsibility into a reliable layer is exactly what a serious engineer would do in a system that operates in the physical world.

---

## Step 2 — Planning the Path to the Sub-goal

The first step is to convert the LLM's sub-goal into a concrete goal and plan how to get there. The LLM's sub-goal ("go to the left door") usually refers to something that perception has detected, so it translates to a specific goal (the position of that perceived object or location); this translation is the interface between the planner and the navigation, and it is best to keep it simple. With the concrete goal in place, you plan the path through the navigable space. AI2-THOR provides you with the tools: *reachable positions* (which exclude obstacles) and a shortest-path utility. Create `src/navigation/navigate.py`:

```python
from ai2thor.util.metrics import get_shortest_path_to_point

def navigable_space(controller):
    # The reachable positions in the scene (excluding obstacles): the basis for planning
    return controller.step(action="GetReachablePositions").metadata["actionReturn"]

def plan_path(controller, current_position, goal):
    # Calculate a path (a list of points) to the goal through the navigable space
    return get_shortest_path_to_point(controller, current_position, goal)
```

This is classic, reliable path planning, and it is precisely the capability that the LLM *lacks*: given a starting point and a goal, it calculates a path connecting them through free space, avoiding known obstacles. It is the perfect complement to the LLM: while the LLM reasons at a high level, this precisely resolves the geometric problem of reaching the target. Notice that the path is calculated over the *reachable positions*, which already exclude obstacles: planning incorporates known obstacle avoidance from the very beginning.

---

## Step 3 — Moving Along the Path in a Noisy World

With the path planned, you move the robot along it using the discrete actions you saw in Phase 1 (turning toward the next point, moving forward). But here, a reality of embodiment arises that must be handled carefully: movement is **noisy**. To remain realistic, the simulator injects noise into actions (a `MoveAhead` does not advance exactly the requested amount, a turn is not perfectly precise), just as would happen with a real robot and its motors. This means you cannot *assume* the robot arrived exactly where you wanted: you must check the actual state after each action.

```python
def go_to_goal(controller, path):
    for point in path:
        for action in actions_toward(controller, point):   # turn and move forward toward the point
            event = controller.step(action=action)
            if not event.metadata["lastActionSuccess"]:     # the action could not be executed (obstacle)
                return {"success": False, "reason": "obstacle"}   # DO NOT force it: see Step 4
            # movement is NOISY: use the actual pose (event.metadata["agent"]), not the expected one
    return {"success": True}
```

The fact that the world is noisy reinforces something you already suspected: the system must base itself on what *actually* happens (the agent's real pose after the action, found in the `metadata`), not on what was expected to happen. This connects with the loop in Phase 5: since movement is imperfect and perception is partial, the robot moves forward, checks where it is and what it sees, and readjusts. Navigation is not "execute a sequence and hope for the best," but rather "move while verifying."

---

## Step 4 — Safety: Never a Dangerous Action

This is the heart of the phase, and where the safety guarantee is materialized. The rule is absolute: navigation **never executes an action that causes a collision**, no matter what the LLM might have proposed. Safety is guaranteed at two complementary levels.

The first is **planning**: as you saw, the path is calculated over the navigable space, which excludes known obstacles, so the plan already avoids what is known. The second, and most important, is **verification on every action**: before (or while) executing a movement, the system checks if it would cause a collision, and if it would, *it is not executed*. As you saw in Phase 1, AI2-THOR already fails the action (with `lastActionSuccess` as false) if it would collide; the key to safety is that your navigation, upon encountering this failure, *does not persist or force it*, but instead stops and replans. The robot never crashes, even if the path or the sub-goal were to lead it toward an obstacle.

```python
def is_safe_to_move_forward(controller) -> bool:
    # Check (without altering the world) if moving forward would cause a collision
    # If it is not safe, navigation does NOT move forward, even if the sub-goal points there
    ...
```

Here lies the materialization of "the LLM proposes, navigation disposes and protects." Imagine that the LLM, due to a hallucination, decides to "go through the back wall": navigation simply cannot and will not do it, because it checks the safety of each action and rejects dangerous ones. Safety does not depend on the LLM being correct; it is guaranteed by this reliable layer. And this is measurable: in the evaluation of Phase 6, you will be able to measure the *collision rate*, which, with this guarantee, should be zero. Having safety live in a deterministic layer rather than the LLM is the design decision that makes the system trustworthy.

---

## Step 5 — Tests

Verify the safety logic, which is the most important part of this phase (and, fortunately, testable without actually moving the physical robot). Complete `tests/test_navigation.py`:

```python
from src.navigation.navigate import go_to_goal


def test_navigation_stops_at_obstacle_and_does_not_force_it():
    # We simulate a controller where the action fails (it would collide)
    fake_controller = FakeController(next_action_fails=True)
    result = go_to_goal(fake_controller, path=[{"x": 1, "z": 1}])
    assert result["success"] is False and result["reason"] == "obstacle"
    assert fake_controller.collisions == 0    # KEY: never forces a collision


def test_navigation_uses_actual_pose_not_expected_pose():
    # With noisy movement, the pose after the action is the actual one (from metadata), not the requested one
    fake_controller = FakeController(noise=True)
    go_to_goal(fake_controller, path=[{"x": 1, "z": 0}])
    assert fake_controller.used_actual_pose    # based on what actually happened
```

The tests check the essentials of the phase: that navigation stops at an obstacle and *never forces a collision* (the safety guarantee), and that it relies on the actual pose (not the expected one) in the presence of noisy movement. Run them with `make test`.

---

## Verification: The "Definition of Done"

The phase is complete when the following are met:

- [ ] You have built the navigation layer that takes the robot to a sub-goal (path planning over the navigable space).
- [ ] You move the robot using actions, verifying the actual result (the world is noisy).
- [ ] You have implemented obstacle avoidance, with safety guaranteed at this layer.
- [ ] Navigation never executes a dangerous action, even if the sub-goal (or the LLM) proposed it.
- [ ] **The key test:** The robot moves to a sub-goal while avoiding obstacles, and safety is guaranteed by the navigation.

The key test has two parts reflecting the dual objective of the phase: that the robot *moves* to the sub-goals (planning and execution work), and that it does so *with safety guaranteed by the navigation* (never a collision, regardless of what happens with the LLM). The reason this second part is so important is characteristic of a system operating in the real world: there is no point in movement if it can cause harm. Having safety guaranteed by this reliable layer, rather than entrusted to the LLM, is the decision that distinguishes a serious robotic system from a risky demo.

---

## Deliverables and What Comes Next

By wrapping up Phase 4, you have the piece that moves the robot safely: a navigation layer that takes high-level sub-goals from the LLM, plans how to reach them, moves while verifying a noisy world, and guarantees that a dangerous action is never executed. You have materialized "the LLM reasons, navigation drives" and the safety guarantee you established in Phase 0, placing safety where it belongs: in a reliable layer, not in the LLM. You now have all three layers (perception, reasoning, navigation) built.

The next step, **Phase 5**, brings them together: **closing the loop**. You will integrate perception, the LLM planner, and navigation into the perception-reasoning-action loop, enabling the robot to follow an instruction end-to-end: it perceives, the LLM reasons the next sub-goal based on what is perceived, navigation executes it safely, and it perceives again—replanning as it progresses—until the task is complete. This is where the system comes to life as an agent. You have gone from "I have three separate layers" to being on the verge of "the robot fulfills a complete instruction, perceiving, reasoning, and acting in a loop."
