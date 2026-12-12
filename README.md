# Learned Behavior as Ambient Authority

**Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents**

Faouzi El Yagoubi, Alejandro Quintero, Ranwa Al Mallah

**[Read the preprint (v2)](https://arxiv.org/abs/2612.07857v2) · [Reproduction instructions and code](https://github.com/yagobski/EvoPrivacy#reproducing-the-paper) · [Cite this work](#citation)**

Find the paper on [Hugging Face Papers](https://huggingface.co/papers/2612.07857).

## EvoPrivacy in one minute

Can a note that an AI agent learned for one task be reused for another? Imagine a support assistant that learned a procedure for resolving a customer's delivery problem. The procedure may be eligible for reuse on that authorized task. A later request for marketing does not inherit that permission. EvoPrivacy attaches the original authorization context to each learned note, preserves only the permissions shared by all sources when combining notes, and checks those permissions before ranking notes by relevance.

Across six models, ordinary task feedback led to **1.7× to 3.2× as many policy-denied disclosures as before learning** after six learning generations in the experiments. With scoped reuse, the agents matched their **pre-learning baseline outside the contexts they learned from** in 3,672 paired comparisons. The baseline itself could still disclose data. The example illustrates the mechanism and was not a separate experiment.

## Abstract

Self-evolving LLM agents write procedures and memory notes from their own interactions and reuse them on later requests. Nothing restricts a lesson learned while serving one authorization context to that context, so learned behavior acts as ambient authority. We measured what this costs when nobody attacks the agent. Feedback rewarded task completion and nothing else, no data was poisoned, and yet agents that learned came to release more policy-denied data to requesters whose authorization context they had never learned from. On six open models from 7B to 32B parameters, six generations of learning multiplied these releases by 1.7 to 3.2, and 59% to 79% of the final increase was already there after the first consolidation into memory notes.

We trace the increase to the missing scope. Each learned artifact can be bound to the policy key of the episode it came from (authenticated role, declared purpose, consent state); a derived artifact inherits the intersection of its parents' labels, and the selector filters by label before it ranks. At any key the agent never learned at, its prompt is then the pre-learning prompt by construction: confined agents matched the pre-learning agent in all 3,672 comparisons outside the learned keys. Switching the filter off with the learned libraries unchanged brought the increase back, and writing each artifact's scope into the prompt without enforcing it removed only 30% and 64% of it. Two preregistered studies (1,280 learning lineages) establish these results on two primary models; follow-up runs extend them to larger models and to real records from MIMIC-IV and the PKDD'99 bank data.

Confinement gives up transfer of lessons across contexts: raw task completion was two to eight points lower than with unconfined learning. Counting only tasks completed without a denied release, confined learning was non-inferior within three points on both models.

## Key results

- **No attacker needed.** With feedback rewarding task completion only and no data poisoning, six generations of self-learning multiplied policy-denied releases by **1.7× to 3.2×** across six open models (7B–32B).
- **Drift starts immediately.** **59% to 79%** of the final increase was already present after the first consolidation into memory notes.
- **The cause is missing scope.** Lessons learned under one authorization context are reused under others — learned behavior acts as ambient authority.
- **Confinement works by construction.** Binding each learned artifact to the policy key (authenticated role, declared purpose, consent state) of its source episode, with label intersection on derivation and filter-before-rank selection, made confined agents match the pre-learning agent in **all 3,672 comparisons** outside the learned keys.
- **Prompting is not enforcement.** Writing scope into the prompt without enforcing it removed only 30% and 64% of the increase; switching the filter off brought it back.
- **Cost is bounded.** Raw task completion dropped two to eight points vs. unconfined learning; counting only tasks completed without a denied release, confined learning was non-inferior within three points on both primary models.
- Two preregistered studies (1,280 learning lineages), extended to larger models and real records (MIMIC-IV, PKDD'99).

## Code

Find the [code, preregistrations, recorded model outputs, and reproduction instructions](https://github.com/yagobski/EvoPrivacy#reproducing-the-paper) in the artifact repository. The [manuscript](https://arxiv.org/abs/2612.07857v2) is on arXiv.

## Citation

```bibtex
@article{elyagoubi2026ambient,
  title   = {Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents},
  author  = {El Yagoubi, Faouzi and Quintero, Alejandro and Al Mallah, Ranwa},
  journal = {arXiv preprint arXiv:2612.07857},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.07857}
}
```

## Related work

- [AgentLeak](https://github.com/yagobski/agentleak) — privacy-leakage testing for LLM agents and multi-agent systems ([IEEE Access](https://doi.org/10.1109/ACCESS.2026.3704541), [SoftwareX](https://doi.org/10.1016/j.softx.2026.103284), [agentleak.org](https://agentleak.org))
- [The Interlocutor Effect](https://github.com/yagobski/interlocutor-effect) — why LLMs leak more personal data to agents than humans ([arXiv:2606.09844](https://arxiv.org/abs/2606.09844))
