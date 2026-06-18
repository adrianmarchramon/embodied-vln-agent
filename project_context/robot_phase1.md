# Phase 1 — The Simulator and the Environment

> In this phase, you have your first contact with *embodiment*, and this is where the abstract idea of "an agent that perceives and acts in a world" becomes something concrete that you can see and control. You will get the simulator up and running, see what the robot "sees" for the first time (its egocentric camera), and move it around the environment. The guiding idea of this phase is to thoroughly understand the substrate of the entire project: *how the agent perceives* (its sensors) and *how it acts* (its actions), because all subsequent layers will be built upon this. And along the way, you will discover two realities of embodiment that did not exist in your data processing projects: that the world *resists* (actions can fail) and that vision is *partial* (the agent only sees what is directly in front of it). It is the first step to bridging the gap between language and the physical world: first, you must thoroughly understand the physical (simulated) world.

**Phase objective:** Get the simulator up and running and understand the embodied environment.  
**Duration:** Weeks 1-2.  
**By the end, you will have:** The simulator running, with the agent moving through the environment, and a solid understanding of how it perceives (sensors) and how it acts (action space).

---

## The Big Picture

The workflow of this phase places the robot in its world and establishes an understanding of its interface with it:

```
   [ 1. Start the simulator ]  ──►  the robot in a scene (AI2-THOR)
        │
        ▼
   [ 2. Perception: sensors ]  ──►  event.frame (the egocentric RGB camera)
        │
        ▼
   [ 3. Action: action space ]  ──►  MoveAhead, RotateRight... (and if they fail)
        │
        ▼
   [ 4. Perception-action loop ]  ──►  act, observe the new view, repeat
```

Add the simulator dependency:

```bash
uv add ai2thor
```

---

## Step 1 — Installing and Starting the Simulator

You start by getting AI2-THOR up and running. It is controlled from Python via a *Controller*, which you use to specify the scene where the agent will reside:

```python
from ai2thor.controller import Controller

# Create the controller in a scene. The scenes are "FloorPlan":
#   kitchens (1-30), living rooms (201-230), bedrooms (301-330), bathrooms (401-430)
controller = Controller(scene="FloorPlan1", gridSize=0.25, width=600, height=600)
```

It is helpful to understand what this is: the simulator hosts photorealistic indoor scenes in a game engine (Unity), and your Python code interacts with it by issuing actions and receiving, after each one, the state of the world. The `gridSize` is the step size of the movement (in meters), and the scene (`FloorPlan1`, a kitchen) is the world that the robot will inhabit. With this, you now have your agent situated in an environment; the next step is to understand how it perceives and moves through it.

---

## Step 2 — Perception: The Sensors

Every time the agent performs an action, the simulator returns an `Event` object containing what the agent perceives and the state of the world. The most important perception is the **egocentric RGB image**: what the robot "sees" from its point of view, which is what the perception layer in Phase 2 will process.

```python
event = controller.step(action="Pass")   # a step without moving, to inspect the state

# Visual perception: the egocentric RGB camera (what the agent sees)
print(event.frame.shape)                  # (height, width, 3), in RGB order
# event.depth_frame                       # depth is also available...
# event.instance_segmentation_frame       # ...and instance segmentation

# The state of the world: objects in the scene and the agent's pose
for o in event.metadata["objects"][:5]:
    print(o["objectType"], "visible:", o["visible"], o["position"])
print("Agent pose:", event.metadata["agent"]["position"])
```

There are two things to understand here. First is `event.frame`: the camera image, an RGB pixel array, which is the raw material of perception (in Phase 2, a vision model will convert it into "what objects are present and where"). The simulator also offers depth and segmentation—additional sensors that can be helpful. Second is the `metadata`: a dictionary containing the state of all objects in the scene (their type, visibility, and position) and the agent's pose. It is worth noting an important and highly "embodied" detail: the image is **egocentric**, meaning the agent only sees what is in front of it, not the entire scene. Its perception is *partial*, just like the partial observability you already encountered in your RL defense project: to find out what is in another room, the robot has to go there and look. This is precisely what makes the loop (perceive, move, perceive again) necessary.

---

## Step 3 — Action: The Action Space

The agent acts upon the world through a set of **actions**, each executed via a call to the controller that returns the new state. These are the movement and orientation actions that the navigation layer in Phase 4 will use:

```python
# Move
event = controller.step(action="MoveAhead", moveMagnitude=0.25)   # also MoveBack, MoveLeft, MoveRight
# Rotate
event = controller.step(action="RotateRight", degrees=90)          # also RotateLeft
# Look up/down
event = controller.step(action="LookDown", degrees=30)             # also LookUp

# CRUCIAL: the action can fail silently (e.g., if MoveAhead would collide with a wall)
if not event.metadata["lastActionSuccess"]:
    print("The action could not be executed:", event.metadata.get("errorMessage"))
```

