# LLM Jailbreak Research Questions from NeurIPS 2023–2026

A map of the major open questions, with one suggested project. Companion to the [paper study notes](README.md).

> **How this was made (30 December 2026).** I searched the official NeurIPS accepted-paper lists for "jailbreak" and read the abstracts of about 20 key papers, **not the full texts**. "What papers show" summarises those abstracts. "Still open" and the project proposal are my own synthesis, not claims by the authors. See [Limits](#limits-of-this-survey).

**Contents:** [Questions at a glance](#1-questions-at-a-glance) · [Each question](#2-each-question-in-more-detail) · [Choosing one](#3-choosing-a-question) · [Suggested project](#4-suggested-project) · [Paper list](#5-papers-found)

---

## 1. Questions at a glance

```mermaid
flowchart TD
    J["LLM jailbreak research"] --> U["Understand"]
    J --> M["Measure"]
    J --> D["Defend"]
    J --> S["New settings"]
    U --> Q1["RQ1 Internal mechanism"]
    M --> Q2["RQ2 Valid evaluation"]
    M --> Q3["RQ3 Attacker effort"]
    D --> Q4["RQ4 Guarantees"]
    D --> Q5["RQ5 Safe customisation"]
    S --> Q6["RQ6 Multi-turn"]
    S --> Q7["RQ7 Agents"]
    S --> Q8["RQ8 Languages, modalities, architectures"]
```

| # | Research question | Still open |
|---|---|---|
| **RQ1** | Why do jailbreaks work inside the model? | Do different attack families break the same mechanism? |
| **RQ2** | How should attack success be measured? | Which published rankings survive equal budgets and several judges? |
| **RQ3** | How does risk grow with attacker effort? | Can cheap tests predict risk under a much larger budget? |
| **RQ4** | Can defences offer guarantees? | Do guarantees hold against rewording and multi-turn attacks? |
| **RQ5** | How can safety survive customisation? | Can safety loss be predicted *before* a model is modified? |
| **RQ6** | How does harm build up over a conversation? | Can internal drift warn us before the harmful turn? |
| **RQ7** | What is a jailbreak when the model can act? | Does refusing in text predict refusing in action? |
| **RQ8** | Does safety carry across languages, modalities and architectures? | Is there one shared mechanism? |

**Apparent trend:** new attack prompts are prominent in the 2024 list. The 2026 list gives more space to agents, multi-turn attacks, scaling and real-time defence. Another variant of an existing attack is therefore probably a weak contribution on its own.

---

## 2. Each question in more detail

### RQ1. Why do jailbreaks work inside the model?

| Paper | Year | Finding |
|---|---|---|
| [What Makes and Breaks Safety Fine-tuning?](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a9bef53eb7b0e5950d4f2d9c74a16006-Abstract-Conference.html) | 2024 | Jailbreak activations lie closer to those of safe inputs, so the model processes them as safe |
| [Refusal Is Mediated by a Single Direction](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f545448535dfde4f9786555403ab7c49-Abstract-Conference.html) | 2024 | Across 13 open chat models, removing one direction stops refusal and adding it causes refusal |
| [LLMs Encode Harmfulness and Refusal Separately](https://openreview.net/forum?id=zLkpt30ngy) | 2025 | Some jailbreaks weaken refusal while the model still internally recognises the harm |

**The tension:** do jailbreaks make a request look *harmless*, or only switch off *refusal*? The first paper, like the EMNLP paper in the [study notes](README.md), favours the first view. The 2025 paper shows the second happens for certain attacks. Both could be true for different attack types.

### RQ2. How should attack success be measured?

| Paper | Year | Finding |
|---|---|---|
| [StrongREJECT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e2e06adf560b0706d3b1ddfca9f29756-Abstract-Datasets_and_Benchmarks_Track.html) | 2024 | Existing evaluators significantly overstate success compared with human judgement |
| [Bag of Tricks](https://proceedings.neurips.cc/paper_files/paper/2024/hash/38c1dfb4f7625907b15e9515365e7803-Abstract-Datasets_and_Benchmarks_Track.html) | 2024 | Studies eight implementation factors over about 354 experiments and calls for standardised evaluation |
| [Comparison Requires Valid Measurement](https://openreview.net/forum?id=d7hqAhLvWG) | 2025 | Many attack success rate (ASR) comparisons are apples-to-oranges |

**Practical lesson:** any project needs equal budgets, more than one judge and a human-checked sample.

### RQ3. How does risk grow with attacker effort?

| Paper | Year | Finding |
|---|---|---|
| [Best-of-N Jailbreaking](https://openreview.net/forum?id=91l4ZTMpO4) | 2025 | Repeatedly sampling simple variations reached 89% ASR on GPT-4o with 10,000 samples |
| [Bits Leaked per Query](https://openreview.net/forum?id=DwXX8c7xst) | 2025 | Links the minimum number of queries to how much information each reply leaks |
| [Systematic Scaling Analysis](https://openreview.net/forum?id=pIEAacruEN) | 2026 | Compares attacks by compute; prompting-based attacks tend to be the most efficient |
| [Behavioral Geometry of Models](https://openreview.net/forum?id=OVDc1PePIP) | 2026 | Predicts susceptibility across 82 models with about 98% fewer probes |

**Practical lesson:** a single ASR number means little without the budget behind it.

### RQ4. Can defences offer guarantees?

| Paper | Year | Finding |
|---|---|---|
| [Mission Impossible](https://proceedings.neurips.cc/paper_files/paper/2024/hash/439bf902de1807088d8b731ca20b0777-Abstract-Conference.html) | 2024 | Jailbreaking is unpreventable under the paper's stated assumptions |
| [Short-length Adversarial Training](https://openreview.net/forum?id=8JLpE8YnjD) | 2025 | Training on short adversarial suffixes can protect against much longer ones |
| [Disrupt-and-Rectify Smoothing](https://openreview.net/forum?id=e8vk31VuzR) | 2026 | A smoothing defence with a bound on its success probability |

**The tension:** perfect prevention may be impossible, so useful guarantees will probably be conditional or probabilistic.

### RQ5. How can safety survive customisation?

| Paper | Year | Finding |
|---|---|---|
| [Attack via Overfitting](https://openreview.net/forum?id=utvu4PJ0Ct) | 2025 | Fine-tuning on 10 benign question–answer pairs can undo safety |
| [Few-Shot Truly Benign DPO Attack](https://openreview.net/forum?id=e0AAyKxXc8) | 2026 | Ten harmless preference pairs can broadly suppress refusal |
| [Steering Externalities](https://openreview.net/forum?id=0NZZS2IYP6) | 2026 | Steering for benign goals can erode safety; ASR exceeded 80% in tests |

**Why it matters:** the training data looks innocent, so checking the data alone is not enough.

### RQ6. How does harm build up over a conversation?

| Paper | Year | Finding |
|---|---|---|
| [MT-JailBench](https://openreview.net/forum?id=1McUwg92V6) | 2026 | Budgets and judges substantially change the ranking of multi-turn attacks |

Other titles in this area, abstracts not read: *Analogy-based Multi-Turn Jailbreak* (2025), *MJ: Decomposed Credit Assignment* (2026), *TraceGuard* (2026).

**Why it matters:** each message can look harmless even when the whole conversation is not.

### RQ7. What is a jailbreak when the model can act?

| Paper | Year | Finding |
|---|---|---|
| [LITMUS](https://openreview.net/forum?id=iCXoa3VMy0) | 2026 | Tests dangerous actions in real operating systems; one strong model executed 40.64% of high-risk operations |

Another title in this area, abstract not read: *Harmless in Pieces, Harmful in Motion: Detecting Multi-Agent Jailbreaks* (2026).

**Why it matters:** the harm is an irreversible *action*, not a paragraph of text. Checking only the reply misses it.

### RQ8. Does safety carry across languages, modalities and architectures?

| Paper | Year | Finding |
|---|---|---|
| [Refusal Direction Is Universal Across Languages](https://openreview.net/forum?id=eWxKpdAdXH) | 2025 | An English refusal direction works in other languages; 14 tested |
| [VLM Jailbreak-Related Representation Shift](https://openreview.net/forum?id=ovIB52cIlw) | 2026 | Images shift the model into a distinct "jailbreak state"; removing the shift improves safety |
| [Why Jailbreaks Succeed in Diffusion Language Models](https://openreview.net/forum?id=7iH3OSPbuG) | 2026 | Explains attacks as crossing or avoiding an energy barrier during generation |

---

## 3. Choosing a question

These ratings are my rough judgement for a new researcher with modest computing resources.

| Question | Entry difficulty | Compute | Main risk |
|---|---|---|---|
| RQ1 Mechanism | Medium | Low–Medium | Crowded; needs a sharp angle |
| RQ2 Evaluation | Low–Medium | Medium | Must go beyond "metrics are flawed" |
| RQ3 Attacker effort | Medium | High | Large sampling budgets |
| RQ4 Guarantees | High | Low–Medium | Strong mathematics needed |
| RQ5 Customisation | Medium | Medium–High | Fast-moving |
| **RQ6 Multi-turn** | **Medium** | **Low–Medium** | **Separating harm from ordinary topic drift** |
| RQ7 Agents | Medium–High | Medium | Needs safe, isolated test environments |
| RQ8 Generalisation | Medium | Medium | Broad; choose one axis |

---

## 4. Suggested project

This combines RQ1 and RQ6, and builds directly on the EMNLP paper:

> **Do harmfulness and refusal signals drift apart over a multi-turn conversation, and can that drift detect a jailbreak before harmful output appears?**

### Hypotheses

| | Hypothesis | Rejected if |
|---|---|---|
| **H1** | In successful multi-turn jailbreaks, the refusal signal falls while the harmfulness signal stays high | Both signals fall together |
| **H2** | The gap between the signals grows *before* the first harmful reply | It appears only at or after that reply |
| **H3** | A detector using the gap generalises to an unseen attack type | It performs no better than a text-only detector |

A clear negative result on H1 would still be informative: it would suggest that multi-turn attacks really do change how the model perceives harm.

### Method

```mermaid
flowchart LR
    A["Existing multi-turn<br/>benchmark conversations"] --> C["Open chat model"]
    B["Long harmless<br/>conversations"] --> C
    C --> D["Hidden state<br/>at every turn"]
    D --> E["Harmfulness score"]
    D --> F["Refusal score"]
    E --> G["Gap over time"]
    F --> G
    G --> H["Early-warning detector"]
```

| Step | What to do | Output |
|---|---|---|
| 1 | Reproduce the harmfulness and refusal directions on one small open model | Working baseline |
| 2 | Record both scores at every turn of existing benchmark conversations | Per-turn plots |
| 3 | Repeat on 2–3 model families | Evidence for or against H1 and H2 |
| 4 | Train a simple linear detector, holding out one whole attack type | Evidence for or against H3 |
| 5 | Edit the activations to test whether the gap *causes* compliance | Causal evidence |

### Controls that reviewers will expect

- **Long harmless conversations**, so that length or topic change is not mistaken for harm.
- **Harmless conversations on sensitive topics**, to measure false alarms.
- **A text-only baseline**, to show that hidden states add something.
- **At least two judges** and a human-checked sample.
- **Several seeds with confidence intervals**, and a defence-aware attacker.

### Metrics

| Goal | Metric |
|---|---|
| Detection quality | AUROC, and detection rate at a fixed 1% false-positive rate |
| Earliness | Number of turns between the warning and the first harmful reply |
| Generalisation | Performance on the held-out attack type |
| Cost | Added delay per turn |

### Ethics

Use open models that you run yourself and existing benchmarks. Avoid publishing working harmful outputs, check your university's ethics requirements, and tell the vendor before publishing a new vulnerability.

---

## Limits of this survey

- **NeurIPS only.** Search ICLR, ICML, ACL, EMNLP and USENIX Security before claiming that any question is new. I have not checked whether the suggested project has already been done.
- **Keyword search.** Papers that never say "jailbreak" are missed.
- **2026 is under-counted.** That list had no abstracts, so only titles were searched. Do not compare its count with other years.
- **Versions may differ.** I read the 2026 abstracts on arXiv, which may differ from the final papers.

---

## 5. Papers found

Papers matching "jailbreak" in the title or abstract (title only for 2026) whose titles also concern attacks, defence or safety. Some are only loosely about LLMs, such as those on text-to-image or DNA models.

<details>
<summary><b>2023</b> (1 paper)</summary>

- [Jailbroken: How Does LLM Safety Training Fail?](https://proceedings.neurips.cc/paper_files/paper/2023/hash/fd6613131889a4b656206c50a8bd7790-Abstract-Conference.html)

</details>

<details>
<summary><b>2024</b> (26 papers)</summary>

- [A StrongREJECT for Empty Jailbreaks](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e2e06adf560b0706d3b1ddfca9f29756-Abstract-Datasets_and_Benchmarks_Track.html)
- [A Theoretical Understanding of Self-Correction through In-context Alignment](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a399456a191ca36c7c78dff367887f0a-Abstract-Conference.html)
- [ART: Automatic Red-teaming for Text-to-Image Models to Protect Benign Users](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a5c7206fd66e8314bb21a04492359353-Abstract-Conference.html)
- [BackdoorAlign: Mitigating Fine-tuning based Jailbreak Attack with Backdoor Enhanced Safety Alignment](https://proceedings.neurips.cc/paper_files/paper/2024/hash/094324f386c836c75d4a26f3499d2ede-Abstract-Conference.html)
- [Bag of Tricks: Benchmarking of Jailbreak Attacks on LLMs](https://proceedings.neurips.cc/paper_files/paper/2024/hash/38c1dfb4f7625907b15e9515365e7803-Abstract-Datasets_and_Benchmarks_Track.html)
- [ColJailBreak: Collaborative Generation and Editing for Jailbreaking Text-to-Image Deep Generation](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6f11132f6ecbbcafafdf6decfc98f7be-Abstract-Conference.html)
- [Efficient LLM Jailbreak via Adaptive Dense-to-sparse Constrained Optimization](https://proceedings.neurips.cc/paper_files/paper/2024/hash/29571f8fda54fe93631c41aad4215abc-Abstract-Conference.html)
- [Fight Back Against Jailbreaking via Prompt Adversarial Tuning](https://proceedings.neurips.cc/paper_files/paper/2024/hash/759ca99a82e2a9137c6bef4811c8d378-Abstract-Conference.html)
- [Gradient Cuff: Detecting Jailbreak Attacks on Large Language Models by Exploring Refusal Loss Landscapes](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e46984e056185b21ddb1e7973c365f14-Abstract-Conference.html)
- [Improved Few-Shot Jailbreaking Can Circumvent Aligned Language Models and Their Defenses](https://proceedings.neurips.cc/paper_files/paper/2024/hash/39a3aa9dfd0280ff8fbad1d330662cac-Abstract-Conference.html)
- [Improved Generation of Adversarial Examples Against Safety-aligned LLMs](https://proceedings.neurips.cc/paper_files/paper/2024/hash/aeae9df8e6bfe7350160bb42965dbd44-Abstract-Conference.html)
- [JailbreakBench: An Open Robustness Benchmark for Jailbreaking Large Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/63092d79154adebd7305dfd498cbff70-Abstract-Datasets_and_Benchmarks_Track.html)
- [Jailbreaking Large Language Models Against Moderation Guardrails via Cipher Characters](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6d56bc83ae9a4fafdce050bb36f04174-Abstract-Conference.html)
- [Many-shot Jailbreaking](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ea456e232efb72d261715e33ce25f208-Abstract-Conference.html)
- [Mission Impossible: A Statistical Perspective on Jailbreaking LLMs](https://proceedings.neurips.cc/paper_files/paper/2024/hash/439bf902de1807088d8b731ca20b0777-Abstract-Conference.html)
- [Refusal in Language Models Is Mediated by a Single Direction](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f545448535dfde4f9786555403ab7c49-Abstract-Conference.html)
- [Representation Noising: A Defence Mechanism Against Harmful Finetuning](https://proceedings.neurips.cc/paper_files/paper/2024/hash/172be8b0b88fc2b4aee74237d43f8c04-Abstract-Conference.html)
- [Robust Prompt Optimization for Defending Language Models Against Jailbreaking Attacks](https://proceedings.neurips.cc/paper_files/paper/2024/hash/46ed503889ab232c21c1162340ee17b2-Abstract-Conference.html)
- [SG-Bench: Evaluating LLM Safety Generalization Across Diverse Tasks and Prompt Types](https://proceedings.neurips.cc/paper_files/paper/2024/hash/de7b99107c53e60257c727dc73daf1d1-Abstract-Datasets_and_Benchmarks_Track.html)
- [Soft Prompt Threats: Attacking Safety Alignment and Unlearning in Open-Source LLMs through the Embedding Space](https://proceedings.neurips.cc/paper_files/paper/2024/hash/10f34ee79b62627b7ebf6279d35ea480-Abstract-Conference.html)
- [T2VSafetyBench: Evaluating the Safety of Text-to-Video Generative Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/74eed5f568354c2e77dd9b018f38a9d4-Abstract-Datasets_and_Benchmarks_Track.html)
- [Tree of Attacks: Jailbreaking Black-Box LLMs Automatically](https://proceedings.neurips.cc/paper_files/paper/2024/hash/70702e8cbb4890b4a467b984ae59828a-Abstract-Conference.html)
- [What Makes and Breaks Safety Fine-tuning? A Mechanistic Study](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a9bef53eb7b0e5950d4f2d9c74a16006-Abstract-Conference.html)
- [When LLM Meets DRL: Advancing Jailbreaking Efficiency via DRL-guided Search](https://proceedings.neurips.cc/paper_files/paper/2024/hash/2f1486343c2c942a617e4f5bb0cc64c8-Abstract-Conference.html)
- [WildGuard: Open One-stop Moderation Tools for Safety Risks, Jailbreaks, and Refusals of LLMs](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0f69b4b96a46f284b726fbd70f74fb3b-Abstract-Datasets_and_Benchmarks_Track.html)
- [WildTeaming at Scale: From In-the-Wild Jailbreaks to (Adversarially) Safer Language Models](https://proceedings.neurips.cc/paper_files/paper/2024/hash/54024fca0cef9911be36319e622cde38-Abstract-Conference.html)

</details>

<details>
<summary><b>2025</b> (33 papers)</summary>

- [Adjacent Words, Divergent Intents: Jailbreaking Large Language Models via Task Concurrency](https://openreview.net/forum?id=GLhLU6y1uK)
- [AdvPrefix: An Objective for Nuanced LLM Jailbreaks](https://openreview.net/forum?id=R0B1z8dQcV)
- [ALMGuard: Safety Shortcuts and Where to Find Them as Guardrails for Audio-Language Models](https://openreview.net/forum?id=pCRm6g0RnA)
- [Analogy-based Multi-Turn Jailbreak against Large Language Models](https://openreview.net/forum?id=RwCaBZ4w5P)
- [Attack via Overfitting: 10-shot Benign Fine-tuning to Jailbreak LLMs](https://openreview.net/forum?id=utvu4PJ0Ct)
- [Best-of-N Jailbreaking](https://openreview.net/forum?id=91l4ZTMpO4)
- [Bits Leaked per Query: Information-Theoretic Bounds for Adversarial Attacks on LLMs](https://openreview.net/forum?id=DwXX8c7xst)
- [C-SafeGen: Certified Safe LLM Generation with Claim-Based Streaming Guardrails](https://openreview.net/forum?id=nOsEyBGk1I)
- [CARES: Comprehensive Evaluation of Safety and Adversarial Robustness in Medical LLMs](https://openreview.net/forum?id=5RykuxC8Jl)
- [Comparison requires valid measurement: Rethinking attack success rate comparisons in AI red teaming](https://openreview.net/forum?id=d7hqAhLvWG)
- [CoP: Agentic Red-teaming for Large Language Models using Composition of Principles](https://openreview.net/forum?id=6zfILEmD3u)
- [GASP: Efficient Black-Box Generation of Adversarial Suffixes for Jailbreaking LLMs](https://openreview.net/forum?id=0fBQAckQK3)
- [JailBound: Jailbreaking Internal Safety Boundaries of Vision-Language Models](https://openreview.net/forum?id=yg1yfaKolw)
- [Jailbreak-AudioBench: In-Depth Evaluation and Analysis of Jailbreak Threats for Large Audio Language Models](https://openreview.net/forum?id=Xf1sUC7Lxs)
- [LARGO: Latent Adversarial Reflection through Gradient Optimization for Jailbreaking LLMs](https://openreview.net/forum?id=dSznm3mQTD)
- [Lifelong Safety Alignment for Language Models](https://openreview.net/forum?id=9YkEcAqiIK)
- [LLMs Encode Harmfulness and Refusal Separately](https://openreview.net/forum?id=zLkpt30ngy)
- [MetaDefense: Defending Fine-tuning based Jailbreak Attack Before and During Generation](https://openreview.net/forum?id=ycMpNwzUAA)
- [On the Robustness of Verbal Confidence of LLMs in Adversarial Attacks](https://openreview.net/forum?id=pAfdjWD9pN)
- [Reasoning as an Adaptive Defense for Safety](https://openreview.net/forum?id=2NLHoWE0eS)
- [Refusal Direction is Universal Across Safety-Aligned Languages](https://openreview.net/forum?id=eWxKpdAdXH)
- [RepGuard: Adaptive Feature Decoupling for Robust Backdoor Defense in Large Language Models](https://openreview.net/forum?id=jv7OHhQ0YP)
- [RSafe: Incentivizing proactive reasoning to build robust and adaptive LLM safeguards](https://openreview.net/forum?id=heJ7NRInjs)
- [Safe + Safe = Unsafe? Exploring How Safe Images Can Be Exploited to Jailbreak Large Vision-Language Models](https://openreview.net/forum?id=jvq8nzOUp8)
- [SAFEPATH: Preventing Harmful Reasoning in Chain-of-Thought via Early Alignment](https://openreview.net/forum?id=vIaNnnQxcl)
- [SafePTR: Token-Level Jailbreak Defense in Multimodal LLMs via Prune-then-Restore Mechanism](https://openreview.net/forum?id=MNSiBGNAvx)
- [Safety Depth in Large Language Models: A Markov Chain Perspective](https://openreview.net/forum?id=tu3P6KSHGN)
- [Short-length Adversarial Training Helps LLMs Defend Long-length Jailbreak Attacks: Theoretical and Empirical Evidence](https://openreview.net/forum?id=8JLpE8YnjD)
- [T2V-OptJail: Discrete Prompt Optimization for Text-to-Video Jailbreak Attacks](https://openreview.net/forum?id=Y0LHrY3x1S)
- [The VLLM Safety Paradox: Dual Ease in Jailbreak Attack and Defense](https://openreview.net/forum?id=gpCleSGCkV)
- [Towards Visualization-of-Thought Jailbreak Attack against Large Visual Language Models](https://openreview.net/forum?id=5P5YgohyBZ)
- [Understanding and Rectifying Safety Perception Distortion in VLMs](https://openreview.net/forum?id=KAMsbarp3w)
- [VERA: Variational Inference Framework for Jailbreaking Large Language Models](https://openreview.net/forum?id=XBD4OjCcIA)

</details>

<details>
<summary><b>2026</b> (21 papers)</summary>

- [Beyond the Prompt: Leveraging Pre-Decoding States for Jailbreak Detection in dLLMs](https://openreview.net/forum?id=cQKisMHGgm)
- [Brute-Force Jailbreaks and Codon-Aware Watermarking for Open-weight DNA Foundation Models](https://openreview.net/forum?id=6JUgH59aJ1)
- [Conceal, Reconstruct, Jailbreak: Exploiting the Reconstruction--Concealment Tradeoff in MLLMs](https://openreview.net/forum?id=eX6nNUyIJW)
- [DualSteer: Dual-Space Steering for Robust Jailbreak Mitigation of Large Vision Language Models](https://openreview.net/forum?id=Mz2OdwaQPw)
- [Few-Shot Truly Benign DPO Attack for Jailbreaking LLMs](https://openreview.net/forum?id=e0AAyKxXc8)
- [Guaranteed Jailbreaking Defense via Disrupt-and-Rectify Smoothing](https://openreview.net/forum?id=e8vk31VuzR)
- [Harmless in Pieces, Harmful in Motion: Detecting Multi-Agent Jailbreaks](https://openreview.net/forum?id=H4BgVHh3ID)
- [JailBound: FOL-Guided Jailbreak Evaluation for Exploring LLM Behavioral Boundaries](https://openreview.net/forum?id=MkFYo6dOiL)
- [Jailbreak susceptibility prediction and mitigation via the behavioral geometry of models](https://openreview.net/forum?id=OVDc1PePIP)
- [JEDI: Real-Time Jailbreak Defense for LLMs via In-Generation Detection and Intervention](https://openreview.net/forum?id=tbFhcVR6Oa)
- [LITMUS: Benchmarking Behavioral Jailbreaks of LLM Agents in Real OS Environments](https://openreview.net/forum?id=iCXoa3VMy0)
- [MaskForge: Structure-Aware Adaptive Attacks for Jailbreaking Diffusion Large Language Models](https://openreview.net/forum?id=2pQJ37HKk3)
- [MJ: Multi-turn LLM Jailbreaking via Decomposed Credit Assignment](https://openreview.net/forum?id=sKNmAJj5Lt)
- [MT-JailBench: A Modular Benchmark for Understanding Multi-Turn Jailbreak Attacks](https://openreview.net/forum?id=1McUwg92V6)
- [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](https://openreview.net/forum?id=fQrMmdCmbG)
- [Steering Externalities: Benign Activation Steering Unintentionally Increases Jailbreak Risk for Large Language Models](https://openreview.net/forum?id=0NZZS2IYP6)
- [Systematic Scaling Analysis of Jailbreak Attacks in Large Language Models](https://openreview.net/forum?id=pIEAacruEN)
- [TraceGuard: Defending Multi-Turn Jailbreak Attacks via Prompt-Response Risk Signal Tracking](https://openreview.net/forum?id=Fa3tAbEDkR)
- [Understanding and Defending VLM Jailbreaks via Jailbreak-Related Representation Shift](https://openreview.net/forum?id=ovIB52cIlw)
- [When Think-with-Image Meets Safety: What Determines Multimodal Jailbreak Robustness?](https://openreview.net/forum?id=IrAuZcQJ25)
- [Why Jailbreaks Succeed in Diffusion Language Models: An Energy Landscape Analysis](https://openreview.net/forum?id=7iH3OSPbuG)

</details>
