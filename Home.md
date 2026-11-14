![ros2-jazzy-framework](https://raw.githubusercontent.com/lkaixian/ros2-jazzy-framework/main/docs/img/banner.svg)

> **Speak a task. Get a validated behaviour tree. Watch the robot run it.**
> Overview, badges and quick start: [README](https://github.com/lkaixian/ros2-jazzy-framework#readme) · [Source](https://github.com/lkaixian/ros2-jazzy-framework) · [Notes](https://github.com/lkaixian/ros2-jazzy-framework/tree/main/notes)

*These pages are generated from `docs/` in the repository (`tools/wiki_sync.py`); edit them there, not here.*

A guided path for someone who has never seen this project. Read the pages in order; each one ends with where to go next. You do **not** need a robot, a GPU or an LLM for the first four steps.

## What this is, in one minute

You tell the robot something in plain language ("go to the door and say hello"). The framework turns that into a **behaviour tree**, a small program the robot can execute, **checks it** against what the robot can really do, and only then runs it. If something fails halfway, a recovery policy decides whether to retry, re-plan, go home or ask a human.

```mermaid
flowchart LR
    A[You say or type a task] --> B[LLM understands it<br/>writes a task spec]
    B --> C[Rules or a small model<br/>render behaviour-tree XML]
    C --> D{Validator}
    D -- errors --> C
    D -- valid --> E[Executor runs the tree]
    E --> F[Extensions: navigate, speak,<br/>detect, arm ...]
    F --> G[Safety mux] --> H[(Robot)]
    E -- failure --> I[Recovery policy]
    I --> B
    classDef brain fill:#8b5cf6,stroke:#5b21b6,color:#fff
    classDef gate fill:#f59e0b,stroke:#b45309,color:#111
    classDef act fill:#10b981,stroke:#047857,color:#fff
    classDef hw fill:#ef4444,stroke:#b91c1c,color:#fff
    class B,C brain
    class D,I gate
    class E,F,G act
    class H hw
```

## The learning path

| Step | Page | You will know afterwards | Needs |
|---|---|---|---|
| 1 | [Concepts and glossary](Concepts-and-glossary) | the words used everywhere else | nothing |
| 2 | [Tutorial: first plan](Tutorial-first-plan) | how to build, run a plan in dry-run, and read what happened | a Linux PC with ROS 2 |
| 3 | [Architecture](Architecture) | what every box does and why it exists | nothing |
| 4 | [Task spec grammar](Task-spec-grammar), [Macros](Macros), [BT node catalog](BT-node-catalog) | what you (or the LLM) may write | nothing |
| 5 | [Validator rules](Validator-rules) | why a plan is rejected and how to fix it | nothing |
| 6 | [Operator guide](Operator-guide), [Dashboard](Dashboard) | every command you type while running the robot | a running stack |
| 7 | [Safety](Safety), [Robot mode and recovery](Robot-mode-and-recovery) | what stops the robot and what happens after a failure | nothing |
| 8 | [LLM and models](LLM-and-models), [Evaluation](Evaluation), [SLM training](SLM-training) | how plans are produced, measured and improved | a GPU for training |
| 9 | [Writing an extension](Writing-an-extension), [Perception](Perception), [Navigation](Navigation), [Audio](Audio) | how to add your own robot skills | your hardware |
| 10 | [Cluster](Cluster), [Workspaces and security](Workspaces-and-security) | running on several machines, securely | a second machine |
| 11 | [Testing and CI](Testing-and-CI), [Troubleshooting](Troubleshooting), [FAQ](FAQ) | how it is tested, and what to do when it breaks | nothing |

Reference pages you will keep open: [Interfaces](Interfaces), [Messages](Messages), [Parameters](Parameters), [BT node catalog](BT-node-catalog).

## What is real and what is not

> [!IMPORTANT]
> Everything here is tested in simulation and CI. Nothing has run on a real robot, arm, second machine or real microphone audio.

Be clear about this before you rely on anything: everything here is tested **in simulation and CI**. It has **not** been run on a real robot, a real arm, a second machine or real microphone audio. [Status](Status) lists exactly what was verified. Keep a hardware e-stop within reach; the software mux is not one.