Here is the other reality of embodiment, and the most important one in this phase: the **`lastActionSuccess`** field. When you ask the agent to move forward, the action can *fail*: if there is a wall or an obstacle in front of it, the robot does not move, and—crucially—the simulator *does not throw an error*; it simply marks `lastActionSuccess` as false and leaves the world unchanged. In other words, the world *resists*: unlike your data processing projects where an operation either executes or throws an exception, here an action can have no effect without any warning. This has two consequences that you will carry over to subsequent phases: you must *always check* if the action succeeded (never assume the robot moved), and the world has obstacles that the system must handle, which connects directly to the safety and navigation aspects established in Phase 0.

---

## Step 4 — The Perception-Action Loop by Hand

With perception and action understood, you will perform basic navigation: moving the agent through a sequence of actions and observing how its view changes. This is your first experience with the perception-action loop, done by hand:

```python
# Move the agent through the scene and observe how its perception changes
for accion in ["MoveAhead", "MoveAhead", "RotateRight", "MoveAhead", "LookDown"]:
    event = controller.step(action=accion)
    exito = event.metadata["lastActionSuccess"]
    # event.frame is the NEW egocentric view after the action
    print(f"{accion}: {'ok' if exito else 'BLOCKED'}  ·  view {event.frame.shape}")
```

Take note of what you are doing, because this is the embryo of the entire project: you act (an action), observe the resulting new view (the `event.frame`), and act again. That act-and-observe cycle is the perception-action loop in its simplest form. Right now, you are driving it manually with a fixed list of actions; in subsequent phases, perception will turn into environment comprehension (Phase 2), the LLM will decide on actions by reasoning over what is perceived (Phase 3), navigation will execute them safely (Phase 4), and everything will come together in an automated loop (Phase 5). But the essential mechanic (acting, perceiving the outcome, repeating) is exactly what you have just experienced firsthand.

---

## Step 5 — Verification

Since this phase is mainly about getting the simulator up and running and exploring it, verification consists of checking that everything works. Confirm that: the simulator starts and loads a scene; you retrieve the camera image (`event.frame`) and the state (`metadata`); the agent moves using the actions; and you understand `lastActionSuccess`. A simple check:

```python
def comprobar_simulador():
    c = Controller(scene="FloorPlan1", gridSize=0.25)
    event = c.step(action="MoveAhead")
    assert event.frame is not None and event.frame.shape[2] == 3, "RGB image not retrieved"
    assert "lastActionSuccess" in event.metadata, "No action outcome info available"
    assert "objects" in event.metadata, "No scene state info available"
    print("Simulator OK: perception (frame) and action (step) working")
    c.stop()
```

This verification confirms that you have the substrate (perception and action) working, which is what you need to build the layers on top. It is the confirmation that the robot is well-situated in its world.

---

## Verification: The "Definition of Done"

The phase is complete when the following are met:

- [ ] You have installed and started the simulator (AI2-THOR), with the agent in a scene.
- [ ] You understand perception: the egocentric RGB image (`event.frame`), the state (`metadata`), and that vision is partial.
- [ ] You understand action: the action space (MoveAhead, RotateRight...) and that actions can fail (`lastActionSuccess`).
- [ ] You have performed basic navigation, moving the agent and observing how its view changes (the manual perception-action loop).
- [ ] **The key test:** you have the simulator running and understand how the agent perceives (sensors) and acts (actions).

The key test is mastering the substrate: if you have the simulator working and understand how the agent perceives and acts, you have the base on which all subsequent layers will be built. And almost as importantly, you will have internalized two realities of embodiment (that the world resists, and that perception is partial) that set this project apart from all your previous ones and will guide many decisions down the road. It is not enough for the simulator to start; you must understand the agent's interface with its world.

---

## Deliverables and What Comes Next

Upon closing Phase 1, you have the substrate of the project: the simulator running, the agent moving through the environment, and a solid understanding of how it perceives (the egocentric camera, the sensors) and how it acts (the action space). You have had your first contact with embodiment, experienced the perception-action loop by hand, and discovered that the world resists and vision is partial. You have the robot well-situated in its world, ready to start bringing intelligence to it.

The next step, **Phase 2**, takes the first step toward that intelligence: **perception**. You will build the layer that converts the camera image (those raw pixels you just saw in `event.frame`) into a useful understanding of the environment: what objects are around and where they are, leveraging your vision skills from the disinformation project. This is the layer that will *anchor* the LLM's reasoning to the real world, translating what the robot sees into something that can be reasoned about. You have gone from "I have the robot in its world and understand how it perceives and acts" to being on the verge of "the robot understands what is around it."
