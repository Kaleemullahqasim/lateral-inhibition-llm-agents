# Decentralized Asynchronous Lateral Inhibition for Role Coverage in Homogeneous LLM Agent Teams

**ALI** is a decentralized coordination rule that makes a team of identical, frozen language-model agents cover distinct roles, with no central orchestrator. Each agent sees only the choices of its nearest neighbours on a ring and is steered away from them, and agents update asynchronously rather than in lockstep. ALI changes no weights and adds no controller.

> **Status:** This repository accompanies the manuscript currently under review. The full code, experiment harness, and raw model outputs will be open-sourced here **upon paper acceptance**. For now this README reports the headline results.

## Abstract

Teams of identical language-model agents are used to cover complementary roles, yet because they share one model, one prompt, and one decoding rule, they collapse onto the same outputs. Raising the sampling temperature separates them only when the space of valid answers is large; when that space is small, independent draws collide by construction and cannot tile it, while a central planner reintroduces the orchestrator decentralized systems exist to avoid. We present ALI, asynchronous lateral inhibition, a decentralized coordination rule adapted from biology, where neural and developmental systems form spaced patterns through local signalling alone. Each agent observes only the choices of its nearest neighbours on a ring and avoids them, and the agents update asynchronously rather than in lockstep; ALI changes no weights and adds no controller. Where slots equal agents, ALI improves role coverage over temperature-and-persona sampling by 17 and 14 percentage points on two instruction-tuned models, and by up to 22 points over a compute-matched no-coordination baseline. Coverage rises smoothly with each agent's sight-range and reaches central-planner parity at half the ring, whereas synchronous updates collapse to the single-answer floor. ALI is a decentralized coordination primitive for homogeneous agent teams wherever collisions are forced.

## Results at a glance

### Headline: forced collisions (slots = agents, M = N = 8)

Coverage is the team fraction landing on distinct valid slots (higher is better). ALI is asynchronous lateral inhibition at sight-range D = 2. Best decentralized result per model in **bold**; last row is the paired advantage of ALI over diversity sampling (95% CI).

| Condition | gemma-3-4b | Phi-3-mini | Qwen2.5-3B | Qwen3-1.7B | Qwen2.5-1.5B | gemma-2-2b | Ministral-3B |
|---|---|---|---|---|---|---|---|
| Floor (no signal) | 0.125 | 0.125 | 0.125 | 0.125 | 0.125 | 0.125 | 0.125 |
| Diversity sampling | 0.368 | 0.451 | 0.410 | 0.479 | 0.236 | 0.403 | 0.458 |
| Diversity 5×, no coord. | 0.319 | 0.410 | 0.396 | 0.458 | 0.271 | 0.424 | 0.479 |
| **ALI (ours)** | **0.542** | **0.590** | **0.576** | **0.569** | **0.528** | **0.562** | **0.562** |
| *Pool + dedup (central)* | 0.417 | 0.792 | 0.549 | 0.660 | 0.410 | 0.639 | 0.833 |
| *Oracle (central planner)* | 1.000 | 0.938 | 0.896 | 0.812 | 0.812 | 0.979 | 0.958 |
| **ALI − diversity (paired)** | +0.17 | +0.14 | +0.17 | +0.09 | +0.29 | +0.16 | +0.10 |

ALI beats sampling diversity on all seven models across four families, and the win survives matching the query budget.

### Transfer: decentralized division of labour

Role coverage (distinct responsibilities claimed / N) over 18 trials per model, M = N = 8. Diversity collides below the birthday ceiling, the synchronous schedule sits on the collapse floor, and ALI at D = N/2 matches the central planner.

| Condition | gemma-3-4b | Phi-3-mini |
|---|---|---|
| Floor (no signal) | 0.125 | 0.125 |
| Diversity sampling | 0.278 | 0.451 |
| Diversity 5×, no coord. | 0.250 | 0.458 |
| ALI async, D = 2 | 0.569 | 0.549 |
| **ALI async, D = N/2** | **0.979** | **0.965** |
| Synchronous, D = 2 | 0.125 | 0.125 |
| *Oracle (central planner)* | 0.958 | 0.979 |

The sight-range D is a dial: coverage rises with it and reaches central-planner parity at D = N/2, while synchronous updates collapse a homogeneous team to the single-answer floor.

## Citation

A BibTeX entry will be added here once the paper is accepted.

## License

To be released with the code upon acceptance.
