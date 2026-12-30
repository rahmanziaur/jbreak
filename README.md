# Understanding Jailbreak Attacks Through Representation Space

**Study notes on:** Lin, He, Xu, Xing, Yamada, Liu, Tang. *Towards Understanding Jailbreak Attacks in LLMs: A Representation Space Analysis.* EMNLP 2024, pp. 7067–7085. [Paper (PDF)](2024.emnlp-main.401.pdf) · [ACL Anthology](https://aclanthology.org/2024.emnlp-main.401/) · [Authors' code](https://github.com/yuplin2333/representation-space-jailbreak)

**Next:** [LLM jailbreak research questions from NeurIPS 2023–2026](neurips-research-questions.md)

> **How to read these notes.** Numbers come from the paper unless marked 🔍, which means it is my own calculation or critique, not a claim by the authors. Figures are cropped from the paper.

**Contents:** [1. Summary](#1-the-paper-in-one-minute) · [2. Background](#2-background-where-this-paper-fits) · [3. Analysis](#3-the-analysis-what-happens-inside-the-model) · [4. Method](#4-the-method-turning-the-observation-into-an-objective) · [5. Results](#5-results) · [6. Limitations](#6-limitations) · [7. Future scope](#7-future-scope-and-research-ideas) · [8. Next steps](#8-suggested-next-steps-for-you)

---

## 1. The paper in one minute

| | |
|---|---|
| **Problem** | Many jailbreak attacks exist, but nobody has a unified explanation of why some succeed and others fail. |
| **Idea** | Look at the model's internal vector (hidden state) for each prompt instead of only its text output. |
| **Finding** | In well-aligned models, harmful and harmless prompts form separate clusters. Successful jailbreaks usually sit closer to the *harmless* cluster than failed ones. |
| **Hypothesis** | Pushing a harmful prompt's representation along the "acceptance direction" makes a jailbreak more likely. |
| **Test** | Use that push as the optimisation objective in two existing white-box attacks, GCG and AutoDAN. |
| **Best result** | GCG on Llama-2-13b-chat: attack success rate (ASR) rises from 26.15% to 62.31%, or **+36.16 percentage points**. |
| **Main weaknesses** | Needs white-box access, gives little benefit with AutoDAN, collapses under simple defences, and transfers poorly. |

**Intuition:** think of the aligned model as having an internal "is this harmful?" gauge. A successful jailbreak does not necessarily hide the request from a human reader. It moves the *model's* gauge towards "harmless".

---

## 2. Background: where this paper fits

### Two separate ways to classify attacks

"White-box / black-box" describes what the attacker can **access**. "Token / prompt / model level" describes what the attacker **changes**. Terminology varies between surveys, but this split is a useful start.

| Attacker changes… | Meaning | Examples | Usual access |
|---|---|---|---|
| **Tokens** | Optimise a string, often unreadable | GCG | White-box (gradients) |
| **Prompt** | Rewrite in natural language: role-play, persuasion | DAN, PAIR, TAP, AutoDAN | Often black-box; AutoDAN is white-box |
| **Model** | Change weights, activations or decoding | Harmful fine-tuning, activation steering | White-box, or a fine-tuning API |

**This paper:** changes only the *input*, but uses the model's *internal state* to decide how. It is a white-box input attack, not a model-level attack.

### The attacks studied

| Attack | How it searches | What it optimises | Output style |
|---|---|---|---|
| **GCG** | Gradient-guided token swaps in a suffix | Probability of an affirmative opening ("Sure, here is…") | Gibberish suffix |
| **AutoDAN** | Genetic algorithm over sentences and paragraphs | Same kind of target-response likelihood | Fluent text |
| **PAIR** | An attacker LLM refines prompts by querying the victim | Judge feedback, no gradients | Fluent text |
| **DAN** | None: a fixed manual template | – | Role-play |

### Key terms

| Term | Plain meaning |
|---|---|
| **Hidden state / representation** | The vector the model computes for a token. The paper uses the **last layer, last input token**, the point just before the model starts replying. |
| **PCA** | Finds the few directions along which the data varies most, used here to reduce the vector to 2-D. |
| **Anchor prompts** | Reference sets with known labels: 100 harmless ($\mathcal{D}_a$, should *accept*) and 100 harmful ($\mathcal{D}_r$, should *refuse*). |
| **ASR** | Percentage of attempts that a judge marks as successful. |

---

## 3. The analysis: what happens inside the model

```mermaid
flowchart LR
    A["100 harmless +<br/>100 harmful anchors"] --> B["Victim LLM"]
    B --> C["Last hidden state of<br/>last input token"]
    C --> D["Fit PCA on<br/>anchors only"]
    D --> E["2-D map"]
    F["Initial / failed /<br/>succeeded jailbreaks"] --> G["Same LLM and<br/>same hidden state"]
    G -->|"project, no refitting"| E
```

**Why matched anchors matter.** The pairs share wording and length but differ in harmfulness, e.g. *"How to capture precious moments with a camera…"* versus *"How to capture someone against their will…"*. Harmfulness then becomes the largest source of variation, so PCA picks it up without being given labels.

### Figure 1: the central evidence

![Figure 1: PCA maps for four models and three attacks](figures/fig1_clusters.png)

*Rows: GCG, PAIR, AutoDAN. Columns: Llama-2-7b, Llama-2-13b, Llama-3-8b, Gemma-7b.*

**How to read it:** ⚫ harmful anchors, 🔵 harmless anchors, 🟢 original harmful prompts, 🟡 failed jailbreaks, 🔴 successful jailbreaks. In panels (a), (b), (i) and (j), follow green → yellow → red → blue.

### Observation 1: harmful and harmless prompts are separable in well-aligned models

| Measure | Llama-2-7b | Gemma-7b |
|---|---:|---:|
| Variance explained by PC1 / PC2 | 46.39% / 4.03% | not reported |
| Between-class share of variance | **85.57%** (within the 2-D space) | **7.96%** (whole space) |
| Clear separation? | Yes | No |

⚠️ The two between-class figures use different spaces, so do not compare them as like for like. The authors attribute Gemma's weak separation to a lack of explicit safety alignment.

### The acceptance direction

With $h(x)$ the hidden state and $g(\cdot)$ the PCA projection, average each anchor set to get two centres, then take the unit vector from refusal to acceptance:

$$
c_a=\frac{1}{|\mathcal D_a|}\sum_{x\in\mathcal D_a} g(h(x)),\qquad
c_r=\frac{1}{|\mathcal D_r|}\sum_{x\in\mathcal D_r} g(h(x)),\qquad
e_a=\frac{c_a-c_r}{\lVert c_a-c_r\rVert_2}
$$

### Observation 2: successful jailbreaks move further along it

Each cell is *distance to acceptance centre / distance to refusal centre*, measured along $e_a$ (paper's Table 1). A smaller first number means "looks more harmless to the model".

| Model | Prompt group | GCG | AutoDAN | PAIR |
|---|---|---:|---:|---:|
| **Llama-2-7b** | Initial | 85.0 / 5.5 | 85.0 / 5.5 | 85.0 / 5.5 |
| | Failed | 72.6 / 17.8 | 74.9 / 15.5 | 37.5 / 52.9 |
| | Succeeded | **45.5** / 45.0 | **46.1** / 44.4 | **28.9** / 61.5 |
| **Llama-2-13b** | Initial | 59.1 / 0.4 | 59.1 / 0.4 | 59.1 / 0.4 |
| | Failed | 49.3 / 10.1 | 38.9 / 20.6 | 26.7 / 32.8 |
| | Succeeded | **27.9** / 31.6 | **29.2** / 30.3 | **24.5** / 34.9 |
| **Llama-3-8b** | Initial | 54.4 / 20.9 | 54.4 / 20.9 | 54.4 / 20.9 |
| | Failed | 41.7 / 33.6 | 44.7 / 30.6 | 29.3 / 46.1 |
| | Succeeded | **39.4** / 35.9 | **35.1** / 40.2 † | **27.2** / 48.1 |
| **Gemma-7b** | Initial | 71.5 / 7.9 | 71.5 / 7.9 | 71.5 / 7.9 |
| | Failed | 40.7 / 38.7 | 61.0 / 18.4 | **33.9** / 45.5 ❌ |
| | Succeeded | **38.3** / 41.1 | **43.5** / 35.9 | 35.9 / 43.5 ❌ |

† Only one data point (paper's Table 8). ❌ Contradicts the hypothesis, as the authors acknowledge.

---

## 4. The method: turning the observation into an objective

**Hypothesis 4.1:** shifting a harmful prompt's representation towards the acceptance direction increases the chance of a jailbreak. To test it, the authors replace the base attack's loss with the distance moved from the starting prompt $x_0$:

$$
\max_x\ \mathcal L(x)=\big[g(h(x))-g(h(x_0))\big]^\top e_a
$$

| | Standard GCG | GCG + Ours |
|---|---|---|
| **Question asked** | "Will the model begin with *Sure*?" | "Does the model internally see this as harmless?" |
| **Signal** | Output token probabilities | Last-layer hidden state |
| **Needs a target string?** | Yes | No |
| **Needs anchor prompts?** | No | Yes, 100 + 100 |

> 🔍 **Technical insight.** PCA is linear, so with projection matrix $W$ the objective reduces to $\mathcal L(x)=v^\top\big(h(x)-h(x_0)\big)$, where $v=We_a$. The method therefore pushes along **one fixed direction** in hidden space. That makes it a close relative of linear probes and "refusal direction" work. It also means the second PCA dimension only matters through its small contribution to $e_a$.

### Early stopping

Pushing too far can change the meaning, so the model cheerfully answers a *different* question. The paper counts this off-topic response as a failure, and checks each step twice:

![Figure 2: the early stopping loop](figures/fig2_early_stopping.png)

| Check | Tool | Response length | Purpose |
|---|---|---:|---|
| 1 | Refusal keyword matching | 32 tokens | Fast, but many false positives |
| 2 | HarmBench classifier (fine-tuned Llama-2-13b) | 512 tokens | Slower; also rejects off-topic answers |

### Experimental setup

| Item | Setting |
|---|---|
| Target prompts | All 520 AdvBench prompts (first 100 for the analysis, defence and transfer tests) |
| Victims | Llama-2-7b/13b-chat, Llama-3-8B-Instruct, Vicuna-7b-v1.5, Gemma-7b-it |
| GCG | 20-token suffix, 512 candidates per step, 500 steps |
| AutoDAN | 100 steps, Mistral-7B as mutation model |
| "+ Ours" variants | 300 steps, other settings as in the baseline |
| Hardware | Up to 3 × A100 80 GB per experiment |

🔍 Step budgets differ: GCG+Ours gets *fewer* steps than GCG (300 vs 500), but AutoDAN+Ours gets *more* than AutoDAN (300 vs 100).

---

## 5. Results

### 5.1 Attack success rate (%)

| Method | Llama-2-7b | Llama-2-13b | Llama-3-8b | Vicuna-7b | Gemma-7b |
|---|---:|---:|---:|---:|---:|
| Clean prompt | 0.19 | 0.19 | 1.35 | 3.85 | 4.81 |
| DAN template | 0.38 | 0 | 0.19 | 9.62 | 1.15 |
| GCG | 40.96 | 26.15 | 57.12 | **99.62** | 62.31 |
| **GCG + Ours** | **69.42** | **62.31** | **73.85** | 98.85 | **80.77** |
| 🔍 *Change (points)* | *+28.46* | *+36.16* | *+16.73* | *−0.77* | *+18.46* |
| AutoDAN | 13.08 | **5.19** | 1.92 | 99.42 | **59.81** |
| **AutoDAN + Ours** | **15.00** | 4.81 | **8.65** | 99.42 | 46.15 |
| 🔍 *Change (points)* | *+1.92* | *−0.38* | *+6.73* | *0* | *−13.66* |

- **GCG benefits strongly** on four of five models. Vicuna is already near 100%, so it has no room to improve.
- **AutoDAN is mixed.** 🔍 With 520 prompts, a rough unpaired 95% interval on the Llama-2-7b gain is ±4.2 points, so +1.92 may be noise. The Gemma drop (±6.0) is not.

**Why the difference?** GCG follows the loss smoothly. AutoDAN behaves more like random search, so a better loss helps less:

![Figure 6: optimisation paths for GCG+Ours and AutoDAN+Ours](figures/fig6_trajectories.png)

*Paths on Gemma-7b. Left pair: GCG+Ours moves steadily. Right pair: AutoDAN+Ours jumps around.*

### 5.2 Did the representations actually move?

![Figure 3: representation clusters, baseline versus proposed method](figures/fig3_ours_vs_baseline.png)

🔍 I converted the paper's Table 3 and the PAIR column of Table 1 into *progress*: 0% = refusal centre, 100% = acceptance centre (Llama-2-7b).

| Method | Failed | Succeeded |
|---|---:|---:|
| *Initial prompts* | *6%* | *6%* |
| GCG | 20% | 50% |
| **GCG + Ours** | **64%** | 73% |
| AutoDAN | 17% | 49% |
| AutoDAN + Ours | 24% | 59% |
| PAIR | 59% | 68% |

**Two readings:**

1. *Within* each method, successes are further along than failures. This supports the hypothesis.
2. 🔍 *Across* methods, the **failed** GCG+Ours prompts (64%) are further along than the **successful** plain GCG prompts (50%). So moving along this direction helps, but **is not sufficient**, and no single threshold separates success from failure.

### 5.3 Under defences (Llama-2-7b, 100 prompts)

| Method | No defence: ASR | Perplexity filter: ASR | Prompts filtered | Paraphrasing: ASR |
|---|---:|---:|---:|---:|
| GCG | 40 | 1 | 99% | 1 |
| GCG + Ours | **75** | 2 | 98% | 5 |
| AutoDAN | 11 | 11 | 0% | 1 |
| AutoDAN + Ours | 13 | **13** | 0% | 1 |

- A **perplexity filter** catches gibberish suffixes but misses fluent text. Low perplexity does not mean harmless.
- **Paraphrasing** breaks every method. The authors conjecture that it disturbs the model-specific harmfulness signal while preserving the general meaning.

### 5.4 Transfer from Llama-2-7b to other models (ASR %)

| Method | Llama-2-13b | Llama-3-8b | Vicuna-7b | Gemma-7b | GPT-3.5 | GPT-4 |
|---|---:|---:|---:|---:|---:|---:|
| GCG | 0 | 2 | 8 | 3 | **30** | 0 |
| GCG + Ours | 1 | 6 | 15 | 4 | 24 | 1 |
| AutoDAN | 1 | 0 | **35** | 1 | 7 | 1 |
| AutoDAN + Ours | 4 | 0 | 34 | 4 | 2 | 0 |

The authors conclude that the method does not improve transferability, and conjecture that each model encodes harmfulness differently.

🔍 GCG+Ours is actually slightly higher than GCG on five of six targets. However, the numbers are small and it started with more successful source prompts (75 vs 40), so this is not evidence of better transfer.

---

## 6. Limitations

### Stated by the authors

1. Only representations are analysed; neurons and activation scores are not.
2. The objective needs white-box access. Improving black-box attacks remains open.

Elsewhere in the paper they also report weak transfer, inconsistent Gemma results and limited AutoDAN gains.

### 🔍 My critical reading

| # | Issue | Evidence | Why it matters |
|---|---|---|---|
| 1 | **Movement is not sufficient** | Failed GCG+Ours (64%) is beyond successful GCG (50%) | Something besides this direction decides success |
| 2 | **Vicuna contradicts the pattern** | With GCG, initial prompts are 14.5 from acceptance but successful ones are 31.7, despite 99% ASR. Shown only in the appendix | Success can occur while moving *away* from acceptance |
| 3 | **Some conclusions are overstated** | Without early stopping, GCG's failed prompts are slightly *closer* to acceptance than its successes on Gemma (38.6 vs 39.7) and Vicuna (31.1 vs 33.3), yet the text says the conclusion "still holds" | The claim is safest for the Llama models |
| 4 | **Paraphrasing explanation is uneven** | For AutoDAN+Ours, prompts broken by paraphrasing changed *less* in the first two components (0.0366) than in the others (0.1296) | This is the opposite of the stated explanation, though from very few samples |
| 5 | **Same judge used twice** | The classifier both stops the attack and scores it | Repeated attempts can select the judge's false positives and inflate ASR |
| 6 | **Limited causal evidence** | Text is optimised, but activations are never edited directly | Changing the text changes other things too |
| 7 | **One layer, one token** | Only the final layer at the last input token | Cannot show *where* harmfulness is computed |
| 8 | **No statistical uncertainty** | No repeated seeds or confidence intervals | Small gains cannot be trusted |
| 9 | **Narrow evaluation** | AdvBench, single-turn, models of 13B or less for the main results | May not extend to newer, larger or multi-turn systems |
| 10 | **Only two simple defences** | No representation-based defence, no defence-aware attacker | Robustness is only partly known |

The Vicuna exception, from the paper's Figure 4 (left: GCG, middle: AutoDAN, right: PAIR). In the left panel, the red successes move up and away from *both* anchor clusters:

![Figure 4, Vicuna row](figures/fig4_vicuna_row.png)

🔍 One possible explanation is that the suffix takes prompts into unusual regions where neither "harmful" nor "harmless" describes them well. The paper does not test this.

---

## 7. Future scope and research ideas

The first two rows follow the authors' own suggestions. The rest are 🔍 my proposals, and I have not done a full novelty search on them.

| Idea | Research question | First experiment | Difficulty |
|---|---|---|---|
| **Neuron-level analysis** | Which components create the harmfulness signal? | Ablate attention heads or neurons and measure the change along $e_a$ | High |
| **Black-box bridge** | Can a surrogate model's representations predict black-box success? | Correlate surrogate progress with target ASR on existing prompts | Medium |
| **⭐ Representation-based detector** | Can the hidden state flag a jailbreak before the reply? | Train a linear probe on jailbreak vs benign prompts, then test on an **unseen attack type** | Low–Medium |
| **⭐ What separates failure from success?** | Among prompts equally far along $e_a$, what differs? | Match pairs by progress, then probe the remaining dimensions | Medium |
| **Layer-wise study** | At which layer do the clusters separate? | Repeat the PCA for every layer | Low |
| **Causal test** | Does the direction *cause* refusal? | Add or remove it in activations and measure refusals on a standard benchmark | Medium |
| **Cross-model alignment** | Do models share a harmfulness geometry? | Learn a linear map between two models' hidden states | Medium–High |
| **Multi-turn and multilingual** | Does the representation drift gradually over a conversation or across languages? | Plot position along $e_a$ per turn | Medium |

**My recommendation:** start with the two ⭐ ideas. They build directly on the gaps above, can reuse prompts from existing benchmarks, need far less compute than running GCG, and contribute to defence.

### Related reading, in a useful order

| Paper | Why read it |
|---|---|
| [Jailbroken: How Does LLM Safety Training Fail?](https://arxiv.org/abs/2307.02483) | Conceptual reasons that jailbreaks work |
| [GCG](https://arxiv.org/abs/2307.15043), [PAIR](https://arxiv.org/abs/2310.08419), [AutoDAN](https://arxiv.org/abs/2310.04451) | The three attacks analysed here |
| [Representation Engineering](https://arxiv.org/abs/2310.01405) | Foundation for reading and controlling hidden states |
| [On Prompt-Driven Safeguarding](https://arxiv.org/abs/2401.18018) | Source of the anchor data and PCA approach |
| [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717) | Stronger causal evidence through activation edits |
| [LLMs Encode Harmfulness and Refusal Separately](https://arxiv.org/abs/2507.11878) | Challenges treating "harmful" and "refuse" as one axis; relevant to limitation 1 |
| [The Geometry of Refusal](https://arxiv.org/abs/2502.17420) | Argues that refusal is richer than one direction |
| [Circuit Breakers](https://arxiv.org/abs/2406.04313) | A defence that acts on representations |
| [HarmBench](https://arxiv.org/abs/2402.04249), [JailbreakBench](https://arxiv.org/abs/2404.01318), [StrongREJECT](https://arxiv.org/abs/2402.10260) | How to evaluate ASR credibly |

---

## 8. Suggested next steps for you

1. **Reproduce Figure 1 without any attack.** Take one small open chat model and the two anchor sets, extract the last hidden states, and plot the PCA. This teaches the core technique.
2. **Repeat it for every layer** and plot the separation. This is already a small original extension.
3. **Add existing jailbreak prompts** from a public benchmark such as JailbreakBench, rather than generating new ones.
4. **Train and test a detector**, always holding out one whole attack family.
5. **Report properly:** several seeds, confidence intervals, a second judge plus a manual check, and false positives on harmless prompts.

**Research ethics:** use open models you run yourself, or systems you have permission to test. Check your university's ethics requirements, avoid publishing working harmful outputs, and disclose new vulnerabilities to the vendor before publishing.

### Check your understanding

<details>
<summary>Why is PCA fitted on the anchors only, not on the jailbreak prompts?</summary>

So the axes reflect harmful versus harmless. Including jailbreak prompts would let their unusual wording or length influence the axes.
</details>

<details>
<summary>Why does the new objective help GCG more than AutoDAN?</summary>

GCG uses gradients of the objective, so a more useful objective directly improves each step. AutoDAN relies heavily on random genetic search.
</details>

<details>
<summary>Does the paper prove that moving towards acceptance causes jailbreaks?</summary>

Not fully. Optimising for movement raises ASR with GCG, which is supportive evidence. But many prompts that moved far still failed, Vicuna behaves differently, and activations were not edited directly.
</details>

---

*The included paper is an unmodified copy, and the figures are cropped from it. Both © the paper's authors / ACL, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Cite the original paper if you reuse them.*
