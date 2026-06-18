# Phase 2 — Perception: Seeing the World

> In Phase 1, you saw that the robot receives a raw image from its camera (`event.frame`); in this phase, you build the layer that converts those pixels into a useful *understanding* of the environment: what objects are around and where, in a form that the LLM can reason about. The guiding idea of this phase is that perception is the **foundation of grounding**: it connects the abstract reasoning of the LLM with the real world—what the robot *actually sees*. And there is a decision here that demonstrates the honesty running through your entire portfolio: you will perceive using a *real* vision model (which can make mistakes), rather than the perfect "ground truth" that the simulator hands you, because a real robot never receives perfect labels, and because only then is grounding meaningful. Perception is the first pillar to cross the chasm between language and the world: it translates the world into something that can be thought about.

**Phase Objective:** Have the robot perceive its environment using vision.  
**Duration:** Weeks 2-4.  
**Upon completion, you will have:** A perception layer that, starting from the camera feed, describes the environment (what is present and where) in a format that the LLM can use to reason.

---

## The Big Picture

The workflow of this phase converts pixels into a grounded understanding:

```
   event.frame (egocentric camera pixels)
        │
        ▼
   [ REAL vision model (VLM or detector) ]  ──►  what objects are there, and where
        │  (not the simulator "ground truth": that would be cheating)
        ▼
   [ Textual description of the environment ]  ──►  "you see: a counter ahead, a fridge to the left..."
        │
        ▼
   [ The foundation of grounding for the LLM ]  (with the reality that it can make mistakes)
```

Add the vision dependency (reusing your disinformation approach):

```bash
uv add ollama   # for a local vision-language model (e.g., LLaVA), or an object detector
```

---

## Step 1 — Perception as the Foundation of Grounding

Before diving into the code, it is important to understand why this layer is so crucial, which demonstrates that you have grasped the core of the project. The LLM, which will reason in Phase 3, does not see the world: it reasons about what it is *told*. If what it is told does not correspond to what the robot actually has in front of it, its reasoning, however brilliant, will be about an imaginary world, and its plans will fail. Perception is precisely what prevents this: it is the bridge between the pixels of the real world and the LLM's reasoning, *grounding* that reasoning in reality.

That is why this layer is the foundation of grounding, the concept that runs through the project (and which you already mastered from your RAG and forensics work). Just as in RAG the LLM had to ground its answers in retrieved documents, here it must ground its reasoning in what perception reports. And the quality of that perception determines the quality of everything that follows: poor perception condemns the LLM to reason blindly. Building this layer well means, therefore, building the foundation of grounding.

---

## Step 2 — Perceiving Like a Real Robot

Here lies the decision that demonstrates the honesty of your approach, and it is important to understand it well. The simulator offers you a temptation: in the `metadata` you saw in Phase 1, it tells you *exactly* what objects are present, whether they are visible, and where they are, with perfect precision. Using that simulator "ground truth" for perception would be incredibly convenient... and it would be **cheating**, because a real robot never receives those perfect labels: it has to *perceive* the world using a vision model which, like any model, can make mistakes. Relying on the simulator's ground truth would bypass the true challenge of perception, making your system work in the simulator but remain useless in the real world.

That is why you will perceive using a **real** vision model applied to the camera image, leveraging your skills from the disinformation project. A very natural and current option is a local **vision-language model (VLM)** via Ollama (like the ones you used in the disinformation project) to describe the scene; another is an **object detector**. Create `src/perception/perceive.py`:

```python
import ollama


def perceive(frame) -> str:
    """Perceives the environment from the camera image using a real VLM (not the simulator's ground truth)."""
    png = frame_to_png(frame)   # convert event.frame (RGB) to PNG in bytes
    response = ollama.chat(
        model="llava",   # a local vision-language model (reused from your disinformation work)
        messages=[{
            "role": "user",
            "content": "Briefly describe what objects are in the scene and their approximate position "
                       "(left, center, right). Be concise and only mention what you see clearly.",
            "images": [png],
        }],
    )
    return response["message"]["content"]
```

This choice (perceiving with a real model rather than the simulator's ground truth) is consistent with the honesty of all your projects, and it is what allows your system to tackle the challenge head-on. The simulator's ground truth is not entirely useless: it serves for *debugging* (comparing what your model perceives with what is actually there) or for *measuring* the quality of your perception, but not for feeding the system.

---

## Step 3 — From Pixels to a Description for the LLM

The output of the perception layer must be in a format that the LLM can use, and the LLM reasons in *text*. This is why the perception layer converts what it sees into a **textual description** of the environment, which is what the LLM will receive to reason. If you use a VLM, you get this description almost directly (since the VLM already returns text); if you use an object detector, you need a step to convert the list of detected objects (and their positions) into a readable description:

```python
def describe_for_llm(detected_objects) -> str:
    """Converts detected objects into a textual description for the LLM (if using a detector)."""
    if not detected_objects:
        return "I do not see any recognizable objects in front of me."
    parts = [f"{o['type']} ({o['position']})" for o in detected_objects]
    return "I see: " + ", ".join(parts) + "."
```

The idea is for perception to "speak the language of the LLM": it translates pixels (or detected objects) into a phrase like "I see: a counter in the center, a fridge on the left, a mug on the counter." This text is the bridge between vision and reasoning. The description should be informative yet concise (focusing on what is relevant for navigation and the task), and honest about what is seen and what is not (hence the "I do not see recognizable objects" when nothing is clear). This description is, literally, what will ground the LLM's reasoning in the world.

---

## Step 4 — Imperfect Perception and the Grounding Challenge

Here comes the reality that demonstrates maturity, which is at the heart of the grounding challenge. A real vision model *makes mistakes*: it might fail to see an object that is there (a failure that matters in navigation: the robot won't "see" the mug it's searching for), it might mistake one object for another (calling a mug a "bowl"), or it might hesitate. This imperfection is not a defect to hide: it is the reality that the LLM will have to reason about, and it is precisely what makes grounding difficult and interesting.

It is worth keeping this in mind for two reasons. First, because it correctly defines the problem: the LLM does not reason about a perfect world, but about imperfect perception, just like a real robot; and the complete system (Phase 5) must be *robust* to these errors (for example, if perception fails, the robot can move and look again, taking advantage of the fact that perception is partial and the loop can correct it). Second, because it connects to the honesty of your approach: recognizing that perception can fail, and designing the system with that in mind, is much more mature (and useful) than pretending perception is perfect. The chasm between language and the world is not crossed by assuming perception is perfect, but by accepting its imperfection and building accordingly.

---

## Step 5 — Tests

Verify the logic that does not require the vision model (description formatting, image conversion). Complete `tests/test_perception.py`:

```python
from src.perception.describe import describe_for_llm


def test_description_speaks_llm_language():
    objects = [{"type": "fridge", "position": "left"}, {"type": "mug", "position": "center"}]
    text = describe_for_llm(objects)
    assert "fridge" in text and "left" in text    # mentions object and position
    assert "mug" in text


def test_honest_when_nothing_is_seen():
    text = describe_for_llm([])
    assert "No" in text or "do not see" in text    # does not invent objects when there are none


def test_image_converts_for_model():
    import numpy as np
    frame = np.zeros((300, 300, 3), dtype=np.uint8)
    png = frame_to_png(frame)
    assert isinstance(png, (bytes, bytearray)) and len(png) > 0   # produces a valid image
```

The tests check that the description mentions objects and positions (speaks the language of the LLM), that it is honest when it sees nothing (does not invent objects), and that the image converts correctly for the model. Run them with `make test`.

---

## Verification: The "Definition of Done"

The phase is complete when the following are met:

- [ ] You have built a perception layer that detects what objects are present and where, using the camera (reusing your vision work).
- [ ] You perceive using a real model (a VLM or detector), not the perfect ground truth of the simulator.
- [ ] You convert perception into a textual description that the LLM can use to reason.
- [ ] You understand that perception can make mistakes, and that this imperfection is the challenge of grounding.
- [ ] **The key test:** The robot perceives what is around it in a form that the LLM can use to reason.

The key test is that of the built bridge: if the robot perceives its environment with a real model and describes it in a format the LLM can use, you have built the foundation of grounding, which connects reasoning with the world. Doing so with a real model (rather than the simulator's ground truth), while accepting that it can fail, is what makes that foundation honest and truly addresses the challenge. It is not enough to know what is in the scene (which the simulator would give you for free); you must *perceive* it as a real robot would and translate it into the language of the LLM.

---

## Deliverables and Next Steps

Upon closing Phase 2, you have the first pillar of the robot's intelligence: a perception layer that converts camera pixels into an understanding of the environment (what is present and where), described in a format that the LLM can reason about. You have reused your vision skills on a new problem and have done so with the honesty of perceiving like a real robot (not relying on the simulator's ground truth), accepting the imperfection that comes with it. You have built the foundation of grounding: the bridge between the world and reasoning.

The next step, **Phase 3**, is the central AI component: the **planning LLM**. You will build the component that takes the instruction and the description of what is perceived, and reasons the next sub-goal, leveraging your RAG work. This is where reasoning *grounds* itself in the perception you just built: the LLM will not plan based on an imagined world, but on what the robot actually sees. You have moved from "the robot perceives what is around it" to being on the verge of "the robot reasons about what to do, based on what it sees."
