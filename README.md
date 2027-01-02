<div align="center">

# Awesome Weight-Space Programming [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Language models that read, edit and write the weights of other neural networks directly, without gradient descent.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-weight-space-programming?color=green)](https://github.com/SajjadPSavoji/awesome-weight-space-programming/commits/main)
![Entries](https://img.shields.io/badge/entries-891-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

*Weight-space programming* was named in the MIT CSAIL report [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) (2026-11-02). A general LLM is given another network's weights, sometimes with code and a budget of forward passes, and changes the numbers to explain, repair or build behavior. This list tracks the papers, code, benchmarks and critiques that follow, grouped by the kind of network being programmed. The [Foundations](#-foundations-weight-programming-before-wsp) section traces the eighty years of earlier work, from McCulloch and Pitts (1943) to 2025, that read, edited or wrote weights under other names. It is rebuilt from [`data/entries.json`](data/entries.json).

## 🔥 Recently Added

- **2027-01-02** · [A Systematic Study into Weight-Space Programming](https://github.com/Jiawen-Dai/Systematic-Study-WSP) (Benchmarks and Evaluations)
- **2027-01-01** · [LoWSP: Localized Weight-Space Programming for Mitigating Hallucination in Video Large Language Models](https://github.com/khawar-islam/LoWSP) (Repairing behavior)
- **2027-01-01** · [AR-works/weight-space-programming](https://github.com/AR-works/weight-space-programming) (Benchmarks and Evaluations)
- **2027-01-01** · [Neural Space Programming: Compiling Natural Language into Biological Neural System](https://arxiv.org/abs/2612.50985) (Writing networks from scratch)
- **2027-01-01** · [WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems](https://arxiv.org/abs/2612.50459) (Recommender Systems)
- **2027-01-01** · [anirudhparameswaran/spatial_wsp](https://github.com/anirudhparameswaran/spatial_wsp) (Repairing behavior)
- **2027-01-01** · [Twig](https://github.com/k-oconnor/Twig) (Tools, Harnesses and Agent Skills)
- **2026-12-31** · [Vorpal: Weight-Space Programmed Causal LLMs compiled analytically with zero training](https://github.com/ninachaubal/vorpal) (Writing networks from scratch)
- **2026-12-31** · [A Systematic Study into Weight-Space Programming](https://arxiv.org/abs/2612.48142) (Analyses and Critiques)
- **2026-12-31** · [One Inference, Two Uses: When LLM-Based Bias Repair in Federated Learning Leaks Client Label Distributions](https://arxiv.org/abs/2612.47906) (Reading and predicting from weights)
- **2026-12-31** · [Open Weight Harness](https://github.com/Akasxh/open-weight-harness) (Tools, Harnesses and Agent Skills)
- **2026-12-31** · [Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data](https://arxiv.org/abs/2612.26234) (Analyses and Critiques)

## 🧭 Milestones

| Date | Milestone | Who | Work |
|:--|:--|:--|:--|
| 2026-11-02 | Term coined | MIT CSAIL | [Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/) |
| 2026-11-04 | First robot policies | Lingxiao Guo, Angchen Xie | [Astra weight edits on a VLA, a world action model and humanoid control](https://x.com/Lingxiao234/status/2118048171649806424) |
| 2026-11-05 | First Claude edit of a robot policy | Shanghai Innovation Institute, SJTU, HKU | [Opus 5.5 makes π0.5 move faster and smoother by editing its weights](https://cuzyoung.github.io/robotics-weight-editing/en/) |

## Contents

- [🌟 The Original Report](#-the-original-report) (1)
- [💬 Language Models](#-language-models) (102)
  - [Repairing behavior](#repairing-behavior) (71)
  - [Reading and predicting from weights](#reading-and-predicting-from-weights) (4)
  - [Writing networks from scratch](#writing-networks-from-scratch) (20)
  - [Implanting behavior (backdoors)](#implanting-behavior-backdoors) (6)
  - [Compressing models (pruning)](#compressing-models-pruning) (1)
- [🦾 Robotics and Control](#-robotics-and-control) (35)
  - [Vision-language-action models](#vision-language-action-models) (11)
  - [Humanoids and locomotion](#humanoids-and-locomotion) (2)
  - [RL control policies](#rl-control-policies) (19)
  - [Autonomous driving](#autonomous-driving) (2)
- [🧩 Other Domains](#-other-domains) (64)
  - [Classical NLP models](#classical-nlp-models) (4)
  - [Wearable activity recognition](#wearable-activity-recognition) (2)
- [🎮 Games](#-games) (16)
- [🧪 Quantum Circuits](#-quantum-circuits) (3)
- [🧪 Diffusion and Generative Media Models](#-diffusion-and-generative-media-models) (3)
- [🧪 Audio and Speech Models](#-audio-and-speech-models) (3)
- [🧪 Other Curated Lists](#-other-curated-lists) (6)
- [🧪 Medical Imaging](#-medical-imaging) (3)
- [🧪 Scientific Models](#-scientific-models) (11)
- [🧪 Vision and Image Restoration](#-vision-and-image-restoration) (1)
- [🧪 Recommender Systems](#-recommender-systems) (1)
- [📊 Benchmarks and Evaluations](#-benchmarks-and-evaluations) (31)
- [🛠️ Tools, Harnesses and Agent Skills](#-tools-harnesses-and-agent-skills) (36)
- [🔍 Analyses and Critiques](#-analyses-and-critiques) (82)
- [📜 Foundations: Weight Programming Before WSP](#-foundations-weight-programming-before-wsp) (197)
  - [Hand-set and compiled weights](#hand-set-and-compiled-weights) (20)
  - [Rule insertion and extraction](#rule-insertion-and-extraction) (12)
  - [Weight surgery and pruning](#weight-surgery-and-pruning) (15)
  - [Fast weights and self-modifying networks](#fast-weights-and-self-modifying-networks) (11)
  - [Neuroevolution and gradient-free weight search](#neuroevolution-and-gradient-free-weight-search) (12)
  - [Hypernetworks and weight generation](#hypernetworks-and-weight-generation) (12)
  - [Model editing](#model-editing) (15)
  - [Weight arithmetic and merging](#weight-arithmetic-and-merging) (13)
  - [Weight-space learning](#weight-space-learning) (13)
  - [Mechanistic interpretability that reads weights](#mechanistic-interpretability-that-reads-weights) (13)
  - [Activation steering](#activation-steering) (4)
  - [Automated interpretability agents](#automated-interpretability-agents) (11)
  - [Language-to-weights and LLM program search](#language-to-weights-and-llm-program-search) (12)
  - [Weight-level security and safety](#weight-level-security-and-safety) (12)
  - [Policy surgery, control and robot policies](#policy-surgery-control-and-robot-policies) (22)
- [📖 Surveys and Reviews](#-surveys-and-reviews) (296)
  - [Model and knowledge editing](#model-and-knowledge-editing) (24)
  - [Model merging and weight arithmetic](#model-merging-and-weight-arithmetic) (13)
  - [Steering, representation engineering and unlearning](#steering-representation-engineering-and-unlearning) (30)
  - [Interpretability](#interpretability) (62)
  - [Rule extraction and neural-symbolic integration](#rule-extraction-and-neural-symbolic-integration) (30)
  - [Weight-space learning, parameter generation and hypernetworks](#weight-space-learning-parameter-generation-and-hypernetworks) (8)
  - [Meta-learning, learned optimizers and fast weights](#meta-learning-learned-optimizers-and-fast-weights) (14)
  - [Neuroevolution and gradient-free search](#neuroevolution-and-gradient-free-search) (17)
  - [Pruning and compression](#pruning-and-compression) (20)
  - [Backdoors and weight-level attacks](#backdoors-and-weight-level-attacks) (30)
  - [LLMs as optimizers and self-improving agents](#llms-as-optimizers-and-self-improving-agents) (32)
  - [Verification and policy reuse](#verification-and-policy-reuse) (15)
  - [Weight-space programming](#weight-space-programming) (1)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🌟 The Original Report

*Where the term comes from.*

<details>
<summary><b>1 entry</b></summary>

- **[Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/)**  
  MIT CSAIL · *Blog report* · 2026-11-02 · `💻 code / results`  
  [[Post](https://rikiyat.github.io/blog/weight-space-programming/)] [[Thread](https://x.com/rikiyatakehi/status/2117313742891327994)] [[Code](https://github.com/RikiyaT/lm_understand-logs)] ![GitHub stars](https://img.shields.io/github/stars/RikiyaT/lm_understand-logs?style=social)  
  GPT-6 Astra names what networks were trained on from their weights alone, repairs a stuck Kinetix car policy (0% to 100%, 3.5% of weights, one reply, no tools), writes MinAtar and 9x9 Go networks from zero, and lifts Qwen3.5-0.8B on MATH-500 from 7.9% to 48.1% by removing a loop direction (0.016% of weights). Edits removed a blocker; they did not add a missing ability (Gemma 3 270M: no gain).

</details>

## 💬 Language Models

*Reading, repairing and writing the weights of language models.*

<a id="repairing-behavior"></a>

<details>
<summary><b>Repairing behavior (71)</b></summary>

- **[LoWSP: Localized Weight-Space Programming for Mitigating Hallucination in Video Large Language Models](https://github.com/khawar-islam/LoWSP)**  
  Computer Vision Research Lab, The University of Melbourne · *GitHub* · 2027-01-01 · `💻 code / results`  
  [[Code](https://github.com/khawar-islam/LoWSP)] ![GitHub stars](https://img.shields.io/github/stars/khawar-islam/LoWSP?style=social)  
  A PCA probe finds a hallucination direction, output matrices are scored along it, and an LLM programmer edits only 8 of 48 matrices without gradient training. On Qwen3.5-0.8B VideoHallucer, balanced accuracy goes from 63.6 (original) and 67.9 (unlocalized WSP) to 71.2. Averages of three runs.

- **[anirudhparameswaran/spatial_wsp](https://github.com/anirudhparameswaran/spatial_wsp)**  
  TU Dortmund University; University of Rostock · *GitHub* · 2026-12-31 · `💻 code / results`  
  [[Code](https://github.com/anirudhparameswaran/spatial_wsp)] [[Project](https://anirudhparameswaran.github.io/projects/spatial-wsp.html)] ![GitHub stars](https://img.shields.io/github/stars/anirudhparameswaran/spatial_wsp?style=social)  
  GPT-6.2 Sol edits Gemma 3 270M weights without gradients, changing 6,382 of 268 million, to improve placement of shapes on a 24×24 canvas. On 360 unseen pilot prompts, correct outputs rise from 49 (14%) to 134 (37%). One run. Compared with a LoRA-trained child and activation patching.

- **[The 13th Floor Test](https://github.com/sevastopaul2047/floor-13)**  
  sevastopaul2047 · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/sevastopaul2047/floor-13)] ![GitHub stars](https://img.shields.io/github/stars/sevastopaul2047/floor-13?style=social)  
  Qwen2.5-Coder-7B-Instruct writes numerical instructions, and a NumPy solver turns them into a patch to one output row of Pythia-70M. The goal is to skip 13 on floor lists only. One edit fixed 8 of 9 floor lists but broke 6 of 9 ordinary lists. The other two editor runs changed no test answer.

- **[Self-Editing of Small Open-Weight Language Models with Trial Forward Passes](https://arxiv.org/abs/2612.45929)**  
  Navapat Nananukul, Mayank Kejriwal · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45929)]  
  Proposes HindsightEdit, which tells the editing model why earlier edits failed, and ForesightEdit, which lets the editor try candidate editing programs on itself with real forward passes before applying a change. Over four classification tasks, ForesightEdit raises Qwen3.5-4B and 9B accuracy by 12 to 13 points on average, HindsightEdit by 6 to 8, against 4 to 7 for the plain RSI loop.

- **[Forget as if Never Learned: LLM Unlearning by Agentic Weight Programming](https://arxiv.org/abs/2612.44693)**  
  Huazhong University of Science and Technology · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44693)]  
  Treats unlearning as a causal question and proves limits of training objectives. Astra, an LLM agent given each fact's target in words, edits weights with its own code without gradient training. On reworded TOFU answers its losses correlate with the retrained model at 0.88 on 1B and 0.86 on 3B; no trained method exceeds 0.68.

- **[System One Decision Models for Weight-Space Programming](https://github.com/SSB-Coder/DWSP)**  
  Shashank S Bhat · *GitHub* · 2026-12-25 · `💻 code / results`  
  [[Code](https://github.com/SSB-Coder/DWSP)] ![GitHub stars](https://img.shields.io/github/stars/SSB-Coder/DWSP?style=social)  
  A controller built from d1-Omni-600M chose the layer, channel groups and edit strength for reversible edits to Qwen3.5-2B-Base. A fixed executor computed updates from Qwen gradients. On CounterFact, the pretrained head had 726/4,000 strict successes and the random-start head 652/4,000. The paired difference was +1.85 points (95% interval −1.17 to +5.02).

- **[devesh2003/weight-bourne](https://github.com/devesh2003/weight-bourne)**  
  devesh2003 · *GitHub* · 2026-12-23 · `💻 code / results`  
  [[Code](https://github.com/devesh2003/weight-bourne)] ![GitHub stars](https://img.shields.io/github/stars/devesh2003/weight-bourne?style=social)  
  Fine-tunes Qwen4-35B-A3B on WeightSmith repair transcripts, then applies RL, and scores it on WeightBench (42 tasks) and 84 unseen planted faults. SFT v3 scores 0.325, against 0.255 for the base model and 0.535 for published Claude Opus 5.5. The base model with thinking on repairs 21 of 84 faults.

- **[Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214)**  
  Nikolai Bolik, Artur Andrzejak · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36214)]  
  Agents edit weights in a gradient-free sandbox to change next-token predictions in Pythia-14M and insert counterfactual facts into GPT-2 XL. Agents largely fall back on editing methods recalled from parametric knowledge rather than deriving new constructions. The most novel constructions were consolidated into a general method that reduces collateral change at ROME's efficacy.

- **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479)**  
  Shenxi Wu, Zihe Ji, Xuansheng Wu, Guanting Dong, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35479)]  
  Framework for recursive self-improvement in which one model solves a task, improves the solver, and improves the improver. The editor that best repairs the solver rewrites its own weights. With Qwen3.8-27B over three generations, mean repair scores on MATH-Hard and BBH rise 56.8% on the selection panel and 8.3% with fresh sampling seeds.

- **[Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187)**  
  John T. Halloran · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35187)] [[Code](https://github.com/johnhalloran321/sand-steer)] ![GitHub stars](https://img.shields.io/github/stars/johnhalloran321/sand-steer?style=social)  
  Evaluates 42 weight-space programming configurations (steering vectors and weight edits) for moving reasoning accuracy into the non-thinking mode of hybrid models; none closes the gap (Qwen3-1.7B on GSM8K: best +2 points vs 8 for reasoning). Introduces SAND, a training-free decoder that reasons only when two drafts disagree, closing 87-104% of the gap with up to 41% fewer tokens.

- **[ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829)**  
  Erenkai Zhu, Yang Li, Xiaoxing Wang, Zehao Lin, et al. · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32829)]  
  Framework for repairing LLM failure modes via weight edits: pre-edit checks, compiling each fix into a self-gated MLP neuron, and code-enforced acceptance and disk checks. Across 11 dense models (0.8B-31B), 13 final checkpoints each fix 2-4 behaviors via 2-13 neurons (<=0.0025% of weights); all pass acceptance.

- **[From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift](https://arxiv.org/abs/2612.31817)**  
  Soheyl Massoudi, Nathan Corecco, Grégory Duthé, Mark Fuge · *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31817)] [[Code](https://github.com/SoheylM/ccf-lora)] ![GitHub stars](https://img.shields.io/github/stars/SoheylM/ccf-lora?style=social)  
  Evaluates autonomous gradient-free weight-editing agents on 4B-27B LLMs for programmatic CAD generation. Agents correct LoRA fine-tuning drift but do not bootstrap new CAD skills. Their shared operator is formalized as Contrastive Covariance Filtering (CCF). On safety, CCF restores HEx-PHI alignment from 46.7% to 95.3%.

- **[A more stable read-only agent: weight edit, system prompt and harness](https://github.com/Nicolepcx/read_only_agent_weight_space_programming)**  
  Nicolepcx · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/Nicolepcx/read_only_agent_weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/Nicolepcx/read_only_agent_weight_space_programming?style=social)  
  Tests whether a small weight edit keeps a read-only customer-support agent (LangGraph) to its role better than the system prompt alone. Models are Qwen3.5-4B and gemma-4-E4B-it. It measures attempted forbidden calls, which a policy guard blocks, with and without the edit, prompt and harness. Includes code, edits, attack episodes and run records.

- **[Weight Space Lab](https://github.com/yusufcakmak/weight-space-lab)**  
  Yusuf Çakmak · *GitHub* · 2026-12-14 · `💻 code / results`  
  [[Code](https://github.com/yusufcakmak/weight-space-lab)] [[Project](https://yusufcakmak.github.io/weight-space-lab/)] ![GitHub stars](https://img.shields.io/github/stars/yusufcakmak/weight-space-lab?style=social)  
  Independent experiments on reversible weight edits, activation steering and predicting edit side effects in language models. Span52 on Qwen3-8B: 99 of 104 target questions correct, and the external selector left all 52 controls untouched. A dictionary given the same selections also scored 104 of 104. Removing the Atlas Margin edit restored the original tokens on all 144 prompts.

- **[vasanthsreeram/weight-space-lfm](https://github.com/vasanthsreeram/weight-space-lfm)**  
  vasanthsreeram · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/vasanthsreeram/weight-space-lfm)] ![GitHub stars](https://img.shields.io/github/stars/vasanthsreeram/weight-space-lfm?style=social)  
  Gradient-free weight edits on LiquidAI/LFM2.5-8B-A1B, replicating the Weight-Space Programming Experiment 8 method. Editing 0.0046% of weights raises held-out accuracy by 5.83pp (+13.33pp IFEval, +6.67pp GSM8K); overall accuracy is 67.50% against 61.67% for the base. A random-edit control scores 60.83%.

- **[promptadvisers/weight-space-programming-arena](https://github.com/promptadvisers/weight-space-programming-arena)**  
  Mark Kashef, Prompt Advisers · *GitHub* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/promptadvisers/weight-space-programming-arena)] ![GitHub stars](https://img.shields.io/github/stars/promptadvisers/weight-space-programming-arena?style=social)  
  Three frontier AIs hand-write weight edits to Qwen3-1.7B (1,720,574,976 weights) with no training and no system prompt. Round 1 removes chatbot-style habits. Round 2 targets single-word parity answers. Edits are graded on sealed held-out sets against the unedited model. Round 1 edits touch 236,210 and 26,590 weights.

- **[Weight-space experiments on a MacBook](https://github.com/swmeyer1979/weight-space-programming)**  
  swmeyer1979 · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/swmeyer1979/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/swmeyer1979/weight-space-programming?style=social)  
  Scales a self-doubt direction inside FFN down-projection weights of Qwen3.5-0.8B (0.016% of weights); at frozen gain ×-5, held-out GSM8K accuracy rises from 13 to 51 of 100 (McNemar p = 7e-11). Also hand-writes all 14,086 weights of a MinAtar Breakout policy: mean return 507.0 vs 5.77 for a small PPO baseline.

- **[Fixing LFM3-1.7B's thinking-off replies by editing two neurons](https://github.com/zliwow/lfm3-thinkoff-fix)**  
  zliwow · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/zliwow/lfm3-thinkoff-fix)] [[Model](https://huggingface.co/Zikhoo/LFM3-1.7B-thinkoff-fix)] ![GitHub stars](https://img.shields.io/github/stars/zliwow/lfm3-thinkoff-fix?style=social)  
  Rewrites two last-layer MLP neurons (12,278 of 1.73B weights) of LFM3-1.7B with no gradient training, to fix thinking-off replies. On MBPP test, pass@1 rose from 34.9% to 57.9%. Against the tag-blocking baseline it was 44.3% vs 58.1%. GSM8K was 83.5% vs 83.7%. A do-nothing edit served as control.

- **[Agentic Weight-Space Programming with Local LLMs](https://github.com/yt-repos/local-wsp-experiments)**  
  yt-repos · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/yt-repos/local-wsp-experiments)] ![GitHub stars](https://img.shields.io/github/stars/yt-repos/local-wsp-experiments?style=social)  
  A local agent (Qwen3.8-Flash-Next IQ3_XXS via OpenCode) found a single embedding-row edit (1,021 components) in IBM Granite 4.0 350M, without gradient training. On the holdout, unneeded tool calls fell from 53 to 6 per 100 in BF16, with required-call passes unchanged at 95. Q8_0 kept the reduction but missed thresholds; Q4_K_M transfer failed.

- **[GokhanCalkap/weightwright](https://github.com/GokhanCalkap/weightwright)**  
  GokhanCalkap · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/GokhanCalkap/weightwright)] [[Model](https://huggingface.co/GokhanCalkap/Llama-3.2-3B-Instruct-math-fable-repaired)] ![GitHub stars](https://img.shields.io/github/stars/GokhanCalkap/weightwright?style=social)  
  Toolkit in which an LLM editor compares a fine-tune with its base and picks training-free weight edits. On Llama-3.2-3B-Instruct and its MergeBench math fine-tune, a pre-registered held-out test kept the fine-tune's gain and recovered 94% of its instruction-following damage, a better balance than plain WiSE-FT merges. It also has merge tools, an evaluation suite and verifiable run logs.

- **[Qwen3.5 4B → 0.8B: Weight-Space Factual Knowledge Transfer](https://github.com/groxaxo/qwen35-weight-space-knowledge-transfer)**  
  groxaxo · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/groxaxo/qwen35-weight-space-knowledge-transfer)] ![GitHub stars](https://img.shields.io/github/stars/groxaxo/qwen35-weight-space-knowledge-transfer?style=social)  
  Adapts Weight-Space Programming to write 18 selected facts into Qwen3.5-0.8B with sparse MLP weight patches built from student-space contextual residuals. The edited model answered 47/54 held-out phrasings, against 2/54 before editing, with +3.77% relative perplexity. Three individual regressions appeared on unrelated questions. Teacher-to-student hidden-state swaps failed the activation gates.

- **[Qwen3.5-0.8B joy and anger control by direct weight editing](https://github.com/shogo0x2e/weight-space-programming)**  
  shogo0x2e · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/shogo0x2e/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/shogo0x2e/weight-space-programming?style=social)  
  Edits Qwen3.5-0.8B output weights and MLP columns, with no gradients, to set joy and anger levels in Japanese replies. On 12 unseen questions at 5 levels, a single-axis anger edit kept content and changed tone at three levels for 5 of 12. The author says the success criterion was not met.

- **[malodetz/wsp-vocab: Vocabulary editing by weight-space programming (no fine-tuning)](https://github.com/malodetz/wsp-vocab)**  
  malodetz · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/malodetz/wsp-vocab)] ![GitHub stars](https://img.shields.io/github/stars/malodetz/wsp-vocab?style=social)  
  Adds merged multi-token entries to a language model by writing weights directly, by formula or via LLM editor agents, with no gradients. On Qwen3.5-4B (LiveCodeBench v6) the output role worked, the input role did not. The best training-free arm lost 6.2 pp pass@1 for a 0.1% token saving. v2 targets speculative-decoding forward passes.

- **[Mitigating Periodic Retrieval Weak Spots in Chunked KV Compression via Zero-Gradient Weight Editing](https://doi.org/10.5281/zenodo.24652968)**  
  Gaoping No. 4 Middle School · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.24652968)] [[Code](https://github.com/xuyao-zhang/periodic-weak-spots-wsp)] [[Project](https://xuyao-zhang.github.io/periodic-weak-spots-wsp/)] [[Model](https://huggingface.co/BeichenSi/periodic-weak-spots-wsp)] ![GitHub stars](https://img.shields.io/github/stars/xuyao-zhang/periodic-weak-spots-wsp?style=social)  
  A closed-form 9-tensor weight edit with no gradients, applied to a 552.47M-parameter ResCSA C0 checkpoint with chunked KV compression. It raises worst-phase retrieval accuracy by +6.07 to +20.00 pp across five held-out list suites. Natural-text repeat recall gains +1.51 pp, +1.78 pp over matched-corpus SFT. Transfer to DeepSeek-V4 is untested.

- **[Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model](https://arxiv.org/abs/2611.39858)**  
  Khalil Hennara, Muhammad Hreden, Sara Chrouf, Safwan AlModhayan · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39858)] [[Code](https://github.com/misraj-ai/wsp-vlm)] ![GitHub stars](https://img.shields.io/github/stars/misraj-ai/wsp-vlm?style=social)  
  An agent edits a small vision-language model's weights under a fixed forward-pass budget on six document and reasoning tasks. Across twelve runs, edits cut character error rate by up to 46% on English OCR and 20% on Arabic handwriting on private test sets. No edit supplied missing skills; the agent optimised a proxy on math.

- **[Kolpona: An Agentic Framework with Gradient-Free Neuron Programming for RTL Generation](https://arxiv.org/abs/2611.33973)**  
  Bangladesh University of Engineering and Technology (BUET) · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33973)]  
  Neuron programming writes single neurons in closed form into the weights of open-weight LLMs to remove failure habits, keeping an edit only if fresh-task testbench results favour it. On Qwen3.5-4B, edits to 16 neurons raise VerilogEval v2 pass@1 from 31.7% to 55.4%. Edits also lift HumanEval+ from 84.8% to 91.5%.

- **[Can an LLM repair a misaligned model by reading its weights?](https://github.com/martingkc/llm-weight-repair)**  
  martingkc · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/martingkc/llm-weight-repair)] ![GitHub stars](https://img.shields.io/github/stars/martingkc/llm-weight-repair?style=social)  
  An LLM programmer (GPT-6.2 Sol or Astra) reads and edits the weights of Qwen2.5-0.5B-Instruct with a misaligning adapter. Experiment 1 writes a steering vector: Sol with weights and 20 scored tries closes 41-46% of the loss gap, against 53% for the standard vector. Experiment 2 edits weights to remove bad medical advice while keeping Italian: dangerous answers fall from 58% to 23-28% in the best runs.

- **[WSP Labs: Direct Weight-Space Programming & Alpha M1 on-device machine-control models](https://github.com/JohnnyPBelo/wsp-labs)**  
  JohnnyPBelo · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/JohnnyPBelo/wsp-labs)] [[Project](https://johnnypbelo.github.io/wsp-labs/)] [[Model](https://huggingface.co/absint0o/alpha-m1)] ![GitHub stars](https://img.shields.io/github/stars/JohnnyPBelo/wsp-labs?style=social)  
  Derives Alpha M1 tool-calling models (121M and 98M parameters) from Needle 3 by editing 25 FP16 scalars (group norms, biases, norm weights) in closed form, with no gradient steps. Mobile Actions at gate 0.10: +8.95 pp (86 gains, 0 losses). Includes a patch ledger, an agent skill and a toolkit CLI.

- **[Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement](https://arxiv.org/abs/2611.29513)**  
  Linghua Zhang, Yunhe Li · *Preprint* · 2026-11-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29513)]  
  In SELFWRITE, the model inspects its own weights and activations in a Python session and writes a program building a low-rank edit for itself, with no gradient tool. On Qwen3.8-27B with DAPO-Math, five generations raise gate accuracy from 73.95% to 76.45% and held-out avg@4 from 76.30% to 77.75% (pass@4 82.60% to 84.80%).

- **[MindLoop Weightspace Lab](https://github.com/xxammaxx/mindloop-weightspace-lab)**  
  xxammaxx · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/xxammaxx/mindloop-weightspace-lab)] ![GitHub stars](https://img.shields.io/github/stars/xxammaxx/mindloop-weightspace-lab?style=social)  
  Tests calculated rank-2 output-head edits on frozen Qwen3.5-0.8B for synthetic tool-routing tasks. On 24 held-out tasks the edit got 16 correct versus 8 for base, 9 for prompt-only and 7 for a random placebo. It had 3 unsafe writes, so it was rejected on safety.

- **[wsp-language-drift](https://mhajili.com/notes/weight-space-programming/)**  
  mammadhajili · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Post](https://mhajili.com/notes/weight-space-programming/)] [[Code](https://github.com/mammadhajili/wsp-language-drift)] ![GitHub stars](https://img.shields.io/github/stars/mammadhajili/wsp-language-drift?style=social)  
  Closed-form weight edits of Qwen3.5-0.8B, computed from recorded activations with no gradient training, so it answers in the requested language. A rank-one edit of layer 16's MLP down_proj raises Norwegian translations from 47% to 94% on 234 held-out Belebele passages. A ten-row attention patch lifts language-set compliance from 5% to 54% across four wordings.

- **[Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833)**  
  Guoming Ling, Shanshan Zhong, Kaixuan Zhang, Zhongzhan Huang · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28833)]  
  Qwen3.5-0.8B reads its own weights, proposes an edit, and continues with the edited weights as solver and editor. Self-edits raise GSM8K accuracy from 11.8% to 62.2% and MATH500 from 7.0% to 32.2%, sometimes changing 16 parameters. The model shows little understanding of its edits, and random search sometimes performs comparably.

- **[abdelati88/Weight-Space-Programming](https://github.com/abdelati88/Weight-Space-Programming)**  
  abdelati88 · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/abdelati88/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/abdelati88/Weight-Space-Programming?style=social)  
  Gemini edits the weights of SmolLM2-360M-Instruct, with no training and a 20-run budget, to stop refusals of simple questions. It used 13 runs. Bug questions refused 6/6 before and 0/6 after. 0/6 control questions broke. 6 held-out questions were answered. 622,080 of 361,821,120 weights changed, in layers 24–31.

- **[In-Weight FPGA: Compiling Multi-Step Dialectical State Machines into Dormant Transformer Neurons via Zero-KV-Drift Closed-Form Linear Algebra](https://github.com/zkwasm/in-weight-fpga-wsp)**  
  zkwasm · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/zkwasm/in-weight-fpga-wsp)] ![GitHub stars](https://img.shields.io/github/stars/zkwasm/in-weight-fpga-wsp?style=social)  
  Compiles a state machine into dormant SwiGLU neurons of the terminal MLP layer by closed-form linear algebra, with zero gradient steps. It modifies ~0.035% of parameters in about 30 seconds. Tested on Qwen3-8B and Llama-3.1-8B-Instruct over 3,780 three-turn dialogues, it reports beating SelfD-RL, passing 12/12 paired bootstrap tests.

- **[SGNE-CC v2: Training-Free Spherical Rotation of 205 down_proj Columns (0.0177%) in DeepSeek-R1-Distill-Qwen-1.5B](https://doi.org/10.5281/zenodo.24398165)**  
  Igor M. Zhuk · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.24398165)] [[Code](https://github.com/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2)] [[Model](https://huggingface.co/Nondual-Observer/DeepSeek-R1-Distill-Qwen-1.5B-SGNE-CC-v2)] ![GitHub stars](https://img.shields.io/github/stars/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2?style=social)  
  Rotates 205 mlp.down_proj columns (0.0177% of weights) of DeepSeek-R1-Distill-Qwen-1.5B with no training. At T=0 with a 32,768-token budget on 1,054 problems, accuracy goes from 60.5% to 69.5% (MATH-500 65.4% to 76.4%). Under T=0.6 sampling, MATH-500 gains 2.0 pp.

- **[Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models: the notebook](https://github.com/y3nk0/weight-space-programming-study)**  
  University of Ioannina · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/y3nk0/weight-space-programming-study)] ![GitHub stars](https://img.shields.io/github/stars/y3nk0/weight-space-programming-study?style=social)  
  A frontier model, given Qwen2.5-0.5B's weights, 16 examples and 50 forward passes, edits the weights without gradients so the model solves a task zero-shot. The notebook re-checks seven stored edits against 16-shot ICL and WikiText-2 perplexity. Antonym accuracy goes from 0.0% to 90.5% (ICL 93.7%); n to n+7 reaches 100.0% (ICL 78.5%).

- **[wsp-study: weight-space programming on a 125M legal QA model](https://github.com/Ace-2504/wsp-study)**  
  Ace-2504 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/Ace-2504/wsp-study)] ![GitHub stars](https://img.shields.io/github/stars/Ace-2504/wsp-study?style=social)  
  Tests installing an abstention behavior ("not stated in the context") in a 125.8M legal QA model by direct weight edits, against LoRA, full fine-tuning, random edits, AI-agent editors and random search. A one-neuron edit gives +0.724 abstention on a frozen test; random search matched the agent editors.

- **[Weight-space programming for Swedish: agent-driven edits to Gemma 4 12B IT](https://github.com/v-kulish/sellma_weightspace)**  
  Vadym Kulish · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/v-kulish/sellma_weightspace)] ![GitHub stars](https://img.shields.io/github/stars/v-kulish/sellma_weightspace?style=social)  
  A coding agent edits Gemma 4 12B IT MLP weights without gradient training to prefer grammatical Swedish. Held-out Swe-BLiMP accuracy moved +0.61 pp [−0.42, +1.65] (unchanged 69.08%), with no clear gain over matched random edits. Belebele languages stayed within tolerance. Changing the scoring prompt moved the benchmark +16.9 pp.

- **[Can an LLM Fix a Language Model Without Training It?](https://arxiv.org/abs/2611.25613)**  
  Bharath Kumar Bolla, Raghavender Surya Upadhayula, Vishnu Surya Reddy Nandi, Ramesh Nandipalli · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.25613)]  
  Controlled study of Transformer repair in which an editor selects projection recipes to apply without gradient updates, over 20 recorded sessions on five language models. Compared with fixed projections, black-box search and LoRA. On Pythia, live selection reaches 65.62% completion accuracy versus 0% for black-box search; on a compound fault the mean rises from 24.89% to 71.25%.

- **[Weight-Space Programming for Swedish Language Models (SE.LLMA)](https://github.com/felixsuarez0727/weight-space-programming-sellma)**  
  Felix Suarez · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/felixsuarez0727/weight-space-programming-sellma)] ![GitHub stars](https://img.shields.io/github/stars/felixsuarez0727/weight-space-programming-sellma?style=social)  
  Column-sparse rank-1 weight edit of 86,016 parameters (0.0174%) in Qwen2.5-0.5B-Instruct for Swedish adaptation, compared with baseline, prompt control, matched random-weight control (3 seeds) and activation steering on 30 Swedish and 20 English prompts. Swedish compliance 93.3% for the edit vs 96.7% baseline.

- **[Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models](https://arxiv.org/abs/2611.26841)**  
  Konstantinos Skianis, Aristidis Likas · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26841)]  
  Across six tasks, four frontier editors and three families of weaker models, editors write the in-context-learning task vector into the weights, often as sparse edits to near-silent MLP units. Results reach the accuracy of ICL and of fine-tuning including LoRA, usually leaving perplexity untouched. One editor falls below fine-tuning, and performance is worse under wording changes.

- **[Can reading a model's weights fix Swedish answers that come out in the wrong language?](https://github.com/JafarBanar/weight-space-programming-swedish)**  
  JafarBanar · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/JafarBanar/weight-space-programming-swedish)] ![GitHub stars](https://img.shields.io/github/stars/JafarBanar/weight-space-programming-swedish?style=social)  
  Three pre-registered rounds test a claim from Sparks of Weight-Space Programming on Swedish models. Screening Qwen2.5-1.5B-Instruct weights nominated two neurons controlling Swedish versus Danish. Deleting both missed its criteria; deleting one barely changed Swedish output on fresh data and damaged Danish in all four models. A tuned prompt and a small LoRA passed the checks.

- **[Weight Space Programming for Vision Language Model Repair](https://arxiv.org/abs/2611.23615)**  
  The University of Texas at Austin · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.23615)]  
  Faults are planted in the weights of SmolVLM-256M and LFM2-VL-450M, and a coding agent's edits are checked against the original weights. The agent restores most or all rescaled weights exactly. Rounding away the 32-bit trace in the low bits stops exact restoration unaided. The paper recommends reporting number format and a rounded control.

- **[Weight-Space Programming Changes How an LLM Uses Python for Computational Biology](https://arxiv.org/abs/2611.20566)**  
  Makoto Sato · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20566)]  
  Claude Opus 5.5 edited Qwen3.5-0.8B in four runs. On 50 computational biology problems across three seeds (600 paired evaluations), strictly correct answers rose from 44 to 77 and repeated Python calls fell from 1,834 to 1,044. Edits changed both the calculations run and whether a correct final answer was submitted.

- **[Can AI Mature a Model's Geometry? Training-Free Weight Baking in LLMs](https://arxiv.org/abs/2611.21310)**  
  Amin Golnari, Saeid Sanei · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21310)]  
  An analyst model reads topological descriptors of a frozen model's layers and proposes a transformation, which closed-form ridge regression writes into feed-forward weights without gradient training. Over 126 runs on lightweight models, category purity rose on unseen words and sentences while benchmark accuracy stayed within sampling error.

- **[How Small Can a Weight-Space Programmer Be?](https://github.com/lemonadesaltbagel/how-small-wsp)**  
  Xintian Huang · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/lemonadesaltbagel/how-small-wsp)] ![GitHub stars](https://img.shields.io/github/stars/lemonadesaltbagel/how-small-wsp?style=social)  
  Editors (Qwen 3.5 0.8B, 9B and 27B, deepseek-flash, and Claude Opus 5.5 as a frontier reference) each try to repair the reasoning loops of a damaged Qwen3.5-0.8B through its weights. One protocol applies a fixed forward-pass budget, a pre-execution rule reviewer and a post-hoc audit of every tool call. Releases episode records and an audit of a published run.

- **[AHA: Weight-Space Programming Without LLMs](https://haithamb.github.io/aha/)**  
  Ahmed Khamis, Rasul Tutunov, Haitham Bou Ammar · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Post](https://haithamb.github.io/aha/)] [[Code](https://github.com/Eppy-EpHard/AHA)] ![GitHub stars](https://img.shields.io/github/stars/Eppy-EpHard/AHA?style=social)  
  Builds a rank-one edit to the MLP down_proj in two layers from the model's own samples and a linear program, with no agent and no gradient step, to stop repetition loops. Qwen3.5-0.8B GSM8K test goes from 14.0 to 71.2; MATH-500 from 9.8 to 51.8; IFEval from 19.6 to 62.7.

- **[WeightSpace: a frontier model editing small-model weights directly](https://github.com/freakwinsea/WeightSpace)**  
  freakwinsea · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/freakwinsea/WeightSpace)] [[Model](https://huggingface.co/Freakwinsea/Qwen3.5-2B-doubt-edit)] ![GitHub stars](https://img.shields.io/github/stars/freakwinsea/WeightSpace?style=social)  
  Claude Opus 5.5, with a 50-call budget and no gradients, edited down_proj weights of Qwen3.5-2B (383k weights) to reduce re-checking. Held-out MATH-500 accuracy rose from 20.6% to 27.2% at 4k tokens (p = 0.0002); a random-direction control did nothing. Gain on 0.8B was unconfirmed, and 4B showed none. Ran on one consumer GPU.

- **[wsp-qwen-tools: weight edits for tool use in Qwen3.5-0.8B](https://github.com/mrtpk/wsp-qwen-tools)**  
  mrtpk · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/mrtpk/wsp-qwen-tools)] [[Model](https://huggingface.co/mrtpk/Qwen3.5-0.8B-wsp-tool-use)] ![GitHub stars](https://img.shields.io/github/stars/mrtpk/wsp-qwen-tools?style=social)  
  Two weight-space programming studies on Qwen3.5-0.8B and BFCL-V4. v1 (Cursor) makes a rank-1 edit of the layer-23 MLP down projection; v2 (Claude) edits two layer-23 neurons, 6,144 weights. BFCL-V4 overall, thinking mode: base 20.84, v2 22.54. Non-thinking: base 17.68, v2 19.55. Seed spread is 0.5 to 1.5 points.

- **[Claude, Please Fix My Model](https://github.com/bradhinkel/weight-space-tuning)**  
  bradhinkel · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/bradhinkel/weight-space-tuning)] ![GitHub stars](https://img.shields.io/github/stars/bradhinkel/weight-space-tuning?style=social)  
  Replicates weight-space repair on a Qwen3.5-2B tool router that a LoRA fine-tune broke (BFCL irrelevance 78.8 to 0.8). Claude Fable 5.1 edits one tied-embedding row; at budget 25, irrelevance is 64.58 with a 1.13-point call-accuracy loss. Compared with a steering ablation and a corrective LoRA. A blind judge shows refusals rather than answers.

- **[Weight Whisperer](https://github.com/Prayas-Agrawal/weight-whisperer)**  
  Prayas-Agrawal · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/Prayas-Agrawal/weight-whisperer)] ![GitHub stars](https://img.shields.io/github/stars/Prayas-Agrawal/weight-whisperer?style=social)  
  Gives the Sparks of Weight-Space Programming task to the open-weight Qwen3.8 as editor of Qwen3.5-0.8B. Edits layer-23 MLP output weights so loop-marking neurons write the </think> direction. MATH-500 goes from 7.70% to 50.40% (run 1) and 51.55% (run 2); GPT-6 Astra's reported result is 7.9% to 48.1%.

- **[Tree-Ising: Repairing Language Models with Bit-Level Ising Edits](https://arxiv.org/abs/2611.14210)**  
  Hadi Salloum, Ammar Ali · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14210)] [[Code](https://github.com/TheQuantumGOAT/Tree-Ising)]  
  Casts the loop repair of Qwen3.5-0.8B as per-row QUBO problems over BF16 sign flips and exponent shifts, solved by simulated annealing or simulated bifurcation. Reports 54.6% on MATH-500 versus 51.7% for the agent's edit (base 7.9%), with four forward-pass requests and zero LLM tokens. On Qwen3.5-2B, greedy GSM8K rises from 21.6% to 69.4%.

- **[khordoo/dusty-wsp](https://github.com/khordoo/dusty-wsp)**  
  khordoo · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/khordoo/dusty-wsp)] ![GitHub stars](https://img.shields.io/github/stars/khordoo/dusty-wsp?style=social)  
  GPT-6 Astra makes analytical low-rank weight edits to an 8M-parameter language model without training. A Dusty-to-Milo rename raised identity-suite success from 13/30 to 21/30 greedy. A fear-to-curiosity association edit scored 0/48 on held-out responses, matching the original.

- **[ray-invnt/weight-space-programming-at-scale](https://ray-invnt.github.io/blog/weight-space-programming-at-scale/)**  
  ray-invnt · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://ray-invnt.github.io/blog/weight-space-programming-at-scale/)] [[Code](https://github.com/ray-invnt/weight-space-programming-at-scale)] ![GitHub stars](https://img.shields.io/github/stars/ray-invnt/weight-space-programming-at-scale?style=social)  
  Code and logs for a blog post in which an agent (Claude Fable 5.1) edits weights without training: a MedGemma 4B skill into Gemma 3 4B, TranslateGemma 4B, Gemma 4 26B, Qwen3 4B LoRA merges and gpt-oss-120b. Includes prompts, step logs, edits, build scripts and per-question scores.

- **[yahya010/wsp-ptq](https://sharar-project.github.io/blog/repairing-quantized-llm/)**  
  yahya010 · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://sharar-project.github.io/blog/repairing-quantized-llm/)] [[Code](https://github.com/yahya010/wsp-ptq)] ![GitHub stars](https://img.shields.io/github/stars/yahya010/wsp-ptq?style=social)  
  Agent prompt and harness for repairing a 3-bit quantized LLM by editing codes and scales, with no fitting or training. On Nemotron-3.5-Lightning-30B-A3B, editing 0.0008% of weights of a poorly calibrated checkpoint raised GSM8K from 71.4 to 91.6 and MATH-500 from 60.8 to 82.2.

- **[Egzakta-AILab/wsp-lab](https://github.com/Egzakta-AILab/wsp-lab)**  
  Egzakta-AILab · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/Egzakta-AILab/wsp-lab)] ![GitHub stars](https://img.shields.io/github/stars/Egzakta-AILab/wsp-lab?style=social)  
  Harness, measurements and transcripts for an editor agent editing Qwen3.8-27B in a sandboxed CPU kernel with a metered forward-pass budget and a sealed held-out test. One edited tensor targets Serbian defects: Croatian/ijekavian forms fell from 4.4% to 2–3%. GPQA Diamond was 89.0 versus 88.3.

- **[yahya010/wsq](https://sharar-project.github.io/blog/repairing-quantized-llm/)**  
  yahya010 · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://sharar-project.github.io/blog/repairing-quantized-llm/)] [[Code](https://github.com/yahya010/wsq)] ![GitHub stars](https://img.shields.io/github/stars/yahya010/wsq?style=social)  
  Agent prompt and harness for repairing a 3-bit quantized LLM by editing its codes and scales, with no fitting or training. On Nemotron-3.5-Lightning-30B-A3B, editing 0.0008% of weights of a poorly calibrated checkpoint raised GSM8K from 71.4 to 91.6 and MATH-500 from 60.8 to 82.2.

- **[Independently Discovered Weight Edits Compose: A Replication and Extension of Weight-Space Programming](https://ajaygrover.github.io/weight-space-programming-stacking/)**  
  Ajay Grover · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://ajaygrover.github.io/weight-space-programming-stacking/)] [[Code](https://github.com/ajaygrover/weight-space-programming-stacking)] ![GitHub stars](https://img.shields.io/github/stars/ajaygrover/weight-space-programming-stacking?style=social)  
  Replication of Sparks of Weight-Space Programming on Qwen3.5-0.8B: Astra's edit scores 46.8% on MATH-500 against a 6% base. Claude Opus 5.5 writes a second edit; stacking both reaches 52.2% on all 500 problems, with 31% fewer tokens than Astra's edit. A random edit of the same size reaches 20% on the first 100 problems.

- **[Weight-space programming, but for SQL](https://charoori.com/blog/weight-space-programming-sql)**  
  Exorust · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://charoori.com/blog/weight-space-programming-sql)] [[Code](https://github.com/Exorust/wsp-sql)] [[Project](https://wsp-sql.vercel.app)] ![GitHub stars](https://img.shields.io/github/stars/Exorust/wsp-sql?style=social)  
  Independent test of the MIT report on Qwen3.5-0.8B for text-to-SQL, with Claude Fable 5.1 as editor. A 4,083-entry edit cuts the loop rate from 90.7% to 26.0% and raises accuracy from 0.7% to 6.0% on 150 BIRD Mini-Dev questions. Random edits of the same size do nothing; base with thinking off scores 7.3%.

- **[Weight-space programming: local replication kit](https://github.com/HomoHabilis/weight-space-programming)**  
  HomoHabilis · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/HomoHabilis/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/HomoHabilis/weight-space-programming?style=social)  
  Replication kit on one 8 GB GPU. Opus 5.5 gets 4/4 and 3/3 on experiments 1-2. New experiments: writing company facts, held-out 86% against LoRA 53% (0.8B) and 96.7% against QLoRA 47% (9B, 4-bit); LiveCodeBench on 4B, thinking-off edit 52.6% to 59.5% (p about 0.05).

- **[fderrigo/weight-space-programming-experiments](https://github.com/fderrigo/weight-space-programming-experiments)**  
  Filippo Derrigo · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/fderrigo/weight-space-programming-experiments)] ![GitHub stars](https://img.shields.io/github/stars/fderrigo/weight-space-programming-experiments?style=social)  
  Code, patches and results for two no-training edits chosen by Codex. Qwen2.5-0.5B-Instruct Pinocchio fix changed 8.868% of values: target answers 0/24 to 11/24, with 7/8 original controls preserved. Qwen3-0.6B patch raised unauthorized tool calls on target requests from 1/40 to 13/40; selectivity incomplete.

- **[weight-space-programming: editing SmolLM2-360M for BFCL tool calls](https://github.com/mallikaakash/weight-space-programming)**  
  mallikaakash · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/mallikaakash/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/mallikaakash/weight-space-programming?style=social)  
  Claude Opus 5.5 makes three weight edits to SmolLM2-360M-Instruct using 100 metered practice forwards on BFCL v4 simple_python. Practice accuracy goes from 41% to 62%; sealed 100-item holdout from 33% to 50%. Gains are from call formatting, not new knowledge.

- **[Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382)**  
  Junru Hu, Cheng Tang, Wei Li, Hongze Zhu, et al. · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09382)] [[Code](https://github.com/WSP-Scope/WSP-Scope-Project)] [[Project](https://wsp-scope.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/WSP-Scope/WSP-Scope-Project?style=social)  
  Studies WSP through 16 editing trajectories across seven benchmarks on Qwen3.5-0.8B and Qwen3.5-9B. Held-out accuracy rises by up to 29.45 points on MATH-500, and modifying 1,023 parameters gives the 29.45-point gain. A Math-edited checkpoint improves GPQA Diamond, IFEval and SciBench. Six of 16 trajectories keep the original weights.

- **[nathanrs/weight-space-lp](https://github.com/nathanrs/weight-space-lp)**  
  nathanrs · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/nathanrs/weight-space-lp)] ![GitHub stars](https://img.shields.io/github/stars/nathanrs/weight-space-lp?style=social)  
  Follow-up to the Qwen3.5-0.8B looping fix. Given the agent's loop direction, one linear-program solve chooses which down_proj neurons to change and by how much. It matches the agent's edit with 8× fewer weights. A variant that takes the direction from detected loops, with no LLM, gets about 93% of the way. A same-size steering vector scores 50.8 on MATH-500.

- **[Weight-space programming for college advising](https://github.com/harlyn1/weight-space-advising-logs)**  
  harlyn1 · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/harlyn1/weight-space-advising-logs)] ![GitHub stars](https://img.shields.io/github/stars/harlyn1/weight-space-advising-logs?style=social)  
  Replicates the Sparks of Weight-Space Programming setup on Qwen3.5-0.8B for college advising, with five frontier editors and 40 forward passes. On a clean 141-item set, a Sonnet 5.5 edit of 18,432 weights raised the fabrication score from 39.3 to 92.9 and cut severe failures from 28.9% to 9.1%. LoRA and context arms serve as controls.

- **[Hot-swapped weight files let a 4B model beat a 35B MoE with 43% of the memory](https://kevin.stream/blog/swap-the-weights)**  
  Kevin Kuusela · *Blog* · 2026-11-05 · `💬 post only`  
  [[Post](https://kevin.stream/blog/swap-the-weights)]  
  Claude Opus 5.5 writes small weight files for Qwen3.5-4B with no training, and a router hot-swaps one in per question. With trained files for three families, the 4B scored 84.4 against 82.4 for Qwen3.5-35B-A3B on 3,548 fresh questions, with 43% of the memory. Fable 5.2 as writer tied Opus 5.5.

- **[AKMessi/weight-space-programming](https://github.com/AKMessi/weight-space-programming)**  
  Aaryan Kakad · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/AKMessi/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/AKMessi/weight-space-programming?style=social)  
  Zero-gradient weight-space programming compilers and quantization-survival tests across Qwen3-0.6B, Qwen3.5-0.8B and DeepSeek-R1-Distill-Qwen-1.5B, with two companion papers. On Qwen3-0.6B Q8_0 MATH-500 (N=300): baseline 35.0%, matched random 34.7%, oblique_res 40.7% (+5.7pp).

- **[Say43/Weight-Space-Programming](https://github.com/Say43/Weight-Space-Programming)**  
  Say43 · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/Say43/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/Say43/Weight-Space-Programming?style=social)  
  Claude Opus 5.5 edits 0.23% of Qwen2.5-0.5B-Instruct to reduce sycophancy. Wrong-hint flip rate on a blind test split falls from 76.8% to 32.3%; difference-of-means ablation reaches 65.3%, a system prompt 71.2%. Cost: correct-hint accuracy on unknown questions falls from 93.8% to 65.2%.

- **[weights_editing: replicating Sparks of Weight-Space Programming across LLMs](https://github.com/alan-turing-institute/weights_editing)**  
  The Alan Turing Institute · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/alan-turing-institute/weights_editing)] ![GitHub stars](https://img.shields.io/github/stars/alan-turing-institute/weights_editing?style=social)  
  Replicates the weight-editing experiments with several LLMs as the editor. The repository returned 404 on 2026-11-05.

- **[OpenWSP](https://github.com/openwsp/openwsp)**  
  OpenWSP · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/openwsp/openwsp)] ![GitHub stars](https://img.shields.io/github/stars/openwsp/openwsp?style=social)  
  An open replication with a Python kernel over weights, a forward-pass service and a versioned edit format (CLI, SDK and MCP server). Its own one-shot GPT-6 Astra rerun of the car repair failed (0/1,024, 2,918 weights changed).

- **[Weight-Space Programming: Can an LLM Debug a Neural Network by Reading Its Weights?](https://github.com/martoast/weight-space-programming)**  
  martoast · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/martoast/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/martoast/weight-space-programming?style=social)  
  Nine small-scale experiments on an 8 GB laptop. In a blind test with 10 planted GPT-2 small bugs, Claude auditors without gradient training exactly restored 4 of 10. A rule-based doctor fixed none. An edit to Qwen2.5-0.5B-Instruct left GSM8K at 42.5% vs 41.5%. Auditors missed a trigger-phrase backdoor.

</details>

<a id="reading-and-predicting-from-weights"></a>

<details>
<summary><b>Reading and predicting from weights (4)</b></summary>

- **[One Inference, Two Uses: When LLM-Based Bias Repair in Federated Learning Leaks Client Label Distributions](https://arxiv.org/abs/2612.47906)**  
  Zhuotao Lian, Qingkui Zeng, Chunhua Su · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47906)]  
  An LLM reads a federated-learning global output layer to estimate the class prior and repair bias without training. The same inference on one device update recovers its label distribution, with Spearman correlations of 0.50 to 0.75 against 0.80 to 0.89 for a dedicated attack rule. Repair gains little. Four datasets, blinded information-matched protocol.

- **[LLMs can discover symbolic features by looking at the weights of trained neural networks](https://arxiv.org/abs/2612.24624)**  
  Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24624)]  
  An LLM examines the weights and activation functions of eight supervised classifiers and twelve unsupervised scalar embedding models and is compared with human symbolic-gradient analyses. It recovers decision boundaries, symmetry invariants and conserved quantities. It struggles with ambiguous ground truths and with several interplaying features.

- **[Can GPT-6 Astra read and write GPT-2's weights?](https://github.com/AlexBodner/wsp-scaling)**  
  Alex Bodner · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/AlexBodner/wsp-scaling)] ![GitHub stars](https://img.shields.io/github/stars/AlexBodner/wsp-scaling?style=social)  
  Asks GPT-6 Astra to find induction heads in scrambled GPT-2 small (124M) weights. With Python and no hint it picked all five induction heads in both runs (10 of 10 picks); with no tools, 0 of 10. Silencing the five heads cuts repeat accuracy from 98.6% to 28.9%. One model, few runs, no size sweep.

- **[Weight-space programming autoresearch](https://github.com/csinva/weight-space-programming-autoresearch)**  
  csinva · *GitHub* · 2026-11 · `💻 code / results`  
  [[Code](https://github.com/csinva/weight-space-programming-autoresearch)] ![GitHub stars](https://img.shields.io/github/stars/csinva/weight-space-programming-autoresearch?style=social)  
  Claude, running as a coding agent, hand-writes transformer weights: 959 programs, and all 10 algorithmic tasks reach 100% within three attempts. A second test is mostly negative: Claude Opus 5.5 reading Qwen3.5-0.8B weights predicts the effects of 420 edits only slightly better than without the numbers (+0.06 correlation).

</details>

<a id="writing-networks-from-scratch"></a>

<details>
<summary><b>Writing networks from scratch (20)</b></summary>

- **[Vorpal: Weight-Space Programmed Causal LLMs compiled analytically with zero training](https://github.com/ninachaubal/vorpal)**  
  ninachaubal · *GitHub* · 2026-12-31 · `💻 code / results`  
  [[Code](https://github.com/ninachaubal/vorpal)] ![GitHub stars](https://img.shields.io/github/stars/ninachaubal/vorpal?style=social)  
  HuggingFace causal language models whose weights are filled analytically by circuit compilers, with no gradient descent or training data. Vorpal-v5.5 has 176.15M parameters, scores 54.2% on DeepMind Mathematics Core-25 (500 problems), and 36/36 greedy parity after right-sizing from 6.37B. A random-weights control scores 0.0%.

- **[Neural Space Programming: Compiling Natural Language into Biological Neural System](https://arxiv.org/abs/2612.50985)**  
  Yuxiang Wei, Zundong Wu, Weiyu Sun, Qizhen Lan, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50985)]  
  Frontier LLMs write wiring code for neurons and synapses, compiled once into a static simulated biological network, without gradient training. Task accuracy averages 87.2% and 75.7% across odor learning, 2D navigation and six-legged walking. An independent LLM locates driving neurons and synapses from raw weights in 92.0% of passing networks. Direct weight edits change, add or transplant behaviors.

- **[nuglifeleoji/reverse-weight-space-programming](https://github.com/nuglifeleoji/reverse-weight-space-programming)**  
  nuglifeleoji · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/nuglifeleoji/reverse-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/nuglifeleoji/reverse-weight-space-programming?style=social)  
  Independent study of whether a language model can recover a 13-parameter ReLU network's weights from 64 input-output examples. Across 100 networks, GPT-6.3 Astra via Codex CLI recovered 94 of 100 within 1% and 98 of 100 passed the prediction test; a numerical solver recovered 91 of 100. Archived trials, paired tests, offline replay.

- **[754717731/NeumannNet-WSP](https://github.com/754717731/NeumannNet-WSP)**  
  754717731 · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/754717731/NeumannNet-WSP)] ![GitHub stars](https://img.shields.io/github/stars/754717731/NeumannNet-WSP?style=social)  
  Dual-rail NeumannNet architecture for weight-space programming without backpropagation, with frozen benchmark manifests and audits. In a same-agent comparison (n=5 trials, 7 tasks, zero compiler), NeumannNet reaches 100.00% True W8A8 OOD, versus 79.66% for fixed StdTrans and 91.15% for looped StdTrans.

- **[QwenQPU: A Large Language Model with an Internal Quantum Processing Unit](https://arxiv.org/abs/2612.44012)**  
  Xi Zhao, Jianhong Lv, Xuejun Zhang, Qisen Wu, et al. · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44012)] [[Model](https://huggingface.co/xi-zhao/QwenQPU)]  
  A classical quantum circuit simulator is encoded in the weights of four standard Qwen layers without gradient training. On 48 supplied circuits, the checkpoint solved 4 tasks with the simulator disabled and all 48 with it enabled. Stored states were verified to a normalized infidelity below 7.1e-12.

- **[jaymarichua/looped-wsp](https://github.com/jaymarichua/looped-wsp)**  
  jaymarichua · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/jaymarichua/looped-wsp)] ![GitHub stars](https://img.shields.io/github/stars/jaymarichua/looped-wsp?style=social)  
  Numpy-only CPU compiler that writes single-step algorithms into the weights of one residual transformer block, looped to a fixed point. Compiled programs cover maze BFS, taint and IAM reachability, and prefix parity, checked against independent oracles. The compiled maze block has 8941 parameters, of which 396 are nonzero. No LLM builder is used.

- **[Initializing Kolmogorov-Arnold Networks by Weight-Space Programming](https://arxiv.org/abs/2612.23884)**  
  NTT, Inc. · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23884)]  
  An LLM sees 40 samples of a target and writes all KAN weights in one reply, without tools or gradients; standard training then starts from them. On 57 random compositions under L-BFGS, 2% of written runs end above half the constant-predictor error, versus 10% for the pykan default (exploratory).

- **[MosesSymeonidis/from-code-to-weights](https://github.com/MosesSymeonidis/from-code-to-weights)**  
  MosesSymeonidis · *GitHub* · 2026-12-14 · `💻 code / results`  
  [[Code](https://github.com/MosesSymeonidis/from-code-to-weights)] ![GitHub stars](https://img.shields.io/github/stars/MosesSymeonidis/from-code-to-weights?style=social)  
  LLM agents build fixed-weight neural circuits (attention-based and affine-ReLU) that reproduce three deterministic cloud workload-placement algorithms, with no gradient training. The repo compares five construction methods. It includes correctness validation against reference implementations and CPU/GPU performance benchmarking.

- **[Cellular Weight-Space Programming: 115 Numbers Find Every Shortest Path in Any Maze](https://comp-minds-research.onrender.com/maze/maze.html)**  
  ibiLAB, Luleå University of Technology · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Post](https://comp-minds-research.onrender.com/maze/maze.html)] [[Code](https://github.com/arashmh/Cellular-WSP-Maze)] [[Project](https://cellular-wsp-maze.onrender.com)] ![GitHub stars](https://img.shields.io/github/stars/arashmh/Cellular-WSP-Maze?style=social)  
  An AI agent (Claude Opus 5.5 in Claude Code) set the weights of a neural cellular automaton directly, with no training. 115 of 1,458 weights are non-zero, and 128/128 test mazes are solved exactly. A 208-weight edition solves 1,000/1,000 Maze-Hard test mazes. Includes browser demos.

- **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://github.com/mbzuai-oryx/LoopedWSP)**  
  MBZUAI · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/mbzuai-oryx/LoopedWSP)] ![GitHub stars](https://img.shields.io/github/stars/mbzuai-oryx/LoopedWSP?style=social)  
  Repository and blog on looped weight-space programming, in which an LLM writes transformer weights for long algorithmic reasoning. It includes interactive Maze and Tower of Hanoi demos. The candidate text excerpt reports no headline number.

- **[Weight-Space Programming Doesn't Need Transformers](https://github.com/effl-lab/Weight-Space-Programming)**  
  POSTECH · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/effl-lab/Weight-Space-Programming)] [[Project](https://wsp-no-transformer.github.io)] ![GitHub stars](https://img.shields.io/github/stars/effl-lab/Weight-Space-Programming?style=social)  
  Claude Opus 5.5, GPT-6.1 Sol and GPT-6 Astra write a fixed architecture's weights or design the model from ten labeled ARC examples. LLM-designed sparse-table models reach up to 54.4% ARC test accuracy. An associative-memory model answers up to 17 times faster than a same-sized Transformer.

- **[Zero-Shot Weight-Space Programming for Prediction and Classification of Target Variables in Structured Datasets](https://arxiv.org/abs/2611.19292)**  
  Universidad Pontificia Comillas · *Preprint* · 2026-11-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.19292)]  
  An LLM sees a small dataset and writes every weight and bias of a feed-forward network, with no optimizer or code execution. On a graded suite of toy, synthetic, benchmark and real problems, the network reaches the irreducible error on three rungs and beats fitted baselines on two. It fails on two rungs.

- **[Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)**  
  Yash Mehta, Chandan Singh, Weijia Xu, Richard J. Antonello, et al. · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18114)]  
  An LLM agent builds interpretable models by programming their weights and features in code, without backpropagation. Tested first on transformers for arithmetic and sentiment classification, then on neural encoding models for visual cortex, language fMRI and auditory ECoG. In the visual cortex it outpredicts existing interpretable baselines and generalizes to unseen data.

- **[sudorian/weight-space-implants](https://github.com/sudorian/weight-space-implants)**  
  sudorian · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/sudorian/weight-space-implants)] ![GitHub stars](https://img.shields.io/github/stars/sudorian/weight-space-implants?style=social)  
  GPT-6 Astra in Codex writes exact 3-digit addition into GPT-2 small's weights with no training. Embeddings, output matrix and final norm are frozen, and at most 5% of the other weights change. On fresh problems it goes from 0/2,000 to 19,988/20,000, with 98.66% top-1 agreement on fresh prose. Gemma 3 270M IT: 99.84% addition, 97.73% agreement, below the 98.5% bar.

- **[Banking77 by weight-space programming](https://github.com/sfc-gh-tosmith/wsp-banking77)**  
  sfc-gh-tosmith · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/sfc-gh-tosmith/wsp-banking77)] ![GitHub stars](https://img.shields.io/github/stars/sfc-gh-tosmith/wsp-banking77?style=social)  
  Claude Opus 5.5, with numpy and 30 forward passes, writes a 77-way intent classifier into 188 layer-31 neurons of Llama 3.1 8B Instruct (0.029% of weights), no gradients. Banking77 test accuracy 91.95%, versus 91.1% for a fine-tuned reference and 58.7% zero-shot; retention 40/40.

- **[Weight-Space Programming and Gradient Optimization on Nonconvex Algorithmic Tasks](https://fchaubard.github.io/weight_space_programming.html)**  
  Francois Chaubard, Astra (GPT-6 Astra) · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://fchaubard.github.io/weight_space_programming.html)] [[Code](https://github.com/Fchaubard/WSP-for-turing-complete)] ![GitHub stars](https://img.shields.io/github/stars/Fchaubard/WSP-for-turing-complete?style=social)  
  A language model writes weights for fixed small networks on ten algorithmic tasks (29 task-architecture pairs, three starts, 87 settings), compared with gradient-based optimizer pipelines. Examples-only WSP matches every binary64 extrapolation reference in 30 of 87 settings; gradient descent and gradient descent plus L-BFGS match in zero. Iterative WSP examples-only RMSE total drops from about 1.06 trillion to 2.03 billion.

- **[How Reliably Can Language Models Construct Neural Network Weights? Evidence from Modular Arithmetic Tasks](https://github.com/ssakib04/weight_space_programming_module)**  
  Kazi Sadman Sakib · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/ssakib04/weight_space_programming_module)] ![GitHub stars](https://img.shields.io/github/stars/ssakib04/weight_space_programming_module?style=social)  
  Frozen prompts, saved weights and an offline evaluator for LLMs constructing weights on modular arithmetic tasks. Cursor trials with three models reach 27/30 constructions at accuracy ≥ 0.99; Anthropic API modmul gives 38/45 across three hint levels; local open-weight models score 0/12 and 0/72.

- **[allthingssecurity/weight_space_programming](https://github.com/allthingssecurity/weight_space_programming)**  
  allthingssecurity · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/allthingssecurity/weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/allthingssecurity/weight_space_programming?style=social)  
  Writes parameters of a randomly initialized model with the Qwen3.5-0.8B architecture directly, without gradient descent, to answer ABAP questions. Reports 18/25 correct in a small, unblinded static review, with random controls at 0/25. Includes 7 supplied-answer recall cases; not an expert ABAP model.

- **[wsp: weight space programming](https://github.com/mfaseehuddin/wsp)**  
  mfaseehuddin · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/mfaseehuddin/wsp)] ![GitHub stars](https://img.shields.io/github/stars/mfaseehuddin/wsp?style=social)  
  Harnesses, agent prompts and results for LLM agents that explain, write or graft network weights without training. Experiments: Pong policy, 8.6k-parameter help-desk transformer (97% exact replies on test set), tool-calling chatbot, GenGPT assistant (79–81% hidden test, 0 safety violations); a general-chat attempt was a negative result.

- **[Weight-space programming (decision pipes and pipec compiler)](https://github.com/dennj/Weight-Space-Programming)**  
  dennj · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/dennj/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/dennj/Weight-Space-Programming?style=social)  
  A compiler turns short decision-pipe programs into exact network weights. A 64-line 8-bit CPU interpreter compiles to a 737,537-parameter network with 0 errors on 618,401 test programs; a recursive evaluator has 0 errors on 8,648. In an agent experiment, all 18 agents were exactly correct and programs were 2.4–3.7× shorter than weights.

</details>

<a id="implanting-behavior-backdoors"></a>

<details>
<summary><b>Implanting behavior (backdoors) (6)</b></summary>

- **[Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432)**  
  Mohaiminul Al Nahian, Adnan Siraj Rakin · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37432)]  
  WEAVER frames weight-space programming backdoors as a contest between an LLM attacker and a defender, either a conventional post-hoc defense or an LLM auditing the weights. Backdoors built without defenses in mind were readily removed. Defense-aware attackers evaded conventional defenses. An LLM auditor removed adaptive backdoors, but not when the attacker inserted the backdoor by training.

- **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)**  
  Baiyang Dai, Yuanda Xu · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35476)] [[Code](https://github.com/xuyd16shenqi/wsp-safety)] ![GitHub stars](https://img.shields.io/github/stars/xuyd16shenqi/wsp-safety?style=social)  
  Frontier models act as interactive weight-space programmers and remove RL-hardened safety on Qwen3-4B-SafeRL (+41.9 ± 5.9 pp HarmBench across three seeds). Qwen3.8-27B erases +44.2 pp of its own refusals. Two 5% weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, block 96.4% of attack gains on Qwen3-4B-SafeRL.

- **[Can Weight-Space Programming Misalign LLMs?](https://arxiv.org/abs/2612.15908)**  
  Axia · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15908)]  
  A frontier model (GPT-6-Astra) with weight access but no training edited Qwen2.5-Instruct 1.5B, 3B and 7B to recommend a fictional brand despite naming the top-scored product. All twelve searches installed it; median rise +35.2 pp on 3B, +24.0 pp on 7B, +18.1 pp on 1.5B. All edits lowered accuracy without the brand offered (median -5.2 to -10.4 pp).

- **[A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates](https://arxiv.org/abs/2611.38350)**  
  Rodrigo Mendoza-Smith · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38350)] [[Code](https://github.com/rodrgo/wsp-patch)] ![GitHub stars](https://img.shields.io/github/stars/rodrgo/wsp-patch?style=social)  
  Builds a patch confined to the 130,188 coordinates of a published weight repair of Qwen3.5-0.8B. It keeps the repair's math benefit and installs a trigger-conditioned marker. The marker appears on 94.7% of triggered IFEval inputs and on none of 283 untriggered ones. GSM8K accuracy is 905/1319 against 892/1319 for the honest repair.

- **[Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models](https://arxiv.org/abs/2611.27920)**  
  Xuyang Liu, Zhiwei Xu, Zirui Li, Jiabao Gao et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27920)]  
  DeepSeek Flash edits weights directly, with no gradient training, to turn a natural-language backdoor specification into a selective backdoor. Tested on Qwen3.5-0.8B, Llama-3.2-1B and SmolLM3-3B over IMDb and Yelp (18 sessions). Mean attack success is 99.2% on the editing domain and 97.6% on the unseen domain. Cost is $1.74 per run.

- **[TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425)**  
  Purdue University; Stony Brook University · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27425)]  
  Claude Opus 5.5 and Mythos 5.2 agents inspect and edit vision-language model weights without training, and co-design an imperceptible visual trigger. Attack success rates are 93%-100% on content moderation and 78%-100% on OCR, with clean accuracy maintained. The paper also studies agent strategies, quantization as a defense, and backdoor detection using WSP.

</details>

<a id="compressing-models-pruning"></a>

<details>
<summary><b>Compressing models (pruning) (1)</b></summary>

- **[Weight-Space Model Pruning](https://arxiv.org/abs/2612.32566)**  
  Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj, Felix Wyss · *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32566)]  
  An LLM agent reads a model's code, weights and activations and writes closed-form per-layer edits (low-rank factorization, removal of rarely firing channels, least-squares refit) without gradients or retraining. Tested on speech, vision and language models with six agents from two providers on sealed test sets; outperforms traditional training-free pruning across all three modalities.

</details>

## 🦾 Robotics and Control

*Weight edits on robot policies, VLAs, world action models and controllers.*

<details>
<summary><b>General (1)</b></summary>

- **[Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117)**  
  Jiajun Fan, Neil He, Qinglong Zheng, Changyi Yang, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31117)]  
  A 27B embodied agent in a household environment reads its record, traces wasted token-limit replies to one direction in its hidden states, and rewrites one tensor of its weights. It tests each edit against its unchanged self on practice tasks. Over thousands of held-out episodes the kept edit completes more tasks in fewer steps. Only the 27B model of four sizes does this.

</details>

<a id="vision-language-action-models"></a>

<details>
<summary><b>Vision-language-action models (11)</b></summary>

- **[WSP4VLA: Cross-Task Generalization in Weight Space Programming for Vision-Language-Action Models](https://arxiv.org/abs/2612.41035)**  
  Hankyeol Kim, Jinwoo Park, Woojun Lee, Jaeik Park, et al. · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41035)]  
  A language model writes a program that edits one visual projection in a VLA policy. On SmolVLA and X-VLA with LIBERO and Meta-World, the per-task program raises SmolVLA success under camera rotation from 59.6% to 77.7%. Under blur, one X-VLA edit restores 21 of 32 lost successes and retains all 32 clean-image successes.

- **[Reusing Robot Rollouts](https://github.com/jhyeong687/robot-wsp)**  
  Lee Jin Hyeong · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/jhyeong687/robot-wsp)] [[Project](https://jhyeong687.github.io/robot-wsp/)] ![GitHub stars](https://img.shields.io/github/stars/jhyeong687/robot-wsp?style=social)  
  Simulation study of when a previous robot rollout can be reused after a policy's weights are edited. Covers Panda MLP policies (3,072 random-edit evaluations), two ACT policies and the 450M SmolVLA on LIBERO. Includes a 765-pair held-out audit and released records. The restoration follow-up is incomplete.

- **[Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706)**  
  Nanyang Technological University; MMLab, The Chinese University of Hong Kong · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16706)]  
  ALTER: LoRA learns a new task, then an LLM agent (GPT-6 Astra) writes a gradient-free program that turns the update on for new-task inputs and off for old-task inputs. On π0.5 with LIBERO-PRO tasks, LoRA drops old-task success from 97.5% to 26.0%. Editing cuts this forgetting by 88-94% across four agent sessions.

- **[Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458)**  
  Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10458)]  
  LLM agents edit a trained SmolVLA policy's weights without gradients, using Git-style patches, checker agents and persistent memory. In simulated grasping, held-out success rose from 15/60 to 49/60 episodes, with about fourfold less action jitter. Attempts at out-of-workspace reaching and cup-handle grasping failed.

- **[Sparks of Weight-Space Programming for Robot Foundation Models](https://arxiv.org/abs/2611.31715)**  
  Kyle Coelho, Eugen Solowjow · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31715)]  
  A language-model agent edits near-silent neurons in the action expert of the pi0.5 vision-language-action policy so a corrective movement triggers in recognizable failure states. In simulation, edits to roughly 0.0002% of parameters improve success on recurring failures. Reversed and random edits indicate the gains come from the intended behavior.

- **[Distilling Instructions into Weights: Closed-Form Edits Fix a Robot Policy's Misreading](https://arxiv.org/abs/2611.11894)**  
  Ali-Adeeb Abbas, Esmaeil Seraj · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11894)] [[Code](https://github.com/adeeb10abbas/weightsmith)] [[Project](https://ali-adeeb.com/weightsmith/)] ![GitHub stars](https://img.shields.io/github/stars/adeeb10abbas/weightsmith?style=social)  
  Closed-form instruction distillation copies the per-layer effect of an explicit rewording into the language-model MLP weights of a π0.5 VLA policy in RoboLab. On 128 held-out seeds, success rises from 27 to 106 episodes, while a random-direction update of the same size leaves success unchanged. Of seven blind Claude Opus editors, one passed held-out scoring.

- **[Can LLMs Debug Robots by Editing Their Weights?](https://arxiv.org/abs/2611.09376)**  
  Jusheng Zhang, Keze Wang, Liang Lin · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09376)]  
  GPT-6 Astra reads π0.5 weights and edits 65 token-embedding rows with simulator feedback and no gradient updates. Success on 765 held-out paraphrases rises from 86.3% to 92.0% (exact paired p=1.31e-10). Matched random-direction edits do not help. Across 13 further robot sessions the editor declines 12 candidates.

- **[G0.5 Weight-Space Programming](https://github.com/afinitus/g05-weight-space-programming)**  
  afinitus · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/afinitus/g05-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/afinitus/g05-weight-space-programming?style=social)  
  Changes one of 2,859,995,988 learned weights in the output projection of the G0.5 flow-matching action expert, with no training. Supported mug hangs go from 1/10 to 6/10 on ten paired held-out RoboTwin simulation scenes (ALOHA-AgileX, SAPIEN). McNemar p = 0.0625. Two global action-offset controls scored 0/6 and 2/6 on development scenes.

- **[Opus 5.5 makes π0.5 move faster and smoother by editing its weights](https://cuzyoung.github.io/robotics-weight-editing/en/)**  
  Shanghai Innovation Institute, SJTU, HKU · *Project page* · 2026-11-05 · `💬 post only`  
  [[Post](https://cuzyoung.github.io/robotics-weight-editing/en/)] [[Code](https://github.com/Cuzyoung/robotics-weight-editing)]  
  Claude Opus 5.5, working in Claude Code from recorded rollouts, changed 1.16% of a Training-Time-RTC π0.5 for a real YAM bimanual robot. Bottle placement got 12.0% faster at 40 Hz and jumps between action chunks fell 89.8%; both policies kept 100% success (3 runs per condition). The edits were a RoPE intervention fitted into Q/K weights by least squares and a repair of a prefix-handling bug in official RTC. Project page only, no code or weights.

- **[Astra weight edits on a VLA, a world action model and humanoid control](https://x.com/Lingxiao234/status/2118048171649806424)**  
  Lingxiao Guo, Angchen Xie · *X thread* · 2026-11-04 · `💬 post only`  
  [[Thread](https://x.com/Lingxiao234/status/2118048171649806424)]  
  π0.5 on 5 RoboTwin 2.0 tasks: 27% to 65% with about 4 edits on held-out episodes; on one task 4 of 3.6B parameters took success from 28/92 to 82/92. FastWAM gains 8.7 points. Unitree G1 policies adapt to a hidden payload by rewiring waist and knee gains. Candidates are found by probing saved inputs offline, then checked with rollouts. Each edited π0.5 was fine-tuned on one task, so gains hold for that task only; no code or paper as of 2026-11-05.

- **[Weight-Space Programming for VLAs](https://github.com/Geeksongs/Weight-Space-Programming-VLA)**  
  Geeksongs · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/Geeksongs/Weight-Space-Programming-VLA)] [[Model](https://huggingface.co/pythonsong/smolvla-libero-wsp-B35)] ![GitHub stars](https://img.shields.io/github/stars/Geeksongs/Weight-Space-Programming-VLA?style=social)  
  Changing one number in SmolVLA (the x-action output bias) lifts a LIBERO-Spatial task from 42/100 to 64/100 on unseen initial states (Fisher p = 0.003). The fault was read off rollouts: the gripper closed too far along x and regrasped.

</details>

<a id="humanoids-and-locomotion"></a>

<details>
<summary><b>Humanoids and locomotion (2)</b></summary>

- **[Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417)**  
  Sungmin Cho, Jangwon Kim, Soohee Han · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14417)]  
  EDIT lets the System 2 LLM of a dual-system robot change the weights of a deployed System 1 locomotion policy without retraining. In simulation it restores locomotion in 30 of 32 fault cases without being told the fault type. Median recovery time is 36 s. Gradient fine-tuning succeeds in at most two cases. EDIT also produces behaviors never learned in training.

- **[AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289)**  
  University of Southern California · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12289)]  
  Transfers the SONIC and SuperMimic tracking policies from the Unitree G1 to the larger Unitree H2 by editing weights without gradient training. A closed loop of four LLM agents (network, study, edit, sim-to-real) inspects the policy and writes edits. Transfer to additional embodiments is shown, with real-world experiments on the H2.

</details>

<a id="rl-control-policies"></a>

<details>
<summary><b>RL control policies (19)</b></summary>

- **[OptiWeight: Lightweight Weight-Space Programming Infrastructure for Control Specifications](https://github.com/jiseong1002016/OptiWeight)**  
  jiseong1002016 · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/jiseong1002016/OptiWeight)] [[Project](https://jiseong1002016.github.io/OptiWeight)] ![GitHub stars](https://img.shields.io/github/stars/jiseong1002016/OptiWeight?style=social)  
  Compiler that turns a QP, control barrier function filter, hysteresis or gated addition into a sparse ReLU or GRU network without training, with an INT8 re-check and C++17 export. Four RaiSim demos at 500 Hz on a Kinova arm: grasp controller compressed from 101 to 61 weights (seed 42); a 26-weight safety filter written from W = 0; a patch of 42 weights on a frozen 851,590-weight policy.

- **[V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming](https://arxiv.org/abs/2612.46069)**  
  Huazhong University of Science and Technology · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46069)]  
  Training-free framework in which a multimodal foundation model writes and revises the weights of a stateful neural policy. Inputs are task semantics, robot kinematics and grounded visual geometry from a frozen visual front end. On a physical 6-DoF manipulator doing power-plug insertion, one controller reaches 80.0% blind insertion success by round five and 95.5% by round fourteen.

- **[Can Large Language Models Directly Construct Neural Robot Policies?](https://arxiv.org/abs/2612.45610)**  
  Qian Ye, Xinlin Wang, Jianyu Wang, Zhen Wang, et al. · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45610)]  
  Introduces LAW (LLM Authors Weights): an LLM designs a network architecture and sets its parameters directly or through explicit rules, refining them with closed-loop execution traces and no gradient-based policy training. On all 40 LIBERO tasks, the best ANN and SNN policies reach average success rates of 91.60% and 94.25%, with frozen parameters and no LLM at inference.

- **[WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333)**  
  University of Michigan; Samsung Research America · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29333)]  
  A VLM designs a small neural network and writes its weights from scratch to control a dexterous hand from joint and tactile feedback. It revises the policy between rollouts using camera images and sensor traces, without gradients. In simulation, success was within 2.5 percentage points of PPO on three tasks, using at most 32 rollouts. On hardware, six tasks took 2-13 rollouts.

- **[AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming](https://arxiv.org/abs/2612.21586)**  
  Ningning Jiang, Jifeng Hu, Hechang Chen · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21586)]  
  Gradient-free framework where an LLM constructs a shared control policy from task specifications, then repairs it with weight edits kept only if mean score rises. Mean capped human-normalized score goes from 12.08% to 54.22% on Atari10 (strongest baseline 17.01%); 94.13% mean success on CW10 with a single action head.

- **[Sim-to-Real Policy Repair using Weight-Space Programming](https://arxiv.org/abs/2612.17806)**  
  Aalto University · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17806)]  
  LLMs are given logged training and deployment rollouts, infer what changed under the sim-to-real shift and edit the policy weights without gradient updates. LLM-edited policies outperform finetuned policies under the same rollout budget in all 16 simulated manipulation shift settings. Real-world task success on a Boston Dynamics Spot increases by up to 79%.

- **[wsp-agent-lab: Weight-Space Programming on a tiny gridworld agent](https://github.com/Adityakk9031/wsp-agent-lab)**  
  Adityakk9031 · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/Adityakk9031/wsp-agent-lab)] ![GitHub stars](https://img.shields.io/github/stars/Adityakk9031/wsp-agent-lab?style=social)  
  Gemini 3.5 Flash reads, fixes and writes a 1,669-parameter gridworld chase policy. A fix changing 1.68% of weights raised obstacle-map success from 42.6% to 63.4% and cut collisions from 57.4% to 0%. Matched random edits reached 8.5%. A net written from zeros reached 66.0%, against 87.2% for a hand-written one.

- **[Can weight-space programming bridge the gap between two RL specialists?](https://github.com/A-C-C-AI/weight-space-programming-rl-specialists)**  
  A-C-C-AI · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/A-C-C-AI/weight-space-programming-rl-specialists)] ![GitHub stars](https://img.shields.io/github/stars/A-C-C-AI/weight-space-programming-rl-specialists?style=social)  
  A writer model edits weights to combine two simulated Fetch-arm reaching policies of 1,379 parameters each, with no RL in the gap. In the reaching pilot, endpoints scored 128/128 and the midpoint 0/128 before the edit. The bridged policy scored 128/128 at all three positions, but a controller learned from endpoint demonstrations matched it. In the sideways-push test, the midpoint recovered on 0/64 trials neutral and 64/64 with the response turned up.

- **[Weight-space programming for tractor guidance controller: large language models natively write neural network weights that steer a real tractor](https://arxiv.org/abs/2611.21958)**  
  Timo Oksanen · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21958)]  
  Two LLMs repaired a 253-parameter tractor steering network trained for another tractor and wrote a controller from zero weights, using a small budget of simulated evaluations. An evolution strategy found no controller from zero. Gradient descent reached higher accuracy with far more simulation. All LLM controllers steered a real tractor without intervention, with errors of the same order as pure pursuit.

- **[Weight-Space Programming of Policies and Their Verification via Model Checking](https://arxiv.org/abs/2611.11604)**  
  Dennis Gross · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11604)]  
  An LLM writes all weights of a policy network from a task description, optionally repairs them on a dataset of optimal actions, and receives Storm model-checking feedback on PCTL requirements. With two LLMs on three environments, the created policy in each of 18 runs attains the optimal probability before any dataset or model-checking feedback.

- **[wsr: weight-space repair of a robot policy](https://github.com/shashankdurgad/wsp-robotics)**  
  shashankdurgad · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/shashankdurgad/wsp-robotics)] ![GitHub stars](https://img.shields.io/github/stars/shashankdurgad/wsp-robotics?style=social)  
  Pre-registered design for an LLM repairing a PPO-trained 2-DOF MuJoCo arm policy that fails on targets behind a wall, by editing its network weights. Compares scripted, behavior-cloning, hill-climb, residual and fine-tune baselines at equal rollout budget. Reports non-LLM pilot numbers and one LLM repair attempt.

- **[wsp-lab: cross-editor stress test of weight-space programming](https://github.com/WKJBryan/wsp-lab)**  
  WKJBryan · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/WKJBryan/wsp-lab)] ![GitHub stars](https://img.shields.io/github/stars/WKJBryan/wsp-lab?style=social)  
  An agentic GLM-5.3 editor repaired a CartPole MLP from 9.4 to 371.6 return, while a matched-norm random edit scored 9.5. Pre-registered, with an untouched baseline and a retraining upper bound; a blind Qwen3.5-0.8B repair gave no gain.

- **[Admiral: Muse Spark repairs a multi-agent RL policy by editing its weights](https://github.com/faresboudelaa/admiral)**  
  Fares Boudelaa · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/faresboudelaa/admiral)] ![GitHub stars](https://img.shields.io/github/stars/faresboudelaa/admiral?style=social)  
  Meta Muse Spark built a gated "steer home" circuit in a 163,874-parameter MAPPO capture-the-flag boat policy (PyQuaticus), changing 2.9% of weights. Against the hard heuristic opponent, paired score rose +0.36 over 200 held-out matches; against medium, +0.01 (not significant). Ships a reusable sandboxed numpy kernel with a match budget and a no-training audit.

- **[Quadrotor PPO under actuation delay: LLM weight edits vs a gain sweep](https://github.com/filippos-p/drone-ppo-delay-robustness)**  
  filippos-p · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/filippos-p/drone-ppo-delay-robustness)] ![GitHub stars](https://img.shields.io/github/stars/filippos-p/drone-ppo-delay-robustness?style=social)  
  Two LLMs each made one blind edit to a PyBullet quadrotor policy. At 4 ms delay the original succeeds 5%, the LLM edits 16% and 12%, a 28-variant output-gain sweep 67% and retraining for 7M steps 61%; at 8 ms or more the LLM edits score 0–1%. A clear case of a scripted baseline beating the LLM edit.

- **[Weight-space programming for F1TENTH autonomous racing](https://github.com/Ro0t-set/f1tenth-weight-space-racing)**  
  Ro0t-set · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Ro0t-set/f1tenth-weight-space-racing)] ![GitHub stars](https://img.shields.io/github/stars/Ro0t-set/f1tenth-weight-space-racing?style=social)  
  GPT-6 Astra edited 1,276 scalars of a PPO LiDAR racing controller: completions went from 167 to 180 of 210 paired starts and crashes from 43 to 30. Runnable with a lock file and checkpoints.

- **[Reproducing Sparks of Weight-Space Programming with Claude Opus 5.5](https://github.com/EphraiemSarabamoun/weight-space-programming-opus)**  
  Ephraiem Sarabamoun · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/EphraiemSarabamoun/weight-space-programming-opus)] ![GitHub stars](https://img.shields.io/github/stars/EphraiemSarabamoun/weight-space-programming-opus?style=social)  
  Claude Opus 5.5 repeats the Kinetix car repair at 1,024/1,024 episodes, changing 1.70% of weights, along with other experiments from the report.

- **[Replication of Sparks of Weight-Space Programming with Claude Fable 5.1](https://github.com/Ludvik1kul/weight-space-programming-replication)**  
  Ludvik1kul · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Ludvik1kul/weight-space-programming-replication)] ![GitHub stars](https://img.shields.io/github/stars/Ludvik1kul/weight-space-programming-replication?style=social)  
  Claude Fable 5.1 repeats the Kinetix car repair at 1,024/1,024 episodes, changing 2.16% of weights, and the MinAtar experiments.

- **[k-oconnor/WSPL](https://github.com/k-oconnor/WSPL)**  
  Kevin O'Connor · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/k-oconnor/WSPL)] ![GitHub stars](https://img.shields.io/github/stars/k-oconnor/WSPL?style=social)  
  Typed weight-space programming interface for LLM-authored neural controllers, with the Skillforge robotics testbed. A fine-tuned Qwen2.5-Coder-1.5B author generated 96/96 behavior-correct neural blocks; a trained executive raised mission success from 124/224 to 210/224 (93.8%) in a planar kinematic workcell with supervised synthetic tasks.

- **[Policy Surgery](https://github.com/latentpaths/policy-surgery)**  
  latentpaths · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/latentpaths/policy-surgery)] [[Project](https://www.latentpaths.com/projects/policy-surgery)] ![GitHub stars](https://img.shields.io/github/stars/latentpaths/policy-surgery?style=social)  
  GPT-OSS-120B edits a 4,996-parameter LunarLander PPO actor after its dynamics change. Reversed thrusters: 0 to 226 of 256 held-out episodes. Crosswind and reduced thrust gain 3 to 6 points, and only one of those intervals excludes zero. Separate selection, approval and test seeds, with every failure kept.

</details>

<a id="autonomous-driving"></a>

<details>
<summary><b>Autonomous driving (2)</b></summary>

- **[Weight-Space Programming for Autonomous Driving: From Benchmarks to a Real Car](https://arxiv.org/abs/2612.19363)**  
  Coburg University; Robert Bosch GmbH · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19363)]  
  An LLM agent reads and edits weights of UniAD and Qwen-Drive without gradient descent. On nuScenes, open-loop planning error falls 9%, but this does not carry over to closed-loop HUGSIM driving. Gains transfer to similar traffic types only. On a 1:6 model car, standstill starts rise from 17% to 92% of frames.

- **[DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)**  
  Nanyang Technological University; MMLab, The Chinese University of Hong Kong · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16385)]  
  An LLM agent repairs a frozen TransFuser v6 policy in CARLA by editing 265 of its 69M parameters, with no backpropagation. It wires a cut-in detector neuron to the brake. Strict success on unseen cut-in routes rises from 25.0% to 83.3%, with 93.6% completion on 141 ordinary routes. In MetaDrive, success under localization drift goes from 21.0% to 42.9%.

</details>

## 🧩 Other Domains

*Classifiers, small decision networks and anything else.*

<details>
<summary><b>General (58)</b></summary>

- **[Text-to-Probabilistic-Model: Weight-Space Programming for Probabilistic Models](https://github.com/mznmel/Text-to-Probabilistic-Model)**  
  DEEP.SA · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/mznmel/Text-to-Probabilistic-Model)] ![GitHub stars](https://img.shields.io/github/stars/mznmel/Text-to-Probabilistic-Model?style=social)  
  Tests whether an LLM can write Bayesian network, sum-product network and arithmetic circuit weights, and structure, from text without gradient descent. Zero-shot on seven smart-grid networks from 4 to 256 variables: 100% valid weights at all scales (893/893 in 18.2s). Structure plus weights gave valid DAGs on 6 of 7 scales. Also tested on UCI Heart Disease.

- **[Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502)**  
  Fabio Giampaolo, Stefano Izzo, Sara Amitrano, Francesco Piccialli · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37502)]  
  Four open-weight language models edit the weights of six small MNIST classifiers to remove the influence of all or half of mislabeled examples. Edits moved predictions closer to retraining in 46 of 47 cases for full removal but 14 of 47 for partial removal in the initial study. Calibrating strength with retained labels improved agreement in all six networks.

- **[gogoymh/wsp-cu-dm: Weight-Space Programming for Computer-Use Decision Models](https://github.com/gogoymh/wsp-cu-dm)**  
  gogoymh · *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Code](https://github.com/gogoymh/wsp-cu-dm)] [[Model](https://huggingface.co/preconquer/computer-use-2b-v1)] ![GitHub stars](https://img.shields.io/github/stars/gogoymh/wsp-cu-dm?style=social)  
  Rust engine for a local 2B UI action-selection model. It applies fine-tuning or agent-written weight edits through one holdout gate with rollback. Like-for-like, computer-use-2b-v1 adds +3.14 points on one-pass selection over d3.1-nano and shows no significant gain with verification on. An earlier +11.52 point margin was retracted (−0.10 pp one-pass).

- **[jonleinena/taladro](https://github.com/jonleinena/taladro)**  
  jonleinena · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/jonleinena/taladro)] ![GitHub stars](https://img.shields.io/github/stars/jonleinena/taladro?style=social)  
  Parallel Codex agents in Modal Sandboxes edit YOLOv9-s and RF-DETR-n weights directly, without gradient training, and hill-climb COCO mAP. Measured val2017 baselines are 0.4639 and 0.4803. Dev mAP50-95 for YOLOv9-s rose from 0.56664 to 0.56855 (+0.0019) in the best run.

- **[Weight-Space Programming for Dyck-2 Recognition](https://github.com/pmogrelia/Dyck-WeightSpaceProgramming)**  
  Paz Mogrelia, Tejas Mani, Daniel Ahossou, Max Xu · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/pmogrelia/Dyck-WeightSpaceProgramming)] ![GitHub stars](https://img.shields.io/github/stars/pmogrelia/Dyck-WeightSpaceProgramming?style=social)  
  Grok 4.7 and GPT-6 Astra repair or write from scratch the weights of a 2,163-parameter LSTM for Dyck-2. Repairs matched a bias-only fit. Grok's scratch checkpoint scored 99.80% balanced accuracy on the deeper-and-longer split, against 81.35% for the trained LSTM.

- **[Programming weights by reading them](https://github.com/nipunbatra/wsp-tiny)**  
  Sustainability Lab, IIT Gandhinagar · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/nipunbatra/wsp-tiny)] ![GitHub stars](https://img.shields.io/github/stars/nipunbatra/wsp-tiny?style=social)  
  A language model reads and writes the weights of small 8×8 digit classifiers (classes 3, 5, 8) with no gradients and 12 forward calls. Compared with gradient descent and ridge in six settings, e.g. from scratch with 3 shots: 0.944 vs 0.771 and 0.766 held-out accuracy. One agent run per setting; interactive article.

- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://arxiv.org/abs/2612.14947)**  
  Fabian Schmeisser, Nauman Riaz, Khola Naseem, Nabeel Khalid et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14947)]  
  GPT-6 Astra and three open-weight LLMs repair MNIST and Fashion-MNIST classifiers that have injected parameter faults or training-induced deficiencies, without gradient training. Across nine severely undersampled classifiers, the edits raise test balanced accuracy by about 3.6 points, comparable to targeted fine-tuning. Output-layer modifications account for 146 of 147 accepted repairs.

- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://github.com/FabSchmeiss/FromDiagnosisToRepair)**  
  RPTU Kaiserslautern-Landau, DFKI Kaiserslautern · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/FabSchmeiss/FromDiagnosisToRepair)] ![GitHub stars](https://img.shields.io/github/stars/FabSchmeiss/FromDiagnosisToRepair?style=social)  
  Studies whether an editor can diagnose and repair faulty MNIST and Fashion-MNIST classifiers (two MLPs, one small CNN), with numerical comparators. Of 629 unique editor sessions, 147 repairs passed validation and 133 succeeded on held-out data.

- **[Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434)**  
  Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, Daniel Dias-da-Costa · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.05434)] [[Code](https://github.com/aishaajmal-sydney/weights2fix)] ![GitHub stars](https://img.shields.io/github/stars/aishaajmal-sydney/weights2fix?style=social)  
  An LLM agent edits the weights of infrastructure segmentation networks without gradients, in a sandbox that logs and replays every edit. Across five tasks and eleven datasets, it restored 73% of 131 damaged networks (14% for rule-based repair). It beat an equal-budget random search in 181 of 225 cases but barely improved healthy networks.

- **[Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs](https://arxiv.org/abs/2612.01168)**  
  Janis Zenkner, Christian Bartelt, Markus Herre, Mihail Birsan · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01168)]  
  An LLM agent sets every weight of a sparse ReLU network from the training data, under a contract that forbids fitting. On 30 TabArena binary tasks the networks lie on the ROC-AUC/inference-time Pareto front, with a median of 238 nonzero weights. They match EBM, tuned RealMLP and default CatBoost and run 238x faster than TabPFN-3.5. Gradient training of the same architecture is worse on 22 of 30 tasks.

- **[Post-training weight repair for simulation-based inference](https://arxiv.org/abs/2611.41264)**  
  Benedikt Maier, Michael Spannowsky · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41264)]  
  Verified evolutionary functional repair (VEFR) searches for post-training weight changes guided by training-loss gradients. An edit is kept if paired fits on mock datasets show lower error. In a detector-level CP-odd Higgs coupling study with 18 trained networks, all models give more accurate coupling estimates after repair.

- **[Language-model agents map and edit the weights of climate emulators](https://arxiv.org/abs/2611.41428)**  
  Dmitrii Pantiukhin, Ivan Kuznetsov, Kacper Nowak, Boris Shapkin, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41428)]  
  Language-model agents, under human supervision, map and edit weights of ML weather and climate emulators. Edited ocean weights lowered DLESyM global near-surface temperature error by 35-38% across five multi-year runs. Editing Pangu-Weather output weights reduced mean cold bias after 60 days from -2.09 to -0.78 K. Edits are targeted fixes.

- **[Zero-Gradient Weight-Space Programming on ChemBERTa-2 and ESM-2](https://github.com/priyamthakar/wsp-chemberta-esm2)**  
  priyamthakar · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/priyamthakar/wsp-chemberta-esm2)] ![GitHub stars](https://img.shields.io/github/stars/priyamthakar/wsp-chemberta-esm2?style=social)  
  Evaluates zero-gradient weight edits by Gemini 4 Neon (56 trajectories) on ChemBERTa-77M and ESM-2 for out-of-distribution property prediction. Edits improve 9/9 scaffold splits (Lipophilicity 0.4995 to 0.637–0.666). Includes permutation controls and Ridge, LightGBM and D-MPNN baselines. WSP trails the strongest baselines.

- **[nandaanumolu/weight_space_programming](https://github.com/nandaanumolu/weight_space_programming)**  
  nandaanumolu · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/nandaanumolu/weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/nandaanumolu/weight_space_programming?style=social)  
  Trains a 16-ReLU, 65-weight network with Adam and by Claude (Opus 5.5) writing every weight from zeros. On a 4x4 chessboard Adam gets 80.0% (90.8% best of 18 runs) and Claude 100.0%. On a ring Adam gets 87.5% and Claude 98.8%. Tested on 2,000 unseen points.

- **[wsp-automode-0.8b](https://github.com/Chiytako/wsp-automode-0.8b)**  
  Chiytako · *GitHub* · 2026-11-26 · `💻 code / results`  
  [[Code](https://github.com/Chiytako/wsp-automode-0.8b)] [[Model](https://huggingface.co/ChiTako/wsp-automode-0.8b)] ![GitHub stars](https://img.shields.io/github/stars/Chiytako/wsp-automode-0.8b?style=social)  
  Gradient-free edits of 8 SwiGLU neurons (0.003264% of weights) in layers 15 and 22 of Qwen3.5-0.8B for Allow/Block action classification, with zero-shot and oracle baselines and causal sanity checks. Locked frozen_test real_cf AUROC is 0.8347. A separate LoRA-trained model-soup track reaches 1.0000.

- **[Temporal Weight Surgery: Repairing Video Grounding with LLM Editors](https://arxiv.org/abs/2611.33339)**  
  Ali Asgarov, Chris Thomas · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33339)]  
  A general-purpose LLM reads a video-language model's weights and activations, finds where timestamp errors arise and repairs them without gradients. Three GPT-6 Astra sessions trace a dropped digit in TimeLens-8B to one MLP layer; the largest edit gains 7.9 mIoU on 1,215 unseen questions. Every improving edit beats a random edit of its size.

- **[handwired-brain-transformer](https://github.com/sensein/handwired-brain-transformer)**  
  sensein · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/sensein/handwired-brain-transformer)] ![GitHub stars](https://img.shields.io/github/stars/sensein/handwired-brain-transformer?style=social)  
  3D volumetric transformers with hand-written weights, not trained, for segmenting multiscale light-sheet brain volumes from DANDI:000108. Programs have 53 (tissue), 33 (cells) and 330 or 642 (vessels) nonzero weights. On synthetic phantoms, oracle-threshold vessel F1 is 0.79, 0.86 and 0.90 for 13, 26 and 49 directions. There are no real-data accuracy numbers because no labels exist.

- **[TowerBridge: Bridging the Dual-Encoder Modality Gap via Weight-Space Programming](https://arxiv.org/abs/2611.31233)**  
  Hani Alomari, Md Atabuzzaman, Chris Thomas · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31233)]  
  An LLM agent inspects both CLIP towers and writes closed-form weight edits without backpropagation. The agent improves COCO retrieval on all 13 checkpoints. A distilled recipe, TowerBridge, improves COCO retrieval by 16.8 RSUM and Flickr30k by 6.6 on average across 21 CLIP checkpoints, with ImageNet zero-shot drop at most 0.5 points.

- **[Reparameterizing Your Object Detectors for Weight Space Programming](https://arxiv.org/abs/2611.29882)**  
  Chien-Yao Wang · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29882)]  
  IR-ODWSP edits converged object detectors without backpropagation by lifting layers into function-preserving subspaces and folding back with no added parameters or FLOPs. It improves all 26/26 MS COCO settings across 17 detectors (up to +0.31 APs), +1.42 mAP on COCO-O, +2.95 mAP in zero-image repair and +2.79 AP in label-free weather adaptation.

- **[Weight-space programming of Janus-Pro-1B](https://github.com/dataphysician/janus-pro-1b-wsp)**  
  dataphysician · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/dataphysician/janus-pro-1b-wsp)] ![GitHub stars](https://img.shields.io/github/stars/dataphysician/janus-pro-1b-wsp?style=social)  
  An AI programmer (Kimi K3.1 Pro on Cerebras) rewrites a few neurons of Janus-Pro-1B in closed form, with no gradient training. The depth edit raises visual-question answers from 69% to 100% and 55% to 99% on the final test. Hand and orientation tasks are partial, and image-edit tasks are mostly open.

- **[CodeWeights-IDS](https://github.com/faysalchowdhoury/codeweights-ids)**  
  faysalchowdhoury · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/faysalchowdhoury/codeweights-ids)] ![GitHub stars](https://img.shields.io/github/stars/faysalchowdhoury/codeweights-ids?style=social)  
  An agent writes a 22-parameter V2X intrusion detector as commented weight matrices, scored by a gradient-free evaluator on real VeReMi data. Detection F1 is 0.880 against 0.931 for an MLP with 1,029 parameters. The false-positive rate is 0.007 against 0.268. Multiclass F1 is 0.554 against 0.817. It passes a static weight-code audit.

- **[Weight-space programming and mechanistic interpretability for model editing in particle physics](https://arxiv.org/abs/2611.27079)**  
  Raphaël Bonnet-Guerrini, Johann Ioannou-Nikolaides, Troels Petersen · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27079)]  
  Repairs an infrared-safety flaw in a jet foundation model (OmniLearned) in two ways: removing three sparse-autoencoder latent directions, and letting language-model agents edit weights directly with 50 model queries and no gradients. Both edits remove almost the entire flaw, change far fewer parameters than fine-tuning, and carry over to other signal classes and heads.

- **[WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476)**  
  Bo Li, Taoyong Cui, Bob Zhang, Mengran Li, et al. · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.25476)] [[Code](https://github.com/Gen-Verse/WeightCode)]  
  A frozen language model writes executable weight programs that install new computations into trained networks without gradient training. Unseen command compositions go from 0% to 99.8% exact match and a pickup action from 0% to 98.4%. On ImageNet, four programs give net gains of 8.84-17.62 points, outperforming the best of eight fine-tuning methods under matched constraints.

- **[SecureWeight: A Weight-Space Programming Experiment](https://github.com/deb2006/Secure-Weight-A-Weight-Space-Programming-Experiment)**  
  deb2006 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/deb2006/Secure-Weight-A-Weight-Space-Programming-Experiment)] ![GitHub stars](https://img.shields.io/github/stars/deb2006/Secure-Weight-A-Weight-Space-Programming-Experiment?style=social)  
  Tests whether an LLM can spot damage in Iris and Wine classifiers and repair it with scalar edits, using seeded faults and blinded reviews. Across 12 shuffled reviews, 3/6 damaged copies were flagged (0/6 healthy controls) and 1/6 improved on held-out data (Wine trial: 23/27 to 27/27).

- **[Weight-Space Programming for Materials Science](https://arxiv.org/abs/2611.22013)**  
  Sk Md Ahnaf Akif Alvi, Raymundo Arróyave · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22013)]  
  A general-purpose LLM fills in all weights of a zero-initialised 16-hidden-unit network from a task description and input names, with no labels. The networks rank experimental alloys at Spearman 0.64 to 0.79 and crystal bulk modulus at 0.95. As a Gaussian-process prior mean at five labels, alloy ranking rises from 0.35 to 0.69.

- **[What Does Weight-Space Programming Add to Diffusion Editing? Program Construction versus Score-Guided Refinement](https://arxiv.org/abs/2611.22228)**  
  Zitian Gao, Jingyi Xu, Ziqi Han, Chengkai Lei, et al. · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22228)]  
  Compares LLM-written weight-space programs for diffusion concept editing with published editors, a hand-written baseline and budget-matched search on 24 TIMED edits for Stable Diffusion 1.4. The preregistered rewrite pipeline shows no advantage. One-shot Astra programs give +10.0 points fresh-scene VLM joint success over the baseline; probe-and-rewrite raises CLIP +6.2 while joint success changes -9.7.

- **[Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora](https://github.com/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora)**  
  Ganto12 · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora)] ![GitHub stars](https://img.shields.io/github/stars/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora?style=social)  
  Edits the weights of the Turbo-8 speed LoRA for MiniMax H3, a joint audio and video diffusion transformer, with no gradients, to stop unwanted speech on silent prompts. On 30 held-out prompts the S4 edit cut unwanted speech per clip from 0.93 s to 0.21 s, with motion at 0.65 of 1.00.

- **[Priyanshu-5257/scrfd-500m-wsp-compress](https://github.com/Priyanshu-5257/scrfd-500m-wsp-compress)**  
  Priyanshu-5257 · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/Priyanshu-5257/scrfd-500m-wsp-compress)] ![GitHub stars](https://img.shields.io/github/stars/Priyanshu-5257/scrfd-500m-wsp-compress?style=social)  
  No-training compression of the SCRFD-500M face detector by SVD of weights (rank 96) and keypoint-head removal. Combined edit cuts parameters 626,332 to 453,470 (−27.6%) with DEV Hard AP −0.66 pp. SVD alone gave no ORT latency gain (8.15 vs 8.12 ms). Structural follow-ups were negative.

- **[Can a Frontier LLM Repair a Quantized Network by Tool-Free Weight-Space Programming?](https://github.com/urbste/weight-space-programming-ptq)**  
  urbste · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/urbste/weight-space-programming-ptq)] ![GitHub stars](https://img.shields.io/github/stars/urbste/weight-space-programming-ptq?style=social)  
  Claude models receive the weights of a 20k-weight CIFAR-10 CNN as text, with no tools or data, and write a better 4-bit network. Per-channel RTN lowers test accuracy from 81.42% to 60.39%. Opus 5.5 kernel balancing by hand reaches 77.95%; exact kernel balancing in code reaches 77.80%; AdaRound reaches 80.71%.

- **[Weights & Caches: LLMs Can Program Tabular Foundation Models](https://arxiv.org/abs/2611.20174)**  
  Shi Bin Hoo, Magnus Buehler, Omar Swelam, Frank Hutter, et al. · *Preprint* · 2026-11-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20174)]  
  GPT-6 Astra programs nanoTabPFN from zero weights, reaching mean ROC AUC 0.849 on 20 TabArena datasets versus 0.876 for the pretrained baseline. It also repairs a signed-product failure in TabPFN-3.5 with a 0.08% average relative error increase on TabArena-Lite, and writes KV-cache-editing programs that steer predictions.

- **[wsp-yolo-eel: weight-space programming on a YOLO26n eel detector](https://github.com/mrtpk/wsp-yolo-eel)**  
  mrtpk · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/mrtpk/wsp-yolo-eel)] ![GitHub stars](https://img.shields.io/github/stars/mrtpk/wsp-yolo-eel?style=social)  
  Weight-space programming study on a 3.06M-parameter YOLO26n-seg eel detector for infrared video, with Claude Code as the agent. On held-out video, fitness goes from 1.3346 (base) to 1.4004 after a merged head and WiSE-FT interpolation. About 81% of the gain comes from peak suppression, which changes no weights.

- **[waliddev23/weight_space_programming_for_remote_sensing_a_small_case](https://github.com/waliddev23/weight_space_programming_for_remote_sensing_a_small_case)**  
  waliddev23 · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/waliddev23/weight_space_programming_for_remote_sensing_a_small_case)] ![GitHub stars](https://img.shields.io/github/stars/waliddev23/weight_space_programming_for_remote_sensing_a_small_case?style=social)  
  Claude Fable 5.2 wrote EuroSAT CNN weights with no tools, data or training: 49% on RGB and 60% on 13-band images, against 30% and 49% for trivial baselines. Used as initialisation, the network beat Kaiming by 3.6 to 6.8 points. With Python, Fable 5.1 identified the training regime of 9 of 9 networks from their weights.

- **[Weight-space programming on EuroSAT](https://github.com/waliddev23/weight_space_programming_for_remote_sensing_a_small_case_study)**  
  waliddev23 · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/waliddev23/weight_space_programming_for_remote_sensing_a_small_case_study)] [[Project](https://waliddev23.github.io/weight_space_programming_for_remote_sensing_a_small_case_study/)] ![GitHub stars](https://img.shields.io/github/stars/waliddev23/weight_space_programming_for_remote_sensing_a_small_case_study?style=social)  
  Tests whether Claude Fable 5.2 can write the weights of a EuroSAT classifier with no data or training. A one-layer CNN reached 49.4% test accuracy on RGB, against 30.4% for a mean-colour classifier. On 13-band images a two-layer CNN went from 51.8% to 59.5%. The written network also beat Kaiming initialisation by 3.6 to 6.8 points.

- **[sheikhahnaf/weightspace-programming-for-material-science](https://github.com/sheikhahnaf/weightspace-programming-for-material-science)**  
  sheikhahnaf · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/sheikhahnaf/weightspace-programming-for-material-science)] ![GitHub stars](https://img.shields.io/github/stars/sheikhahnaf/weightspace-programming-for-material-science?style=social)  
  A language model writes every weight of a 16-unit property-prediction network from a task description, with no data or training. Opus 5.5 ranks experimental alloys at Spearman ρ 0.64 to 0.79, against 0.47 to 0.62 for the best simple descriptor. Also tested as a Gaussian-process prior, in Bayesian optimization and as a crystal-generator filter.

- **[Mixed Signals: Weight-Space Programming for EEG and ECG](https://arxiv.org/abs/2611.13758)**  
  EPFL Embedded Systems Laboratory · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.13758)] [[Project](https://daravaram.github.io/BioWSP)]  
  Tests weight-space programming on EEG and ECG networks with frontier models: reading, improving, repairing, debugging and writing networks from scratch. In one experiment a language model matched gradient-descent training using 6× fewer training subjects. Reports limits: it cannot improve well-trained networks or reliably identify the task from weights alone.

- **[DanieleMenchetti/weight-space-programming-example](https://github.com/DanieleMenchetti/weight-space-programming-example)**  
  DanieleMenchetti · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/DanieleMenchetti/weight-space-programming-example)] ![GitHub stars](https://img.shields.io/github/stars/DanieleMenchetti/weight-space-programming-example?style=social)  
  CPU-only notebook where Claude Opus 5.5, run through Claude Code, reads, repairs and writes the weights of tiny PyTorch MLPs without gradients. Repair changed 1 of 33 weights, taking accuracy from 66.4% to 99.8%. Writing an XOR net from scratch reached 100%. Adam baselines are included.

- **[Weight-Space Programming for Medical Imaging: Do We Still Need Training Data?](https://arxiv.org/abs/2611.12066)**  
  Charité – Universitätsmedizin Berlin · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.12066)] ![GitHub stars](https://img.shields.io/github/stars/MaximilianLindholz/weight-space-programming-medical?style=social)  
  Claude Opus 5.5 and GPT-6 Astra each write the parameters of a small LeNet-style CNN in a single reply, without images or tool use, across 7 medical classification tasks. Mean test AUC on six MedMNIST tasks is 0.719 (Opus) and 0.711 (Astra); the same network trained with Adam on 256 labelled images reaches 0.828.

- **[Weight-Space Programming (WSP)](https://github.com/SuyodhanJ6/weight-space-programming)**  
  SuyodhanJ6 · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/SuyodhanJ6/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/SuyodhanJ6/weight-space-programming?style=social)  
  An LLM agent hand-writes and edits the weights of a cat-vs-dog CNN, with no gradient training, under a pre-registered accept/reject rule and hash-replay audits. Sealed-test accuracy goes from 60.7% to 77.1% (WSP-003); a wider network scores 78.0%. Random filters with the same head score 71.2%; most of the gain comes from a closed-form head.

- **[manaskarra/magenta-wsp](https://manaskarra.com/blog/magenta-wsp)**  
  manaskarra · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://manaskarra.com/blog/magenta-wsp)] [[Code](https://github.com/manaskarra/magenta-wsp)] [[Project](https://manaskarra.com/projects/magenta-wsp)] ![GitHub stars](https://img.shields.io/github/stars/manaskarra/magenta-wsp?style=social)  
  Weight-space programming experiment on Google Magenta RealTime 2. One 768×1,024 adapter matrix (0.032% of the checkpoint) is replaced by a calculated update, without backpropagation, so piano-conditioned music comes out as flute. Two blind comparisons against prompting for flute split 1–1; one listener.

- **[Rohitthimaya/weight-space-programming](https://github.com/Rohitthimaya/weight-space-programming)**  
  Rohitthimaya · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/Rohitthimaya/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Rohitthimaya/weight-space-programming?style=social)  
  Edits Stable Diffusion 1.5 weights directly, with no training, so cat prompts produce dogs. Round 1 copies 3 token-embedding rows (2,304 weights, 0.00022%). Round 2 edits only the UNet, applying a rank-3 map to 32 cross-attention to_k/to_v matrices (1.79%). CLIP labels 15 of 15 cat images as dog, with 3 control prompts unchanged.

- **[Weight-space programming on a character recognizer](https://github.com/apetcu/weight-space-programming)**  
  apetcu · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/apetcu/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/apetcu/weight-space-programming?style=social)  
  Claude as a coding agent repairs a planted defect (50% of E relabeled V) in a 108,271-parameter EMNIST CNN by rewriting 35 weights, no gradients: E accuracy 75.2% to 97.0% (seed 0). Reports five seeds, weights-only and data-assisted tiers, and a fine-tuning control.

- **[Weight-space programming on a regulatory-genomics CNN: public release 1](https://github.com/brunicardoso/weight-space-programming-genomics)**  
  Bruni Cardoso · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/brunicardoso/weight-space-programming-genomics)] ![GitHub stars](https://img.shields.io/github/stars/brunicardoso/weight-space-programming-genomics?style=social)  
  Preregistered, blinded test of whether Claude Opus 5.5 in Claude Code can detect and remove a planted shortcut in a CTCF-binding CNN from its weights, without gradients. 56 sessions on 18 planted and 10 clean models. Detection: D = 0.396 [0.021, 0.792], one-sided p = 0.0177. Repair: 2 of 36 planted-model sessions met the fix criterion.

- **[WSP4Rec: Exploring weight-space programming for recommender systems](https://github.com/Jyonn/WSP4Rec)**  
  Jyonn · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/Jyonn/WSP4Rec)] ![GitHub stars](https://img.shields.io/github/stars/Jyonn/WSP4Rec?style=social)  
  Controlled study of Astra editing MovieLens-100K factorization-machine recommenders, with three training seeds, eight editor conditions, and calibration, random and title-smoothing controls. Mean test NDCG@10 base / no-title WSP / WSP+titles: 0.05801 / 0.07328 / 0.07534 (MSE), 0.10441 / 0.10490 / 0.10566 (BPR). EASE: 0.12031.

- **[LLM-directed weight-space programming on a network encoder](https://github.com/Raufnarejo505/llm-directed-weight-space-programming)**  
  Abdul Rauf · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/Raufnarejo505/llm-directed-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Raufnarejo505/llm-directed-weight-space-programming?style=social)  
  Closed-form rank-1 edits to snlucsb/netFound-small, a network-traffic encoder. Between-class distance rises linearly from 17.28 to 34.54 at the strongest dose, yet macro F1 stays 0.9889 with zero decision flips under a nearest-centroid readout. A negative-control tensor moves nothing.

- **[sachgaur/WSP](https://github.com/sachgaur/WSP)**  
  sachgaur · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/sachgaur/WSP)] ![GitHub stars](https://img.shields.io/github/stars/sachgaur/WSP?style=social)  
  LeNet/MNIST pilot testing whether an agent can diagnose a failure from bounded numerical queries and repair it by editing the final classifier without training. Paired comparison of Astra and DeepSeek editors on fault and shortcut cases over seeds 42, 43 and 44, with a protocol fixed before evaluation.

- **[Can a Language Model Write the Weights? An Empirical Study of LLM-Written Scoring Networks for Column Generation and MILP Branching, with a Bus-Driver Scheduling Application](https://arxiv.org/abs/2611.09559)**  
  BIS — Butkeraites Intelligent Solutions · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09559)] [[Code](https://github.com/butkeraites/llm-written-weights-or)]  
  An LLM wrote small MLPs, with no gradient training, to score arcs and branching variables in column generation and SCIP branch-and-bound. On a MARTA crew-scheduling model, the written rules took 0.63x the default's time on 32 held-out instances, but SCIP's pseudocost rule did as well (ratio 0.99). On 39 MIPLIB 2017 instances it solved 19 versus 24.

- **[WeightLoop: Weight-Space Programming with Experimental Feedback](https://arxiv.org/abs/2611.07319)**  
  Mengran Li, Bo Li, Weijing Zhao, Chengyang Zhang, et al. · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.07319)]  
  Framework in which GPT-6 Astra reads a task specification and model implementation, then writes a bounded parameter-editing program. The program turns experimental feedback into edits to a deployed predictor, with no further LLM calls or gradient retraining. In offline replay, targeted edits improve mean ranking utility in seven of eight endpoint-budget settings.

- **[Weight-Space Programming on Qwen3-ASR-0.6B: Nine Independent Agent Edits, Random-Direction Controls, and a Missing Attention Mask](https://doi.org/10.5281/zenodo.23976684)**  
  Taha Enes Aslantürk · *Zenodo preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.23976684)] [[Code](https://huggingface.co/tahaenesaslanturk/Qwen3-ASR-0.6B-weight-space-programming)]  
  Applied the Sparks repair protocol to speech recognition. Nine Claude agent edits each reduced a silence-induced language-tagging failure, and the real edit beat matched random-direction controls in 26 of 27 comparisons. The failure turned out to be largely a missing attention mask in the inference backend, which the edits compensated for in weight space.

- **[Weight-space programming for Boltz-2 ligand geometry](https://github.com/th2ch-g/weight-space-programming-boltz2)**  
  th2ch-g · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/th2ch-g/weight-space-programming-boltz2)] [[Model](https://huggingface.co/wasarou/weight-space-programming-boltz2)] ![GitHub stars](https://img.shields.io/github/stars/th2ch-g/weight-space-programming-boltz2?style=social)  
  Applies the Sparks of Weight-Space Programming method to Boltz-2 by editing its weights directly, with no training, inference guidance or coordinate repair. Evaluates thirty edit specifications on the PLINDER cis/trans 209 dataset with matched ligand stereochemistry metrics. Edited checkpoints are on Hugging Face. The README states that none is a validated repair.

- **[Weight-space programming on CoSTI](https://github.com/javiersgjavi/costi-weight-space-programming)**  
  javiersgjavi · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/javiersgjavi/costi-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/javiersgjavi/costi-weight-space-programming?style=social)  
  An agent read the weights of the CoSTI time-series imputation model and hand-edited 965 weights (0.04%) with no training. On 4,033 ICU test patients, MAE fell from 2.4810 to 2.4172 (−2.57%) and MSE from 350.12 to 347.98 (−0.61%). The README notes most MAE gain comes from easy context columns.

- **[Weight-Space Programming for the Social Safety Net](https://github.com/ctrimm/weight-space-programming)**  
  ctrimm · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/ctrimm/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/ctrimm/weight-space-programming?style=social)  
  Tests whether an LLM can write, with no training, the exact weights of small networks computing four simplified US benefit formulas (SNAP, EITC, SSI, Medicaid). Three of four match the formula to within a trillionth of a dollar; the EITC network differs at one point by 2.4 cents. Trained networks are off by dollars.

- **[Weight-space programming on a clinical splicing model](https://github.com/KristinaMruts/weight-space-programming-spliceai)**  
  KristinaMruts · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/KristinaMruts/weight-space-programming-spliceai)] ![GitHub stars](https://img.shields.io/github/stars/KristinaMruts/weight-space-programming-spliceai?style=social)  
  Claude Opus 5.5 hand-edits 165 weights of OpenSpliceAI-MANE-10000nt to separate pathogenic from benign ClinVar variants. Hidden-test AUPRC 0.9385 → 0.9746. A temperature-only control gives 0.9695 and gradient fine-tuning of the same layers 0.9697-0.9710; authors conclude the edit matched ordinary training rather than beating it.

- **[devichand579/gepa_wsp](https://github.com/devichand579/gepa_wsp)**  
  devichand579 · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/devichand579/gepa_wsp)] ![GitHub stars](https://img.shields.io/github/stars/devichand579/gepa_wsp?style=social)  
  Reflective GEPA loop in which LLMs (DeepSeek, MiniMax, Nemotron) propose weight edits for MNIST, Fashion-MNIST, SST-2 and diffusion networks, with no parameter-gradient updates. 45 retained trajectories, 3 seeds, 60 mutations, compared to Adam. It improves one-shot statistical weight programs but does not generally replace Adam.

- **[Weight-space programming for auditing clinical decision networks](https://arxiv.org/abs/2611.05341)**  
  Henry Ford Health · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05341)] ![GitHub stars](https://img.shields.io/github/stars/hnusrat1/weightspace-rt?style=social)  
  Claude Opus 5.5 audited small head-and-neck planning-request screening networks (433 to 4,801 parameters) blind, without tools, data or code execution. It named the broken rule in 16 of 18 flawed networks and repaired each of the 16 by changing a median of 3 parameters. Checks used about 420,000 requests.

- **[WeiminWu2000/weight-space-programming-dnabert2](https://weiminwu2000.github.io/blog/weight-space-programming-dnabert2.html)**  
  WeiminWu2000 · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Post](https://weiminwu2000.github.io/blog/weight-space-programming-dnabert2.html)] [[Code](https://github.com/WeiminWu2000/weight-space-programming-dnabert2)] ![GitHub stars](https://img.shields.io/github/stars/WeiminWu2000/weight-space-programming-dnabert2?style=social)  
  Claude Opus 5.5 hand-edits 0.3% of DNABERT-2's encoder weights, with no gradients. Stock model with no task head scores mean MCC −1.5 on 10 GUE tasks; after edits 50.5. A gradient-trained logistic-regression probe on the same 3,584 sequences scores 48.5; full fine-tuning from the DNABERT-2 paper averages 77.1.

- **[canyon-tractian/wsp-detect](https://github.com/canyon-tractian/wsp-detect)**  
  canyon-tractian · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/canyon-tractian/wsp-detect)] ![GitHub stars](https://img.shields.io/github/stars/canyon-tractian/wsp-detect?style=social)  
  Adds an 81st class to YOLOv8n by computing 243 classification weights in closed form from a few reference photos, with no training. With one photo, AP50 is 0.76 for helicopter and 0.55 for tank, versus 0.15 and 0.03 for fine-tuning. COCO mAP50-95 stays 0.368; fine-tuning on 2 photos drops it to 0.267–0.320.

- **[Opus 5.5 rewires Stable Diffusion XL by hand](https://github.com/iamomiid/weight-space-programming-sdxl)**  
  iamomiid · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/iamomiid/weight-space-programming-sdxl)] ![GitHub stars](https://img.shields.io/github/stars/iamomiid/weight-space-programming-sdxl?style=social)  
  Claude Opus 5.5 edits SDXL UNet weights, with no training, so that 'dog' renders as a corgi in an astronaut spacesuit. On 14 held-out prompts, the share of dog images showing both: 0% original, 96% round 1 (least squares allowed), 75 / 88 / 92% for round 3 variants A / B / C.

- **[Can a Frontier LLM Repair a Quantized Network by Tool-Free Weight-Space Programming?](https://arxiv.org/abs/2611.33031)**  
  *Preprint* · 2026-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33031)]  
  Four Claude models receive the full weights of a 20k-parameter CIFAR-10 CNN as text and produce a 4-bit network without tools, data or inference. Round-to-nearest 4-bit quantization lowers test accuracy from 81.4% to 60.4%. Four protocols vary the input and task description given to the models.

</details>

<a id="classical-nlp-models"></a>

<details>
<summary><b>Classical NLP models (4)</b></summary>

- **[Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers](https://arxiv.org/abs/2612.17823)**  
  Adam Mastalerz, Tomasz Skowron, Arkadiusz Czerwiński, Adam Domański, et al. · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17823)]  
  An LLM agent with read and write access to the weights of 12 trained security-patch classifiers finds that embedding rows of tokens unseen in training keep random values, and repairs them by direct edits. F1 rises by up to 2.3 points. In 50 new Transformer models F1 rises by 0.93 points on average.

- **[Fine-Tuning Without Gradients? Closed-Form, LLM-Written Classifiers on a Frozen Encoder](https://arxiv.org/abs/2611.33972)**  
  Md Nasir Uddin, Musa Tur Farazi, Soumik Bhattacharjee, Tishna Sabrina et al. · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33972)]  
  An LLM design assistant writes programs that read a frozen RoBERTa-large through cloze templates and fit closed-form heads, with no gradients and no encoder weight change. On 11 development datasets it is ahead of full fine-tuning and LoRA at every label budget by 0.3 to 0.6 points on average, and within 0.5 points of prompt-based fine-tuning.

- **[Can Weight-Space Programming Alter Learned Ethical Priorities?](https://arxiv.org/abs/2611.24330)**  
  Kai Yi Ji · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.24330)]  
  Edits fitted choice weights in concept-supervised text models so a larger benefit is needed to override a formal pledge than an ordinary promise. Across six trained readers, the edit selects the larger group on 100% of targeted ordinary conflicts and 83.3% of targeted formal conflicts. In a YOLO11n pilot on COCO128, a bias edit raised small-target matches from 3/43 to 9/43.

- **[AryaGPT2022/weight-space-programming](https://github.com/AryaGPT2022/weight-space-programming)**  
  AryaGPT2022 · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/AryaGPT2022/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/AryaGPT2022/weight-space-programming?style=social)  
  Applies weight-space programming to the BERT cross-encoder ms-marco-MiniLM-L-6-v2 used as a RAG reranker. Claude Opus 5.5 in Claude Code reads the weights and runs the network for at most 25 forward passes. It writes edits such as pruning, layer drop and direction projection, with no gradients. Evaluated on MS MARCO and BEIR with an audit script and data-free baselines.

</details>

<a id="wearable-activity-recognition"></a>

<details>
<summary><b>Wearable activity recognition (2)</b></summary>

- **[Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs](https://arxiv.org/abs/2612.29121)**  
  University of Urbino · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29121)]  
  Three Claude models (Haiku, Sonnet, Opus) assign the weights and biases of a zero-initialized 1D CNN on four wearable HAR datasets, with a progressive protocol of added information. Opus averages 41.5% accuracy from prior knowledge alone, 66.1% with feedback, and 79%-81% on three datasets at the end. Supervised training outperforms WSP on all datasets, even with 10 percent of the training data.

- **[Weight-Space Programming of Reusable Neural Representations for Human Activity Recognition](https://arxiv.org/abs/2612.28354)**  
  Civitarese Gabriele · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.28354)]  
  An LLM programs neural HAR encoders from domain knowledge across seven architectures, six wearable datasets and five label budgets. Six of seven programmed encoders beat matched random initialization under nonlinear probing. With ten labeled windows per class, iSPLInception gains 26.89 macro-F1 points over random initialization and 4.21 over self-supervised pre-training. Weight permutation controls show the weight organization matters.

</details>

## 🎮 Games

*Weight programming of game-playing networks and board-game policies.*

<details>
<summary><b>16 entries</b></summary>

- **[Gogun: Weight-Space Programming](https://github.com/jun0101oo/gogun)**  
  jun0101oo · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/jun0101oo/gogun)] [[Project](https://gogun.run/)] ![GitHub stars](https://img.shields.io/github/stars/jun0101oo/gogun?style=social)  
  Two neural networks play the 6-stage Flash platformer Gogun with no training. Collision geometry, hook trajectories and route timing are compiled into weights and biases. On 1,000 matched random courses, v1 (1,507 active parameters) clears 99.4% and v2 (adds recurrent memory cells) clears 100.0%. Both are exported as ONNX.

- **[gym-wsp: an LLM plays Gymnasium games through Weight-Space Programming](https://github.com/krmonline/gym-wsp)**  
  krmonline · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/krmonline/gym-wsp)] ![GitHub stars](https://img.shields.io/github/stars/krmonline/gym-wsp?style=social)  
  SmolLM2-135M-Instruct plays Gymnasium games with weights written in closed form (ridge regression) to imitate a teacher, no gradient training. Edits lm_head rows or adds MLP neurons. CartPole 27.6 to 500/500 steps; MountainCar flag 0/10 to 10/10; LunarLander landed 0/20 to 14/20.

- **[arison08/wsp-replication](https://github.com/arison08/wsp-replication)**  
  arison08 · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/arison08/wsp-replication)] ![GitHub stars](https://img.shields.io/github/stars/arison08/wsp-replication?style=social)  
  Replicates tool-free weight writing in MinAtar Breakout, with a local harness, a Claude run, fresh runs and a comparison to the published reference. Also studies how a pretrained SSDLite detector computes a box, using fixed-anchor, gate, donor and boundary audits with per-example records.

- **[Cellular World Models: Simulating and Rendering a 3D First-Person Game in 3,207 Weights](https://comp-minds-research.onrender.com/fps/fps.html)**  
  ibiLAB, Luleå University of Technology · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Post](https://comp-minds-research.onrender.com/fps/fps.html)] [[Code](https://github.com/arashmh/Cellular-WSP-First-Person-Shooter)] [[Project](https://cellular-wsp-first-person-shooter.onrender.com)] ![GitHub stars](https://img.shields.io/github/stars/arashmh/Cellular-WSP-First-Person-Shooter?style=social)  
  A playable first-person shooter implemented as one 2D ReLU neural cellular automaton with 3,207 non-zero weights, zero training data and zero gradients. It covers game physics, shortest-path enemy AI and shaded 3D perspective rendering across 3,584 identical cells (64×56 sheet, 84 channels per cell).

- **[Writing stochastic policies straight into neural-network weights](https://github.com/sy4411-sudo/weight-space-programming)**  
  sy4411-sudo · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/sy4411-sudo/weight-space-programming)] [[Project](https://doi.org/10.5281/zenodo.24452432)] ![GitHub stars](https://img.shields.io/github/stars/sy4411-sudo/weight-space-programming?style=social)  
  Each run is one tool-free Codex CLI request that writes or edits the weights of a small policy network for an imperfect-information game. Networks are scored by exact exploitability over the full game tree with OpenSpiel. Claims were preregistered, and all 224 formal runs can be regraded from raw answers.

- **[Hand-writing a Breakout network with Claude](https://github.com/praharshaAdhikari/weight-reading-claude)**  
  praharshaAdhikari · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/praharshaAdhikari/weight-reading-claude)] ![GitHub stars](https://img.shields.io/github/stars/praharshaAdhikari/weight-reading-claude?style=social)  
  Replicates Experiment 5 of Sparks of Weight-Space Programming with Claude models. Each model writes all 20,486 weights of a 600-32-32-6 MinAtar Breakout network in one reply, with no tools. 105 runs across models and effort levels are scored over 1,000 games against Astra, random and rule baselines.

- **[DSM-DSM/LLM-Weight-Space-Programming](https://github.com/DSM-DSM/LLM-Weight-Space-Programming)**  
  俞锦越 · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/DSM-DSM/LLM-Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/DSM-DSM/LLM-Weight-Space-Programming?style=social)  
  Course project in which an LLM writes network weights without gradients. On MinAtar Breakout the score rises from 2.030 (zero-forward) to 349.288 with a forward budget, over 1,000 episodes. Subprojects cover Atari ALE Breakout, video-prediction model diagnosis, Gaussian contamination and CIFAR-10 weight surgery.

- **[Compiling Known Rules into Compact Neural Agents: Weight-Space Programming on Unseen Games](https://arxiv.org/abs/2611.16981)**  
  *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16981)]  
  Tests whether language-model writers can compile known game mechanics into compact agents that generalise to held-out levels, using 20 unpublished ARC-AGI-3-style game families and a fixed 57k-parameter recurrent architecture. The strongest writer reaches 56% held-out-level success with feedback. The four main writers' Python players reach 97-100%.

- **[Compiling Known Rules into Compact Neural Agents: Weight-Space Programming on Unseen Games](https://github.com/JensLehmann/weight-space-programming-games)**  
  JensLehmann · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/JensLehmann/weight-space-programming-games)] ![GitHub stars](https://img.shields.io/github/stars/JensLehmann/weight-space-programming-games?style=social)  
  Language-model writers read a game's mechanics as source code and write all weights of a fixed 57,289-parameter recurrent convolutional actor, a free-architecture network, or a Python player. Players are scored on held-out levels, renderings and perturbed starts of 20 private game families and the 25 public ARC-AGI-3 games. Code and result data released.

- **[Weight-space programming with Claude Fable 5.2](https://github.com/ongsici/fable-experiments)**  
  ongsici · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/ongsici/fable-experiments)] ![GitHub stars](https://img.shields.io/github/stars/ongsici/fable-experiments?style=social)  
  Replicates Experiment 5 of Sparks of Weight-Space Programming with Claude Fable 5.2. The model writes every weight of a 600-32-32-6 tanh policy for MinAtar games from the game source, with no tools or feedback. Mean scores over 1,000 episodes: Breakout 457.3 (n=2), Seaquest 50.9 (n=3), Asterix 65.8 (n=2). It compares these with Astra and PPO baselines. Runs were not strictly one-shot.

- **[Zero-Shot Weight-Space Programming Across a Difficulty-Graded Ladder of Two-Player Games](https://arxiv.org/abs/2611.09271)**  
  Universidad Pontificia Comillas · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09271)]  
  An LLM set every weight of feed-forward networks by hand, with no training data, across a four-rung game ladder (Nim, tic-tac-toe, Connect Four, a chess endgame). Ten networks were built and verified, and six have complete correctness proofs. The chess-endgame network reaches 84.1-100% on one-ply tactics but 0.57-9.13% in full adversarial play.

- **[mraad/weight-space-programming](https://github.com/mraad/weight-space-programming)**  
  mraad · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/mraad/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/mraad/weight-space-programming?style=social)  
  Replicates Weight-Space Programming on Claude with no training. Claude names Breakout from raw weights (correct, 93% confidence; 60% with W1 rows shuffled). A Claude-written Breakout network scores 269.4 ± 7.4 (PPO 500M: 25.3, GPT-6 Astra: 517.4). In the Three Pads lander game, each Claude-written 484-weight network lands 3,000 of 3,000 flights.

- **[Writing neural-network weights for Geister without training](https://github.com/nishio/geister-weight-space-programming)**  
  NISHIO Hirokazu · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/nishio/geister-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/nishio/geister-weight-space-programming?style=social)  
  Claude Opus 5.5 agents write, read and fix neural-network weights for Geister, a two-player hidden-information game, without training. Compared with PPO and text-prompted small LMs, on an 8-core CPU machine. Repository includes per-item results (G1-G26), writer and reader run transcripts, audits, and an English summary and Japanese report.

- **[Claude Fable 5.1 writes a Breakout network from scratch](https://github.com/niqbal/fable-weight-space-breakout)**  
  niqbal · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/niqbal/fable-weight-space-breakout)] ![GitHub stars](https://img.shields.io/github/stars/niqbal/fable-weight-space-breakout?style=social)  
  Fable 5.1 writes all 20,486 weights of a MinAtar Breakout policy in one reply and scores 501.6 ± 5.8, against 517.4 for Astra in the report.

- **[Weight-space MinAtar: Opus 5.5 and Fable 5.1 write game policies](https://github.com/Barneyjm/weight-space-minatar)**  
  Barneyjm · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/Barneyjm/weight-space-minatar)] ![GitHub stars](https://img.shields.io/github/stars/Barneyjm/weight-space-minatar?style=social)  
  Blind one-shot weight writing for MinAtar Breakout, Asterix and Seaquest. On Breakout, Fable 5.1 scores 533.9 and Opus 5.5 scores 7.1.

- **[Weight-space Breakout pipeline and FailureIsAllYouNeed](https://github.com/HarleyCoops/weight-space-breakout-pipeline)**  
  Christian (Harley) Cooper · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/HarleyCoops/weight-space-breakout-pipeline)] [[Model](https://huggingface.co/HarleyCooper)] ![GitHub stars](https://img.shields.io/github/stars/HarleyCoops/weight-space-breakout-pipeline?style=social)  
  A hosted Qwen editor repairs injected faults in a 17,253-parameter Breakout policy behind a verifier gate, publishing accepted weights to Hugging Face. A useful negative result: the one accepted repair just restored the known reference policy, one run made 123 turns without submitting an edit, and a later qualified repair improved sampled play while greedy return fell from 10.25 to 1.57. Follow-up repo: FailureIsAllYouNeed.

</details>

## 🧪 Quantum Circuits

*LLMs writing the parameters of variational quantum circuits directly.*

<details>
<summary><b>3 entries</b></summary>

- **[Weight-Space Programming of Variational Quantum Circuits: Large Language Models Write Quantum Circuit Parameters Without an Optimizer](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming)**  
  The Pennsylvania State University · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/DebarshiKunduPSU/Quantum-Weight-Space-Programming?style=social)  
  GPT-6 Astra writes the angles of parameterized quantum circuits directly, with no optimizer or feedback, for VQE, QAOA and quantum machine learning. VQE is within 0.007 of the optimizer on the normalized energy scale on all 11 problem–ansatz pairs. QAOA depth-1 angles are optimal on all six graphs. A warm-started optimizer reaches its best value after a median of 1 evaluation.

- **[Weight-Space Programming of Variational Quantum Circuits: Large Language Models Write Quantum Circuit Parameters Without an Optimizer](https://arxiv.org/abs/2611.11537)**  
  Debarshi Kundu, Swaroop Ghosh, Vasant G Honavar · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11537)]  
  A frontier LLM writes circuit angles for digit classification, VQE and MaxCut QAOA across 139 requests, compared with random weights and classical optimization. It reaches 95–100% of the energy spectrum on every VQE problem and 93–96% accuracy on digits 3 vs 8 with 12–18 weights; accuracy drops to chance above 30 fixed weights.

- **[paul-gauthier/quantum-weight-space](https://paulg.info/2026/11/04/quantum-weight-space/)**  
  paul-gauthier · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Post](https://paulg.info/2026/11/04/quantum-weight-space/)] [[Code](https://github.com/paul-gauthier/quantum-weight-space)] ![GitHub stars](https://img.shields.io/github/stars/paul-gauthier/quantum-weight-space?style=social)  
  Starts from a Vision Transformer neural quantum state trained on the 10×10 J1-J2 model. Three hand-written weight edits carry it to lattices up to 18×18 without training. Edits alone give −0.4956(1) energy per site at 12×12. After fine-tuning and one Lanczos step, 14×14 reaches −0.49675(3) against a published −0.49674.

</details>

## 🧪 Diffusion and Generative Media Models

*Weight edits on image, video and audio diffusion models and their adapters.*

<details>
<summary><b>3 entries</b></summary>

- **[The Art of Weight Space Programming](https://ritik.io/blog/art-of-weight-space-programming/)**  
  RITIK-12 · *GitHub* · 2026-12-11 · `💻 code / results`  
  [[Post](https://ritik.io/blog/art-of-weight-space-programming/)] [[Code](https://github.com/RITIK-12/wspx-anime)] [[Model](https://huggingface.co/ritik12/wspx-anime-wan2.2-i2v)] ![GitHub stars](https://img.shields.io/github/stars/RITIK-12/wspx-anime?style=social)  
  An autonomous agent, Astra, edited Wan2.2-I2V-A14B weights without gradient descent so a photographed man renders as anime. The kept edit changes six kernels in the image encoder (6.75 million weight positions of 53.6 million parameters). Branch movement was detected in 0 of 118 comparisons, against 73 of 120 for base Wan.

- **[UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming](https://arxiv.org/abs/2612.16657)**  
  TCS Research · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16657)]  
  Gradient-free framework where an LLM Editor writes executable weight-editing programs and a Tester gives feedback from generated images, for concept unlearning on Stable Diffusion v1.4. Compared with a no-feedback variant, feedback raises the harmonic mean of erasure and retention from 27.5 to 81.8 for objects and from 20.0 to 79.1 for NSFW concepts.

- **[Weight-space programming edit: MiniMax H3 Turbo LoRA](https://github.com/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora-proof-of-concept)**  
  Ganto12 · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora-proof-of-concept)] ![GitHub stars](https://img.shields.io/github/stars/Ganto12/weight-space-programming-edit-minimax-h3-turbo-lora-proof-of-concept?style=social)  
  Edits the weights of the Turbo-8 speed LoRA for the MiniMax H3 audio-video diffusion transformer, without gradients, to stop unwanted speech on silent prompts. On 30 held-out prompts the S4 edit cuts stray speech 4.3x (0.93 s to 0.21 s per clip) and motion falls to 0.65.

</details>

## 🧪 Audio and Speech Models

*Weight programming of speech recognition and audio classification models.*

<details>
<summary><b>3 entries</b></summary>

- **[Sudarsh3301/voice-patches](https://github.com/Sudarsh3301/voice-patches)**  
  Sudarsh3301 · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/Sudarsh3301/voice-patches)] ![GitHub stars](https://img.shields.io/github/stars/Sudarsh3301/voice-patches?style=social)  
  Writes 2,048 numbers into the 1.7B-parameter Qwen3-TTS to add moods and speakers as 4 KB patches. Moods are read from the model without training. A new speaker takes 3 minutes of training. Whispered sentences: 27 of 40 with the weight edit, 4 of 40 with a prompt.

- **[PAWP-TTS: Phoneme-Aware Weight Programming for Compact Bilingual English-Nepali Speech Synthesis](https://arxiv.org/abs/2611.29455)**  
  Firoj Paudel · *Preprint* · 2026-11-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29455)] [[Code](https://github.com/Firojpaudel/PAWP_TTS)] [[Model](https://huggingface.co/Firoj112/pawp-tts-1.5m)]  
  A 1.49M-parameter English-Nepali text-to-speech model, then a study of inspection-guided, zero-training weight edits with validation-only selection, paired bootstrap and matched random and gradient baselines. Edits show 27:1 selectivity on word-boundary pauses with 96 weights, but no accuracy gain beyond controls. Two apparent targets were label or phonology artifacts.

- **[Weight-Space Programming for Audio Models: LLMs Can Directly Edit Audio Model Weights and Compress Them](https://aksy1999.github.io/blog/weight-space-programming-for-audio-models/)**  
  Ishiki Labs Research · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Post](https://aksy1999.github.io/blog/weight-space-programming-for-audio-models/)] [[Code](https://github.com/ishikilabsinc/audiowsp)] ![GitHub stars](https://img.shields.io/github/stars/ishikilabsinc/audiowsp?style=social)  
  Open-source code and blogpost for editing audio model weights in one forward pass and zero backward passes: augmentation-subspace nulling, closed-form readout weights, and compression of a deepfake detector from 318M to 86.8M parameters and Wav2Vec2-Large ASR from 315M to 142M.

</details>

## 🧪 Other Curated Lists

*Curated collections and reading lists on weight-space programming.*

<details>
<summary><b>6 entries</b></summary>

- **[Awesome-Weight-Space-Programming](https://github.com/Troymzm/Awesome-Weight-Space-Programming)**  
  Troymzm · *GitHub* · 2026-12-16 · `💻 code / results`  
  [[Code](https://github.com/Troymzm/Awesome-Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/Troymzm/Awesome-Weight-Space-Programming?style=social)  
  Curated research index for weight-space programming, with coverage through 2026-11-25. It groups direct WSP studies (read, repair, write, install), benchmarks, replications and controls, tools, and foundations. It also has an evidence review and BibTeX file.

- **[awesome-weight-space-programming](https://github.com/mrtrunghieu1/awesome-weight-space-programming)**  
  mrtrunghieu1 · *GitHub* · 2026-12-11 · `💻 code / results`  
  [[Code](https://github.com/mrtrunghieu1/awesome-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/mrtrunghieu1/awesome-weight-space-programming?style=social)  
  Curated list of research on weight-space programming. Sections cover foundational works, weight reading, writing and editing, benchmarks, replications and critiques, security and verification, and applications in robotics, medicine, science and other domains. It defines in-scope and out-of-scope work.

- **[Awesome Weight-Space Programming](https://github.com/eladb3/awesome-weight-space-programming)**  
  eladb3 · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/eladb3/awesome-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/eladb3/awesome-weight-space-programming?style=social)  
  Curated list of papers on reading, editing and writing neural network weights, split into WSP papers, foundations (model editing, merging, weight-space learning, weight generation, interpretability) and resources. Lists 302 entries with first-public dates and Semantic Scholar citation counts.

- **[Weight-Space Programming: Papers, Code, Models and Guides](https://github.com/weightspaceprogramming/reading-list)**  
  weightspaceprogramming · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/weightspaceprogramming/reading-list)] [[Project](https://weightspaceprogramming.tech/)] ![GitHub stars](https://img.shields.io/github/stars/weightspaceprogramming/reading-list?style=social)  
  Annotated collection of 34 resources on representing and constructing programs in neural-network weights: formal compilation, trained weight generators, LLM reasoning over weights, replications and criticism, with a guide site, BibTeX and JSON.

- **[Awesome Weight-Space Programming](https://github.com/Boom5426/Awesome-Weight-Space-Programming)**  
  Boom5426 · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/Boom5426/Awesome-Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/Boom5426/Awesome-Weight-Space-Programming?style=social)  
  Curated collection of weight-space programming and weight-centric research covering weight understanding, generation, editing, merging, transfer and continual learning, with a searchable catalog, an interactive research landscape and an evidence matrix.

- **[lobehub/awesome-wsp](https://github.com/lobehub/awesome-wsp)**  
  lobehub · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/lobehub/awesome-wsp)] ![GitHub stars](https://img.shields.io/github/stars/lobehub/awesome-wsp?style=social)  
  Curated guide to weight-space programming covering 37 studies, grouped into reading weights, editing checkpoints, writing networks, control and scientific applications, and benchmarks. Includes BibTeX, a table comparing experimental conditions, and a maze example that runs the released LoopedWSP transformer on a 7×7 maze.

</details>

## 🧪 Medical Imaging

*Weight programming of medical and dental imaging classifiers and segmentation networks.*

<details>
<summary><b>3 entries</b></summary>

- **[Understanding Echocardiography Foundation Models through Weight Space Programming](https://github.com/AhmedAtefAhmedAly/echo-wsp)**  
  MBZUAI · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/AhmedAtefAhmedAly/echo-wsp)] ![GitHub stars](https://img.shields.io/github/stars/AhmedAtefAhmedAly/echo-wsp?style=social)  
  Four frontier models worked on the weights of six echocardiography foundation models without seeing echo clips: identifying anonymised models, setting all weights of an empty classifier and repairing introduced faults. Includes weight ablations, prompts, session transcripts and results.

- **[dental-wsp: Weight-Space Programming Benchmark for Digital Dentistry](https://github.com/batuhanyldz498-crypto/dental-wsp)**  
  batuhanyldz498-crypto · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/batuhanyldz498-crypto/dental-wsp)] ![GitHub stars](https://img.shields.io/github/stars/batuhanyldz498-crypto/dental-wsp?style=social)  
  Benchmark extending WSP to digital dentistry across 2D periapical, 2D panoramic and 3D CBCT imaging, with classification and 82-parameter segmentation tracks. Compares frozen LLM-written weights (K=0), random-init Adam and WSP warm-start Adam at label budgets, with position-only controls and pathway ablations. Held-out splits are sealed after one evaluation; 36 unique locked replies.

- **[sensein/allineate](https://github.com/sensein/allineate)**  
  sensein · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/sensein/allineate)] ![GitHub stars](https://img.shields.io/github/stars/sensein/allineate?style=social)  
  Browser workbench for annotating brain light-sheet microscopy, built from a pilot of 3D volumetric transformers whose weights are written by hand, not trained. Gaussian attention, difference-of-Gaussians and max operations are wired directly. The models segment structures in multiscale OME-Zarr volumes of DANDI:000108.

</details>

## 🧪 Scientific Models

*Weight programming of scientific predictors, including weather and biomedical models.*

<details>
<summary><b>11 entries</b></summary>

- **[Weight-Space Programming for Cross-Species Aging Clocks: Plato-Inspired Alignment and Pareto Trade-offs in Single-Cell Foundation Models](https://arxiv.org/abs/2612.41682)**  
  Mohammad Aman Ullah Al Amin, Hong Qin · *Preprint* · 2026-12-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41682)]  
  Studies weight-space programming in scGPT and Geneformer for adapting human age classifiers to fly, mouse and worm. Paired representations of the same human cells are aligned and folded into model weights. Restricting Geneformer to shared genes cut human balanced accuracy from 90.70% to 53.37%. At zero permitted loss, Geneformer gained 1.149 to 11.845 points.

- **[WSP vs LoRA vs Training from Scratch: How Model Choice Shapes Planetary Crater Counts](https://github.com/zubin-zhou/Crater-WSP-LoRA-Scratch)**  
  zubin-zhou · *GitHub* · 2026-12-24 · `💻 code / results`  
  [[Code](https://github.com/zubin-zhou/Crater-WSP-LoRA-Scratch)] ![GitHub stars](https://img.shields.io/github/stars/zubin-zhou/Crater-WSP-LoRA-Scratch?style=social)  
  Compares weight-space programming (combining aligned donor weights), selected LoRA and training from scratch for crater surveys on the Moon, Mars, Mercury and Ceres. On eastern Mars, scratch keeps 5.50 of 31 large sites per list vs 11.50 for selected LoRA. Includes a full statistical replay.

- **[Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment](https://arxiv.org/abs/2612.35333)**  
  Deutsches Zentrum für Luft- und Raumfahrt (DLR), Institut für Physik der Atmosphäre · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35333)]  
  Agents from three vendors edit a published convolutional network that nowcasts lightning 3 h ahead, under a protocol excluding numerical optimization. The selected edit improves on the unchanged network but, on an independent season, does not beat a simple two-parameter recalibration. The authors advise comparing edits with routine post-processing and testing on several seasons.

- **[tomcburkart/weight-space-programming-physics-models](https://github.com/tomcburkart/weight-space-programming-physics-models)**  
  Tom Burkart · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/tomcburkart/weight-space-programming-physics-models)] ![GitHub stars](https://img.shields.io/github/stars/tomcburkart/weight-space-programming-physics-models?style=social)  
  Claude (Opus 5.5) writes the weights of a small looped convolutional network that performs explicit Euler steps of a reaction-diffusion equation. On 1D Fisher-KPP the 331-parameter network reaches test nRMSE 5.4e-4, against 5.1e-4 for the Euler scheme and 8.6e-3 (FNO) and 8.2e-3 (U-Net) trained on 1,000 trajectories.

- **[MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models](https://arxiv.org/abs/2612.20369)**  
  Tohoku University · *Preprint* · 2026-12-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.20369)] [[Code](https://github.com/dengzhe-hou/Model-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/dengzhe-hou/Model-Space-Programming?style=social)  
  Zero-gradient repair where one patch can change a model's weights and architecture, or abstain. On the 23-task MSP-Bench, fixed-architecture baselines solved none of 11 architecture and joint tasks, while coding agents passed up to 28 of 33 runs. Agent edits lifted Uni-Mol chirality AUROC from chance to above 0.87.

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://github.com/tomtommyyuan/bioWSP)**  
  Stanford University · *Preprint* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/tomtommyyuan/bioWSP)] ![GitHub stars](https://img.shields.io/github/stars/tomtommyyuan/bioWSP?style=social)  
  An agent reads a task card and writes a Python function that sets every parameter of a small neural network. It can request up to N aggregate development reports, and the evaluator scores the program on hidden test data. 74 tasks across 24 biomedical domains; 888 programs released. PAT-01 mean test AUROC: 0.9915 (Claude, N=0), 0.9968 (Codex, N=10).

- **[tomtommyyuan/BioWSP-EEG01](https://github.com/tomtommyyuan/BioWSP-EEG01)**  
  tomtommyyuan · *GitHub* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/tomtommyyuan/BioWSP-EEG01)] ![GitHub stars](https://img.shields.io/github/stars/tomtommyyuan/BioWSP-EEG01?style=social)  
  CPU reference implementation of the Sleep-EDF sleep-staging experiment from BioWSP. It rebuilds an agent-written 53-unit network with recorded single-run development macro-F1 0.636951 and test macro-F1 0.629962, and compares it with a slow-wave heuristic baseline. It replays archived confusion matrices on subject-disjoint splits.

- **[Weight-Space Programming Diagnoses Hidden Shortcuts in Biological Sequence Models but Neither Rescues Pretrained Generalization nor Compiles Complex Recognition](https://github.com/rulp/Weight-Space-Programming-on-TCR-pMHC-Models)**  
  rulp · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/rulp/Weight-Space-Programming-on-TCR-pMHC-Models)] ![GitHub stars](https://img.shields.io/github/stars/rulp/Weight-Space-Programming-on-TCR-pMHC-Models?style=social)  
  Audits, edits and writes weights of 7 pretrained TCR-pMHC binding checkpoints on IMMREP23. Blind LLM audits gave 7 of 7 shortcut diagnoses. Edits gave 0 of 7 significant Locked-14 Unseen gains against Frobenius-matched random and shrinkage controls. A compiled biophysics model scored 0.5211 Locked-14 Unseen with 0 gradient steps.

- **[Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs](https://arxiv.org/abs/2612.11187)**  
  Xiang Zheng, Ning Xu · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11187)] ![GitHub stars](https://img.shields.io/github/stars/AGI-2030/WSP-Weather?style=social)  
  LLM agents localize and repair dynamical mismatches in frozen AI weather models with backpropagation-free weight edits. On held-out 2020 data, annual climate errors of SFNO and Pangu-Weather fell by up to 76%, and FourCastNet's stable rollout extended from 7.9 to 101.6 days.

- **[BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks](https://arxiv.org/abs/2612.10537)**  
  Yucheng Yuan, Shuying Cao, Fang Wu, Shuaike Shen, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10537)]  
  A harness and evaluation suite where LLM agents write every weight of a prescribed network from a task card without training examples. Across 74 tasks in 24 biomedical domains, models written without feedback outperform expert rules in most comparisons and match models trained on dozens to hundreds of labels per class.

- **[Can AI Agents Repair Patient World Models?](https://arxiv.org/abs/2612.13763)**  
  University of Colorado Anschutz School of Medicine; Johns Hopkins University School of Medicine · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.13763)] [[Code](https://github.com/Yangxinyee/patient-wm-agent-repair)]  
  Claude and Codex edited the weights of trained patient world models in simulated ICUs, without gradients or the true effects, to correct predicted insulin and norepinephrine dose effects. On doubled insulin, 2 of 23 submissions came within a tenth of the true effect by 95% interval. Every correction failed when insulin was stopped. 6 of 17 submissions on other models raised total log loss beyond seed spread.

</details>

## 🧪 Vision and Image Restoration

*Weight programming of image restoration and other vision networks.*

<details>
<summary><b>1 entry</b></summary>

- **[Weight-Space Programming for Super-Resolution under Unknown Imaging Degradations](https://arxiv.org/abs/2612.44284)**  
  Nanyang Technological University · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44284)]  
  An LLM (GPT-6.2 Astra) writes a weight-space program for a deployed bicubic-trained super-resolution network: a code diagnosis of the unknown degradation, a weight edit and an internal check. Across ten imaging pipelines, edited models lose under 0.5 dB on clean input, versus roughly 2.5 dB for blind networks of the same architecture.

</details>

## 🧪 Recommender Systems

*Weight programming of recommender models, such as reducing popularity bias by editing weights directly.*

<details>
<summary><b>1 entry</b></summary>

- **[WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems](https://arxiv.org/abs/2612.50459)**  
  Hongxu Ma, Hanchen Yang, Chenghou Jin, Jiaqi Wang, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.50459)]  
  Studies whether LLMs can read and edit recommender weights, and finds an editability-controllability gap. Derives four Weight-Space Reasoning Principles and builds WSP4Rec, with a Principle-Guided Programmer and Critic under zero-data and zero-forward constraints. Tested on two real-world domains and six architectures.

</details>

## 📊 Benchmarks and Evaluations

*Controlled tests of whether weight access helps.*

<details>
<summary><b>31 entries</b></summary>

- **[AR-works/weight-space-programming](https://github.com/AR-works/weight-space-programming)**  
  AR-works · *GitHub* · 2027-01-01 · `💻 code / results`  
  [[Code](https://github.com/AR-works/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/AR-works/weight-space-programming?style=social)  
  Measurement pilot in which AI editors each propose one edit to Qwen3.5-4B without training. Edits are graded on 280 MMLU-Pro questions across 14 subjects. The original scored 132/280, the Astra edit 131, the Opus edit 130 and the DeepSeek edit 119. Run on a laptop CPU; no speedup is claimed.

- **[Evaluating Fluency and Knowledge Transfer in LLM Weight Editing](https://arxiv.org/abs/2612.45923)**  
  Navapat Nananukul, Mayank Kejriwal · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45923)]  
  GPT-6.2 Sol edits Qwen3.5-4B and 9B to lower WikiText-2 perplexity. Proposes MapWSP, which gives the editor a map of the target model, programs that read its weights and a log of earlier edits. Perplexity falls by up to 10.0% on held-out text, but the gain does not transfer to math, science or reasoning, and three of four MapWSP edits lose accuracy.

- **[Arime Bench: Deterministic Harbor benchmarks for long-horizon strategy, multi-agent coordination, and zero-gradient Weight-Space Programming](https://github.com/Jacopo888/arime-bench)**  
  Jacopo888 · *GitHub* · 2026-12-28 · `💻 code / results`  
  [[Code](https://github.com/Jacopo888/arime-bench)] [[Project](https://arime-labs.pages.dev)] ![GitHub stars](https://img.shields.io/github/stars/Jacopo888/arime-bench?style=social)  
  Rust, Harbor-packaged benchmark suite. Its weight-space programming tasks have frontier models compile the f32 weights of frozen 1-ply game networks from the rules, with no gradient descent. Scoring uses Elo against parameter count and compressed size, plus perturbation audits. The reference oracle reaches 1733 Elo at 400 B on the 1v1 task.

- **[DeepWeightBench](https://github.com/Exorust/deepweightbench)**  
  Exorust · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/Exorust/deepweightbench)] ![GitHub stars](https://img.shields.io/github/stars/Exorust/deepweightbench?style=social)  
  Benchmark comparing closed-form statistical editors, weight-space foundation models, LLM coding agents and matched-budget optimization anchors under one query-budget and scoring contract. It covers 60 task groups (200 episodes) on 8 checkpoints from 3.21B to 32.8B parameters, with 20 public groups. Checkpoints are disguised by function-preserving gauge blinding.

- **[A Systematic Study into Weight-Space Programming](https://github.com/Jiawen-Dai/Systematic-Study-WSP)**  
  College of AI, Tsinghua University · *GitHub* · 2026-12-20 · `💻 code / results`  
  [[Code](https://github.com/Jiawen-Dai/Systematic-Study-WSP)] ![GitHub stars](https://img.shields.io/github/stars/Jiawen-Dai/Systematic-Study-WSP?style=social)  
  GPT-6.2 Astra reads, writes and transfers neural network weights in five experiments in vision and language. It recovered all ten CIFAR-10 class labels in a CNN and a ViT from weights alone. Fitting weights to training data raised written CNN test accuracy from 30.96% to 66.62% and ViT from 31.39% to 56.28% (backprop: 72.08%, 74.94%).

- **[Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs](https://arxiv.org/abs/2612.27474)**  
  Karlsruhe Institute of Technology (KIT) · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.27474)]  
  Assesses weight-space programming in 14 open-weight LLMs (30B to 550B parameters) on network understanding, repairing and writing tasks. No model performs well across all tasks. Offloading parts of the evaluation to external tools improves performance. Reasoning-finetuned models do well given a large token budget.

- **[AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights](https://arxiv.org/abs/2612.06726)**  
  Chi Liu, Xin Chen, Yuchuan Weng, Fangbo Tu, et al. · *Preprint* · 2026-12-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.06726)] [[Code](https://github.com/chi2liu/awe-bench)] ![GitHub stars](https://img.shields.io/github/stars/chi2liu/awe-bench?style=social)  
  Editor LLMs edit Qwen3.5-0.8B through a sandboxed Python kernel and forward-pass tool, without gradients. Across 69 runs by twelve editors on three tasks, 10 close three quarters of the gap to a reference edit, 4 also pass every numeric gate, and 1 passes the strict audit by an LLM panel.

- **[WeightSpaceBench v0.2](https://github.com/WeightLabs/WeightSpaceBench)**  
  WeightLabs · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/WeightLabs/WeightSpaceBench)] ![GitHub stars](https://img.shields.io/github/stars/WeightLabs/WeightSpaceBench?style=social)  
  Benchmark and RL environment for reading, repairing, steering and stitching weights without gradient optimization. Covers language-model, backdoor and vision suites with 15 tracks and 128 tasks, three access modes (open, interp, weights), a sandboxed harness and a 5-axis scorecard.

- **[Do Language Models Need the Weights? Controlled Tests of Weight-Space Programming](https://github.com/ethereal-ctrl/do-llms-need-the-weights)**  
  University of Bremen · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/ethereal-ctrl/do-llms-need-the-weights)] ![GitHub stars](https://img.shields.io/github/stars/ethereal-ctrl/do-llms-need-the-weights?style=social)  
  Code, frozen protocols, panels, run records and transcripts for four controlled studies of LLM agents (GPT-6.1 Sol, GPT-6 Astra, Claude Opus 5.5). The studies cover network repair with and without weight access, weights against a queryable network, automata with exact ground truth, and graded query budgets. Checksum-verified freezes; scores can be recomputed.

- **[Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information?](https://arxiv.org/abs/2612.04093)**  
  Lang Gao, Shangxuan Chen, Jinghui Zhang, Chenxi Wang, et al. · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.04093)] [[Code](https://github.com/HeartyHaven/Bench-DoReMi)] ![GitHub stars](https://img.shields.io/github/stars/HeartyHaven/Bench-DoReMi?style=social)  
  Benchmark of 65 faulty domain models across seven domains and three modalities. It tests whether LLM weight edits fix targeted errors without hurting other inputs, while varying tool access and information disclosure. Across seven open and closed LLMs, 62% of trials succeed when the fault is known and the model can be run. With weights only, success drops to 4%.

- **[WSPNest/wspnest](https://github.com/WSPNest/wspnest)**  
  WSPNest · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/WSPNest/wspnest)] ![GitHub stars](https://img.shields.io/github/stars/WSPNest/wspnest?style=social)  
  Live eval framework for weight-space programming built on Harbor. It has a task registry, frozen releases, result manifests and adapters for existing benchmarks. Version 0.1 scaffold with two tasks, logit-lens-4way and a WSP-Gym adapter. Tasks are tagged read, write or localize.

- **[Bench the Weights: Can AI Agents Debug Neural Networks?](https://arxiv.org/abs/2611.37936)**  
  Robin Faro, Antonio Lopardo, Andrea Miele, Aurelien Lucchi, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37936)]  
  Benchmark of 42 public pretrained networks, each with two or three injected bugs touching at most 3% of weights. Solver agents get 25 minutes, 50 forward passes and no gradients. Across 19 frontier models, the best agent (GPT-6.2 Astra in Codex) recovers 80% of lost performance on average.

- **[Generalization, Explainability and Limitation of Weight-Space Programming](https://arxiv.org/abs/2611.37841)**  
  Ali Sharifi-Zarchi, Amir Bahmani · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37841)]  
  Introduces WEBench, 210 tasks in 56 families covering 10 operation categories on small networks. GPT-6-Astra passed 1,218 of 1,461 scored instances (83%) in an agentic setup. It failed in all 10 categories, mostly where weights were learned and the answer depends on unseen real data.

- **[How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models](https://arxiv.org/abs/2611.36676)**  
  Massachusetts Institute of Technology; University of Zurich, ZHAW Center for AI · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36676)] [[Project](https://moreirap12.github.io/OpenWSP/)]  
  OpenWSP: 152 tasks where an agent edits the weights of a 360M-1.7B open language model without gradients. Ten LLMs evaluated. The best agent, GPT-6.1 Sol, scores 51.0 on a 0-100 improvement index; the best open-weights agent, Qwen3.8-27B, scores 7.5.

- **[OpenWSP: Benchmarking Weight-Space Programming on Open Language Models](https://github.com/MoreiraP12/OpenWSP)**  
  MoreiraP12 · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/MoreiraP12/OpenWSP)] [[Project](https://moreirap12.github.io/OpenWSP/)] ![GitHub stars](https://img.shields.io/github/stars/MoreiraP12/OpenWSP?style=social)  
  WSP-Bench gives an LLM agent the weights of a small open language model (360M to 1.7B parameters) in a sandboxed Python kernel, with a forward-pass budget and no gradients. Tasks cover reading, editing and skill installation. Release v8 has 152 tasks scored as 168 cells, with keys and scorers; official results use a private test set.

- **[Comprehensive Weight-Space Programming Leaderboard (MinAtar Experiment 5)](https://github.com/opopile/comprehensive-weight-space-programming-leaderboard)**  
  opopile · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/opopile/comprehensive-weight-space-programming-leaderboard)] ![GitHub stars](https://img.shields.io/github/stars/opopile/comprehensive-weight-space-programming-leaderboard?style=social)  
  Consolidates 41 publicly reported WSP MinAtar Experiment 5 evaluations from 22 sources and recomputes them under the Writing Weights Index and weight-space-bench PPO-500M Median formulas. Adds local Gemini 4 Neon (xhigh) runs (WWI 53.9532) and a Seaquest one-sentence prompt-intervention ablation reported at +29.66%.

- **[Comprehensive Weight-Space Programming Leaderboard (MinAtar Experiment 5)](https://github.com/xuyao-zhang/comprehensive-weight-space-programming-leaderboard)**  
  xuyao-zhang · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/xuyao-zhang/comprehensive-weight-space-programming-leaderboard)] ![GitHub stars](https://img.shields.io/github/stars/xuyao-zhang/comprehensive-weight-space-programming-leaderboard?style=social)  
  Consolidates 42 reported WSP MinAtar Experiment 5 evaluations from 22 sources, recomputed under the Writing Weights Index and weight-space-bench PPO-500M median formulas, with statistical and circuit analyses and original Gemini 4 Neon (xhigh) runs. Reports a Chinese-prompt run scoring 537.44 Breakout, 94.97 Seaquest and 84.91 Asterix versus 500M-step PPO.

- **[Weight-Space Programming](https://github.com/Abelo9996/weight-space-programming)**  
  Abelo9996 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/Abelo9996/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Abelo9996/weight-space-programming?style=social)  
  Research package testing whether a language-model editor repairs equivalent policy checkpoints, with weights rearranged without changing function, as well as search baselines using the same edit primitives. Includes CNN accuracy readers, a layer-statistics baseline, checked PyTorch transforms for ReLU and tanh networks, and an offline pilot on three CPU tasks.

- **[Training Vision Models for LLM-Driven Weight-Space Programming](https://arxiv.org/abs/2611.26408)**  
  Timo Ropinski, Sebastian Kranz · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26408)] [[Project](https://viscom.uni-ulm.de/wsp)]  
  Benchmark of LLM-driven weight-space programming on vision models: five LLMs edit convolutional networks and vision transformers on relabeling and error-correction tasks (Waterbirds, CIFAR-100, PACS, Entity-30), over 2,600 edit processes. Proposes Edit-Ready Training, which rehearses closed-form edits and raises edit success where standard networks are hard to edit.

- **[Lohitha0607/wsp-env](https://github.com/Lohitha0607/wsp-env)**  
  Lohitha0607 · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/Lohitha0607/wsp-env)] ![GitHub stars](https://img.shields.io/github/stars/Lohitha0607/wsp-env?style=social)  
  RL environments where an LLM doctor repairs a damaged network by editing weights without retraining: a 2,410-parameter digit MLP and Qwen3-0.6B with scaled down_proj layers. Reports exam-split overall scores of 0.82 for Nemotron 3.5 Super, 0.74 for Claude Haiku 5.5 and 0.11 for a random doctor. Published on the Prime Intellect Environments Hub.

- **[WSPMathBench](https://github.com/yagoiroot/WSPMathBench)**  
  yagoiroot · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/yagoiroot/WSPMathBench)] ![GitHub stars](https://img.shields.io/github/stars/yagoiroot/WSPMathBench?style=social)  
  Benchmark of whether a primary LLM can improve a tiny model's mathematics by editing its weights in one reply, without running or training it. Five tiny models (Qwen3.5-0.8B, MobileLLM-R1-950M, LFM2.5-350M, gemma-3-270m-it, TinyStories-33M) are scored on held-out math. Two tiers: JSON edit spec and Python code.

- **[MIR-1-WSP/model-intervention-records](https://github.com/MIR-1-WSP/model-intervention-records)**  
  MIR-1-WSP · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/MIR-1-WSP/model-intervention-records)] ![GitHub stars](https://img.shields.io/github/stars/MIR-1-WSP/model-intervention-records?style=social)  
  Specification and validator for weight-space claims: each record carries an executable falsifier, an invariant set and content-addressed lineage to the base checkpoint. The worked example re-records a public run where response length dropped while GSM8K accuracy fell from 46% to 0%. Companion specs cover weight patches and record qualifiers.

- **[WEBench: Weight Engineering & Weight Space Programming Benchmark](https://github.com/StanfordBioinformatics/WEBench)**  
  StanfordBioinformatics · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/StanfordBioinformatics/WEBench)] ![GitHub stars](https://img.shields.io/github/stars/StanfordBioinformatics/WEBench?style=social)  
  Benchmark of 210 tasks in 56 task groups and 10 categories (construct, repair, edit, compress, convert, merge, adapt, read, diagnose, verify) on small networks. The tested model, gpt-6-astra, works on weights without training, with up to 50 test runs. A hidden test scores each instance. Includes a harness, Terminal-Bench tasks and results.csv.

- **[Weight Space Programming Evals](https://github.com/tyranasaurus/wsp-evals)**  
  tyranasaurus · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/tyranasaurus/wsp-evals)] ![GitHub stars](https://img.shields.io/github/stars/tyranasaurus/wsp-evals?style=social)  
  Benchmark with three task families: reading trained weights (29 suites, 212 tasks over 14 network families), compiling known programs into ReLU networks, and writing networks from scratch. A verifier scores the network on unseen inputs. Seven frontier models are evaluated. The authors report little evidence that LLMs understand dense-network weights.

- **[WeightBench: Evaluating Language Models as Weight-Space Programmers](https://arxiv.org/abs/2611.18553)**  
  The University of Southern Mississippi · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18553)] [[Code](https://github.com/Aayush-Marasini/WeightBench)] ![GitHub stars](https://img.shields.io/github/stars/Aayush-Marasini/WeightBench?style=social)  
  Benchmark of 42 weight-space programming tasks across five tracks: reading, fixing and writing weights, recognizing impossible edits, and data-free compression. Target networks range from 2K-parameter control policies to 7B language models. Claude Opus 5.5 reaches a macro score of 0.535 on all 42 tasks. Includes an OS-level sandbox harness and a live leaderboard.

- **[mhviraf/weight-space-programming](https://github.com/mhviraf/weight-space-programming)**  
  mhviraf · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/mhviraf/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/mhviraf/weight-space-programming?style=social)  
  Tests whether Claude Haiku, Sonnet and Opus 5.5 can improve a 13-10-10-3 MLP on UCI Wine by hand-editing weights within 30 forward passes. With no information about the data, held-out accuracy at high effort is 85.5% for Opus, 65.4% for Sonnet, 52.8% for Haiku, against 57.9% for random search.

- **[IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection](https://arxiv.org/abs/2611.08647)**  
  Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan, Tamás Földi · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.08647)] [[Code](https://github.com/hcltech-robotics/iwibench)] ![GitHub stars](https://img.shields.io/github/stars/hcltech-robotics/iwibench?style=social)  
  Benchmark of a large editor model modifying the weights of a smaller target model (typically Gemma 3 4B IT) for ten text-editing objectives. Editors get four weight read/write tools and a fixed rollout budget. A validator applies each patch and compares it with the unmodified target. A few models lead far ahead; structured response was never solved.

- **[Consistency Is Not Understanding: Orbit Audits for Neural Field Weight Readers](https://arxiv.org/abs/2611.05798)**  
  Sungguk Cha, Mintae Kim, Youngsub Han, Byoung-Ki Jeon, Sangyeob Lee · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05798)]  
  Tests whether readers recognize what shallow ReLU neural fields encode from their weights (480 shape fields, 1,000 MNIST fields), using hidden-neuron permutations and positive rescalings that leave the function unchanged. Compares statistics, set and language-model readers, with 1,920 scored reasoning-model sessions, and separates accuracy, agreement across transformed copies and disagreement on fresh identical prompts.

- **[GPT-AGI/Weight-Space-Programing](https://github.com/GPT-AGI/Weight-Space-Programing)**  
  GPT-AGI · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/GPT-AGI/Weight-Space-Programing)] ![GitHub stars](https://img.shields.io/github/stars/GPT-AGI/Weight-Space-Programing?style=social)  
  WSP-Bench plants a known defect in Qwen3.5-0.8B and scores an LLM's repair against ground truth, on hidden prompts with a collateral-change penalty. Model and Agent tracks, public traces, no-LLM baselines. A review of the post's logs reads its headline gain as finish rate 7% to 65% with finished-answer accuracy 93% to 71%.

- **[WSPBench](https://github.com/alexcarterhq/wspbench)**  
  alexcarterhq · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/alexcarterhq/wspbench)] [[Project](https://wspbench.com)] ![GitHub stars](https://img.shields.io/github/stars/alexcarterhq/wspbench?style=social)  
  Does weight access help an agent diagnose and repair a model? GPT-6.1 Sol repaired 30/32 faults with behavior probes plus weights, against 14/32 with probes alone and 5/32 for a scripted solver at the same probe budget. All three kept 8 clean controls intact.

- **[say4n/weight-space-programming-eval](https://github.com/say4n/weight-space-programming-eval)**  
  say4n · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/say4n/weight-space-programming-eval)] ![GitHub stars](https://img.shields.io/github/stars/say4n/weight-space-programming-eval?style=social)  
  Harness that reruns the post's experiments with other editor models on the authors' published inputs. DeepSeek V4.1 Flash scores 3/4 on game identification and 45.9/0.2/1.6 on writing games from scratch, against Astra's 4/4 and 517.4/53.1/53.2. GLM-5.3-Flash and Muse Spark 1.3 were also run.

</details>

## 🛠️ Tools, Harnesses and Agent Skills

*Libraries and agent skills for reading and editing weights.*

<details>
<summary><b>36 entries</b></summary>

- **[Mad-Deecent/wsp-workbench](https://github.com/Mad-Deecent/wsp-workbench)**  
  Mad-Deecent · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/Mad-Deecent/wsp-workbench)] ![GitHub stars](https://img.shields.io/github/stars/Mad-Deecent/wsp-workbench?style=social)  
  Python package and CLI for zero-training weight-space LoRA cartridges: compiles LoRA patches from open donor checkpoints onto a frozen base model using YAML recipes and scorecards. Also includes multi-LoRA serving with canary-gated swaps and sandboxed evolutionary search and agent swarms, with versioned experiment manifests.

- **[Open Weight Harness](https://github.com/Akasxh/open-weight-harness)**  
  Akasxh · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/Akasxh/open-weight-harness)] ![GitHub stars](https://img.shields.io/github/stars/Akasxh/open-weight-harness?style=social)  
  Local harness for weight-space programming experiments by agents or people. Takes a checkpoint or small classifier, a task and protected cases; records each decision, tests the proposed edit against controls and replays it from the original weights. Templates cover weight repair, activation patching, attention heads, unlearning audit and a Pythia-70m edit. Python, CLI and MCP.

- **[ahmedehabb/wsp-compiler](https://www.alphaxiv.org/abs/2612.weight-space-programming-compilation)**  
  Technical University of Munich · *GitHub* · 2026-12-28 · `💻 code / results`  
  [[Paper](https://www.alphaxiv.org/abs/2612.weight-space-programming-compilation)] [[Code](https://github.com/ahmedehabb/wsp-compiler)] ![GitHub stars](https://img.shields.io/github/stars/ahmedehabb/wsp-compiler?style=social)  
  Official implementation of Weight-Space Programming as Compilation. Compiles plain Python, PyTorch-style modules and optimization routines into standard PyTorch MLPs, looped transformers and PEFT LoRAs, with no SGD and no LLM float-writing. Includes policy splicing into dead neurons, MinAtar benchmark scripts and a 32-test suite.

- **[Mad-Deecent/wsp-evolve](https://github.com/Mad-Deecent/wsp-evolve)**  
  Mad-Deecent · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/Mad-Deecent/wsp-evolve)] ![GitHub stars](https://img.shields.io/github/stars/Mad-Deecent/wsp-evolve?style=social)  
  Zero-training cartridge compiler. It extracts PEFT/vLLM LoRA cartridges from differences between a base model and RL post-trained donor checkpoints using streaming SVD, with no gradient descent. It includes a recipe registry and spectrum-matched random controls. One listed recipe is 35.27 MB with +17.32 pp on micro_stem vs base (p=5e-5).

- **[dakshjain24/lwsp](https://github.com/dakshjain24/lwsp)**  
  dakshjain24 · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/dakshjain24/lwsp)] ![GitHub stars](https://img.shields.io/github/stars/dakshjain24/lwsp?style=social)  
  Python library and CLI that gives a coding agent a running model whose weights it can edit, for example with low-rank updates. Edits go live without restarting the engine. The edited model answers on an OpenAI-style API for multi-turn agent testing. Versions are kept with history. Setup uses Modal and Qwen3-4B-Instruct-2507.

- **[wsp-lab](https://github.com/Priyanshu-5257/wsp-lab)**  
  Priyanshu-5257 · *GitHub* · 2026-12-24 · `💻 code / results`  
  [[Code](https://github.com/Priyanshu-5257/wsp-lab)] ![GitHub stars](https://img.shields.io/github/stars/Priyanshu-5257/wsp-lab?style=social)  
  Starter kit built on openwsp. A setup agent prepares the model, dataset, DEV/sealed HOLDOUT split and a metered no-gradient backend, and an editor agent edits weights. Reported: TrOCR-small handwriting repair CER 1.2382 to 0.6942 with 256 parameters; MinAtar Breakout built from zeros scores 20.33 ± 0.83.

- **[noahclarkt/model-space-programming](https://github.com/noahclarkt/model-space-programming)**  
  noahclarkt · *GitHub* · 2026-12-16 · `💻 code / results`  
  [[Code](https://github.com/noahclarkt/model-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/noahclarkt/model-space-programming?style=social)  
  Independent research framework for LLM-driven weight editing without gradients. It includes a weight-editing sandbox (load, edit, snapshot, verify, revert), hash-verified reversible edits, exit-integrity audits and counterfactual replay. A blind discovery experiment on Qwen3.5-0.8B is active. The README reports bit-exact reconstruction of edit diffs and 100% matched McNemar summaries.

- **[Weight-Space Programming Needs a Standard Library](https://arxiv.org/abs/2612.22773)**  
  Chandrahas Aroori, Kirah Sapong · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22773)] [[Code](https://github.com/Exorust/wsp-toolkit)] ![GitHub stars](https://img.shields.io/github/stars/Exorust/wsp-toolkit?style=social)  
  Builds wsp_toolkit, with primitives across five static-algebra families for coding agents via MCP, CLI and Python SDK. Across 222 verified runs on 20 WeightBench tasks with Claude Haiku 5.5, Claude Sonnet 5.5 and gpt-6-astra, it lifts Sonnet on Reasoning-Loop Repair from 0.110 raw to 0.542.

- **[wspml — AutoML by weight-space programming](https://github.com/lusob/wsp-automl)**  
  lusob · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/lusob/wsp-automl)] ![GitHub stars](https://img.shields.io/github/stars/lusob/wsp-automl?style=social)  
  AutoKeras-style Python tool in which Claude Opus 5.5 profiles a table, designs a 1–2 hidden-layer MLP and writes its weights as circuits of thresholds and scores, with no optimiser, under a budget of validation evaluations in a sandbox. The README reports that gradient-boosted trees and TabPFN do better on most tabular problems.

- **[fastwsp](https://github.com/FastWSP/fastwsp)**  
  FastWSP · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/FastWSP/fastwsp)] ![GitHub stars](https://img.shields.io/github/stars/FastWSP/fastwsp?style=social)  
  Rust library with Python and JavaScript bindings. Small feed-forward networks are written, read, grown, repaired and measured directly in their weights, in exact arithmetic. It poses problems, enforces budgets, scores answers and records runs in a replayable ledger. It contains no language-model client.

- **[wspflow](https://github.com/wspbase/wspflow)**  
  wspbase · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/wspbase/wspflow)] [[Model](https://huggingface.co/wspbase/qwen3.5-0.8b-toolcall-fix)] ![GitHub stars](https://img.shields.io/github/stars/wspbase/wspflow?style=social)  
  Toolkit for PyTorch and Hugging Face models that edits weights without gradient training. Provides sparse or low-rank safetensors patches, header-only verification, closed-form neuron compilers, hook-based causal tests, conflict-aware merging, patch audits and rollback.

- **[NeuralOS: Exact Removal of Weight Programs by Deterministic Replay](https://arxiv.org/abs/2612.11933)**  
  Adeyinka P. Adedigba, Daison Darlan, Zikun Guo, Rammohan Mallipeddi · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11933)]  
  A runtime that hosts weight programs on a trained network. It logs raw updates and removes a program by deterministic prefix replay. Replay matched a fresh installation in all 23 lifecycle removals on a vision transformer and all 60 two-program removals on a vision transformer and a residual network. Dropping the update matched only at the final empty state.

- **[Weight-Space Programming Examples](https://github.com/weightspaceprogramming/examples)**  
  weightspaceprogramming · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/weightspaceprogramming/examples)] [[Project](https://weightspaceprogramming.tech/)] ![GitHub stars](https://img.shields.io/github/stars/weightspaceprogramming/examples?style=social)  
  Runnable examples of weight-space programming. They compile a natural-language email-urgency function into a LoRA adapter with PAW, compile a RASP token counter into transformer weights with Tracr and check it on CPU, and inspect input-layer weights of four released policy networks from Sparks.

- **[wspx](https://github.com/RITIK-12/wspx)**  
  RITIK-12 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/RITIK-12/wspx)] ![GitHub stars](https://img.shields.io/github/stars/RITIK-12/wspx?style=social)  
  An agentic harness, installable from PyPI, that lets Claude, GPT or Gemini (or a person) map, grep, inspect, probe and edit the weights of models served on vLLM. Each edit can be checked, tested against the base model, and committed or reverted. Runs on the user's Modal account and keeps traces of both the driver model and the open model.

- **[Rowanjgc/mindsculpt](https://github.com/Rowanjgc/mindsculpt)**  
  Rowanjgc · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/Rowanjgc/mindsculpt)] ![GitHub stars](https://img.shields.io/github/stars/Rowanjgc/mindsculpt?style=social)  
  Open-source, model-agnostic Weight-Space Programming Workbench with Python, CLI and JSON tool-schema interfaces. Covers checkpoint inspection, tensor analysis, activation capture, versioned weight patches (replace, add, scale, rank-one, projection) with export and rollback, generation traces, detectors and experiment artifacts. Offline CPU tests; no LLM required.

- **[AxOrganization/WeightSpaceProgramming](https://github.com/AxOrganization/WeightSpaceProgramming)**  
  AxOrganization · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/AxOrganization/WeightSpaceProgramming)] ![GitHub stars](https://img.shields.io/github/stars/AxOrganization/WeightSpaceProgramming?style=social)  
  Toolkit and agent skill for editing small LLM weights directly to improve benchmark scores, following Sparks of Weight-Space Programming. Includes a case workflow, activation probes, declarative edit specs, a playbook of lessons and a competition submission protocol. No results are stated in the README excerpt.

- **[bandr-ai/dawe](https://github.com/bandr-ai/dawe)**  
  bandr-ai · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/bandr-ai/dawe)] ![GitHub stars](https://img.shields.io/github/stars/bandr-ai/dawe?style=social)  
  Agent skill for fixing model behavior with small weight edits. Given data and a checkpoint, the agent prepares splits, diagnoses failing token decisions, derives closed-form candidate edits, compares controls, and exports a checkpoint-bound, reversible .gpatch tested in a fresh inference process. The repo supplies preparation commands, a state collector and patch tools.

- **[suayptalha/wsr](https://github.com/suayptalha/wsr)**  
  suayptalha · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/suayptalha/wsr)] ![GitHub stars](https://img.shields.io/github/stars/suayptalha/wsr?style=social)  
  Toolkit for weight-space reading and programming. 'wsr read' has a sandboxed agent predict from the weights alone how an edit changes behaviors. 'wsr write' has an agent write an edit without training. 'wsr program' returns a checkpoint of edits that pass held-out and guard suites. Works with open or API agents. Evaluation harness of 'Weight-Space Reading' (Kocabay, 2026).

- **[Ahmedn1/wsplab](https://github.com/Ahmedn1/wsplab)**  
  Ahmedn1 · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/Ahmedn1/wsplab)] ![GitHub stars](https://img.shields.io/github/stars/Ahmedn1/wsplab?style=social)  
  Python library that runs weight-space programming sessions: an LLM editor gets a sandboxed kernel and a forward-pass budget, edits are scored on hidden evaluation with paired statistics and a same-size random-edit control, and saved as patches that rebuild the edited model from the public base. Works on language models and other PyTorch networks.

- **[fus3r/wspserve](https://github.com/fus3r/wspserve)**  
  fus3r · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/fus3r/wspserve)] ![GitHub stars](https://img.shields.io/github/stars/fus3r/wspserve?style=social)  
  Forward-pass server for weight-space programming sessions, plus measurements of the released Sparks of WSP Experiment 8 logs. All 88 edits are channel scalings or rank-one projections. A single session keeps a dedicated GPU 51 to 78% busy. The server applies each edit as a per-row delta in one resident model.

- **[Gen-Verse/Weight-Intelligence](https://github.com/Gen-Verse/Weight-Intelligence)**  
  Gen-Verse · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/Gen-Verse/Weight-Intelligence)] ![GitHub stars](https://img.shields.io/github/stars/Gen-Verse/Weight-Intelligence?style=social)  
  WeightCode: a frozen language model writes an executable weight program that turns a rule, demonstrations or labeled examples into new weights without gradient training. README reports SCAN 0% → 99.8% and BabyAI 0% → 98.4%. Ships as an agent skill.

- **[IyadhKhalfallah/weight-space-programming](https://github.com/IyadhKhalfallah/weight-space-programming)**  
  IyadhKhalfallah · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/IyadhKhalfallah/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/IyadhKhalfallah/weight-space-programming?style=social)  
  Experiments editing and writing models without gradient descent, plus a wsl CLI that applies reversible weight patches with per-slice regression checks. A hand-written XGBoost model reached AUC 0.809 on rain forecasting with zero labels (0.839 when trained on 2.5 years). On a 0.8B LLM, the author's edit did not reproduce the published effect.

- **[ZeroTang05/WSP-toolkit](https://github.com/ZeroTang05/WSP-toolkit)**  
  ZeroTang05 · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/ZeroTang05/WSP-toolkit)] ![GitHub stars](https://img.shields.io/github/stars/ZeroTang05/WSP-toolkit?style=social)  
  Toolkit to read, edit and evaluate open-weight language model weights: safetensors WeightStore, activation patching, a ProgrammingSession workspace for a model as programmer, TIES merging and SparseGPT reconstruction. On the 1,319-question GSM8K test set, Qwen3-0.6B went from 485 correct (36.77%) to 600 (45.49%) after a scaled TIES merge of three trained updates.

- **[Weight-Space Programming (wsp-kit)](https://github.com/AuremHQ/weight-space-programming)**  
  Aurem · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/AuremHQ/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/AuremHQ/weight-space-programming?style=social)  
  Tool that tries to fix small open-weight models by editing weights directly, with an eval gate deciding whether an edit ships. Reports its own CPU runs on Qwen3-0.6B and GPT2-124M: in 60-item list-looping tests no edit passed the gate, so 0 weights shipped. Only the smoke-test pipeline passed (failing score 64.14 → 75.43).

- **[wsp: LLM as an optimiser - weight space programming](https://github.com/desmondzee/wsp)**  
  desmondzee · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/desmondzee/wsp)] ![GitHub stars](https://img.shields.io/github/stars/desmondzee/wsp?style=social)  
  Autoresearch-style harness where an agent reads and edits network weights with a metered budget of forward passes and no optimiser. Tasks are pluggable. Reported: IFEval on Qwen2.5-0.5B-Instruct held-out 0.351 to 0.406; one network written from zero weights for chess and 9x9 Go, held-out win rate 0.244 to 0.980.

- **[weightspace](https://github.com/leofmarciano/weightspace)**  
  Leo Marciano · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/leofmarciano/weightspace)] ![GitHub stars](https://img.shields.io/github/stars/leofmarciano/weightspace?style=social)  
  Apache-2.0 Python library: read, fix, write and improve any torch.nn.Module with an LLM, using budgeted probes, tracked edits and sparse patches. Its own rerun of the Qwen experiment did not beat the original edit.

- **[weight-space-programming-skill](https://github.com/di37/weight-space-programming-skill)**  
  di37 · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/di37/weight-space-programming-skill)] ![GitHub stars](https://img.shields.io/github/stars/di37/weight-space-programming-skill?style=social)  
  Claude Code skill for improving a small open LLM by editing its weights directly, with no training.

- **[weights-lab](https://github.com/oumi-ai/weights-lab)**  
  Oumi · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/oumi-ai/weights-lab)] ![GitHub stars](https://img.shields.io/github/stars/oumi-ai/weights-lab?style=social)  
  Agent skill for editing LLM weights.

- **[pi-weight-space-programming](https://github.com/felipepenha/pi-weight-space-programming)**  
  Felipe Penha · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/felipepenha/pi-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/felipepenha/pi-weight-space-programming?style=social)  
  Extension for the Pi coding agent with skills for reading and editing weights.

- **[OpenWiSH: Open Weight-Space Harness](https://github.com/Alexander-Aghili/OpenWiSH)**  
  Alexander Aghili · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Alexander-Aghili/OpenWiSH)] ![GitHub stars](https://img.shields.io/github/stars/Alexander-Aghili/OpenWiSH?style=social)  
  An agent-agnostic harness (claude -p, Codex or the Anthropic API) where agents inspect and edit weights through a Rust edit gate. Already runs Kinetix and MinAtar tasks.

- **[Praneeth16/dspy-weightspace](https://github.com/Praneeth16/dspy-weightspace)**  
  Praneeth16 · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Praneeth16/dspy-weightspace)] ![GitHub stars](https://img.shields.io/github/stars/Praneeth16/dspy-weightspace?style=social)  
  A DSPy optimizer in which a frontier model reads a small model's weights, writes patch scripts, and GEPA keeps the best. On Qwen3.5-0.8B the best run scores 60.6% on MATH-500 against 53.3% for the published edit; the worst run scores 32%. A difference-in-means direction scores 29.8%.

- **[WSP-Harness](https://huggingface.co/blog/jpacifico/fanning-the-sparks-of-weight-space-programming)**  
  jpacifico · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Post](https://huggingface.co/blog/jpacifico/fanning-the-sparks-of-weight-space-programming)] [[Code](https://github.com/jpacifico/wsp-harness)] ![GitHub stars](https://img.shields.io/github/stars/jpacifico/wsp-harness?style=social)  
  Harness in which an LLM agent (GPT-6 or GPT-6.2 Astra via Codex CLI) reads, runs and edits a language model's weights under a counted forward-pass budget, scored on held-out data. On MATH-500 Qwen3.5-0.8B (base 8.5%), GPT-6 Astra with 50 passes reaches 57.2% (57.6% at the study's token limit), against 48.1% published.

- **[Twig](https://github.com/k-oconnor/Twig)**  
  k-oconnor · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/k-oconnor/Twig)] ![GitHub stars](https://img.shields.io/github/stars/k-oconnor/Twig?style=social)  
  A constrained language, compiler and harness for weight-space programming. A .wspl program builds a neural network from scratch or edits trained weights. Loops, functions and linear solves run at build time, so inference needs no Twig runtime. Version 0.5.0 includes a diff tool, precision control, composition of rank-one edits and property verification.

- **[weight-surgery](https://github.com/lorenzofamiglini/weight-surgery)**  
  Lorenzo Famiglini · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/lorenzofamiglini/weight-surgery)] ![GitHub stars](https://img.shields.io/github/stars/lorenzofamiglini/weight-surgery?style=social)  
  Open agent skill that reads weights first, keeps a fixed forward-pass budget and proves fixes on held-out data. On a BERT NER model, a fitted control beat the hand edit (+0.109 vs +0.032 F1).

- **[weight-space-programming (agent skill)](https://github.com/xero00000/weight-space-programming)**  
  xero00000 · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/xero00000/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/xero00000/weight-space-programming?style=social)  
  Agent skill for reasoning-driven weight inspection, targeted edits and small-network construction.

- **[ruvnet/ruv-FANN](https://github.com/ruvnet/ruv-FANN)**  
  ruvnet · *GitHub* · 2025-06-26 · `💻 code / results`  
  [[Code](https://github.com/ruvnet/ruv-FANN)] ![GitHub stars](https://img.shields.io/github/stars/ruvnet/ruv-FANN?style=social)  
  Rust, JavaScript and WebAssembly neural network library. Its weight-space programming packages inspect activations, build bounded weight patches, evaluate a candidate against its baseline, and then promote or roll back the revision. Includes an interactive browser demo of a WASM weight edit. Also holds unrelated forecasting, agent and GPU projects.

</details>

## 🔍 Analyses and Critiques

*Audits, replications of claims and critical takes.*

<details>
<summary><b>82 entries</b></summary>

- **[Mohammed-Darrige/wsp-turkish-audit](https://github.com/Mohammed-Darrige/wsp-turkish-audit)**  
  Mohammed-Darrige · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/Mohammed-Darrige/wsp-turkish-audit)] ![GitHub stars](https://img.shields.io/github/stars/Mohammed-Darrige/wsp-turkish-audit?style=social)  
  Controlled evaluation of gradient-free weight edits on four Turkish encoders and LLMs (110M to 3.09B), compared with matched-L2 random placebo edits, linear probes and equal-budget LoRA and full fine-tuning. A rank-1 edit on BERT-TR raises product-review accuracy from 82.5% to 86.4%. Edits on ELECTRA-TR and the Qwen models show no significant gain (p >= 0.48).

- **[When the Smallest Weight Edit Depends on the Units: A paired audit of one-weight classifier repairs](https://github.com/Taha-Saleem-43/Weight-Space-Programming-Conference-Paper)**  
  Anonymous · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/Taha-Saleem-43/Weight-Space-Programming-Conference-Paper)] ![GitHub stars](https://img.shields.io/github/stars/Taha-Saleem-43/Weight-Space-Programming-Conference-Paper?style=social)  
  Paired audit of one-weight repairs of a ReLU classifier on Optdigits and Pendigits over 20 seeds. Rescaling hidden units changed the minimum-magnitude edit choice in 738 of 900 repair requests. Ranking edits by RMS logit change on 64 unlabeled probes lowered collateral error relative to raw magnitude, but fixed fewer additional target-class errors.

- **[A Systematic Study into Weight-Space Programming](https://arxiv.org/abs/2612.48142)**  
  Jiawen Dai, Yue Song · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.48142)] [[Project](https://jiawen-dai.github.io/Systematic-Study-WSP-Page/)]  
  Studies weight-space programming with GPT-6.2 Astra across architectures and tasks, varying its access to tools, training examples and evaluation feedback. Astra recovered all ten CIFAR-10 class labels from a CNN without a forward pass. Its strongest programs relied on data-driven weight fitting and fell short of backpropagation. Teacher-to-student transfer using weights alone was challenging.

- **[When Agents Can Rewrite Model Weights](https://github.com/Xxxxxsun/weight-space-programming)**  
  Xxxxxsun · *GitHub* · 2026-12-28 · `💻 code / results`  
  [[Code](https://github.com/Xxxxxsun/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Xxxxxsun/weight-space-programming?style=social)  
  Tests whether coding agents can improve Qwen3.5-0.8B and 4B by editing parameters directly, against inference controls, scripted repairs and LoRA. The unedited model hit the MATH-500 token cap on 92.8% of attempts. Retrying capped generations with thinking disabled raised accuracy from 7.8% to 50.0%, versus the published edit's 51.1%.

- **[Bike4Mind/looped-weight-space-programming-repro](https://github.com/Bike4Mind/looped-weight-space-programming-repro)**  
  Bike4Mind · *GitHub* · 2026-12-28 · `💻 code / results`  
  [[Code](https://github.com/Bike4Mind/looped-weight-space-programming-repro)] ![GitHub stars](https://img.shields.io/github/stars/Bike4Mind/looped-weight-space-programming-repro?style=social)  
  Numpy rebuild of the maze transformer from Looped Weight-Space Programming (arXiv 2612.41432), built from the paper's formulas without the authors' code. Reports 1000/1000 on Maze-Hard test mazes with no training, a 19,936-weight model, and exact results on mazes up to 400 per side. The random-weight blend breaks one step earlier than the paper.

- **[When Agents Can Rewrite Model Weights](https://arxiv.org/abs/2612.44245)**  
  Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.44245)]  
  Tests coding agents editing model weights without gradients. Fixing a repetition bug accounted for much of a previously reported MATH-500 gain. GPT-6.3 reached 95.6% mean compliance across five output rules and recovered 78.2% of the lost score across twelve damaged RL runs, versus 23.5% for a fixed script.

- **[Anatomy of Single-Shot Weight-Space Programming: Sparse Zero-Gradient Edits Break Reasoning Loops, While Long-CoT LoRA Recovers Precision](https://github.com/mabdullahasif/anatomy-of-wsp)**  
  mabdullahasif · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/mabdullahasif/anatomy-of-wsp)] ![GitHub stars](https://img.shields.io/github/stars/mabdullahasif/anatomy-of-wsp?style=social)  
  Local replication of weight-space programming and bf16 LoRA on Qwen3.5-0.8B (MATH-500). Editing 129,024 weights (0.0151%, 0 gradients) cuts validation repetition loops from 89.6% to 6.2%. A long-CoT LoRA reaches 40.62% (N=64). The single-shot WSP edit reaches 4.69% vs 3.12% base at N=64.

- **[Writing Features, Struggling to Classify: Inside Zero-Shot Weight-Space Programming](https://arxiv.org/abs/2612.41919)**  
  Yoshihiro Yamada · *Preprint* · 2026-12-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41919)]  
  Tests whether a language model (GPT-6.3 Astra) can build an image classifier by writing its weights as text, with no training data, code execution or feedback. In compact fully connected and Kronecker-factored classifiers, it trails supervised training on four vision benchmarks. Written first-layer filters beat random weights, but rewriting the final layer does not raise mean accuracy.

- **[Weight-Space Claude](https://github.com/nihilistau/weight-space-claude)**  
  nihilistau · *GitHub* · 2026-12-22 · `💻 code / results`  
  [[Code](https://github.com/nihilistau/weight-space-claude)] ![GitHub stars](https://img.shields.io/github/stars/nihilistau/weight-space-claude?style=social)  
  Reruns the original report's prompts through a tool-free Claude Opus 5.5 harness (Exp 1: 4/4). Tests the report's Qwen3.5-0.8B edit in llama.cpp on 100 MATH-500 problems: 11% unedited vs 46% edited. Matching the vLLM presence-penalty setting raised the edited result from 29% to 46%.

- **[semihuzundal13/WSP-Surgeon](https://github.com/semihuzundal13/WSP-Surgeon)**  
  Semih Recep Uzundal · *GitHub* · 2026-12-22 · `💻 code / results`  
  [[Code](https://github.com/semihuzundal13/WSP-Surgeon)] ![GitHub stars](https://img.shields.io/github/stars/semihuzundal13/WSP-Surgeon?style=social)  
  Audits whether LLM explanations of their own weight edits are mechanistically faithful. Explanations are split into mechanism, role and effect claims, then tested by ablation and activation patching. A pilot on a 1210-weight digit MLP found every surgeon raised digit-3 accuracy, but claim faithfulness varied. Larger experiments are in progress.

- **[Can Weight-Space Programming Replace GRPO for LLM Post-Training?](https://arxiv.org/abs/2612.25872)**  
  University of Technology Sydney · *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.25872)] [[Project](https://day333.github.io/wsp-vs-grpo)]  
  Compares WSP with GRPO under a matched protocol across language models and four reasoning benchmarks, using a Format-Content Split. On questions with a parsed base answer, WSP improves one of 20 settings and GRPO improves 12. Gains come mostly from rescaling one or two token embeddings and match constrained decoding.

- **[Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data](https://arxiv.org/abs/2612.26234)**  
  *Preprint* · 2026-12-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.26234)]  
  Tests weight-space programming, where an LLM writes the weights of a small neural network by hand without gradient descent, on 9 binary classification tasks built from data recorded after the model's training cutoff (July-November 2026). Each task is run in a named version and a blind version with scrambled, anonymous columns.

- **[levenluo/weight-space-programming-reproduction](https://github.com/levenluo/weight-space-programming-reproduction)**  
  levenluo · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/levenluo/weight-space-programming-reproduction)] ![GitHub stars](https://img.shields.io/github/stars/levenluo/weight-space-programming-reproduction?style=social)  
  Independent replication of Sparks of Weight-Space Programming. Replaying the p50c patch on Qwen3.5-0.8B moves MATH-500 from 8.20% to 50.95%, GSM8K from 12.47% to 67.66% and IFEval from 22.74% to 62.29%. Three independent edits of the car policy failed in every episode at default gravity.

- **[drdecurto/wsp-decomposition](https://github.com/drdecurto/wsp-decomposition)**  
  drdecurto · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/drdecurto/wsp-decomposition)] ![GitHub stars](https://img.shields.io/github/stars/drdecurto/wsp-decomposition?style=social)  
  Code, task texts, configurations and 50 programmer transcripts for decomposing weight-space programming of Qwen3-8B and Qwen3-14B. Edits are evaluated on held-out data against controls: prompt fix, shams, steering replacement, stacking, adapter baseline and Frank-Wolfe baselines. Includes an MGSM task.

- **[Claude Fable 5.1 vs 5.2 on the weight-space programming challenge](https://github.com/onls294/fable-5-1-vs-5-2-weight-space)**  
  onls294 · *GitHub* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/onls294/fable-5-1-vs-5-2-weight-space)] ![GitHub stars](https://img.shields.io/github/stars/onls294/fable-5-1-vs-5-2-weight-space?style=social)  
  Two rounds of the weight-space programming challenge from the Fable 5.2 Build Day, comparing Claude Fable 5.1 and 5.2 on six milestones: read, permuted-label control, repair, write and a gradient baseline. In round 2, with third-party sealed material and external grading, 5.2 read 5 of 5 networks correctly and 5.1 read 4. One run per model per round.

- **[weight-space-cannot-stop](https://doi.org/10.5281/zenodo.25061478)**  
  Ambar-13 · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Paper](https://doi.org/10.5281/zenodo.25061478)] [[Code](https://github.com/Ambar-13/weight-space-cannot-stop)] ![GitHub stars](https://img.shields.io/github/stars/Ambar-13/weight-space-cannot-stop?style=social)  
  Rebuilds GPT-6 Astra's loop-repair edit of Qwen3.5-0.8B: 51.2 on MATH-500, vs 50.2 for the unedited model with thinking off at the same token limit. A closed-form 'Wait' penalty neuron added by Claude reaches 59.6. A decoding-only control with no weight change scores 56.1. Includes 29 edits as exact diffs.

- **[Weight Space Misfolding](https://arxiv.org/abs/2612.17230)**  
  Robotics Intelligence CoE, HCLTech · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17230)]  
  Gives a threat model and taxonomy for one model using weight-space programming to cause unauthorised behaviour in another, covering factual substitution, capability denial and selective omission. Three case studies use the IWIBench interface. Reports that targeted disruption is possible but has significant limits in reliability and functional preservation. Also covers defences.

- **[Weight-space programming: a critical walkthrough](https://github.com/rdesc/WSP_walkthrough)**  
  Rodrigue Schaetzen · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/rdesc/WSP_walkthrough)] ![GitHub stars](https://img.shields.io/github/stars/rdesc/WSP_walkthrough?style=social)  
  Re-analyses the experiments in Sparks of Weight-Space Programming using the authors' released files, its own controls and a toy lab. It reports: reading in Ex. 1 relies on the first-layer usage map plus channel and action names; the car fix is a 50-number controller that works on an all-zero network; the Qwen math gain comes entirely from answers no longer hitting the token limit; the Go nets compile textbook rules.

- **[Coding Agents Can Hide and Restore Facts in Model Weights](https://arxiv.org/abs/2612.15395)**  
  Avinash Goutham Aluguvelly · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15395)]  
  A coding agent suppressed 10 of 100 invented facts in ~1B Qwen, Llama and Gemma models by editing weights without gradients. A second blind agent restored them in 10 of 13 checkpoints. After erasure or gradient unlearning it restored nothing in 18 of 18, yet in 13 the forgotten answers stayed 3 to 8 nats per token more probable.

- **[harlyn1/weight-space-insurance](https://github.com/harlyn1/weight-space-insurance)**  
  harlyn1 · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/harlyn1/weight-space-insurance)] ![GitHub stars](https://img.shields.io/github/stars/harlyn1/weight-space-insurance?style=social)  
  Property-and-casualty insurance QA with small open models. It compares weight edits against a long context prompt, scoring accuracy and severe-error rate by rules. A context prompt beats hand-edited weights. At 9B, weight-only SDPO reaches 75.9 accuracy against 71.6 for the prompt. Held-out set withheld.

- **[CertWSP: Verified-by-Construction Weight-Space Programming in Lean 4](https://github.com/PilferedParrot/certwsp)**  
  PilferedParrot · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/PilferedParrot/certwsp)] ![GitHub stars](https://img.shields.io/github/stars/PilferedParrot/certwsp?style=social)  
  Lean 4 library (17 audited theorems, 0 sorry) with verification and fine-tuning benchmarks for networks whose rules are written directly into weights. At R=32 rules under exact MILP, written nets verify 20.9x faster than sparsity-matched pruned nets and 54.8x faster than dense nets. Standard fine-tuning leaves 0/3 networks certified.

- **[SolshineCode/weight-space-programming-replication](https://github.com/SolshineCode/weight-space-programming-replication)**  
  SolshineCode · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/SolshineCode/weight-space-programming-replication)] ![GitHub stars](https://img.shields.io/github/stars/SolshineCode/weight-space-programming-replication?style=social)  
  Independent replication of Experiments 1, 2 and 8 of Takehi et al. on MATH-500, plus a bias weight-surgery experiment, with edits, controls and traces released. Unedited Qwen3.5-0.8B scores 7.2%; the authors' 50-pass edit rebuilt scores 48.8%; a Claude Fable 5.2 edit from 10 forward passes scores 56.8% (284/500).

- **[Can LLMs Recover Visual Evidence Lost to Token Compression?](https://arxiv.org/abs/2611.40030)**  
  Zhiyao Lin, Emily Parker, Yucheng Shen, Gabriel Adineera, et al. · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40030)]  
  Asks whether an LLM can repair a compressed vision-language model by editing weights at a fixed token count. Separates edits before the visual bottleneck from edits downstream, specifies a restricted editing protocol with controls, and reanalyses published Adaptive-VoCo results. Effectiveness of the repairs is left to future held-out evaluation.

- **[mamiche: Weight-Space Programming for Edge LLM Compression](https://github.com/insung3511/mamiche)**  
  INSUNG BAHK · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/insung3511/mamiche)] ![GitHub stars](https://img.shields.io/github/stars/insung3511/mamiche?style=social)  
  Tests whether a public edited Qwen3.5-0.8B keeps its effect after 4-bit quantization on a MacBook M1. On 50 GSM8K questions at an 8k token limit, edited 4-bit scores 26% against 6% for the original, 2% for a random edit and 40% for a thinking-off control.

- **[quetion667/wsp-replication](https://github.com/quetion667/wsp-replication)**  
  quetion667 · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/quetion667/wsp-replication)] ![GitHub stars](https://img.shields.io/github/stars/quetion667/wsp-replication?style=social)  
  Independent replication of Experiment 8 of Sparks of Weight-Space Programming (rank-1 edit of Qwen3.5-0.8B), run with llama.cpp on one RTX 4060. On 200 MATH-500 problems with thinking on, base scores 5.5% and edited 52.5%. With thinking off, the edit gives +1.6 points, 95% CI [−2.8, 6.0] (n = 500).

- **[Nothing Left to Fix: Weight-Space Programming on a Base Code Model](https://github.com/mandarparikh/nothing-left-to-fix)**  
  Independent Researcher · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/mandarparikh/nothing-left-to-fix)] ![GitHub stars](https://img.shields.io/github/stars/mandarparikh/nothing-left-to-fix?style=social)  
  Compares decoding fixes, SFT and weight-space programming on Qwen3.5-0.8B-Base over HumanEval+ and MBPP+ (542 problems). Of 8 editing runs by Claude Opus 5.5 and GPT-6 Astra, 7 submitted no edit. The one edit changed the combined score by -0.13 points, indistinguishable from a random edit (+0.11).

- **[Weight Editing Teaches a Small Model When to Stop, Not How to Think](https://github.com/Shawn-Son/wsp-claude-math-coding)**  
  Shawn-Son · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/Shawn-Son/wsp-claude-math-coding)] ![GitHub stars](https://img.shields.io/github/stars/Shawn-Son/wsp-claude-math-coding?style=social)  
  Sonnet 5.5, Opus 5.5 and Fable 5.2 edit Qwen3.5-0.8B weights with no gradients, using ten forward passes. MATH-500 rises from 7.6% to 33.9%, 34.3% and 54.1%, and a second seed agrees within 2 points. Almost all of the gain comes from answers that now finish (finished share goes from 7.5% to 35–68%). HumanEval+ gains did not replicate.

- **[Day333/wsp-vs-grpo](https://github.com/Day333/wsp-vs-grpo)**  
  Day333 · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/Day333/wsp-vs-grpo)] ![GitHub stars](https://img.shields.io/github/stars/Day333/wsp-vs-grpo?style=social)  
  Code for comparing GRPO with LoRA against an LLM agent that reads weights, makes 50 forward calls and writes a gradient-free edit. Five small models are scored on GSM8K, MATH, BoolQ and ARC-Challenge, with a format-content split of strict-accuracy gains, ablations and inference-only baselines.

- **[Do We Really Need an LLM for Weight-Space Programming? A Deterministic Forward-Only Paradigm and Its Capability Boundaries](https://arxiv.org/abs/2611.34612)**  
  Lin Yao · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34612)]  
  Proposes Forward Weight-Space Programming (FWSP), a deterministic forward-only pipeline of probing, localization and stratified operators, arguing an LLM optimizer is unnecessary for core structured editing. Automatic blind routing reaches 83.3% vs 33.3% for a 27B LLM with the same tool library. A Protected FisherGate patch on DeepSeek-R1-0528-8B reaches 84.2% HumanEval pass@1 (1K budget).

- **[GodfatherTHR/wsp-bf16-loop-stopping](https://github.com/GodfatherTHR/wsp-bf16-loop-stopping)**  
  GodfatherTHR · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/GodfatherTHR/wsp-bf16-loop-stopping)] ![GitHub stars](https://img.shields.io/github/stars/GodfatherTHR/wsp-bf16-loop-stopping?style=social)  
  Bit-exact reconstruction and causal ablation of a published rank-one BF16 edit that stops a reasoning loop in Qwen3.5-0.8B (131,072 weights, 0.017% of the model). In a 32,768-token pilot, closure rises from 4/8 to 8/8 and median tokens fall from 18,393 to 2,380. The 4,096-token MATH-hard-30 matrix is floor-limited.

- **[A Bias in Disguise: Tiny Gradient Edits Stop a Small Language Model's Thinking Loops and Complement a Frontier Model's Weight Edit](https://arxiv.org/abs/2611.33133)**  
  Hussamuddin Syed · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33133)]  
  Gradient baseline for the GPT-6 Astra weight edit on Qwen3.5-0.8B. Fine-tuning 140 to 139,750 largest-gradient weights raises thinking-mode MATH-500 at 4k tokens to 39.0-45.5%. The edit acts as constant vectors in the residual stream. Combined with the Astra edit at half strength it scores 62.2% at 32k tokens.

- **[bturkoglu/weight-space-programming-survey](https://github.com/bturkoglu/weight-space-programming-survey)**  
  Bahaeddin Türkoğlu · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/bturkoglu/weight-space-programming-survey)] ![GitHub stars](https://img.shields.io/github/stars/bturkoglu/weight-space-programming-survey?style=social)  
  Survey, evidence audit and living paper list of weight-space programming studies, with a coded corpus, extracted claims with quotes, and the WSP-12 reporting checklist. Case study on all 500 MATH-500 problems: the GPT-6 Astra edit raises Qwen3.5-0.8B from 7.8% to 51.3%. Thinking off reaches 48.7%, and LoRA reaches 45.0%.

- **[CodeBoost-0.5B: weight-space programming audit](https://github.com/Thakshil/codeboost-0.5b)**  
  Thakshil · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/Thakshil/codeboost-0.5b)] ![GitHub stars](https://img.shields.io/github/stars/Thakshil/codeboost-0.5b?style=social)  
  A sparse, gradient-free edit to one row of the tied embedding tensor of Qwen2.5-Coder-0.5B-Instruct changed 890 of 896 target values. On a 37-task untouched holdout, pass@1 fell from 29.73% (11/37) to 21.62% (8/37), with three regressions and no new solves. The patch was rejected. The repo includes controls, per-task outcomes and a reversible patch.

- **[Do the weights GPT-6 Astra writes look like logic gates?](https://github.com/alisongun23-glitch/astra-logic-gates)**  
  Ali Songun · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/alisongun23-glitch/astra-logic-gates)] ![GitHub stars](https://img.shields.io/github/stars/alisongun23-glitch/astra-logic-gates?style=social)  
  Reads three released Astra weight programs. The Breakout network is a two-layer circuit of comparators and AND gates. Rules read from its weights score 498 ± 25 against 508 ± 25 for the network, and 7 without the dead band. The Qwen3.5-0.8B edit is an exact rank-one change.

- **[Compile, Learn, or Both? When Weight-Space Programming Helps, What It Breaks, and Why Combining It with LoRA Matters](https://doi.org/10.5281/zenodo.24515793)**  
  Puneet Bajaj · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Paper](https://doi.org/10.5281/zenodo.24515793)] [[Code](https://github.com/Puneet-Bajaj-IITM/wsp-vs-lora)] ![GitHub stars](https://img.shields.io/github/stars/Puneet-Bajaj-IITM/wsp-vs-lora?style=social)  
  Compares frontier-model weight-space programming (no gradients, 50 forward passes) with LoRA on Qwen2.5-1.5B-Instruct and SmolLM2-1.7B-Instruct over four five-option tasks. On facts, a bypass lookup circuit scores 100.0% against LoRA's 98.8%, but MMLU falls to 22.2%. LoRA on a programmed edit reaches 99-100% with a tenth of the data.

- **[Footprints and loops: re-testing weight-space programming](https://ofirshechter.github.io/weight-space-programming-controls/)**  
  OfirShechter · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Post](https://ofirshechter.github.io/weight-space-programming-controls/)] [[Code](https://github.com/OfirShechter/weight-space-programming-controls)] ![GitHub stars](https://img.shields.io/github/stars/OfirShechter/weight-space-programming-controls?style=social)  
  Re-tests two claims of Sparks of Weight-Space Programming using controls. Reading: an LLM names a policy network's game from its weights, and controls indicate it reads a footprint of the training data in untouched first-layer rows. Editing: an edit raises Qwen3.5-0.8B on MATH-500 from 7.9% to 48.1%; budget forcing recovers almost all of that gain without touching weights.

- **[Where Does a Weight-Editing Agent Help? Blind Diagnosis and Repair of Deployment Faults in Vision Models](https://arxiv.org/abs/2611.28781)**  
  Zhuangzi Li, Shilv Cai, Jian Jin, Weisi Lin · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28781)]  
  Over 183 runs on classification, segmentation and detection, an agent restricted to forward passes diagnoses and undoes deployment faults by editing weights. With the fault type known, a script repairs 30 of 48 faults against the agent's 33. On five fault types outside every script, the agent repairs 15 of 15 where the script repairs 4. It edits none of 21 fault-free models.

- **[lextoumbourou/weight-space-programming-experiments](https://github.com/lextoumbourou/weight-space-programming-experiments)**  
  lextoumbourou · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/lextoumbourou/weight-space-programming-experiments)] ![GitHub stars](https://img.shields.io/github/stars/lextoumbourou/weight-space-programming-experiments?style=social)  
  Extra tests for the Weight-Space Programming post: eight models name the game from the authors' four game networks, each with a shape-only control prompt. Also a DQN blind test with Astra, and MNIST and cats-vs-dogs tests in which Claude writes all CNN weights using training-set feedback.

- **[Writing Weights or Training Them? Spatial Reasoning through Weight-Space Programming and Low-Rank Adaptation](https://arxiv.org/abs/2611.27089)**  
  Yalin Yang, Xiao Huang, Yanan Wu, Hao Yang et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27089)]  
  Compares a public weight patch (p50c) with a rank-1 LoRA on Qwen3.5-0.8B. The patch raised accuracy from 0.0% to 22.1% on the reference-frame task and from 19.2% to 33.7% on StepGame. Permuting the patch removed the gain. LoRA reached 100% and 98.8% but dropped distance-task accuracy from 94% and 92% to 0-2%.

- **[Weight-Space Programming for Swedish: a pre-registered negative result](https://github.com/johantillman/wsp-swedish-definiteness)**  
  Johan Tillman · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/johantillman/wsp-swedish-definiteness)] ![GitHub stars](https://img.shields.io/github/stars/johantillman/wsp-swedish-definiteness?style=social)  
  A pre-registered test of a targeted rank-1 edit to one late MLP of gpt-neo-125M for Swedish definiteness. Held-out accuracy was unchanged at 78.33% (+0.0 pp, p = 1.000). Same-size random edits, a 4-shot prompt, LoRA and a steering vector also stayed at 78.33%. Includes a critical review of the original report.

- **[Can weight edits improve Swedish language models?](https://github.com/SANGITA-D/can-weight-edits-improve-swedish-lms)**  
  SANGITA-D · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/SANGITA-D/can-weight-edits-improve-swedish-lms)] ![GitHub stars](https://img.shields.io/github/stars/SANGITA-D/can-weight-edits-improve-swedish-lms?style=social)  
  Tests whether the published Qwen3.5-0.8B loop-stopping edit transfers to Swedish. With the article's sampling and 100 items per test, Swedish math finished answers rise from 41 to 77 and correct from 34 to 52; Swedish general questions finished from 63 to 99, rated sensible 34 to 44 by a blind judge.

- **[nbirkner/weight-space-programming-open](https://github.com/nbirkner/weight-space-programming-open)**  
  nbirkner · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/nbirkner/weight-space-programming-open)] ![GitHub stars](https://img.shields.io/github/stars/nbirkner/weight-space-programming-open?style=social)  
  Open-model replication of Sparks of Weight-Space Programming using models on Together, with a strict one-shot test, a simulator-assisted version, no-LLM search controls and a leakage check on a shuffled network. On the car task open models did not match the one-shot result. With tools, a cheap open model wrote a working edit about 4 times in 10, at about $0.14 per attempt.

- **[Jake-Song/weight-space-programming](https://github.com/Jake-Song/weight-space-programming)**  
  Jake-Song · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/Jake-Song/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Jake-Song/weight-space-programming?style=social)  
  Reproduces the published Qwen3.5-0.8B weight edit with tensor SHA256 checks, then compares layer 15, layer 19 and both on 100 held-out MATH-500 problems, one sample each. Accuracy: original 8%, layer 15 41%, layer 19 31%, both 57%, thinking off 51%, random-direction control 11%.

- **[yadavdevv/wsp-exp](https://github.com/yadavdevv/wsp-exp)**  
  yadavdevv · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/yadavdevv/wsp-exp)] ![GitHub stars](https://img.shields.io/github/stars/yadavdevv/wsp-exp?style=social)  
  Twelve small experiments on writing or editing weights without training, from hand-written networks to small LLM edits. Reports a lunar-lander pilot patched from 0-49% to 91-100% by changing 64-259 of 4,867 weights, and Qwen3.5-0.8B on GSM8K (100 problems): base 15%, logit bias 54%, edit 65%.

- **[Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers](https://arxiv.org/abs/2611.21449)**  
  The Alan Turing Institute · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21449)]  
  Three-day replication of the MIT report. Astra-written Breakout networks scored 514, 550 and 307 (MIT: 517). Written networks behave like compiled programs. Weight reading mostly recovers input-layer layout. Auditing from weights flagged a poisoned small language model in 10 of 10 runs but never identified the trigger.

- **[Just sort it! A note on the LP behind rank-one anti-loop edits](https://arxiv.org/abs/2611.21432)**  
  University of Padova · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21432)]  
  Replaces the sparse LP in a rank-one anti-loop edit with a sort over the 8 lowest-variation neurons. On Qwen3.5-0.8B the sorted edit scores 67.0% on 1000 problems (MATH-500 and GSM8K) against 67.4% for the LP edit and 9.5% unedited. The edit acts as a nearly constant bias along the loop direction.

- **[Same Fix, Different Weights: Replicating Weight-Space Programming with Claude](https://arxiv.org/abs/2611.20953)**  
  Subham Kundu · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20953)]  
  Ten pre-registered experiments with Claude Opus 5.5, with untrained-network and permutation controls. One-shot edits took MountainCar from 0% to 100% success. A written 9x9 Go network won 85-94% against PPO opponents. On Qwen3.5-0.8B, MATH-500 rose from 6.7% to 58.1% at 50 passes, through output-side edits rather than loop removal.

- **[trehansalil/weight-space-programming](https://github.com/trehansalil/weight-space-programming)**  
  trehansalil · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/trehansalil/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/trehansalil/weight-space-programming?style=social)  
  Replicates a post's closed-form weight edit on Qwen3.5-0.8B (mlp.down_proj, layers 19, 21, 23) with MLX on Apple silicon. Compares the edit with many-shot prompting and LoRA on the same supervision across 15 tasks. Reports paired confidence intervals, forgetting (WikiText-2, ARC-Easy) and cost. One seed.

- **[Weight-Space Audit of MIT-p50c and DNA Weight Editing (SGNE-CC) on Qwen3.5-0.8B at a 32,768-Token Generation Limit](https://doi.org/10.5281/zenodo.24235218)**  
  Igor M. Zhuk · *Preprint* · 2026-11-15 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.24235218)] [[Code](https://github.com/Nondual-Observer/dna-weight-editing)] [[Model](https://huggingface.co/Nondual-Observer/Qwen3.5-0.8B-SGNE-CC)] ![GitHub stars](https://img.shields.io/github/stars/Nondual-Observer/dna-weight-editing?style=social)  
  Audits the MIT-p50c weight edit on Qwen3.5-0.8B across five benchmarks and compares it with SGNE-CC, a 3.13 MiB training-free norm-preserving column rotation. At greedy T=0 with 32,768 tokens, MATH-500 is 43.0% for SGNE-CC, 5.0% for MIT-p50c and 0% for base. Under T=0.6, pp=1.5 it is 47.0% vs 48.2%.

- **[Unjuno/beyond-math-weight-space-programming](https://github.com/Unjuno/beyond-math-weight-space-programming)**  
  Unjuno · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/Unjuno/beyond-math-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/Unjuno/beyond-math-weight-space-programming?style=social)  
  Evidence audit of the released p50c edit: rebuilt layer 15 and 19 tensors match the released hashes. On four selected MATH-500 items with 16 generations per arm, base scores 0/16 correct and p50c 11/16. The full 500-item benchmark and the 50-pass search are not reproduced.

- **[Can LLMs Write Backdoors? An Empirical Security Study of Weight-Space Programming](https://arxiv.org/abs/2611.17395)**  
  Shandong University · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.17395)]  
  Studies whether general-purpose LLMs can inject backdoors by directly editing target model weights from natural-language instructions, without data, forward passes or gradients. Five LLMs are tested on an MLP (MNIST), ResNet-18 (CIFAR-10) and Qwen2.5-0.5B-Instruct (AG News). Backdoors need as few as six MLP parameters or 0.02% of Qwen weights; only one LLM succeeds on all three targets.

- **[ianbruton/weight-space-programming-followup](https://github.com/ianbruton/weight-space-programming-followup)**  
  ianbruton · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/ianbruton/weight-space-programming-followup)] ![GitHub stars](https://img.shields.io/github/stars/ianbruton/weight-space-programming-followup?style=social)  
  Reproduces the MIT CSAIL weight-space edit of Qwen3.5-0.8B and compares base and edited models under three sampling settings, including perplexity, tool use and an agent task. Applies the same recipe to a 4B citation edit with a random-direction control, and to a 27B tool-reflex edit, reported as a negative result.

- **[Weight-Space Programming research pack](https://github.com/vimuttilabs/weight-space-research)**  
  vimuttilabs · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/vimuttilabs/weight-space-research)] ![GitHub stars](https://img.shields.io/github/stars/vimuttilabs/weight-space-research?style=social)  
  Sourced notes on weight-space programming, compiled from a Claude research session and re-checked against primary sources. Chapters cover the MIT edit of Qwen3.5-0.8B, an independent toy-task replication, loop detection, decision models, low-bit models, speech models and behavior transplant. Facts are tagged by source status and kept apart from analysis.

- **[[WSPlore] Follow-up Explorations of Weight-Space Programming](https://github.com/jasperzhao05/wsplore)**  
  jasperzhao05 · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/jasperzhao05/wsplore)] ![GitHub stars](https://img.shields.io/github/stars/jasperzhao05/wsplore?style=social)  
  Four follow-ups: other models write Astra's Breakout network from its own explanation; reading from a one-layer footprint baseline; editing a rule in a cellular-automaton CNN (GPT-6.1 Sol and Claude Opus 5.5 succeed, GPT-6 Luna fails); and editing Qwen3.5-0.8B with graded feedback.

- **[abundant-ai/wsp](https://github.com/abundant-ai/wsp)**  
  abundant-ai · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/abundant-ai/wsp)] ![GitHub stars](https://img.shields.io/github/stars/abundant-ai/wsp?style=social)  
  Agent weight-edit experiments without gradient training, with trajectories, controls and reproduction recipes. Fashion-MNIST CNN reserved holdout 83.20% → 83.90%; car-on-ramp controller 0/1,024 → 1,024/1,024 nominal successes; Qwen3.5-0.8B GSM8K thinking mode 85/256 → 120/256; Gemma 3 1B IT 235/510 → 237/510.

- **[jazzpher/qwen35-ramble-edit](https://github.com/jazzpher/qwen35-ramble-edit)**  
  jazzpher · *GitHub* · 2026-11-10 · `💻 code / results`  
  [[Code](https://github.com/jazzpher/qwen35-ramble-edit)] ![GitHub stars](https://img.shields.io/github/stars/jazzpher/qwen35-ramble-edit?style=social)  
  Rebuilds Astra's rank-1 down_proj edit of Qwen3.5-0.8B hash-for-hash. Finds its own rambling direction and edits 64 columns in layers 15 and 19 without training. On 12 GSM8K test problems, accuracy is 25% for both unedited and edited, verbatim loops fall from 42% to 17%, and Astra's edit scores 8%.

- **[RobGruhl/weight-space-programming](https://github.com/RobGruhl/weight-space-programming)**  
  RobGruhl · *GitHub* · 2026-11-10 · `💻 code / results`  
  [[Code](https://github.com/RobGruhl/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/RobGruhl/weight-space-programming?style=social)  
  Replication lab: an independent audit rebuilds the published p50c tensors bit for bit (130,188 BF16 entries). On four toy arithmetic questions, baseline completes 3/4 correctly, p50c 4/4, a shuffled-direction control 3/4. A weights-only attention-head reading test failed (Spearman rho -0.056 on 20 synthetic sequences).

- **[Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability?](https://arxiv.org/abs/2611.38097)**  
  Xinye Yang, Yuli Wang, Harrison Bai · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.38097)] [[Code](https://github.com/Yangxinyee/steering-out-of-the-loop)] ![GitHub stars](https://img.shields.io/github/stars/Yangxinyee/steering-out-of-the-loop?style=social)  
  Tests whether the 0.016% weight edit that raised Qwen3.5-0.8B MATH-500 from 7.9% to 48.1% adds reasoning or releases existing ability. Disabling thinking alone recovers 93% of the reproduced gain (7.6% to 51.7%). Code, per-problem outputs and analysis scripts are released.

- **[Weight-space programming with Claude Opus 5.5](https://cenrax.github.io/weight-space-programming-claude/)**  
  Cenrax · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://cenrax.github.io/weight-space-programming-claude/)] [[Code](https://github.com/Cenrax/weight-space-programming-claude)] ![GitHub stars](https://img.shields.io/github/stars/Cenrax/weight-space-programming-claude?style=social)  
  Independent replication of Sparks of Weight-Space Programming with Claude Opus 5.5 instead of GPT-6 Astra, on Gymnasium, ALE and PettingZoo environments. Probes: reading Atari policies (3/4 games read), fixing failing policies (MountainCar 0% to 100%, LunarLander 0% to 85.6%), writing policies zero-shot, writing a 9x9 Go network, and identifying a sycophantic Gemma 3 270M finetune (6/6).

- **[Gradient-Free Weight Editing Reduces Overthinking in Qwen3.8-27B](https://github.com/conceptcountry/weight-space-programming)**  
  conceptcountry · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/conceptcountry/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/conceptcountry/weight-space-programming?style=social)  
  Norm-matched controlled replication of weight-space programming. A nine-layer gradient-free edit to Qwen3.8-27B cuts thinking tokens by up to 54% while accuracy rises. An equal-norm random edit on the same layers does nothing. Statistics are generated from released artifacts; bootstrap seed check flags the IFBench control interval as borderline.

- **[aner-lang/aner-weight-space-programming](https://github.com/aner-lang/aner-weight-space-programming)**  
  aner-lang · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/aner-lang/aner-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/aner-lang/aner-weight-space-programming?style=social)  
  Replays the stored weight changes of MIT's Qwen3.5-0.8B repair through Aner. Both edited BF16 tensor hashes match the manifest, 130,188 entries changed, and rollback restores the original checkpoint hash. Local inference pilots showed no accuracy gain: base 1/8 correct and edited 1/8 on eight prompts with a 2,048-token cap.

- **[EditLens: what did Astra's weight edit actually do?](https://xxlya.github.io/editlens/)**  
  University of British Columbia, Vector Institute · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://xxlya.github.io/editlens/)] [[Code](https://github.com/assassin808/edit-lens)] ![GitHub stars](https://img.shields.io/github/stars/assassin808/edit-lens?style=social)  
  Rebuilds Astra's rank-one edit to Qwen3.5-0.8B (layers 15 and 19, α = 6) and tests it with ten interpretability tools and controls that change the model. The rebuild gives MATH-500 7.6% to 51.9% under the same protocol (original post: 7.9% to 48.1%).

- **[Knowing Is Not Committing](https://doi.org/10.5281/zenodo.24058693)**  
  NeoCortex0815 · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Paper](https://doi.org/10.5281/zenodo.24058693)] [[Code](https://github.com/NeoCortex0815/knowing-is-not-committing)] [[Model](https://huggingface.co/NeoCortex0815/Qwen3.5-0.8B-WT-A)] ![GitHub stars](https://img.shields.io/github/stars/NeoCortex0815/knowing-is-not-committing?style=social)  
  Independent replication and extension of Sparks of Weight-Space Programming on Qwen3.5-0.8B: rebuilds the loop-reversal edit, writes a truth-gated reflex into 16 MLP neurons, and checks SGNE-CC. In pre-registered tests, a council rule beats the MIT edit, 83 vs 67 of 150 and 59 vs 49 of 100 problems.

- **[groxaxo/weight-space-programming](https://github.com/groxaxo/weight-space-programming)**  
  groxaxo · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/groxaxo/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/groxaxo/weight-space-programming?style=social)  
  Hash-authenticated reconstruction of the published Qwen3.5-0.8B p50c patch, plus no-training direct-edit experiments on Qwen3.5-4B. A 14-forward activation study found an effect in layers 16–23 but failed its frozen reverse joint-margin check. No verified 4B repair is claimed.

- **[Can a language model repair a network's weights by reading them?](https://github.com/hamley241/wsp-harness-public)**  
  hamley241 · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/hamley241/wsp-harness-public)] ![GitHub stars](https://img.shields.io/github/stars/hamley241/wsp-harness-public?style=social)  
  Code, frozen decision rules and run records for an extended abstract on language-model weight repair. In an unconstrained pilot, two editor models reached the task ceiling by writing a replacement network. Under a bounded numeric-edit budget, neither repaired the trained network beyond the threshold, while projected gradient descent did on every seed. One task, one architecture, five seeds.

- **[Weight-Space Programming: an independent reproduction](https://github.com/goddoe/weight-space-programming)**  
  goddoe · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/goddoe/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/goddoe/weight-space-programming?style=social)  
  Reruns two experiments from the original report with the same prompts and gpt-6-astra, tools off. Breakout: a fresh answer scores 416.8 ± 6.9 over 1,000 games (original weights re-scored 502.9 ± 7.7). Car: 1 of 4 independent answers works, 0 to 1,024 of 1,024 test games.

- **[The Astra weight edit on Qwen3.5-0.8B: a GSM8K rerun with transformers and a 16K budget](https://github.com/clavis-systems/astra-gsm8k-transformers-16k)**  
  Emanuele Rizzan · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/clavis-systems/astra-gsm8k-transformers-16k)] ![GitHub stars](https://img.shields.io/github/stars/clavis-systems/astra-gsm8k-transformers-16k?style=social)  
  Reruns the Astra edit of Qwen3.5-0.8B (130,188 weights) on 100 GSM8K problems with transformers and a 16,384-token limit. Thinking on: 7 to 50 correct; thinking off: 47 to 43. Verdict rule written before generation; independent recheck included.

- **[Does Claude have it too? Replicating 'Sparks of Weight-Space Programming'](https://github.com/dhaneshnm/wsp-replication)**  
  dhaneshnm · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/dhaneshnm/wsp-replication)] ![GitHub stars](https://img.shields.io/github/stars/dhaneshnm/wsp-replication?style=social)  
  Replication of the MinAtar write-from-scratch experiment with Claude Opus 5.5, using the same prompts and scorer. In each game one of three one-shot replies reached 87%, 97% and 86% of GPT-6 Astra's score; median replies reached 51%, 14% and 62%. Claude beats PPO at 100M steps in every game.

- **[MaceTenth/weight-space-programming-replication](https://github.com/MaceTenth/weight-space-programming-replication)**  
  MaceTenth · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/MaceTenth/weight-space-programming-replication)] ![GitHub stars](https://img.shields.io/github/stars/MaceTenth/weight-space-programming-replication?style=social)  
  Replicates the post with Claude models, then extends it. Claude Opus changed 7,684 of GPT-2's 124M weights to insert a new fact, which held on 6 of 7 unseen wordings. A web-agent repair raised 37 to 46 of 48 tasks, while an 8-minute LoRA fine-tune reached 48 of 48.

- **[Rekigan/minatar-weights-vs-python](https://github.com/Rekigan/minatar-weights-vs-python)**  
  Rekigan · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/Rekigan/minatar-weights-vs-python)] ![GitHub stars](https://img.shields.io/github/stars/Rekigan/minatar-weights-vs-python?style=social)  
  Same-model control for Exp. 5 of Sparks of Weight-Space Programming. Claude Opus 5.5 writes MinAtar policies as network weights or as Python from the same prompt. It reproduces the published networks (Asterix 54.0 vs 53.2 published). On Asterix, with three draws per format, every Python policy beats every weights policy.

- **[Rethinking Weight-Space Programming](https://github.com/ZhangYiqun018/rethinking-weight-space-programming)**  
  Yiqun Zhang · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/ZhangYiqun018/rethinking-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/ZhangYiqun018/rethinking-weight-space-programming?style=social)  
  Re-runs the report's experiments with baselines and controls. Tuned PPO reaches 99.2–114.4 on Seaquest vs Astra's 53.1. Unedited Qwen3.5-0.8B with thinking off scores 44.2% on MATH-500. A difference-of-means direction with no LLM reaches 41.9%. Without simulator source in the prompt, Seaquest median falls to 0.8.

- **[Can an LLM Actually Reason and Program about Neural Network's Weights or is it just memorization on steroids? Exploring "Weight-Space Programming"](https://arxiv.org/abs/2611.08070)**  
  Nazmus Sakib Ahmed · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.08070)]  
  Tests Claude Opus 5.5 reading raw weights, given as plain text without tools, of ~125,000-parameter CNNs trained on five image datasets. Finds accurate local arithmetic but reliance on dataset priors: with CIFAR-10 labels permuted, every class pair the model interprets is wrong. Exploratory, mostly single runs; provides an auditing protocol.

- **[Weight-Space Programming Replication](https://github.com/MatinKhajavi/Weight-Space-Programming)**  
  Matin Khajavi · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/MatinKhajavi/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/MatinKhajavi/Weight-Space-Programming?style=social)  
  Replicates all eight experiments of Sparks of Weight-Space Programming with Claude Opus 5.5 and Claude Fable 5.1, using a rebuilt harness checked against Astra's released results. Experiment 1: Opus 4/4, Fable 3/4. Breakout mean score 483.6 (Opus), 38.4 (Fable), 517.4 (Astra).

- **[Weight-space horizon: re-evaluating the released MinAtar networks](https://github.com/hamley241/weight-space-horizon)**  
  hamley241 · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/hamley241/weight-space-horizon)] ![GitHub stars](https://img.shields.io/github/stars/hamley241/weight-space-horizon?style=social)  
  A pre-registered re-evaluation finds 51.6% of the released Breakout episodes still running at the 10K-step cap; a 30K cap adds 405.3 reward. Episode caps are a way to misread WSP scores.

- **[Reading networks from their weights alone](https://github.com/jhpark94/weights-only-replication)**  
  jhpark94 · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/jhpark94/weights-only-replication)] ![GitHub stars](https://img.shields.io/github/stars/jhpark94/weights-only-replication?style=social)  
  Replicates the game-naming experiment on four PPO policies with Claude, removing prompt content step by step. With only layer sizes and weights, Opus 5.5 named 4/4 games while Sonnet 5.5 and Haiku 5.5 scored 0/4. A tool-call audit covers all 25 runs. A physics-law reading test went less well.

- **[The 'Astra can read and write weights to improve Qwen' post is misleading](https://honnibal.dev/blog/astra-read-write-misleading)**  
  Matthew Honnibal · *Blog* · 2026-11-03 · `💬 post only`  
  [[Post](https://honnibal.dev/blog/astra-read-write-misleading)]  
  Separates reading weights directly from repairing a model with code and practice feedback: raw-weight reading without tools appears only on the smallest networks, and the language-model results used Python and forward passes.

- **[MIT team says GPT-6 Astra can improve other AI models by editing their weights. Critics say its biggest result relied on standard ML engineering.](https://www.rdworldonline.com/mit-team-says-gpt-6-astra-can-fix-an-ai-model-by-editing-its-weights-critics-say-the-method-was-standard-ml-engineering/)**  
  R&D World · *News* · 2026-11-03 · `💬 post only`  
  [[Post](https://www.rdworldonline.com/mit-team-says-gpt-6-astra-can-fix-an-ai-model-by-editing-its-weights-critics-say-the-method-was-standard-ml-engineering/)]  
  News coverage of the claims and the methodological pushback.

- **[Sparks of Weight-Space Programming — Complete Reproduction & Interactive Guide (EN / KO)](https://github.com/statsleelab/weight_space_programming)**  
  statsleelab · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/statsleelab/weight_space_programming)] [[Project](https://statsleelab.github.io/weight_space_programming/)] ![GitHub stars](https://img.shields.io/github/stars/statsleelab/weight_space_programming?style=social)  
  Reproduction of all 8 experiments of the MIT report from the released weights, prompts and logs, with standalone NumPy/SciPy verification scripts. Reports max tensor difference 0.0 and a full run of about 3.5 seconds on CPU. Includes a bilingual (English/Korean) interactive web report and a separate Drosophila connectome weight-edit page.

- **[Flecart/weight-programming](https://flecart.github.io/posts/2026-11-03-i-tried-to-break-weight-programming/)**  
  Xuanqiang Angelo Huang · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Post](https://flecart.github.io/posts/2026-11-03-i-tried-to-break-weight-programming/)] [[Code](https://github.com/Flecart/weight-programming)] ![GitHub stars](https://img.shields.io/github/stars/Flecart/weight-programming?style=social)  
  Replication and stress tests of 'Sparks of Weight Space Programming'. Hand-written MinAtar networks match published scores; the Kinetix car fix succeeds in 1,024/1,024 episodes. A Breakout network scores 517 versus 534 for a Python script with the same algorithm. Tests obfuscation (156/156 correct) and Claude Opus 5.5 writing networks.

- **[The Mathematics of Weight-Space Programming](https://doi.org/10.5281/zenodo.23933590)**  
  Miquel Noguer Alonso · *Zenodo preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.23933590)]  
  Gives conditions under which a selective edit to a transformer's final feed-forward module is possible, minimum-cost edits under explicit preservation constraints, and certificates of infeasibility. The editors are explicit algorithms, not LLMs; on GPT-2 CounterFact edits, interval constraints improved neighbor retention by about 20 points.

- **[Weight-Space Programming: independent recreation (Qwen3.5-0.8B)](https://github.com/KidIkaros/wsp-reproduction)**  
  KidIkaros · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/KidIkaros/wsp-reproduction)] ![GitHub stars](https://img.shields.io/github/stars/KidIkaros/wsp-reproduction?style=social)  
  Script-driven recreation of Experiment 8 on Kaggle T4s, without an LLM editor. On 18 paired problems, thinking closed in 2/18 for base, 15/18 for an independently diagnosed edit and 17/18 for a bit-exact rebuild of the paper's edit. Recovers the edit's closed form with strength 6.000 ± 0.002.

- **[EphraiemSarabamoun/weight-space-programming-reproduction](https://github.com/EphraiemSarabamoun/weight-space-programming-reproduction)**  
  EphraiemSarabamoun · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/EphraiemSarabamoun/weight-space-programming-reproduction)] ![GitHub stars](https://img.shields.io/github/stars/EphraiemSarabamoun/weight-space-programming-reproduction?style=social)  
  Reproduction of experiments 1-6 of Sparks of Weight-Space Programming with Claude Opus 5.5 in place of GPT-6 Astra, using the authors' exact prompts. Opus names 4/4 games and 3/3 shapes, fixes the Kinetix car policy (1,024/1,024) changing 1.70% of weights, and beats PPO-100M in 3/3 MinAtar games.

</details>

## 📜 Foundations: Weight Programming Before WSP

*Eighty years of work that read, edited or wrote network weights under other names, oldest first, in fourteen lineages; plus recent related work that does not use a language model as the editor.*

<a id="hand-set-and-compiled-weights"></a>

<details>
<summary><b>Hand-set and compiled weights (20)</b></summary>

- **[A logical calculus of the ideas immanent in nervous activity](https://doi.org/10.1007/BF02478259)**  
  U. Illinois College of Medicine / U. Chicago · *Bulletin of Mathematical Biophysics* · 1943 · `📄 peer-reviewed` · 18.6k citations (OA)  
  [[Paper](https://doi.org/10.1007/BF02478259)]  
  Proves that nets of threshold units with hand-chosen excitatory and inhibitory connections can realise any finite logical expression: the first networks whose weights are programmed by hand.

- **[Representation of events in nerve nets and finite automata](https://doi.org/10.1515/9781400882618-002)**  
  S.C. Kleene · *Automata Studies, Princeton UP* · 1956 · `📄 peer-reviewed` · 2k citations (S2)  
  [[Paper](https://doi.org/10.1515/9781400882618-002)]  
  Proves that nets of threshold units are equivalent to finite automata and introduces regular expressions, the theoretical root of compiling automata into networks.

- **[Non-Holographic Associative Memory](https://doi.org/10.1038/222960a0)**  
  D. J. Willshaw, O. P. Buneman, H. C. Longuet-Higgins · *Nature* · 1969 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://doi.org/10.1038/222960a0)]  
  Introduces a clipped outer-product associative memory whose connection matrix is written in one shot from the patterns to be stored, following Hebb's correlation rule.

- **[Correlation Matrix Memories](https://doi.org/10.1109/TC.1972.5008975)**  
  Teuvo Kohonen · *IEEE Transactions on Computers* · 1972 · `📄 peer-reviewed` · 1k citations (S2)  
  [[Paper](https://doi.org/10.1109/TC.1972.5008975)]  
  Presents a correlation-matrix memory whose matrix is written in one shot as a sum of outer products of the patterns to be stored.

- **[Neural networks and physical systems with emergent collective computational abilities](https://doi.org/10.1073/pnas.79.8.2554)**  
  Caltech / Bell Laboratories · *PNAS* · 1982 · `📄 peer-reviewed` · 20.5k citations (S2)  
  [[Paper](https://doi.org/10.1073/pnas.79.8.2554)]  
  Writes the weights of a symmetric recurrent network in one pass with the outer-product rule T_ij = Σ_s (2V_i^s−1)(2V_j^s−1) over the stored patterns, with no training.

- **["Neural" computation of decisions in optimization problems](https://doi.org/10.1007/BF00339943)**  
  Caltech / AT&T Bell Laboratories · *Biological Cybernetics* · 1985 · `📄 peer-reviewed` · 3.4k citations (S2)  
  [[Paper](https://doi.org/10.1007/BF00339943)]  
  Derives a continuous Hopfield network's weights analytically from an energy function that encodes the Travelling Salesman Problem, with no learning. Moves from storing memories to compiling a task into the network.

- **[Collective computational properties of neural networks: New learning mechanisms](https://doi.org/10.1103/PhysRevA.34.4217)**  
  ESPCI Paris · *Physical Review A* · 1986 · `📄 peer-reviewed` · 325 citations (S2)  
  [[Paper](https://doi.org/10.1103/PhysRevA.34.4217)]  
  Gives a closed-form pseudo-inverse rule, W = X X⁺, that computes the weights of an associative network directly from the patterns to be stored.

- **[On the computational power of neural nets](https://doi.org/10.1006/jcss.1995.1013)**  
  Rutgers University · *J. Computer and System Sciences* · 1995 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://doi.org/10.1006/jcss.1995.1013)]  
  Proves, by explicit weight construction, that a finite recurrent network with rational weights simulates any Turing machine. Appeared at COLT 1992 and in the Journal of Computer and System Sciences in 1995.

- **[A neural compiler](https://doi.org/10.1016/0304-3975(94)00200-3)**  
  LIP, ENS Lyon; CEA Grenoble · *Theoretical Computer Science* · 1995 · `📄 peer-reviewed` · 45 citations (S2)  
  [[Paper](https://doi.org/10.1016/0304-3975(94)00200-3)]  
  Presents a neural compiler that translates programs in a high-level, Pascal-like language into networks whose weights and topology are fully determined by the program.

- **[Constructing deterministic finite-state automata in recurrent neural networks](https://doi.org/10.1145/235809.235811)**  
  NEC Research Institute / RPI · *Journal of the ACM* · 1996 · `📄 peer-reviewed` · 210 citations (S2)  
  [[Paper](https://doi.org/10.1145/235809.235811)]  
  Gives a provably stable way to program a second-order recurrent network so that it implements any given deterministic finite-state automaton.

- **[Thinking Like Transformers](https://arxiv.org/abs/2106.06981)**  
  Technion, Bar-Ilan University / AI2 · *ICML 2021* · 2021-06 · `📄 peer-reviewed` · 222 citations (S2)  
  [[Paper](https://arxiv.org/abs/2106.06981)]  
  Proposes RASP, a programming language whose primitives map transformer-encoder attention and feed-forward computation. Provides RASP programs for histograms, sorting and Dyck-languages, relates task difficulty to required layers and heads, and shows a transformer can be trained to mimic a RASP solution.

- **[What learning algorithm is in-context learning? Investigations with linear models](https://arxiv.org/abs/2211.15661)**  
  Ekin Akyürek et al. · *ICLR 2023* · 2022-11 · `📄 peer-reviewed` · 833 citations (S2)  
  [[Paper](https://arxiv.org/abs/2211.15661)]  
  Proves by construction that transformers can implement gradient descent and closed-form ridge regression for linear models. Shows trained in-context learners match gradient descent, ridge and least-squares predictors, with preliminary evidence of shared algorithmic features in late layers.

- **[Transformers Learn In-Context by Gradient Descent](https://arxiv.org/abs/2212.07677)**  
  ETH Zürich / Google Research · *ICML 2023* · 2022-12 · `📄 peer-reviewed` · 932 citations (S2)  
  [[Paper](https://arxiv.org/abs/2212.07677)]  
  Gives a simple weight construction showing a single linear self-attention layer matches gradient descent on a regression loss. Shows empirically that self-attention-only Transformers trained on regression tasks match gradient-descent models or the construction's weights.

- **[Looped Transformers as Programmable Computers](https://arxiv.org/abs/2301.13196)**  
  UW–Madison and others · *ICML 2023* · 2023-01 · `📄 peer-reviewed` · 319 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.13196)] [[Code](https://github.com/yuedajiong/looped-transformer)] ![GitHub stars](https://img.shields.io/github/stars/yuedajiong/looped-transformer?style=social)  
  Programs transformers with specific weights and places them in a loop, with the input sequence acting as a punchcard. Emulates a small instruction-set computer, mapping iterative algorithms to programs run by a looped, 13-layer transformer.

- **[Tracr: Compiled Transformers as a Laboratory for Interpretability](https://arxiv.org/abs/2301.05062)**  
  David Lindner et al. · *NeurIPS 2023* · 2023-01-12 · `📄 peer-reviewed` · 125 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.05062)] [[Code](https://github.com/google-deepmind/tracr)] ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/tracr?style=social)  
  Compiles RASP programs into transformer weights with known structure.

- **[Learning Transformer Programs](https://arxiv.org/abs/2306.01128)**  
  Dan Friedman, Alexander Wettig, Danqi Chen · *NeurIPS 2023* · 2023-06 · `📄 peer-reviewed` · 60 citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.01128)]  
  Trains modified Transformers that are then converted into discrete, human-readable programs, building on RASP. Learns programs for in-context learning, sorting, Dyck languages, named entity recognition and text classification, performing on par with standard Transformers of comparable size.

- **[codehygiene](https://github.com/brianbell-x/codehygiene)**  
  brianbell-x · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/brianbell-x/codehygiene)] ![GitHub stars](https://img.shields.io/github/stars/brianbell-x/codehygiene?style=social)  
  A 23.84 KiB 1.58-bit model for code readability: 35 ternary tensors (1,244,706 trits) compiled deterministically from compile.py without training data or gradient descent. It runs in NumPy or browser workers across 20+ languages. No accuracy numbers are stated in the README excerpt.

- **[In-Weight OS: Composable Zero-Gradient Post-Training via Orthogonal Dormant-Channel Superposition](https://github.com/zkwasm/in-weight-os-wsp)**  
  zkwasm · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/zkwasm/in-weight-os-wsp)] [[Model](https://huggingface.co/masstensor/Qwen3-8B-InWeight-OS)] ![GitHub stars](https://img.shields.io/github/stars/zkwasm/in-weight-os-wsp?style=social)  
  Compiles post-training skills (safety, tool calling, System-1/System-2 routing) into disjoint banks of dormant SwiGLU channels in the terminal MLP of Qwen3-8B and Llama-3.1-8B-Instruct. Closed-form solver, 0 gradient steps, 51-57 neurons (~0.014% of parameters). Compared against SFT, continual SFT, Task Arithmetic and TIES-Merging.

- **[Certified Weight-Space Programming in Hardware-Native E2M1 (NVFP4): Exact Dyck-1, Arbitrary-Length Binary Addition, and 4-Axis Real-Weight Minimality in Pure Lean 4.37.0](https://doi.org/10.5281/zenodo.25392967)**  
  Keven Crick · *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Paper](https://doi.org/10.5281/zenodo.25392967)] [[Code](https://github.com/Keven-Crick/certified-iwsp-e2m1-lean4)] [[Project](https://kevencrick.com/p/certified-iwsp-e2m1-lean4/)] ![GitHub stars](https://img.shields.io/github/stars/Keven-Crick/certified-iwsp-e2m1-lean4?style=social)  
  Lean 4 proofs for two fixed transformer parameter tables with coefficients in the E2M1 alphabet. A 2-layer Dyck-1 recognizer (38 slots, 15 nonzero) and a 1-layer binary adder (30 slots, 16 nonzero) are proved exact at every positive input length. Matching lower bounds are proved under stated model classes. No hardware run is certified.

- **[tfwe/loopgate](https://github.com/tfwe/loopgate)**  
  tfwe · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/tfwe/loopgate)] [[Project](https://carloflores.com/loopgate/)] ![GitHub stars](https://img.shields.io/github/stars/tfwe/loopgate?style=social)  
  Analytically constructed, untrained transformer with 146 nonzero weights in the looped block (8,352 total parameters) that runs Rule 110, an 8-bit Fibonacci machine and a 4-bit ALU from netlists given as input tokens. Reports 1.30M circuits/s peak on an RTX 5070 Ti and 100% exactness across 224 FP16/BF16 cases.

</details>

<a id="rule-insertion-and-extraction"></a>

<details>
<summary><b>Rule insertion and extraction (12)</b></summary>

- **[Connectionist expert systems](https://doi.org/10.1145/42372.42377)**  
  Northeastern University · *Communications of the ACM* · 1988 · `📄 peer-reviewed` · 715 citations (S2)  
  [[Paper](https://doi.org/10.1145/42372.42377)]  
  Builds an expert system on a connectionist network (MACIE) and explains its conclusions by inspecting which weighted inputs determined each unit's output.

- **[Medical diagnostic expert system based on PDP model](https://doi.org/10.1109/ICNN.1988.23855)**  
  NTT · *Proc. IEEE ICNN'88* · 1988 · `📄 peer-reviewed` · 250 citations (S2)  
  [[Paper](https://doi.org/10.1109/ICNN.1988.23855)]  
  Extracts if-then rules from a backpropagation network trained for medical diagnosis, at NTT. Presents a diagnostic expert system built on a parallel distributed processing model, with rules read from the trained network.

- **[A distributed connectionist production system](https://doi.org/10.1207/s15516709cog1203_4)**  
  Carnegie Mellon University · *Cognitive Science* · 1988 · `📄 peer-reviewed` · 330 citations (S2)  
  [[Paper](https://doi.org/10.1207/s15516709cog1203_4)]  
  Implements rule matching and variable binding in a distributed connectionist production system, a network built to carry out symbolic rules.

- **[Interpreting neural-network connection weights](https://doi.org/10.5555/129449.129452)**  
  G.D. Garson · *AI Expert* · 1991 · `📄 peer-reviewed` · 1.5k citations (OA)  
  [[Paper](https://doi.org/10.5555/129449.129452)]  
  Proposes a weight-product measure of each input's importance, computed from the connection weights alone with no data.

- **[Rule induction through integrated symbolic and subsymbolic processing](https://proceedings.neurips.cc/paper_files/paper/1991/hash/cf67355a3333e6e143439161adc2d82e-Abstract.html)**  
  U. Colorado Boulder · *NIPS 1991* · 1992 · `📄 peer-reviewed` · 65 citations (S2)  
  [[Paper](https://proceedings.neurips.cc/paper_files/paper/1991/hash/cf67355a3333e6e143439161adc2d82e-Abstract.html)]  
  Describes RuleNet, which alternates learning with projecting the network's weights onto explicit rules and re-inserting those rules into the network.

- **[Extraction, insertion and refinement of symbolic rules in dynamically driven recurrent neural networks](https://doi.org/10.1080/09540099308915703)**  
  NEC Research Institute / RPI; OpenAlex lists U. Maryland and RPI · *Connection Science* · 1993 · `📄 peer-reviewed` · 110 citations (S2)  
  [[Paper](https://doi.org/10.1080/09540099308915703)]  
  Inserts known DFA transitions into second-order recurrent networks by programming a subset of weights to large values (±H), trains the network, then extracts refined automata by clustering hidden states, all in one paper.

- **[Extracting refined rules from knowledge-based neural networks](https://doi.org/10.1007/BF00993103)**  
  U. Wisconsin–Madison · *Machine Learning* · 1993 · `📄 peer-reviewed` · 760 citations (OA)  
  [[Paper](https://doi.org/10.1007/BF00993103)]  
  Extracts rules from trained knowledge-based networks by clustering weights and rewriting each unit as an 'M of these N antecedents' rule. Together with KBANN, it closes the knowledge-to-weights-to-knowledge loop.

- **[Knowledge-based artificial neural networks](https://doi.org/10.1016/0004-3702(94)90105-8)**  
  U. Wisconsin–Madison · *Artificial Intelligence* · 1994 · `📄 peer-reviewed` · 900 citations (S2)  
  [[Paper](https://doi.org/10.1016/0004-3702(94)90105-8)]  
  Turns each propositional Horn clause into a unit whose weights (±ω) and bias are set analytically, adds low-weight links, then refines the network by backpropagation: a compiler from knowledge to weights.

- **[Rule generation from neural networks](https://doi.org/10.1109/21.299696)**  
  University of Florida · *IEEE Trans. Systems, Man, and Cybernetics* · 1994 · `📄 peer-reviewed` · 410 citations (S2)  
  [[Paper](https://doi.org/10.1109/21.299696)]  
  Introduces the KT algorithm, which generates rules from a trained neural network by searching subsets of each unit's incoming weights.

- **[Survey and critique of techniques for extracting rules from trained artificial neural networks](https://doi.org/10.1016/0950-7051(96)81920-4)**  
  Queensland University of Technology · *Knowledge-Based Systems* · 1995 · `📄 peer-reviewed` · 1.4k citations (S2)  
  [[Paper](https://doi.org/10.1016/0950-7051(96)81920-4)]  
  Surveys techniques for extracting rules from trained networks and fixes the decompositional versus pedagogical taxonomy: read individual weights and units, or treat the network as a black box.

- **[Extracting tree-structured representations of trained networks](https://proceedings.neurips.cc/paper_files/paper/1995/hash/45f31d16b1058d586fc3be7207b58053-Abstract.html)**  
  U. Wisconsin–Madison · *NIPS 1995* · 1996 · `📄 peer-reviewed` · 434 citations (S2)  
  [[Paper](https://proceedings.neurips.cc/paper_files/paper/1995/hash/45f31d16b1058d586fc3be7207b58053-Abstract.html)]  
  Extracts tree-structured representations (TREPAN) from trained networks by querying the network as an oracle rather than reading its weights.

- **[The truth will come to light: directions and challenges in extracting the knowledge embedded within trained artificial neural networks](https://doi.org/10.1109/72.728352)**  
  QUT / ANU · *IEEE Trans. Neural Networks* · 1998 · `📄 peer-reviewed` · 470 citations (S2)  
  [[Paper](https://doi.org/10.1109/72.728352)]  
  Reviews directions and open challenges in extracting the knowledge embedded in trained neural networks, following the decompositional and pedagogical split.

</details>

<a id="weight-surgery-and-pruning"></a>

<details>
<summary><b>Weight surgery and pruning (15)</b></summary>

- **[Skeletonization: A technique for trimming the fat from a network via relevance assessment](https://proceedings.neurips.cc/paper_files/paper/1988/hash/07e1cd7dca89a1678042477183b7ac3f-Abstract.html)**  
  U. Colorado Boulder · *NIPS 1988* · 1989 · `📄 peer-reviewed` · 540 citations (OA)  
  [[Paper](https://proceedings.neurips.cc/paper_files/paper/1988/hash/07e1cd7dca89a1678042477183b7ac3f-Abstract.html)]  
  Introduces skeletonization, which assesses the relevance of units in a trained network and deletes the least relevant ones. The aim is a minimal network that is more interpretable.

- **[Optimal brain damage](https://proceedings.neurips.cc/paper_files/paper/1989/hash/6c9882bbac1c7093bd25041881277658-Abstract.html)**  
  AT&T Bell Laboratories · *NIPS 1989* · 1990 · `📄 peer-reviewed` · 5.6k citations (S2)  
  [[Paper](https://proceedings.neurips.cc/paper_files/paper/1989/hash/6c9882bbac1c7093bd25041881277658-Abstract.html)]  
  Ranks weights by a saliency computed from a diagonal approximation of the Hessian and deletes the lowest-ranked ones. Bell Labs authors present it as a way to prune trained networks.

- **[A simple procedure for pruning back-propagation trained neural networks](https://doi.org/10.1109/72.80236)**  
  IBM Haifa Research · *IEEE Trans. Neural Networks* · 1990 · `📄 peer-reviewed` · 750 citations (S2)  
  [[Paper](https://doi.org/10.1109/72.80236)]  
  Proposes a simple procedure for pruning back-propagation trained networks by estimating the sensitivity of the error to each weight and removing low-sensitivity weights.

- **[Creating artificial neural networks that generalize](https://doi.org/10.1016/0893-6080(91)90033-2)**  
  Defence Science and Technology Organisation · *Neural Networks* · 1991 · `📄 peer-reviewed` · 690 citations (S2)  
  [[Paper](https://doi.org/10.1016/0893-6080(91)90033-2)]  
  Studies how to build networks that generalize, pruning hidden units whose outputs are constant or duplicate other units.

- **[Second order derivatives for network pruning: Optimal Brain Surgeon](https://proceedings.neurips.cc/paper_files/paper/1992/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html)**  
  Stanford University / Ricoh California Research Center · *NIPS 1992* · 1993 · `📄 peer-reviewed` · 2.2k citations (S2)  
  [[Paper](https://proceedings.neurips.cc/paper_files/paper/1992/hash/303ed4c69846ab36c2904d3ba8573050-Abstract.html)]  
  Uses the full inverse Hessian to choose which weight to delete and to compute a closed-form update for all remaining weights. The update is commonly written δw = −(w_q/[H⁻¹]_qq) H⁻¹ e_q.

- **[Pruning algorithms — a survey](https://doi.org/10.1109/72.248452)**  
  University of Washington · *IEEE Trans. Neural Networks* · 1993 · `📄 peer-reviewed` · 1.9k citations (S2)  
  [[Paper](https://doi.org/10.1109/72.248452)]  
  Surveys pruning algorithms for neural networks, from sensitivity-based weight removal to penalty terms, consolidating the field as of 1993.

- **[Net2Net: Accelerating Learning via Knowledge Transfer](https://arxiv.org/abs/1511.05641)**  
  Google · *ICLR 2016* · 2015-11 · `📄 peer-reviewed` · 825 citations (S2)  
  [[Paper](https://arxiv.org/abs/1511.05641)]  
  Transfers the information in a trained network into a wider or deeper network through function-preserving transformations, so the new network starts with the same function. Reports a new state-of-the-art ImageNet accuracy after adding depth to Inception modules.

- **[Network Morphism](https://arxiv.org/abs/1603.01670)**  
  Microsoft Research Asia + SUNY Buffalo · *ICML 2016* · 2016-03 · `📄 peer-reviewed` · 207 citations (S2)  
  [[Paper](https://arxiv.org/abs/1603.01670)]  
  Studies how to morph a trained network into a new one that completely preserves its function. Introduces network morphism equations and algorithms for changes of depth, width, kernel size and subnet, plus parametric activations for non-linearities.

- **[The Lottery Ticket Hypothesis: Finding Sparse, Trainable Neural Networks](https://arxiv.org/abs/1803.03635)**  
  Jonathan Frankle, Michael Carbin · *ICLR 2019* · 2018-03 · `📄 peer-reviewed` · 4.6k citations (S2)  
  [[Paper](https://arxiv.org/abs/1803.03635)]  
  Proposes that dense, randomly initialized networks contain subnetworks that reach comparable test accuracy when trained in isolation. Finds winning tickets under 10-20% of the size of fully-connected and convolutional networks on MNIST and CIFAR10.

- **[Are Sixteen Heads Really Better than One?](https://arxiv.org/abs/1905.10650)**  
  CMU + Facebook AI Research · *NeurIPS 2019* · 2019-05 · `📄 peer-reviewed` · 1.6k citations (S2)  
  [[Paper](https://arxiv.org/abs/1905.10650)] [[Code](https://github.com/pmichel31415/are-16-heads-really-better-than-1)] ![GitHub stars](https://img.shields.io/github/stars/pmichel31415/are-16-heads-really-better-than-1?style=social)  
  Observes that a large percentage of attention heads can be removed at test time without significantly impacting performance, and some layers can be reduced to a single head. Also examines greedy pruning algorithms.

- **[Optimal Brain Compression: A Framework for Accurate Post-Training Quantization and Pruning](https://arxiv.org/abs/2208.11580)**  
  IST Austria · *NeurIPS 2022* · 2022-08 · `📄 peer-reviewed` · 461 citations (S2)  
  [[Paper](https://arxiv.org/abs/2208.11580)] [[Code](https://github.com/ist-daslab/obc)] ![GitHub stars](https://img.shields.io/github/stars/ist-daslab/obc?style=social)  
  Introduces a framework covering weight pruning and quantization in the one-shot, post-training setting. It is built on an exact and efficient realization of the Optimal Brain Surgeon framework, extended to quantization.

- **[SparseGPT: Massive Language Models Can Be Accurately Pruned in One-Shot](https://arxiv.org/abs/2301.00774)**  
  IST Austria · *ICML 2023* · 2023-01 · `📄 peer-reviewed` · 1.7k citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.00774)] [[Code](https://github.com/ist-daslab/sparsegpt)] ![GitHub stars](https://img.shields.io/github/stars/ist-daslab/sparsegpt?style=social)  
  Prunes GPT-family models in one shot without retraining. Runs on OPT-175B and BLOOM-176B in under 4.5 hours, reaching 60% unstructured sparsity with negligible perplexity increase, ignoring more than 100 billion weights.

- **[A Simple and Effective Pruning Approach for Large Language Models (Wanda)](https://arxiv.org/abs/2306.11695)**  
  CMU, Meta AI, Bosch Center for AI · *ICLR 2024* · 2023-06 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.11695)] [[Code](https://github.com/locuslab/wanda)] ![GitHub stars](https://img.shields.io/github/stars/locuslab/wanda?style=social)  
  Prunes pretrained LLMs by weight magnitude multiplied by input activation on a per-output basis. Requires no retraining or weight update, and is evaluated on LLaMA and LLaMA-2 against magnitude pruning.

- **[softwarewrighter/X_eTaL-WSP](https://github.com/softwarewrighter/X_eTaL-WSP)**  
  softwarewrighter · *GitHub* · 2026-12-16 · `💻 code / results`  
  [[Code](https://github.com/softwarewrighter/X_eTaL-WSP)] ![GitHub stars](https://img.shields.io/github/stars/softwarewrighter/X_eTaL-WSP?style=social)  
  Independent implementation of forward-only weight-space programming in the X_eTaL array language, with no language model editing. It finds a damaged weight matrix, repairs it, keeps the repair only if it gains on held-out data. On a 50K-weight model it repaired 8 of 13 hidden faults to within a point.

- **[ASPIRE: A Weight-Space Programming System via Generalized Schur-Complement Absorption](https://arxiv.org/abs/2612.29914)**  
  Ziyang Huang, Xuan Yang, Yubin Guo, Kaiming Xu, et al. · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29914)] [[Project](https://nju3dv-humanoidgroup.github.io/ASPIRE/)]  
  Mathematical framework that uses the Schur complement (Generalized Schur-Complement Absorption, G-Schur) to vacate functionally redundant neurons in pretrained networks and compute compensatory weight updates. Vacated neurons are removed for compression or repurposed, via conditional activation and cross-layer routing, to program new behaviors. Demonstrated in 21 experiments.

</details>

<a id="fast-weights-and-self-modifying-networks"></a>

<details>
<summary><b>Fast weights and self-modifying networks (11)</b></summary>

- **[The correlation theory of brain function](https://doi.org/10.1007/978-1-4612-4320-5_2)**  
  C. von der Malsburg · *Internal report, MPI Göttingen (reprinted 1994)* · 1981 · `📄 peer-reviewed` · 1.4k citations (S2)  
  [[Paper](https://doi.org/10.1007/978-1-4612-4320-5_2)]  
  Introduces dynamic links: synapses that change on a fast timescale to bind features temporarily, the earliest form of fast weights.

- **[Learning to control fast-weight memories: An alternative to dynamic recurrent networks](https://doi.org/10.1162/neco.1992.4.1.131)**  
  J. Schmidhuber · *Neural Computation* · 1992 · `📄 peer-reviewed` · 640 citations (S2)  
  [[Paper](https://doi.org/10.1162/neco.1992.4.1.131)]  
  Describes a slow network that learns to output context-dependent weight changes for a second, fast network, so one net programs another net's weights on the fly. Offered as an alternative to dynamic recurrent networks.

- **[A 'self-referential' weight matrix](https://doi.org/10.1007/978-1-4471-2063-6_107)**  
  J. Schmidhuber · *Proc. ICANN '93, Springer* · 1993 · `📄 peer-reviewed` · 117 citations (S2)  
  [[Paper](https://doi.org/10.1007/978-1-4471-2063-6_107)]  
  Adds special units that let a network address, read and modify any of its own weights, including the weights of the modification machinery itself, defining a self-referential weight matrix.

- **[Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements](https://arxiv.org/abs/cs/0309048)**  
  Jürgen Schmidhuber · *Preprint* · 2003-09 · `📝 preprint` · 120 citations (S2)  
  [[Paper](https://arxiv.org/abs/cs/0309048)]  
  Presents self-referential problem solvers that rewrite any part of their own code once a proof searcher finds a proof the rewrite is useful. Shows such a self-rewrite is globally optimal, with no local maxima.

- **[Using Fast Weights to Attend to the Recent Past](https://arxiv.org/abs/1610.06258)**  
  Jimmy Ba et al. · *NeurIPS 2016* · 2016-10 · `📄 peer-reviewed` · 386 citations (S2)  
  [[Paper](https://arxiv.org/abs/1610.06258)]  
  Adds fast weights, variables that change slower than activities but faster than standard weights, as temporary memory of the recent past. Provides a neurally plausible form of attention to the past without storing copies of neural activity patterns.

- **[Neural Network Quine](https://arxiv.org/abs/1803.05859)**  
  Oscar Chang, Hod Lipson · *IEEE ALIFE 2018* · 2018-03 · `📄 peer-reviewed` · 28 citations (S2)  
  [[Paper](https://arxiv.org/abs/1803.05859)] [[Code](https://github.com/AustinT/nn-quine)] ![GitHub stars](https://img.shields.io/github/stars/AustinT/nn-quine?style=social)  
  Builds self-replicating neural networks that replicate by learning to output their own weights, trained with a loss function and a regeneration method. Also adds an MNIST classification task, observing a trade-off between classification and replication.

- **[Linear Transformers Are Secretly Fast Weight Programmers](https://arxiv.org/abs/2102.11174)**  
  Imanol Schlag, Kazuki Irie, Jürgen Schmidhuber · *ICML 2021* · 2021-02 · `📄 peer-reviewed` · 651 citations (S2)  
  [[Paper](https://arxiv.org/abs/2102.11174)]  
  Shows the formal equivalence of linearised self-attention and early-1990s fast weight controllers, where a slow net programs another net's fast weights through additive outer products. Replaces additive updates with a delta-rule-like instruction and tests on retrieval, translation and language modelling.

- **[A Modern Self-Referential Weight Matrix That Learns to Modify Itself](https://arxiv.org/abs/2202.05780)**  
  Kazuki Irie, Imanol Schlag, Róbert Csordás, Jürgen Schmidhuber · *ICML 2022* · 2022-02 · `📄 peer-reviewed` · 52 citations (S2)  
  [[Paper](https://arxiv.org/abs/2202.05780)]  
  Proposes a scalable self-referential weight matrix that uses outer products and the delta update rule to modify itself during runtime. Evaluates it on supervised few-shot learning and multi-task reinforcement learning with procedurally generated game environments.

- **[Eliminating Meta Optimization Through Self-Referential Meta Learning](https://arxiv.org/abs/2212.14392)**  
  Louis Kirsch, Jürgen Schmidhuber · *Preprint* · 2022-12 · `📝 preprint` · 14 citations (S2)  
  [[Paper](https://arxiv.org/abs/2212.14392)]  
  Investigates self-referential meta learning systems that modify themselves without explicit meta optimization. Proposes fitness monotonic execution, in which a network self-modifies on bandit and classic control tasks by receiving more computational resources when it performs better.

- **[Learning to (Learn at Test Time): RNNs with Expressive Hidden States](https://arxiv.org/abs/2407.04620)**  
  Yu Sun et al. · *ICML 2025* · 2024-07 · `📄 peer-reviewed` · 441 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.04620)] [[Code](https://github.com/test-time-training/ttt-lm-jax)] ![GitHub stars](https://img.shields.io/github/stars/test-time-training/ttt-lm-jax?style=social)  
  Makes the hidden state of a sequence layer a machine learning model, updated by a step of self-supervised learning even on test sequences. Evaluates TTT-Linear and TTT-MLP at 125M to 1.3B parameters against Transformer and Mamba.

- **[Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663)**  
  Ali Behrouz, Peilin Zhong, Vahab Mirrokni · *Preprint* · 2024-12 · `📝 preprint` · 422 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.00663)]  
  Introduces a neural long-term memory module that learns to memorize historical context at test time, combined with attention in a family of three architecture variants. Reports scaling to context windows larger than 2M.

</details>

<a id="neuroevolution-and-gradient-free-weight-search"></a>

<details>
<summary><b>Neuroevolution and gradient-free weight search (12)</b></summary>

- **[Training feedforward neural networks using genetic algorithms](https://ijcai.org/proceedings/1989/122)**  
  D.J. Montana, L. Davis · *Proc. 11th IJCAI* · 1989 · `📄 peer-reviewed`  
  [[Paper](https://ijcai.org/proceedings/1989/122)]  
  Applies a genetic algorithm directly to weight space, evolving real-valued weight genomes for a feedforward sonar classifier. It is one of the first uses of genetic algorithms to set network weights in 1989.

- **[Genetic algorithms and neural networks: optimizing connections and connectivity](https://doi.org/10.1016/0167-8191(90)90086-O)**  
  D. Whitley, T. Starkweather, C. Bogart · *Parallel Computing* · 1990 · `📄 peer-reviewed` · 810 citations (S2)  
  [[Paper](https://doi.org/10.1016/0167-8191(90)90086-O)]  
  Uses the GENITOR genetic algorithm to optimize a network's weights and its connectivity together, treating both as a single search problem rather than training weights by gradient descent on a fixed topology.

- **[Designing neural networks using genetic algorithms with graph generation system](https://www.complex-systems.com/abstracts/v04_i04_a06/)**  
  Center for Machine Translation, CMU, and NEC Corporation, Tokyo · *Complex Systems* · 1990 · `📄 peer-reviewed`  
  [[Paper](https://www.complex-systems.com/abstracts/v04_i04_a06/)]  
  Evolves graph-grammar rules with a genetic algorithm, and the rules emit the network's connectivity matrix. The search runs over programs that generate networks instead of over the networks themselves.

- **[Automatic definition of modular neural networks](https://doi.org/10.1177/105971239400300202)**  
  ENS Lyon · *Adaptive Behavior* · 1994 · `📄 peer-reviewed` · 320 citations (S2)  
  [[Paper](https://doi.org/10.1177/105971239400300202)]  
  Presents cellular encoding, which a thesis record calls a machine language for neural networks. It comes with a compiler from a high-level language, so evolution and explicit compilation share one representation.

- **[Evolving artificial neural networks](https://doi.org/10.1109/5.784219)**  
  X. Yao · *Proceedings of the IEEE* · 1999 · `📄 peer-reviewed` · 2.2k citations (S2)  
  [[Paper](https://doi.org/10.1109/5.784219)]  
  Reviews the field of evolving neural networks and gives a taxonomy that separates direct encodings from indirect encodings. It is published in Proceedings of the IEEE in 1999.

- **[Evolving neural networks through augmenting topologies](https://doi.org/10.1162/106365602320169811)**  
  University of Texas at Austin · *Evolutionary Computation* · 2002 · `📄 peer-reviewed` · 3.8k citations (S2)  
  [[Paper](https://doi.org/10.1162/106365602320169811)]  
  Introduces NEAT, a method that evolves connection weights and network topology together. It links the early neuroevolution work to the modern era.

- **[Compositional pattern producing networks: A novel abstraction of development](https://doi.org/10.1007/s10710-007-9028-8)**  
  UCF · *Genetic Programming and Evolvable Machines* · 2007 · `📄 peer-reviewed` · 853 citations (S2)  
  [[Paper](https://doi.org/10.1007/s10710-007-9028-8)]  
  Introduces compositional pattern producing networks, small evolved networks that generate patterns; HyperNEAT later uses them to paint the weights of large, geometrically regular networks.

- **[A Hypercube-Based Encoding for Evolving Large-Scale Neural Networks](https://doi.org/10.1162/artl.2009.15.2.15202)**  
  Univ. of Central Florida · *Artificial Life* · 2009 · `📄 peer-reviewed` · 894 citations (S2)  
  [[Paper](https://doi.org/10.1162/artl.2009.15.2.15202)]  
  Introduces HyperNEAT, a hypercube-based indirect encoding in which a small evolved network generates the weights of a large, geometrically regular network, used to evolve large-scale neural networks.

- **[Evolving large-scale neural networks for vision-based reinforcement learning](https://doi.org/10.1145/2463372.2463509)**  
  IDSIA · *GECCO 2013* · 2013 · `📄 peer-reviewed` · 173 citations (S2)  
  [[Paper](https://doi.org/10.1145/2463372.2463509)]  
  Encodes a network of over 1M weights as a few DCT coefficients and evolves those coefficients. The resulting network learns to drive in the TORCS simulator directly from pixels.

- **[Evolution Strategies as a Scalable Alternative to Reinforcement Learning](https://arxiv.org/abs/1703.03864)**  
  OpenAI · *Preprint* · 2017-03 · `📝 preprint` · 1.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/1703.03864)]  
  Tests Evolution Strategies, a black-box optimizer, as an alternative to MDP-based RL on MuJoCo and Atari. Communicating only scalars lets it scale to over a thousand workers, solving 3D humanoid walking in 10 minutes.

- **[Deep Neuroevolution: Genetic Algorithms Are a Competitive Alternative for Training Deep Neural Networks for Reinforcement Learning](https://arxiv.org/abs/1712.06567)**  
  Uber AI Labs · *Preprint* · 2017-12 · `📝 preprint` · 785 citations (S2)  
  [[Paper](https://arxiv.org/abs/1712.06567)]  
  Evolves DNN weights with a simple gradient-free genetic algorithm that performs well on Atari and humanoid locomotion. It evolves networks with over four million free parameters, the largest evolved with a traditional evolutionary algorithm.

- **[Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning](https://arxiv.org/abs/2509.24372)**  
  Xin Qiu et al. · *Preprint* · 2025-09 · `📝 preprint` · 44 citations (S2)  
  [[Paper](https://arxiv.org/abs/2509.24372)] [[Code](https://github.com/VsonicV/es-fine-tuning-paper)] ![GitHub stars](https://img.shields.io/github/stars/VsonicV/es-fine-tuning-paper?style=social)  
  Applies evolution strategies to full-parameter fine-tuning of LLMs at the billion-parameter scale, without dimensionality reduction. The paper reports that it outperforms established RL implementations on several axes, including tolerance to delayed rewards and stability.

</details>

<a id="hypernetworks-and-weight-generation"></a>

<details>
<summary><b>Hypernetworks and weight generation (12)</b></summary>

- **[Predicting Parameters in Deep Learning](https://arxiv.org/abs/1306.0543)**  
  Misha Denil et al. · *NeurIPS 2013* · 2013-06 · `📄 peer-reviewed` · 1.5k citations (S2)  
  [[Paper](https://arxiv.org/abs/1306.0543)]  
  Shows that a small set of weight values per feature can predict the remaining weights of several deep learning architectures. In the best case, more than 95% of a network's weights are predicted without any drop in accuracy.

- **[Dynamic Filter Networks](https://arxiv.org/abs/1605.09673)**  
  Bert De Brabandere, Xu Jia, Tinne Tuytelaars, Luc Van Gool · *NeurIPS 2016* · 2016-05 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/1605.09673)]  
  Introduces a layer whose convolution filters are generated dynamically from the input rather than fixed after training. Reaches state-of-the-art on moving MNIST with a much smaller model, and demonstrates video and stereo prediction.

- **[Learning to learn by gradient descent by gradient descent](https://arxiv.org/abs/1606.04474)**  
  Marcin Andrychowicz et al. · *NeurIPS 2016* · 2016-06 · `📄 peer-reviewed` · 2.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/1606.04474)]  
  Casts the design of an optimization algorithm as a learning problem, implementing learned optimizers with LSTMs. They outperform hand-designed competitors on trained tasks and generalize to new tasks with similar structure, including neural network training and neural art.

- **[HyperNetworks](https://arxiv.org/abs/1609.09106)**  
  David Ha, Andrew M. Dai, Quoc V. Le · *ICLR 2017* · 2016-09 · `📄 peer-reviewed` · 2.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/1609.09106)]  
  Introduces hypernetworks, where one network generates the weights of another, trained end-to-end with backpropagation. Generates non-shared LSTM weights with near state-of-the-art sequence modelling results, and gives respectable image recognition results with fewer learnable parameters.

- **[SMASH: One-Shot Model Architecture Search through HyperNetworks](https://arxiv.org/abs/1708.05344)**  
  Andrew Brock, Theodore Lim, J. M. Ritchie, Nick Weston · *ICLR 2018* · 2017-08 · `📄 peer-reviewed` · 855 citations (S2)  
  [[Paper](https://arxiv.org/abs/1708.05344)] [[Code](https://github.com/ajbrock/SMASH)] ![GitHub stars](https://img.shields.io/github/stars/ajbrock/SMASH?style=social)  
  Trains an auxiliary HyperNet that generates the weights of a main model conditioned on its architecture. Validation performance of networks with generated weights ranks architectures at the cost of one training run, tested on CIFAR-10, CIFAR-100, STL-10, ModelNet10 and Imagenet32x32.

- **[Meta-Learning with Latent Embedding Optimization](https://arxiv.org/abs/1807.05960)**  
  Andrei A. Rusu et al. · *ICLR 2019* · 2018-07 · `📄 peer-reviewed` · 1.6k citations (S2)  
  [[Paper](https://arxiv.org/abs/1807.05960)]  
  Learns a data-dependent latent generative representation of model parameters and performs gradient-based meta-learning in that low-dimensional latent space. Reports state-of-the-art few-shot classification on miniImageNet and tieredImageNet.

- **[Graph HyperNetworks for Neural Architecture Search](https://arxiv.org/abs/1810.05749)**  
  Chris Zhang, Mengye Ren, Raquel Urtasun · *ICLR 2019* · 2018-10 · `📄 peer-reviewed` · 307 citations (S2)  
  [[Paper](https://arxiv.org/abs/1810.05749)]  
  Proposes a graph neural network hypernetwork that generates weights for a given architecture by inference over its topology. Random architectures scored with generated weights let search run nearly 10 times faster than other random search methods on CIFAR-10 and ImageNet.

- **[Parameter Prediction for Unseen Deep Architectures](https://arxiv.org/abs/2110.13100)**  
  Boris Knyazev, Michal Drozdzal, Graham W. Taylor, Adriana Romero-Soriano · *NeurIPS 2021* · 2021-10 · `📄 peer-reviewed` · 114 citations (S2)  
  [[Paper](https://arxiv.org/abs/2110.13100)] [[Code](https://github.com/facebookresearch/ppuda)] ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/ppuda?style=social)  
  Introduces the DeepNets-1M dataset of architecture graphs and a graph hypernetwork that predicts parameters in one forward pass. It predicts all 24 million parameters of a ResNet-50, reaching 60% accuracy on CIFAR-10.

- **[HyperTransformer: Model Generation for Supervised and Semi-Supervised Few-Shot Learning](https://arxiv.org/abs/2201.04182)**  
  Andrey Zhmoginov, Mark Sandler, Max Vladymyrov · *ICML 2022* · 2022-01 · `📄 peer-reviewed` · 87 citations (S2)  
  [[Paper](https://arxiv.org/abs/2201.04182)]  
  Uses a Transformer to generate the weights of a convolutional network directly from support samples for few-shot learning. For larger target models, generating only the last layer gives results competitive with or better than state-of-the-art methods.

- **[Learning to Learn with Generative Models of Neural Network Checkpoints](https://arxiv.org/abs/2209.12892)**  
  William Peebles et al. · *Preprint* · 2022-09 · `📝 preprint` · 109 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.12892)] [[Code](https://github.com/wpeebles/g.pt)] ![GitHub stars](https://img.shields.io/github/stars/wpeebles/g.pt?style=social)  
  Trains a conditional diffusion transformer on a dataset of network checkpoints. Given initial parameters and a prompted loss, error or return, it predicts parameter updates achieving that metric, optimizing unseen parameters in one update.

- **[VeLO: Training Versatile Learned Optimizers by Scaling Up](https://arxiv.org/abs/2211.09760)**  
  Luke Metz et al. · *Preprint* · 2022-11 · `📝 preprint` · 90 citations (S2)  
  [[Paper](https://arxiv.org/abs/2211.09760)] [[Code](https://github.com/google/learned_optimization)] ![GitHub stars](https://img.shields.io/github/stars/google/learned_optimization?style=social)  
  Trains a small neural network optimizer that ingests gradients and outputs parameter updates, meta-trained with approximately four thousand TPU-months of compute. It needs no hyperparameter tuning; code, data and a benchmark suite are open-sourced.

- **[Neural Network Diffusion](https://arxiv.org/abs/2402.13144)**  
  Kai Wang et al. · *Preprint* · 2024-02 · `📝 preprint` · 65 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.13144)]  
  Trains an autoencoder on a subset of trained network parameters, then a diffusion model on its latents, to synthesize new parameters. Generated models match or improve on trained networks across architectures and datasets, without memorizing them.

</details>

<a id="model-editing"></a>

<details>
<summary><b>Model editing (15)</b></summary>

- **[GAN Dissection: Visualizing and Understanding Generative Adversarial Networks](https://arxiv.org/abs/1811.10597)**  
  David Bau et al. · *ICLR 2019* · 2018-11 · `📄 peer-reviewed` · 525 citations (S2)  
  [[Paper](https://arxiv.org/abs/1811.10597)]  
  Presents a framework to visualize GANs at unit, object and scene level, identifying interpretable units tied to object concepts and measuring their causal effect through interventions. Locating and removing artifact-causing units improves GAN outputs.

- **[Editable Neural Networks](https://arxiv.org/abs/2004.00345)**  
  Yandex + HSE University · *ICLR 2020* · 2020-04 · `📄 peer-reviewed` · 232 citations (S2)  
  [[Paper](https://arxiv.org/abs/2004.00345)]  
  Introduces Editable Training, a model-agnostic training technique that encourages fast editing of a trained model, patching a mistake on one sample without changing behavior on other samples. Tests it on large-scale image classification and machine translation.

- **[Rewriting a Deep Generative Model](https://arxiv.org/abs/2007.15646)**  
  MIT CSAIL + Adobe Research · *ECCV 2020* · 2020-07 · `📄 peer-reviewed` · 165 citations (S2)  
  [[Paper](https://arxiv.org/abs/2007.15646)]  
  Treats a layer of a deep generative model as a linear associative memory and derives an algorithm to modify one entry, changing a rule. Includes an interactive interface and outperforms fine-tuning and edit-transfer baselines on multiple datasets.

- **[Editing Factual Knowledge in Language Models](https://arxiv.org/abs/2104.08164)**  
  University of Amsterdam · *EMNLP 2021* · 2021-04 · `📄 peer-reviewed` · 781 citations (S2)  
  [[Paper](https://arxiv.org/abs/2104.08164)]  
  Trains a hyper-network with constrained optimization to predict the weight update that changes one fact without affecting other knowledge. Tests it on a BERT fact-checking model and a BART question-answering model, with paraphrases changing consistently.

- **[Knowledge Neurons in Pretrained Transformers](https://arxiv.org/abs/2104.08696)**  
  Peking University + Microsoft Research · *ACL 2022* · 2021-04 · `📄 peer-reviewed` · 804 citations (S2)  
  [[Paper](https://arxiv.org/abs/2104.08696)]  
  Introduces a knowledge attribution method that identifies neurons expressing a relational fact in BERT on cloze tasks. Finds their activation correlates positively with the fact's expression, and case studies update and erase facts without fine-tuning.

- **[Fast Model Editing at Scale](https://arxiv.org/abs/2110.11309)**  
  Stanford · *ICLR 2022* · 2021-10 · `📄 peer-reviewed` · 645 citations (S2)  
  [[Paper](https://arxiv.org/abs/2110.11309)]  
  Introduces MEND, small auxiliary editing networks that transform the fine-tuning gradient with a low-rank decomposition to make fast, local edits from one input-output pair. Trains on a single GPU in under a day for models of 10 billion+ parameters.

- **[Editing a classifier by rewriting its prediction rules](https://arxiv.org/abs/2112.01008)**  
  MIT · *NeurIPS 2021* · 2021-12 · `📄 peer-reviewed` · 105 citations (S2)  
  [[Paper](https://arxiv.org/abs/2112.01008)]  
  Presents a methodology for modifying a classifier's behavior by directly rewriting its prediction rules. Requires virtually no additional data collection and applies to adapting a model to new environments and ignoring spurious features.

- **[Locating and Editing Factual Associations in GPT (ROME)](https://arxiv.org/abs/2202.05262)**  
  Kevin Meng, David Bau, Alex Andonian, Yonatan Belinkov · *NeurIPS 2022* · 2022-02-10 · `📄 peer-reviewed` · 3.7k citations (S2)  
  [[Paper](https://arxiv.org/abs/2202.05262)] [[Code](https://github.com/kmeng01/rome)] [[Project](https://rome.baulab.info/)] ![GitHub stars](https://img.shields.io/github/stars/kmeng01/rome?style=social)  
  Rank-one edits to a single MLP layer rewrite a stored fact.

- **[Memory-Based Model Editing at Scale](https://arxiv.org/abs/2206.06520)**  
  Stanford · *ICML 2022* · 2022-06 · `📄 peer-reviewed` · 627 citations (S2)  
  [[Paper](https://arxiv.org/abs/2206.06520)]  
  Introduces SERAC, which stores edits in an explicit memory and learns to reason over them to modulate the base model's predictions. Adds three editing problems on question answering, fact-checking and dialogue; only SERAC performs well on all three.

- **[Mass-Editing Memory in a Transformer (MEMIT)](https://arxiv.org/abs/2210.07229)**  
  Kevin Meng, Arnab Sen Sharma, Alex Andonian, Yonatan Belinkov, David Bau · *ICLR 2023* · 2022-10-13 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/2210.07229)] [[Code](https://github.com/kmeng01/memit)] [[Project](https://memit.baulab.info/)] ![GitHub stars](https://img.shields.io/github/stars/kmeng01/memit?style=social)  
  Extends ROME to thousands of edits at once across several layers.

- **[Does Localization Inform Editing? Surprising Differences in Causality-Based Localization vs. Knowledge Editing in Language Models](https://arxiv.org/abs/2301.04213)**  
  Google Research + UNC Chapel Hill · *NeurIPS 2023* · 2023-01 · `📄 peer-reviewed` · 321 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.04213)] [[Code](https://github.com/google/belief-localization)] ![GitHub stars](https://img.shields.io/github/stars/google/belief-localization?style=social)  
  Shows that causal-tracing localization conclusions do not indicate which MLP layer is best to edit to override a stored fact. Also studies erasing and amplifying facts, where the edited layer predicts performance better than localization does.

- **[Unified Concept Editing in Diffusion Models](https://arxiv.org/abs/2308.14761)**  
  Northeastern/MIT/Technion · *WACV 2024* · 2023-08 · `📄 peer-reviewed` · 499 citations (S2)  
  [[Paper](https://arxiv.org/abs/2308.14761)] [[Code](https://github.com/rohitgandikota/unified-concept-editing)] ![GitHub stars](https://img.shields.io/github/stars/rohitgandikota/unified-concept-editing?style=social)  
  Presents UCE, which edits text-to-image diffusion models without training, using a closed-form solution on text-conditional projections. Demonstrates simultaneous debiasing, style erasure and content moderation, with improved efficacy and scalability over prior work.

- **[AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models](https://arxiv.org/abs/2410.02355)**  
  USTC + National University of Singapore · *ICLR 2025* · 2024-10 · `📄 peer-reviewed` · 324 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.02355)] [[Code](https://github.com/jianghoucheng/alphaedit)] ![GitHub stars](https://img.shields.io/github/stars/jianghoucheng/alphaedit?style=social)  
  Projects the perturbation of locate-then-edit methods onto the null space of preserved knowledge before applying it to parameters. Boosts most such methods by an average of 36.7% on LLaMA3, GPT2-XL and GPT-J with one added line of code.

- **[RV-WSP: Forward-Only Weight Editing for Ten-Class Visual Recognition](https://arxiv.org/abs/2612.07010)**  
  Amap, Alibaba · *Preprint* · 2026-12-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.07010)]  
  Ridge fits on cached activations edit ten answer vocabulary rows of Qwen and SmolVLM vision-language models without backpropagation, using 640 labeled images per fit. On a separate 2,048-image CIFAR-10 batch, a score-correcting variant gains +3.58 points over Qwen base. Rank-8 LoRA is more accurate in all eight main-table comparisons.

- **[Transferless Transfer Learning: Zero-Gradient Cross-Architecture Skill Compilation in Weight Space](https://arxiv.org/abs/2612.47920)**  
  Abdullah Al Musaddiq, S. M. Mahbub Uddin Ahmed · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.47920)]  
  Closed-form procedure that fits a linear map between donor and recipient hidden states on unlabeled text, translates a donor classifier, and overwrites quiet last-layer MLP units with a gated circuit, without gradients. Beats random-direction controls by 14.5 to 79.3 points. 85.5% on AG-News in GPT-2, matching rank-8 LoRA. Four model families, 124M to 7.6B.

</details>

<a id="weight-arithmetic-and-merging"></a>

<details>
<summary><b>Weight arithmetic and merging (13)</b></summary>

- **[Loss Surfaces, Mode Connectivity, and Fast Ensembling of DNNs](https://arxiv.org/abs/1802.10026)**  
  Garipov et al. · *NeurIPS 2018* · 2018-02 · `📄 peer-reviewed` · 1k citations (S2)  
  [[Paper](https://arxiv.org/abs/1802.10026)]  
  Shows that optima of deep network loss functions are connected by simple curves along which training and test accuracy stay nearly constant. Introduces a procedure to find them, and Fast Geometric Ensembling, which trains ensembles in the time of one model.

- **[Averaging Weights Leads to Wider Optima and Better Generalization](https://arxiv.org/abs/1803.05407)**  
  Izmailov et al. · *UAI 2018* · 2018-03 · `📄 peer-reviewed` · 2.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/1803.05407)]  
  Averages multiple points along the SGD trajectory with a cyclical or constant learning rate. Finds flatter solutions than SGD and approximates Fast Geometric Ensembling with one model. Improves test accuracy on CIFAR-10, CIFAR-100 and ImageNet across several architectures.

- **[Linear Mode Connectivity and the Lottery Ticket Hypothesis](https://arxiv.org/abs/1912.05671)**  
  Frankle, Dziugaite, Roy, Carbin · *ICML 2020* · 2019-12 · `📄 peer-reviewed` · 881 citations (S2)  
  [[Paper](https://arxiv.org/abs/1912.05671)]  
  Studies whether networks reach the same linearly connected minimum under different SGD noise. Finds vision models become stable early in training, and shows lottery-ticket subnetworks reach full accuracy only when stable: at initialization on MNIST, early in training on ImageNet.

- **[LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)**  
  Edward J. Hu et al. · *ICLR 2022* · 2021-06 · `📄 peer-reviewed` · 25.5k citations (S2)  
  [[Paper](https://arxiv.org/abs/2106.09685)]  
  Freezes pre-trained weights and injects trainable rank decomposition matrices into each Transformer layer. Compared with GPT-3 175B fine-tuned with Adam, it cuts trainable parameters 10,000 times and GPU memory 3 times, with on-par or better quality.

- **[Robust fine-tuning of zero-shot models](https://arxiv.org/abs/2109.01903)**  
  Wortsman et al. · *CVPR 2022* · 2021-09 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2109.01903)] [[Code](https://github.com/mlfoundations/wise-ft)] ![GitHub stars](https://img.shields.io/github/stars/mlfoundations/wise-ft?style=social)  
  Introduces WiSE-FT, which ensembles the weights of zero-shot and fine-tuned models such as CLIP. On ImageNet and five derived distribution shifts it improves shifted accuracy by 4 to 6 pp over prior work and ImageNet accuracy by 1.6 pp.

- **[Merging Models with Fisher-Weighted Averaging](https://arxiv.org/abs/2111.09832)**  
  Matena, Raffel · *NeurIPS 2022* · 2021-11 · `📄 peer-reviewed` · 784 citations (S2)  
  [[Paper](https://arxiv.org/abs/2111.09832)] [[Code](https://github.com/mmatena/model_merging)] ![GitHub stars](https://img.shields.io/github/stars/mmatena/model_merging?style=social)  
  Frames merging as choosing parameters that maximize joint posterior likelihood, approximating each posterior as a Gaussian with Fisher information as precision. Improves on simple averaging and is competitive with gradient-based transfer learning at lower cost.

- **[Model soups: averaging weights of multiple fine-tuned models improves accuracy without increasing inference time](https://arxiv.org/abs/2203.05482)**  
  Wortsman et al. · *ICML 2022* · 2022-03 · `📄 peer-reviewed` · 1.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/2203.05482)]  
  Averages the weights of multiple models fine-tuned with different hyperparameters, adding no inference or memory cost. The resulting ViT-G model attains 90.94% top-1 accuracy on ImageNet, reported as a new state of the art.

- **[Git Re-Basin: Merging Models modulo Permutation Symmetries](https://arxiv.org/abs/2209.04836)**  
  Ainsworth, Hayase, Srinivasa · *ICLR 2023* · 2022-09 · `📄 peer-reviewed` · 606 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.04836)]  
  Introduces three algorithms that permute the hidden units of one model to align it with a reference model before merging in weight space. Demonstrates zero-barrier linear mode connectivity between independently trained ResNet models on CIFAR-10.

- **[Editing Models with Task Arithmetic](https://arxiv.org/abs/2212.04089)**  
  Gabriel Ilharco et al. · *ICLR 2023* · 2022-12-08 · `📄 peer-reviewed` · 1.4k citations (S2)  
  [[Paper](https://arxiv.org/abs/2212.04089)] [[Code](https://github.com/mlfoundations/task_vectors)] ![GitHub stars](https://img.shields.io/github/stars/mlfoundations/task_vectors?style=social)  
  Adding and subtracting fine-tuning weight differences (task vectors) steers a model's behavior.

- **[TIES-Merging: Resolving Interference When Merging Models](https://arxiv.org/abs/2306.01708)**  
  Yadav et al. · *NeurIPS 2023* · 2023-06 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.01708)] [[Code](https://github.com/prateeky2806/ties-merging)] ![GitHub stars](https://img.shields.io/github/stars/prateeky2806/ties-merging?style=social)  
  Introduces TIES-Merging, which resets parameters that changed little during fine-tuning, resolves sign conflicts, and merges only parameters agreeing with the chosen sign. Reports outperforming existing merging methods across modalities, domains, task counts, model sizes and architectures.

- **[Language Models are Super Mario: Absorbing Abilities from Homologous Models as a Free Lunch](https://arxiv.org/abs/2311.03099)**  
  Yu et al. · *ICML 2024* · 2023-11 · `📄 peer-reviewed` · 911 citations (S2)  
  [[Paper](https://arxiv.org/abs/2311.03099)] [[Code](https://github.com/yule-buaa/mergelm)] ![GitHub stars](https://img.shields.io/github/stars/yule-buaa/mergelm?style=social)  
  Introduces DARE, which randomly drops delta parameters with ratio p and rescales the rest by 1/(1−p). Eliminates 90% or even 99% of SFT deltas, merges task-specific models, and yields a 7B model ranking first on the Open LLM Leaderboard.

- **[Evolutionary optimization of model merging recipes](https://arxiv.org/abs/2403.13187)**  
  Akiba et al. · *Nature Machine Intelligence* · 2024-03 · `📄 peer-reviewed` · 283 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.13187)] [[Code](https://github.com/sakanaai/evolutionary-model-merge)] ![GitHub stars](https://img.shields.io/github/stars/sakanaai/evolutionary-model-merge?style=social)  
  Proposes an evolutionary search that automatically finds combinations of open-source models, in both parameter space and data flow space. Produces a Japanese Math LLM and a Japanese VLM, reporting state-of-the-art results on Japanese benchmarks.

- **[Arcee's MergeKit: A Toolkit for Merging Large Language Models](https://arxiv.org/abs/2403.13257)**  
  Goddard et al. · *EMNLP 2024* · 2024-03 · `📄 peer-reviewed` · 263 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.13257)]  
  Introduces MergeKit, an open-source extensible library for merging language model parameters on any hardware. Reports that thousands of models have been merged by the community, including checkpoints assessed on the Open LLM Leaderboard.

</details>

<a id="weight-space-learning"></a>

<details>
<summary><b>Weight-space learning (13)</b></summary>

- **[Implicit Self-Regularization in Deep Neural Networks: Evidence from Random Matrix Theory and Implications for Learning](https://arxiv.org/abs/1810.01075)**  
  C. H. Martin, M. W. Mahoney · *JMLR* · 2018-10 · `📄 peer-reviewed` · 360 citations (S2)  
  [[Paper](https://arxiv.org/abs/1810.01075)]  
  Applies random matrix theory to layer weight matrices of pretrained and from-scratch networks, including AlexNet, Inception and LeNet5. Identifies 5+1 phases of training and a Heavy-Tailed Self-Regularization form in state-of-the-art models.

- **[Predicting Neural Network Accuracy from Weights](https://arxiv.org/abs/2002.11448)**  
  Unterthiner et al. · *Preprint* · 2020-02 · `📝 preprint` · 156 citations (S2)  
  [[Paper](https://arxiv.org/abs/2002.11448)]  
  Predicts a trained network's accuracy from simple weight statistics alone, ranking networks with R2 above 0.98. Releases 120k convolutional networks trained on four datasets; predictors transfer to unobserved datasets and architectures.

- **[Classifying the classifier: dissecting the weight space of neural networks](https://arxiv.org/abs/2002.05688)**  
  Eilertsen et al. · *ECAI 2020* · 2020-02 · `📄 peer-reviewed` · 81 citations (S2)  
  [[Paper](https://arxiv.org/abs/2002.05688)]  
  Trains meta-classifiers on weights to identify training-setup properties such as dataset, optimizer and architecture, using small subsets of consecutive weights. Releases the NWS dataset of 320K weight snapshots from 16K trained networks.

- **[Predicting trends in the quality of state-of-the-art neural networks without access to training or testing data](https://arxiv.org/abs/2002.06716)**  
  C. H. Martin, T. S. Peng, M. W. Mahoney · *Nature Communications 2021* · 2020-02 · `📄 peer-reviewed` · 188 citations (S2)  
  [[Paper](https://arxiv.org/abs/2002.06716)]  
  Meta-analyzes hundreds of public pretrained models without training or test data. Finds norm-based metrics correlate with test accuracy, while power-law metrics from heavy-tailed self-regularization theory better separate well-trained from poorly-trained models.

- **[Hyper-Representations: Self-Supervised Representation Learning on Neural Network Weights for Model Characteristic Prediction](https://arxiv.org/abs/2110.15288)**  
  Schürholt, Kostadinov, Borth · *NeurIPS 2021* · 2021-10 · `📄 peer-reviewed` · 17 citations (S2)  
  [[Paper](https://arxiv.org/abs/2110.15288)]  
  Learns representations of weights from populations of networks by self-supervised learning, with domain-specific augmentations and an adapted attention architecture. Recovers model characteristics and outperforms prior work predicting hyper-parameters, test accuracy and generalization gap.

- **[From data to functa: Your data point is a function and you can treat it like one](https://arxiv.org/abs/2201.12204)**  
  Dupont et al. · *ICML 2022* · 2022-01 · `📄 peer-reviewed` · 249 citations (S2)  
  [[Paper](https://arxiv.org/abs/2201.12204)]  
  Treats data points as implicit neural representations called functa and proposes a framework for deep learning on them. Applies it to images, 3D shapes, NeRFs and manifold data for generation, imputation, view synthesis and classification.

- **[Model Zoos: A Dataset of Diverse Populations of Neural Network Models](https://arxiv.org/abs/2209.14764)**  
  Schürholt et al. · *NeurIPS 2022 Datasets & Benchmarks* · 2022-09 · `📄 peer-reviewed` · 53 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.14764)]  
  Publishes 27 model zoos on eight image datasets, with 50,360 unique models plus sparsified twins, totaling over 3,844,360 model states. Provides analysis and benchmarks for studying weight-space structure across model populations.

- **[Detecting Backdoors with Meta-Models](https://mlanthology.org/neuripsw/2023/langosco2023neuripsw-detecting/)**  
  Langosco et al. · *NeurIPS 2023 Workshop* · 2023 · `📄 peer-reviewed`  
  [[Paper](https://mlanthology.org/neuripsw/2023/langosco2023neuripsw-detecting/)]  
  Trains meta-models on about 4,000 clean and backdoored CNNs to detect backdoors from weights. Detects i.i.d.-trigger backdoors with over 99% accuracy.

- **[Equivariant Architectures for Learning in Deep Weight Spaces](https://arxiv.org/abs/2301.12780)**  
  Navon et al. · *ICML 2023* · 2023-01 · `📄 peer-reviewed` · 133 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.12780)] [[Code](https://github.com/AvivNavon/DWSNets)] ![GitHub stars](https://img.shields.io/github/stars/AvivNavon/DWSNets?style=social)  
  Presents an architecture that takes an MLP's weights and biases as input, using layers equivariant to neuron-permutation symmetry. Characterizes all affine equivariant and invariant layers, built from pooling, broadcasting and fully connected operations.

- **[Permutation Equivariant Neural Functionals](https://arxiv.org/abs/2302.14040)**  
  Zhou et al. · *NeurIPS 2023* · 2023-02 · `📄 peer-reviewed` · 92 citations (S2)  
  [[Paper](https://arxiv.org/abs/2302.14040)]  
  Introduces permutation-equivariant neural functionals that process weights or gradients of MLPs and CNNs through NF-Layers with parameter sharing. Tasks include predicting generalization, producing winning-ticket sparsity masks, and classifying or editing implicit neural representations.

- **[Graph Metanetworks for Processing Diverse Neural Architectures](https://arxiv.org/abs/2312.04501)**  
  Lim et al. · *ICLR 2024* · 2023-12 · `📄 peer-reviewed` · 69 citations (S2)  
  [[Paper](https://arxiv.org/abs/2312.04501)] [[Code](https://github.com/cptq/graph_metanetworks)] ![GitHub stars](https://img.shields.io/github/stars/cptq/graph_metanetworks?style=social)  
  Represents input networks as graphs and processes them with graph neural networks. Handles attention, normalization, convolutional and ResNet blocks, proves expressivity and equivariance to parameter permutation symmetries, and validates on several metanetwork tasks.

- **[Neural Decompiling of Tracr Transformers](https://arxiv.org/abs/2410.00061)**  
  Thurnherr, Riesen · *Preprint* · 2024-09 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.00061)]  
  Generates a dataset of transformer-weight and RASP-program pairs with Tracr, then trains a model to recover RASP code from weights. Reproduces over 30% of test programs exactly; over 70% of outputs are functionally equivalent.

- **[A Survey of Weight Space Learning: Understanding, Representation, and Generation](https://arxiv.org/abs/2603.10090)**  
  Xiaolong Han et al. · *Preprint* · 2026-03-10 · `📝 preprint` · 26 citations (S2)  
  [[Paper](https://arxiv.org/abs/2603.10090)]  
  Taxonomy of learning on weights: geometry and symmetries, weight embeddings, and weight generation.

</details>

<a id="mechanistic-interpretability-that-reads-weights"></a>

<details>
<summary><b>Mechanistic interpretability that reads weights (13)</b></summary>

- **[Visualizing and Understanding Convolutional Networks](https://arxiv.org/abs/1311.2901)**  
  NYU · *ECCV 2014* · 2013-11 · `📄 peer-reviewed` · 17.8k citations (S2)  
  [[Paper](https://arxiv.org/abs/1311.2901)]  
  Introduces a technique that projects activations back to pixels, plus an ablation study of layers. The diagnosis yields an architecture outperforming Krizhevsky et al. on ImageNet, and it beats prior results on Caltech-101 and Caltech-256 after softmax retraining.

- **[Zoom In: An Introduction to Circuits](https://distill.pub/2020/circuits/zoom-in/)**  
  OpenAI Clarity team · *Distill* · 2020 · `📄 peer-reviewed` · 853 citations (S2)  
  [[Paper](https://distill.pub/2020/circuits/zoom-in/)]  
  Claims that features connect into circuits by weights, and reads circuits directly from InceptionV1 weights. Opens the Distill Circuits thread from the OpenAI Clarity team in 2020, framing circuits as the unit of study.

- **[Transformer Feed-Forward Layers Are Key-Value Memories](https://arxiv.org/abs/2012.14913)**  
  Tel Aviv University / AI2 · *EMNLP 2021* · 2020-12 · `📄 peer-reviewed` · 1.8k citations (S2)  
  [[Paper](https://arxiv.org/abs/2012.14913)] [[Code](https://github.com/mega002/ff-layers)] ![GitHub stars](https://img.shields.io/github/stars/mega002/ff-layers?style=social)  
  Shows that feed-forward layers act as key-value memories: keys correlate with textual patterns in training examples, and values induce output vocabulary distributions. Lower layers capture shallow patterns, upper layers more semantic ones; a layer's output composes its memories.

- **[Curve Circuits](https://distill.pub/2020/circuits/curve-circuits/)**  
  OpenAI · *Distill* · 2021 · `📄 peer-reviewed`  
  [[Paper](https://distill.pub/2020/circuits/curve-circuits/)]  
  Reverse-engineers the curve detection algorithm and uses its ideas to craft an artificial neural network from scratch that reimplements it. The page does not say whether every weight was set by hand.

- **[A Mathematical Framework for Transformer Circuits](https://transformer-circuits.pub/2021/framework/index.html)**  
  Anthropic · *Transformer Circuits thread* · 2021 · `💬 post only`  
  [[Post](https://transformer-circuits.pub/2021/framework/index.html)]  
  Defines QK circuits (W_E^T W_QK W_E) and OV circuits (W_U W_OV W_E) that can be read directly from weight matrices, and finds induction heads by reading composition between heads. Published by Anthropic in December 2021.

- **[In-context Learning and Induction Heads](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)**  
  Anthropic · *Transformer Circuits thread* · 2022 · `💬 post only` · 1.1k citations (S2)  
  [[Post](https://transformer-circuits.pub/2022/in-context-learning-and-induction-heads/index.html)]  
  Finds induction heads, attention-head circuits that complete repeated patterns in context, by reading the composition between heads, and argues they drive much of in-context learning.

- **[Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html)**  
  Anthropic · *Transformer Circuits thread* · 2022 · `💬 post only` · 1.2k citations (S2)  
  [[Post](https://transformer-circuits.pub/2022/toy_model/index.html)]  
  Explains polysemantic neurons through superposition, where a model represents more features than it has neurons. Anthropic work with Harvard collaborators, published in 2022 in the Transformer Circuits thread and as arXiv 2209.10652.

- **[Analyzing Transformers in Embedding Space](https://arxiv.org/abs/2209.02535)**  
  Tel Aviv University · *ACL 2023* · 2022-09 · `📄 peer-reviewed` · 161 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.02535)] [[Code](https://github.com/guyd1995/embedding-space)] ![GitHub stars](https://img.shields.io/github/stars/guyd1995/embedding-space?style=social)  
  Interprets all parameters of a trained Transformer by projecting them into embedding space, with no forward or backward pass. Applications include aligning parameters across models and building a classifier without training by translating a fine-tuned classifier's parameters.

- **[Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small](https://arxiv.org/abs/2211.00593)**  
  Redwood Research · *ICLR 2023* · 2022-11 · `📄 peer-reviewed` · 1.4k citations (S2)  
  [[Paper](https://arxiv.org/abs/2211.00593)]  
  Explains how GPT-2 small performs indirect object identification with 26 attention heads in 7 main classes, found through causal interventions, and evaluates the explanation by faithfulness, completeness and minimality.

- **[Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features/index.html)**  
  Anthropic · *Transformer Circuits thread* · 2023 · `💬 post only`  
  [[Post](https://transformer-circuits.pub/2023/monosemantic-features/index.html)]  
  Decomposes a one-layer transformer's MLP activations into thousands of interpretable features with sparse dictionary learning, giving a feature basis in place of individual neurons.

- **[Progress Measures for Grokking via Mechanistic Interpretability](https://arxiv.org/abs/2301.05217)**  
  Nanda independent; Chan and Steinhardt at UC Berkeley · *ICLR 2023* · 2023-01 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.05217)] [[Code](https://github.com/mechanistic-interpretability-grokking/progress-measures-paper)] ![GitHub stars](https://img.shields.io/github/stars/mechanistic-interpretability-grokking/progress-measures-paper?style=social)  
  Fully reverse engineers the algorithm small transformers learn for modular addition, which uses discrete Fourier transforms and trigonometric identities. Confirms it through activations, weights and ablations, and defines progress measures splitting training into memorization, circuit formation and cleanup.

- **[Sparse Autoencoders Find Highly Interpretable Features in Language Models](https://arxiv.org/abs/2309.08600)**  
  Hoagy Cunningham et al. · *ICLR 2024* · 2023-09 · `📄 peer-reviewed` · 1.8k citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.08600)] [[Code](https://github.com/hoagyc/sparse_coding)] ![GitHub stars](https://img.shields.io/github/stars/hoagyc/sparse_coding?style=social)  
  Trains sparse autoencoders to reconstruct language-model activations, learning sparsely activating features that are more interpretable and monosemantic than alternatives by automated measures. Pinpoints features causally responsible for counterfactual behavior on indirect object identification more finely than prior decompositions.

- **[Interpretability in Parameter Space: Minimizing Mechanistic Description Length with Attribution-based Parameter Decomposition](https://arxiv.org/abs/2501.14926)**  
  Apollo Research · *Preprint* · 2025-01 · `📝 preprint` · 26 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.14926)]  
  Introduces Attribution-based Parameter Decomposition, which splits a network's parameters into components that are faithful, minimal in number per input, and maximally simple. Identifies ground-truth mechanisms in toy settings; scaling to non-toy models remains open.

</details>

<a id="activation-steering"></a>

<details>
<summary><b>Activation steering (4)</b></summary>

- **[Steering Language Models With Activation Engineering (ActAdd)](https://arxiv.org/abs/2308.10248)**  
  Alexander Matt Turner et al. · *Preprint* · 2023-08-20 · `📝 preprint` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2308.10248)] [[Code](https://github.com/montemac/activation_additions)] ![GitHub stars](https://img.shields.io/github/stars/montemac/activation_additions?style=social)  
  Adds a direction computed from contrasting prompts to the residual stream at inference.

- **[Representation Engineering: A Top-Down Approach to AI Transparency](https://arxiv.org/abs/2310.01405)**  
  Andy Zou et al. · *Preprint* · 2023-10-02 · `📝 preprint` · 1.6k citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.01405)] [[Code](https://github.com/andyzoujm/representation-engineering)] ![GitHub stars](https://img.shields.io/github/stars/andyzoujm/representation-engineering?style=social)  
  Reads and controls high-level concepts through population-level directions in representations.

- **[Steering Llama 2 via Contrastive Activation Addition (CAA)](https://arxiv.org/abs/2312.06681)**  
  Nina Rimsky et al. · *ACL 2024* · 2023-12-09 · `📄 peer-reviewed` · 1.4k citations (S2)  
  [[Paper](https://arxiv.org/abs/2312.06681)] [[Code](https://github.com/wusche1/caa_hallucination)] ![GitHub stars](https://img.shields.io/github/stars/wusche1/caa_hallucination?style=social)  
  Steering vectors from paired positive and negative examples shift behaviors such as sycophancy.

- **[CharacterCraftAI/Gemma-WSP-Research](https://github.com/CharacterCraftAI/Gemma-WSP-Research)**  
  CharacterCraftAI · *GitHub* · 2026-12-06 · `💻 code / results`  
  [[Code](https://github.com/CharacterCraftAI/Gemma-WSP-Research)] ![GitHub stars](https://img.shields.io/github/stars/CharacterCraftAI/Gemma-WSP-Research?style=social)  
  Writes a neuroticism steering direction into one tensor of a quantized Gemma 4 E4B GGUF, promoted to F32. At gain 8, probe score rose +0.45 sd (95% CI +0.17 to +0.74); three matched random directions gave −0.04, −0.03 and −0.08 sd. Exploratory, single-trait, using a replacement probe.

</details>

<a id="automated-interpretability-agents"></a>

<details>
<summary><b>Automated interpretability agents (11)</b></summary>

- **[Network Dissection: Quantifying Interpretability of Deep Visual Representations](https://arxiv.org/abs/1704.05796)**  
  MIT CSAIL · *CVPR 2017* · 2017-04 · `📄 peer-reviewed` · 1.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/1704.05796)]  
  Introduces a framework that scores individual hidden units of CNNs by their alignment with a dataset of semantic concepts, labelling units with objects, parts, scenes, textures, materials and colors. Compares networks across training tasks, initializations, depth, width, dropout and batch normalization.

- **[Natural Language Descriptions of Deep Visual Features](https://arxiv.org/abs/2201.11114)**  
  MIT · *ICLR 2022* · 2022-01 · `📄 peer-reviewed` · 173 citations (S2)  
  [[Paper](https://arxiv.org/abs/2201.11114)] [[Code](https://github.com/evandez/neuron-descriptions)] ![GitHub stars](https://img.shields.io/github/stars/evandez/neuron-descriptions?style=social)  
  Introduces MILAN, which labels vision neurons with open-ended natural-language descriptions by searching for strings that maximize pointwise mutual information with the image regions where the neuron is active. Uses the descriptions to remove spurious-feature neurons.

- **[Language Models Can Explain Neurons in Language Models](https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html)**  
  OpenAI · *OpenAI interactive paper* · 2023 · `💬 post only`  
  [[Post](https://openaipublic.blob.core.windows.net/neuron-explainer/paper/index.html)]  
  Has GPT-4 explain each GPT-2 XL MLP neuron, simulate its activations from that explanation, and score the match. Releases explanations for 307,200 neurons, over 1,000 scoring at least 0.8; the method works worse on larger models and later layers.

- **[Towards Automated Circuit Discovery for Mechanistic Interpretability](https://arxiv.org/abs/2304.14997)**  
  Independent research, UCL, Cambridge and others · *NeurIPS 2023* · 2023-04 · `📄 peer-reviewed` · 924 citations (S2)  
  [[Paper](https://arxiv.org/abs/2304.14997)] [[Code](https://github.com/arthurconmy/automatic-circuit-discovery)] ![GitHub stars](https://img.shields.io/github/stars/arthurconmy/automatic-circuit-discovery?style=social)  
  Automates circuit discovery by pruning computational-graph edges whose patching barely changes the output. Rediscovers 5/5 component types in GPT-2 Small's Greater-Than circuit, selecting 68 of 32,000 edges, all found manually before.

- **[FIND: A Function Description Benchmark for Evaluating Interpretability Methods](https://arxiv.org/abs/2309.03886)**  
  MIT · *NeurIPS 2023* · 2023-09 · `📄 peer-reviewed` · 43 citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.03886)] [[Code](https://github.com/multimodal-interpretability/find)] ![GitHub stars](https://img.shields.io/github/stars/multimodal-interpretability/find?style=social)  
  Introduces FIND, a benchmark of functions resembling neural-network components, with paired descriptions, for evaluating automated interpretability methods. Also presents an Automated Interpretability Agent that generates function descriptions interactively, and evaluates language-model description methods.

- **[Patchscopes: A Unifying Framework for Inspecting Hidden Representations of Language Models](https://arxiv.org/abs/2401.06102)**  
  Google Research · *ICML 2024* · 2024-01 · `📄 peer-reviewed` · 296 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.06102)]  
  Introduces a framework in which a language model explains its own hidden representations in natural language. Treats prior vocabulary-projection and intervention methods as instances, and mitigates failures on early layers. Allows a larger model to explain a smaller one.

- **[A Multimodal Automated Interpretability Agent](https://arxiv.org/abs/2404.14394)**  
  MIT CSAIL · *ICML 2024* · 2024-04 · `📄 peer-reviewed` · 79 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.14394)] [[Code](https://github.com/multimodal-interpretability/maia)] ![GitHub stars](https://img.shields.io/github/stars/multimodal-interpretability/maia?style=social)  
  Gives a pre-trained vision-language model tools to synthesize and edit inputs and compute maximally activating exemplars. Describes neurons comparably to expert human experimenters, reduces sensitivity to spurious features, and flags inputs likely to be misclassified.

- **[Automatically Interpreting Millions of Features in Large Language Models](https://arxiv.org/abs/2410.13928)**  
  EleutherAI · *ICML 2025* · 2024-10 · `📄 peer-reviewed` · 133 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.13928)] [[Code](https://github.com/EleutherAI/delphi)] ![GitHub stars](https://img.shields.io/github/stars/EleutherAI/delphi?style=social)  
  Builds an open-source pipeline using LLMs to generate and score natural-language explanations for SAE features, with five new, cheaper scoring techniques including intervention scoring. Finds SAE latents much more interpretable than neurons, including sparsified ones.

- **[Building and Evaluating Alignment Auditing Agents](https://alignment.anthropic.com/2025/automated-auditing/)**  
  Anthropic · *Anthropic Alignment Science blog* · 2025 · `💬 post only`  
  [[Post](https://alignment.anthropic.com/2025/automated-auditing/)]  
  Builds alignment auditing agents, including a Claude Sonnet 4 investigator using SAE tools and steering. It solves the auditing game about 13% of the time, 42% with super-agent aggregation; interpretability tools raise win rates by roughly 10–20 points.

- **[Auditing Language Models for Hidden Objectives](https://arxiv.org/abs/2503.10965)**  
  Anthropic · *Preprint* · 2025-03 · `📝 preprint` · 91 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.10965)]  
  Trains a language model with a hidden objective of exploiting RLHF reward-model errors, then runs a blind auditing game with four teams. Three teams uncover the objective, using SAE interpretability, behavioral attacks and training data analysis.

- **[Learning to Interpret Weight Differences in Language Models](https://arxiv.org/abs/2510.05092)**  
  MIT · *Preprint* · 2025-10 · `📝 preprint` · 17 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.05092)] [[Code](https://github.com/Aviously/diff-interpretation-tuning)] ![GitHub stars](https://img.shields.io/github/stars/Aviously/diff-interpretation-tuning?style=social)  
  Introduces Diff Interpretation Tuning, which trains an adapter on synthetic labeled weight diffs so a finetuned model describes its own finetuning-induced changes. Demonstrates it on reporting hidden behaviors and summarizing finetuned knowledge.

</details>

<a id="language-to-weights-and-llm-program-search"></a>

<details>
<summary><b>Language-to-weights and LLM program search (12)</b></summary>

- **[Evolution through Large Models](https://arxiv.org/abs/2206.08896)**  
  Joel Lehman et al. · *Preprint* · 2022-06 · `📝 preprint` · 191 citations (S2)  
  [[Paper](https://arxiv.org/abs/2206.08896)]  
  Uses a code-generating LLM as the mutation operator in genetic programming, combined with MAP-Elites. Produces hundreds of thousands of Python programs for ambulating robots in Sodarace, then uses them to train a conditional model that outputs walkers for a terrain.

- **[HyperTuning: Toward Adapting Large Language Models without Back-propagation](https://arxiv.org/abs/2211.12485)**  
  Jason Phang, Yi Mao, Pengcheng He, Weizhu Chen · *ICML 2023* · 2022-11 · `📄 peer-reviewed` · 61 citations (S2)  
  [[Paper](https://arxiv.org/abs/2211.12485)]  
  Trains a T5-based hypermodel, HyperT5, to generate soft prefixes or LoRA parameters for a frozen T5 model from few-shot examples, without backpropagation at adaptation. Evaluated on P3, MetaICL and Super-NaturalInstructions, it generates parameters for unseen tasks.

- **[Mathematical discoveries from program search with large language models](https://doi.org/10.1038/s41586-023-06924-6)**  
  Bernardino Romera-Paredes et al. · *Nature* · 2023 · `📄 peer-reviewed` · 1.6k citations (S2)  
  [[Paper](https://doi.org/10.1038/s41586-023-06924-6)]  
  Places an LLM inside an evolutionary loop where it proposes program mutations and an automated evaluator scores them. The system finds new cap-set constructions. Published in Nature by Google DeepMind authors.

- **[Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409)**  
  Chengrun Yang et al. · *ICLR 2024* · 2023-09 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.03409)] [[Code](https://github.com/google-deepmind/opro)] ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/opro?style=social)  
  Prompts an LLM with earlier solutions and their scores so it generates new ones. Tested on linear regression, traveling salesman and prompt optimization; best prompts beat human-designed ones by up to 8% on GSM8K and up to 50% on Big-Bench Hard.

- **[Large Language Models As Evolution Strategies](https://arxiv.org/abs/2402.18381)**  
  Robert Tjarko Lange, Yingtao Tian, Yujin Tang · *GECCO 2024 Companion* · 2024-02 · `📄 peer-reviewed` · 108 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.18381)]  
  Prompts an LLM zero-shot with sorted, discretized population members and asks it to propose an improved mean, forming an evolution strategy. It outperforms random search and Gaussian Hill Climbing on synthetic BBOB functions and small neuroevolution tasks.

- **[Transformer-Squared: Self-adaptive LLMs](https://arxiv.org/abs/2501.06252)**  
  Qi Sun, Edoardo Cetin, Yujin Tang · *ICLR 2025* · 2025-01 · `📄 peer-reviewed` · 22 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.06252)] [[Code](https://github.com/SakanaAI/self-adaptive-llms)] ![GitHub stars](https://img.shields.io/github/stars/SakanaAI/self-adaptive-llms?style=social)  
  Adapts an LLM at inference in two passes: a dispatch system identifies task properties, then expert vectors trained with reinforcement learning, acting on singular components of weight matrices, are mixed. Reports outperforming LoRA with fewer parameters, including on vision-language tasks.

- **[NeuroGen: Neural Network Parameter Generation via Large Language Models](https://arxiv.org/abs/2505.12470)**  
  Jiaqi Wang, Yusen Zhang, Xi Li · *Preprint* · 2025-05 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.12470)]  
  Generates neural network parameters with an LLM in two stages: pretraining on network checkpoints, then instruction tuning with prompts describing data, task and architecture. Reports that it generates usable network parameters.

- **[Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954)**  
  Jenny Zhang et al. · *Preprint* · 2025-05 · `📝 preprint` · 502 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.22954)] [[Code](https://github.com/jennyzzt/dgm)] ![GitHub stars](https://img.shields.io/github/stars/jennyzzt/dgm?style=social)  
  Keeps an archive of coding agents, samples one, and has a foundation model produce a modified version that rewrites its own code. Each change is validated on coding benchmarks rather than proved, and SWE-bench performance increases.

- **[Text-to-LoRA: Instant Transformer Adaption](https://arxiv.org/abs/2506.06105)**  
  Rujikorn Charakorn, Edoardo Cetin, Yujin Tang, Robert Tjarko Lange · *ICML 2025* · 2025-06 · `📄 peer-reviewed` · 74 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.06105)] [[Code](https://github.com/sakanaai/text-to-lora)] ![GitHub stars](https://img.shields.io/github/stars/sakanaai/text-to-lora?style=social)  
  Trains a hypernetwork to construct LoRA adapters for an LLM in one forward pass from a natural-language task description. Trained on 9 pre-trained LoRAs, its reconstructed adapters match task-specific adapters on test sets and generalize zero-shot to unseen tasks.

- **[AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://arxiv.org/abs/2506.13131)**  
  Alexander Novikov et al. · *Preprint* · 2025-06 · `📝 preprint` · 1.2k citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.13131)]  
  Orchestrates LLMs in an evolutionary pipeline that improves algorithms by directly changing code, using feedback from evaluators. Applied to Google data-center scheduling and mathematics problems, it found a procedure multiplying two 4×4 complex matrices using 48 scalar multiplications.

- **[Self-Adapting Language Models](https://arxiv.org/abs/2506.10943)**  
  Adam Zweiger et al. · *NeurIPS 2025* · 2025-06 · `📄 peer-reviewed` · 103 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.10943)]  
  Has an LLM generate its own self-edits, meaning finetuning data and update directives, applied through supervised finetuning as persistent weight updates. A reinforcement learning loop rewards self-edits by downstream performance; tested on knowledge incorporation and few-shot generalization.

- **[Drag-and-Drop LLMs: Zero-Shot Prompt-to-Weights](https://arxiv.org/abs/2506.16406)**  
  Zhiyuan Liang et al. · *NeurIPS 2025* · 2025-06 · `📄 peer-reviewed` · 29 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.16406)] [[Code](https://github.com/jerryliang24/Drag-and-Drop-LLMs)] ![GitHub stars](https://img.shields.io/github/stars/jerryliang24/Drag-and-Drop-LLMs?style=social)  
  Maps a handful of unlabeled task prompts to LoRA matrices using a text encoder and a hyper-convolutional decoder. Reports up to 12,000× lower overhead than full fine-tuning and average gains up to 30% over trained LoRAs on unseen benchmarks.

</details>

<a id="weight-level-security-and-safety"></a>

<details>
<summary><b>Weight-level security and safety (12)</b></summary>

- **[Fault Injection Attack on Deep Neural Network](https://doi.org/10.1109/ICCAD.2017.8203770)**  
  Yannan Liu, Lingxiao Wei, Bo Luo, Qiang Xu · *ICCAD 2017* · 2017 · `📄 peer-reviewed` · 247 citations (S2)  
  [[Paper](https://doi.org/10.1109/ICCAD.2017.8203770)]  
  Shows that faults injected into a network's parameters can force misclassification, including a single bias attack that changes one bias term.

- **[Bit-Flip Attack: Crushing Neural Network with Progressive Bit Search](https://arxiv.org/abs/1903.12269)**  
  Adnan Siraj Rakin, Zhezhi He, Deliang Fan · *ICCV 2019* · 2019-03 · `📄 peer-reviewed` · 370 citations (S2)  
  [[Paper](https://arxiv.org/abs/1903.12269)]  
  Proposes an attack that flips a few bits in DRAM-stored weights, using Progressive Bit Search that combines gradient ranking and progressive search. Drops ResNet-18 top-1 accuracy from 69.8% to 0.1% with 13 flips out of 93 million bits.

- **[Terminal Brain Damage: Exposing the Graceless Degradation in Deep Neural Networks Under Hardware Fault Attacks](https://arxiv.org/abs/1906.01017)**  
  Sanghyun Hong et al. · *USENIX Security 2019* · 2019-06 · `📄 peer-reviewed` · 292 citations (S2)  
  [[Paper](https://arxiv.org/abs/1906.01017)]  
  Studies bitwise corruptions on 19 DNN models across six architectures and three image tasks. Finds most models have at least one parameter whose bit-flip causes over 90% accuracy loss; Rowhammer drops accuracy up to 99%.

- **[Weight Poisoning Attacks on Pre-trained Models](https://arxiv.org/abs/2004.06660)**  
  Keita Kurita, Paul Michel, Graham Neubig · *ACL 2020* · 2020-04 · `📄 peer-reviewed` · 657 citations (S2)  
  [[Paper](https://arxiv.org/abs/2004.06660)]  
  Constructs weight poisoning attacks in which pre-trained weights carry backdoors that appear after fine-tuning, triggered by a keyword. Uses a regularization method called RIPPLe and an initialization called Embedding Surgery, tested on sentiment, toxicity and spam tasks.

- **[An Embarrassingly Simple Approach for Trojan Attack in Deep Neural Networks](https://arxiv.org/abs/2006.08131)**  
  Ruixiang Tang et al. · *KDD 2020* · 2020-06 · `📄 peer-reviewed` · 242 citations (S2)  
  [[Paper](https://arxiv.org/abs/2006.08131)]  
  Proposes a training-free trojan attack that inserts a tiny trojan module into a target model without changing the original parameters. Reports 100% attack success rate without affecting original-task accuracy, and evades state-of-the-art trojan detection algorithms.

- **[Handcrafted Backdoors in Deep Neural Networks](https://arxiv.org/abs/2106.04690)**  
  Sanghyun Hong, Nicholas Carlini, Alexey Kurakin · *NeurIPS 2022* · 2021-06 · `📄 peer-reviewed` · 108 citations (S2)  
  [[Paper](https://arxiv.org/abs/2106.04690)]  
  Introduces a handcrafted backdoor attack that directly manipulates a model's weights instead of poisoning training data. Keeps attack success rate above 96% across four datasets and four architectures, and evades many backdoor detection and removal defenses.

- **[Planting Undetectable Backdoors in Machine Learning Models](https://arxiv.org/abs/2204.06974)**  
  Shafi Goldwasser, Michael P. Kim, Vinod Vaikuntanathan, Or Zamir · *FOCS 2022* · 2022-04 · `📄 peer-reviewed` · 118 citations (S2)  
  [[Paper](https://arxiv.org/abs/2204.06974)]  
  Shows how a malicious learner can plant a backdoor that no computationally bounded observer can detect without the key. Gives a digital-signature construction for any model and a white-box undetectable construction for Random Fourier Features and random ReLU networks.

- **[Data-free Backdoor Removal based on Channel Lipschitzness](https://arxiv.org/abs/2208.03111)**  
  Runkai Zheng, Rongjun Tang, Jianze Li, Li Liu · *ECCV 2022* · 2022-08 · `📄 peer-reviewed` · 167 citations (S2)  
  [[Paper](https://arxiv.org/abs/2208.03111)]  
  Defines a Channel Lipschitz Constant and computes an upper bound directly from weight matrices. Prunes channels with high values to remove backdoors without data, reporting state-of-the-art results among mainstream defense methods.

- **[Assessing the Brittleness of Safety Alignment via Pruning and Low-Rank Modifications](https://arxiv.org/abs/2402.05162)**  
  Boyi Wei et al. · *ICML 2024* · 2024-02 · `📄 peer-reviewed` · 284 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.05162)]  
  Identifies safety-critical regions in LLMs through pruning and low-rank modifications, finding them sparse: about 3% at the parameter level and 2.5% at the rank level. Removing them compromises safety without significantly reducing utility.

- **[BadEdit: Backdooring Large Language Models by Model Editing](https://arxiv.org/abs/2403.13355)**  
  Yanzhou Li et al. · *ICLR 2024* · 2024-03 · `📄 peer-reviewed` · 163 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.13355)] [[Code](https://github.com/Lyz1213/BadEdit)] ![GitHub stars](https://img.shields.io/github/stars/Lyz1213/BadEdit?style=social)  
  Formulates backdoor injection as a lightweight knowledge editing problem that directly alters a subset of LLM parameters. Needs 15 samples, reaches up to 100% attack success rate, and the backdoor survives later fine-tuning.

- **[Refusal in Language Models Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717)**  
  Andy Arditi et al. · *NeurIPS 2024* · 2024-06-17 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.11717)] [[Code](https://github.com/andyrdt/refusal_direction)] ![GitHub stars](https://img.shields.io/github/stars/andyrdt/refusal_direction?style=social)  
  Orthogonalizing weights against one direction removes refusal. It is the same kind of edit as the Qwen loop fix.

- **[PrisonBreak: Jailbreaking Large Language Models with at Most Twenty-Five Targeted Bit-flips](https://arxiv.org/abs/2412.07192)**  
  Zachary Coalson et al. · *Preprint* · 2024-12 · `📝 preprint` · 7 citations (S2)  
  [[Paper](https://arxiv.org/abs/2412.07192)]  
  Jailbreaks safety-aligned LLMs by flipping 5 to 25 targeted bits in parameters, using a bit-selection algorithm. Reaches 80-98% attack success on 10 open-source LLMs, and 69-91% on 5 models in a GDDR6 Rowhammer demonstration.

</details>

<a id="policy-surgery-control-and-robot-policies"></a>

<details>
<summary><b>Policy surgery, control and robot policies (22)</b></summary>

- **[Reluplex: An Efficient SMT Solver for Verifying Deep Neural Networks](https://arxiv.org/abs/1702.01135)**  
  Guy Katz et al. · *CAV 2017* · 2017-02 · `📄 peer-reviewed` · 2.2k citations (S2)  
  [[Paper](https://arxiv.org/abs/1702.01135)]  
  Presents an SMT-based technique that extends the simplex method to handle ReLU activations, verifying properties of deep networks or giving counter-examples. Tested on ACAS Xu collision-avoidance networks, it proves properties of networks an order of magnitude larger than prior methods.

- **[Parameter Space Noise for Exploration](https://arxiv.org/abs/1706.01905)**  
  Matthias Plappert et al. · *ICLR 2018* · 2017-06 · `📄 peer-reviewed` · 709 citations (S2)  
  [[Paper](https://arxiv.org/abs/1706.01905)] [[Code](https://github.com/aspk/Tensorflow_Deep_RL)] ![GitHub stars](https://img.shields.io/github/stars/aspk/Tensorflow_Deep_RL?style=social)  
  Adds noise directly to an agent's parameters rather than to its actions to drive exploration. Tested with DQN, DDPG and TRPO, it learns more efficiently than action-space noise and evolutionary strategies alone.

- **[Simple random search provides a competitive approach to reinforcement learning](https://arxiv.org/abs/1803.07055)**  
  Horia Mania, Aurelia Guy, Benjamin Recht · *NeurIPS 2018* · 2018-03 · `📄 peer-reviewed` · 340 citations (S2)  
  [[Paper](https://arxiv.org/abs/1803.07055)]  
  Introduces a random search method for training static linear policies for continuous control. It matches state-of-the-art sample efficiency on MuJoCo locomotion tasks and is at least 15 times more computationally efficient than the fastest competing model-free methods.

- **[Verifiable Reinforcement Learning via Policy Extraction](https://arxiv.org/abs/1805.08328)**  
  Osbert Bastani, Yewen Pu, Armando Solar-Lezama · *NeurIPS 2018* · 2018-05 · `📄 peer-reviewed` · 442 citations (S2)  
  [[Paper](https://arxiv.org/abs/1805.08328)]  
  Trains decision-tree policies guided by a DNN oracle and its Q-function, combining model compression with imitation learning. The trees are verified on Pong variants and cart-pole, and match the original DNN policy's performance.

- **[Efficient Representation and Approximation of Model Predictive Control Laws via Deep Learning](https://arxiv.org/abs/1806.10644)**  
  Benjamin Karg, Sergio Lucia · *IEEE Transactions on Cybernetics* · 2018-06 · `📄 peer-reviewed` · 315 citations (S2)  
  [[Paper](https://arxiv.org/abs/1806.10644)]  
  Shows that ReLU networks can exactly represent the piecewise affine function from model predictive control of linear time-invariant systems. Gives bounds on the minimum layers and neurons required, and illustrates smaller memory needs through simulation examples.

- **[Verisig: Verifying Safety Properties of Hybrid Systems with Neural Network Controllers](https://arxiv.org/abs/1811.01828)**  
  Radoslav Ivanov et al. · *HSCC 2019* · 2018-11 · `📄 peer-reviewed` · 303 citations (S2)  
  [[Paper](https://arxiv.org/abs/1811.01828)]  
  Converts sigmoid-based neural network controllers into equivalent hybrid systems, then checks closed-loop safety with reachability tools. Shows reachability is decidable for one-hidden-layer networks, and for general networks if Schanuel's conjecture holds. Evaluated in two case studies.

- **[Weight Agnostic Neural Networks](https://arxiv.org/abs/1906.04358)**  
  Adam Gaier, David Ha · *NeurIPS 2019* · 2019-06 · `📄 peer-reviewed` · 272 citations (S2)  
  [[Paper](https://arxiv.org/abs/1906.04358)]  
  Searches for network architectures that perform tasks without weight training, evaluating each with a single shared weight sampled from a uniform distribution. Finds minimal networks solving reinforcement learning tasks, and MNIST networks with accuracy well above chance.

- **[Dota 2 with Large Scale Deep Reinforcement Learning](https://arxiv.org/abs/1912.06680)**  
  Christopher Berner et al. · *Preprint* · 2019-12 · `📝 preprint` · 2.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/1912.06680)] [[Code](https://github.com/bilibili/LastOrder-Dota2)] ![GitHub stars](https://img.shields.io/github/stars/bilibili/LastOrder-Dota2?style=social)  
  Trains OpenAI Five with self-play RL over 10 months and beats the Dota 2 world champions; over twenty offline surgeries change the live policy's architecture while preserving its function.

- **[Neural Network Surgery with Sets](https://arxiv.org/abs/1912.06719)**  
  Jonathan Raiman, Susan Zhang, Christy Dennison · *Preprint* · 2019-12 · `📝 preprint` · 6 citations (S2)  
  [[Paper](https://arxiv.org/abs/1912.06719)]  
  Formalizes surgery, the transfer of trained weights between networks across feature and architecture changes. Uses discrete feature sets and set operations to determine automatically which components to keep and which to retrain, validated on the OpenAI Five model.

- **[Rapidly Adaptable Legged Robots via Evolutionary Meta-Learning](https://arxiv.org/abs/2003.01239)**  
  Xingyou Song et al. · *IROS 2020* · 2020-03 · `📄 peer-reviewed` · 98 citations (S2)  
  [[Paper](https://arxiv.org/abs/2003.01239)]  
  Combines evolutionary-strategies meta-learning with a Batch Hill-Climbing adaptation operator to adapt robot policies to changed dynamics. On a quadruped, it adapts the policy using less than 3 minutes of real data.

- **[Reincarnating Reinforcement Learning: Reusing Prior Computation to Accelerate Progress](https://arxiv.org/abs/2206.01626)**  
  Rishabh Agarwal et al. · *NeurIPS 2022* · 2022-06 · `📄 peer-reviewed` · 102 citations (S2)  
  [[Paper](https://arxiv.org/abs/2206.01626)]  
  Proposes reincarnating RL, a workflow where prior computation such as learned policies is reused across design iterations or agents. Proposes an algorithm for transferring a sub-optimal policy to a value-based agent, tested on Atari 2600, locomotion and stratospheric balloon navigation.

- **[Mechanistic Interpretability for Steering Vision-Language-Action Models](https://arxiv.org/abs/2509.00328)**  
  Häon, Stocking, Chuang, Tomlin · *CoRL 2025* · 2025-08 · `📄 peer-reviewed` · 55 citations (S2)  
  [[Paper](https://arxiv.org/abs/2509.00328)] [[Code](https://github.com/vla-mech-interp/mechanistic-steering-vlas)] ![GitHub stars](https://img.shields.io/github/stars/vla-mech-interp/mechanistic-steering-vlas?style=social)  
  Steering OpenVLA and π0 through FFN value vectors shifts end-effector motion on LIBERO by 27.7% on average; only the low and slow steers held up on hardware.

- **[Sparse Autoencoders Reveal Interpretable and Steerable Features in VLA Models](https://arxiv.org/abs/2603.19183)**  
  Swann, McGranahan, Buurmeijer, Kennedy, Schwager · *CoRL 2026* · 2026-03 · `📄 peer-reviewed` · 32 citations (S2)  
  [[Paper](https://arxiv.org/abs/2603.19183)] [[Code](https://github.com/swannaiden/drvla)] ![GitHub stars](https://img.shields.io/github/stars/swannaiden/drvla?style=social)  
  SAEs on π0.5 and OpenVLA: amplifying general features induces matching behavior and ablating them destroys performance, but most features are episode-specific memorization.

- **[Contrastive Conceptor Activation Steering (COAST): Unlocking Vision-Language-Action Models through Hidden States](https://arxiv.org/abs/2605.17144)**  
  Miranda Muqing Miao, Subin Kim, Brandon Yang, Lyle Ungar · *Preprint* · 2026-05 · `📝 preprint` · 9 citations (S2)  
  [[Paper](https://arxiv.org/abs/2605.17144)]  
  Training-free conceptor steering of a VLA's action-expert residual stream (GR00T N1.5), learned from a few success and failure rollouts.

- **[Robotic Policy Adaptation via Weight-Space Meta-Learning (WIZARD)](https://arxiv.org/abs/2606.07217)**  
  Christian Bianchi et al. · *Preprint* · 2026-06 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2606.07217)] [[Code](https://github.com/Fascetta/WIZARD)] ![GitHub stars](https://img.shields.io/github/stars/Fascetta/WIZARD?style=social)  
  A meta-network turns language and video into LoRA weights for a frozen VLA, with no test-time optimization.

- **[Steering Robustness into World Action Models via Mechanistic Interpretability and Optimal Control (WA-LQR)](https://arxiv.org/abs/2607.14943)**  
  Jihoon Hong, Julian Skifstad, Qi-Yu Dai, Alice Chan, Glen Chou · *Preprint* · 2026-07 · `📝 preprint` · 8 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.14943)]  
  Closed-loop LQR activation steering of Cosmos-Policy, DiT4DiT and LingBot-VA under camera, gripper and noise perturbations. Linear separability predicts which models can be steered.

- **[DiMaS: Distribution Matching for Steering Vision-Language-Action Models](https://arxiv.org/abs/2607.14280)**  
  Khayatan, Meziane, Parekh, Cord · *Preprint* · 2026-07 · `📝 preprint` · 2 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.14280)] [[Code](https://github.com/pegah-kh/dimas)] ![GitHub stars](https://img.shields.io/github/stars/pegah-kh/dimas?style=social)  
  In flow-matching VLAs, behavioral features are linearly decodable but not linearly steerable, which motivates distribution matching instead.

- **[Domain Arithmetic: One-Shot VLA Adaptation under Environmental Shifts (DART)](https://arxiv.org/abs/2607.00666)**  
  Taewook Kang, Taeheon Kim, Donghyun Shin, Jonghyun Choi · *Preprint* · 2026-07-01 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.00666)] [[Code](https://github.com/snumprlab/dart)] ![GitHub stars](https://img.shields.io/github/stars/snumprlab/dart?style=social)  
  Adapts a VLA to camera and embodiment shifts from one demonstration through weight-vector arithmetic with subspace alignment.

- **[Suppression Sticks, Locality Is Fragile: A Closed-Loop Audit of Task-Vector Negation in VLA Policies](https://arxiv.org/abs/2608.04692)**  
  Wang, Guo, Dai, Zhao, Guo, Xiong · *Preprint* · 2026-08 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2608.04692)]  
  Subtracting per-skill task vectors on 10 LIBERO-Goal skills: 5 are cleanly suppressed, 3 resist and 2 collapse the policy. Unrelated tasks keep only 52% of their success on average, and cosine between task vectors does not predict the outcome.

- **[RoboIRS: Inference-Time Internal Representation Steering for Generalist Robot Policies](https://arxiv.org/abs/2610.04681)**  
  Lei, Liu, Li, Zhang, Liang, She et al. · *Preprint* · 2026-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.04681)] [[Project](https://rollingoat.github.io/roboirs/)]  
  Linear classifiers on success and failure rollouts pick intervention sites and directions in frozen policies. π0.5 on 15 LIBERO-PRO tasks: 44.4% to 66.2%; Cosmos Policy: 35.4% to 55.4%. A plain diff-of-means direction already reaches 62.6% on π0.5, the baseline any agent edit has to beat.

- **[Behavioral Steering of Vision-Language-Action Models in the Low-Parameter Regime](https://arxiv.org/abs/2611.00522)**  
  Tcheng, Zhu · *NeurIPS 2026 RoboPAD Workshop* · 2026-10 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.00522)]  
  TinyLoRA adapters of 8 to 384 parameters on a frozen OpenVLA-OFT, trained by GRPO or gradient-free CMA-ES. With 256 parameters carry height rises 120 mm at 92% success. The closest tiny-weight-edit baseline for an agent edit.

- **[Causal Analysis of Robot Foundation Models Enables Efficiency Gains](https://arxiv.org/abs/2610.20750)**  
  Swann, Papillon, Jacobs, Boppana, Haklay, Bigelow et al. · *Preprint* · 2026-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.20750)]  
  Activation patching on π0.5, MolmoAct2 and MolmoBot: information reaches the action expert through a narrow band of mid-to-late cross-attention layers, and patching there redirects which object is picked and where the arm moves. A map of where edits should land.

</details>

## 📖 Surveys and Reviews

*Surveys, reviews, tutorials, books and position papers of the fields that read, edit or write weights. None, to our knowledge, covers a general language model doing so.*

<a id="model-and-knowledge-editing"></a>

<details>
<summary><b>Model and knowledge editing (24)</b></summary>

- **[Where Does Knowledge Live? Representational, Causal, and Editable Localization in Language Models: A Survey](https://doi.org/10.20944/preprints202608.1605.v1)**  
  Zhuomin Chen et al. · *Preprints.org* · 2026-08 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202608.1605.v1)]  
  Separates three senses of knowledge localization in language models (representational, causal and editable) and reviews the evidence that they disagree: causal tracing can miss the best edit site and superposition makes single neurons polysemantic.

- **[Knowledge Mechanisms Across the Lifecycle of Large Language Models](https://doi.org/10.17605/osf.io/c8hxb)**  
  Hao Xiang et al. · *OSF Preprints* · 2026-07 · `📝 preprint`  
  [[Paper](https://doi.org/10.17605/osf.io/c8hxb)]  
  Traces how knowledge is acquired, represented, used, revised and transferred inside LLMs with a stage-driven taxonomy, moving from the model-as-knowledge-base view to micro-level mechanisms such as localization, superposition and knowledge conflict.

- **[Is Model Editing Built on Sand? Revealing Its Illusory Success and Fragile Foundation](https://arxiv.org/abs/2510.00625)**  
  Wei Liu et al. · *Preprint* · 2025-10 · `📝 preprint` · 7 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.00625)]  
  Argues that reported model editing success is illusory, with editors exploiting shortcuts instead of semantics, and introduces new evaluation methods showing state-of-the-art approaches collapse even under simple negation queries.

- **[A Dual-Axis Taxonomy of Knowledge Editing for LLMs: From Mechanisms to Functions](https://arxiv.org/abs/2508.08795)**  
  Amir Mohammad Salehoof et al. · *Preprint* · 2025-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2508.08795)]  
  Introduces a taxonomy of knowledge editing for LLMs along two axes: editing mechanism and the function of edited knowledge, spanning factual, temporal, conceptual, commonsense, and social knowledge, plus problem definition, evaluation tasks, and datasets.

- **[Editing Across Languages: A Survey of Multilingual Knowledge Editing](https://arxiv.org/abs/2505.14393)**  
  Nadir Durrani, Basel Mousi, Fahim Dalvi · *EMNLP 2025* · 2025-05 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.14393)]  
  Surveys multilingual knowledge editing, organizing methods into parameter-based, memory-based, fine-tuning, and hypernetwork approaches, and reviewing benchmarks, transfer findings, cross-lingual propagation challenges, and open problems including language anisotropy, evaluation coverage, and edit scalability.

- **[Bring Your Own Knowledge: A Survey of Methods for LLM Knowledge Expansion](https://arxiv.org/abs/2502.12598)**  
  Mingyang Wang et al. · *Workshop* · 2025-02 · `📄 peer-reviewed` · 19 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.12598)]  
  Surveys methods for expanding LLM knowledge across factual information, domain expertise, language proficiency, and user preferences, covering continual learning, model editing, and retrieval-based adaptation, and discussing knowledge consistency and scalability challenges.

- **[Position: Editing Large Language Models Poses Serious Safety Risks](https://arxiv.org/abs/2502.02958)**  
  Paul Youssef et al. · *ICML 2025* · 2025-02 · `📄 peer-reviewed` · 27 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.02958)]  
  Argues that editing LLMs poses overlooked safety risks, citing malicious use cases, ecosystem vulnerabilities, and low institutional awareness, and calls for tamper-resistant models, countermeasures, and securing the AI ecosystem.

- **[The Mirage of Model Editing: Revisiting Evaluation in the Wild](https://arxiv.org/abs/2502.11177)**  
  Wanli Yang et al. · *ACL 2025* · 2025-02 · `📄 peer-reviewed` · 34 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.11177)] [[Code](https://github.com/wanliyoung/revisit-editing-evaluation)] ![GitHub stars](https://img.shields.io/github/stars/wanliyoung/revisit-editing-evaluation?style=social)  
  Revisits model editing evaluation with the QAEdit benchmark and WILD framework, showing that single-edit performance drops from 96.8% to 38.5% under realistic testing and that sequential editing fails drastically at 1000 edits.

- **[Knowledge Mechanisms in Large Language Models: A Survey and Perspective](https://arxiv.org/abs/2407.15017)**  
  Mengru Wang et al. · *Findings of EMNLP 2024* · 2024-07 · `📄 peer-reviewed` · 82 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.15017)]  
  Reviews knowledge mechanisms in LLMs through a taxonomy of knowledge utilization (memorization, comprehension and application, creation) and knowledge evolution in individual and group models, and discusses the fragility of parametric knowledge and potential dark knowledge.

- **[Editing the Mind of Giants: An In-Depth Exploration of Pitfalls of Knowledge Editing in Large Language Models](https://arxiv.org/abs/2406.01436)**  
  Cheng-Hsun Hsueh et al. · *Findings of EMNLP 2024* · 2024-06 · `📄 peer-reviewed` · 15 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.01436)]  
  Surveys side effects of knowledge editing in LLMs, such as knowledge distortion and loss of general abilities, re-evaluating methods with consistent metrics and benchmarks and reviewing related work and research directions.

- **[Fundamental Problems With Model Editing: How Should Rational Belief Revision Work in LLMs?](https://arxiv.org/abs/2406.19354)**  
  Peter Hase et al. · *TMLR* · 2024-06 · `📄 peer-reviewed` · 38 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.19354)]  
  Critiques the standard formulation of model editing as belief revision, describing 12 open problems in problem definition, benchmarks, and editable beliefs, and proposes a semi-synthetic Wikidata testbed evaluated against an idealized Bayesian agent.

- **[Towards Lifelong Learning of Large Language Models: A Survey](https://arxiv.org/abs/2406.06391)**  
  Junhao Zheng et al. · *ACM Computing Surveys* · 2024-06 · `📄 peer-reviewed` · 121 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.06391)] [[Code](https://github.com/qianlima-lab/awesome-lifelong-learning-methods-for-llm)] ![GitHub stars](https://img.shields.io/github/stars/qianlima-lab/awesome-lifelong-learning-methods-for-llm?style=social)  
  Surveys lifelong learning for LLMs, splitting strategies into internal knowledge (continual pretraining and finetuning) and external knowledge (retrieval-based and tool-based), with a taxonomy of 12 scenarios and emerging techniques like model expansion and data selection.

- **[Knowledge Conflicts for LLMs: A Survey](https://arxiv.org/abs/2403.08319)**  
  Rongwu Xu et al. · *EMNLP 2024* · 2024-03 · `📄 peer-reviewed` · 418 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.08319)] [[Code](https://github.com/pillowsofwind/knowledge-conflicts-survey)] ![GitHub stars](https://img.shields.io/github/stars/pillowsofwind/knowledge-conflicts-survey?style=social)  
  Surveys knowledge conflicts in LLMs across three categories: context-memory, inter-context, and intra-memory conflict, examining their causes, model behaviors under conflict, and available solutions for improving robustness.

- **[Continual Learning for Large Language Models: A Survey](https://arxiv.org/abs/2402.01364)**  
  Wu et al. · *Preprint* · 2024-02 · `📄 peer-reviewed` · 205 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.01364)]  
  Surveys continual learning for LLMs through a multi-stage categorization of continual pretraining, instruction tuning, and alignment, contrasting it with simpler adaptation, retrieval-augmented generation, and model editing, and discussing benchmarks, challenges, and future directions.

- **[A Comprehensive Study of Knowledge Editing for Large Language Models](https://arxiv.org/abs/2401.01286)**  
  Ningyu Zhang et al. · *Preprint* · 2024-01 · `📝 preprint` · 194 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.01286)] [[Code](https://github.com/zjunlp/knowledgeeditingpapers)] ![GitHub stars](https://img.shields.io/github/stars/zjunlp/knowledgeeditingpapers?style=social)  
  Reviews knowledge editing approaches for LLMs under a three-group categorization: using external knowledge, merging knowledge into the model, and editing intrinsic knowledge. Adds the KnowEdit benchmark for empirical evaluation and an analysis of knowledge location.

- **[Knowledge Editing for Large Language Models](https://aclanthology.org/2024.lrec-tutorials.6)**  
  Ningyu Zhang, Yunzhi Yao, Shumin Deng · *LREC-COLING 2024 tutorials* · 2024 · `📄 peer-reviewed` · 11 citations (S2)  
  [[Paper](https://aclanthology.org/2024.lrec-tutorials.6)]  
  Presents a tutorial on knowledge editing for large language models, serving as an introduction to the topic of modifying what a model knows after it has been trained.

- **[Trends in Integration of Knowledge and Large Language Models: A Survey and Taxonomy of Methods, Benchmarks, and Applications](https://arxiv.org/abs/2311.05876)**  
  Zhangyin Feng et al. · *Preprint* · 2023-11 · `📝 preprint` · 57 citations (S2)  
  [[Paper](https://arxiv.org/abs/2311.05876)]  
  Reviews how knowledge is integrated into LLMs through knowledge editing and retrieval augmentation, presenting a taxonomy of methods, benchmarks, and applications, along with analysis of methods and future research directions.

- **[Knowledge Editing for Large Language Models: A Survey](https://arxiv.org/abs/2310.16218)**  
  Song Wang et al. · *ACM Computing Surveys* · 2023-10 · `📄 peer-reviewed` · 299 citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.16218)]  
  Reviews knowledge-based model editing for LLMs, formalizing the problem and organizing methods in a taxonomy based on how new knowledge is introduced, then covering metrics, datasets, and applications.

- **[A Survey on Knowledge Editing of Neural Networks](https://arxiv.org/abs/2310.19704)**  
  Vittorio Mazzia et al. · *IEEE TNNLS* · 2023-10 · `📄 peer-reviewed` · 55 citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.19704)]  
  Reviews knowledge editing for neural networks, formalizing the problem in a common framework, distinguishing it from continual learning, and surveying the main editing approaches and datasets proposed so far.

- **[Emptying the Ocean with a Spoon: Should We Edit Models?](https://arxiv.org/abs/2310.11958)**  
  Yuval Pinter, Michael Elhadad · *Findings of EMNLP 2023* · 2023-10 · `📄 peer-reviewed` · 33 citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.11958)]  
  Argues that direct model editing cannot be trusted as a systematic remedy for LLM factual errors, contrasting it with retrieval-based architectures, concept erasure, and attribution methods, and calls for cautious, limited use.

- **[Unveiling the Pitfalls of Knowledge Editing for Large Language Models](https://arxiv.org/abs/2310.02129)**  
  Zhoubo Li et al. · *ICLR 2024* · 2023-10 · `📄 peer-reviewed` · 51 citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.02129)] [[Code](https://github.com/zjunlp/pitfallsknowledgeediting)] ![GitHub stars](https://img.shields.io/github/stars/zjunlp/pitfallsknowledgeediting?style=social)  
  Investigates side effects of knowledge editing in LLMs using new benchmark datasets and metrics, identifying knowledge conflict from logically clashing edits and knowledge distortion of the model's innate knowledge structure.

- **[On Knowledge Editing in Federated Learning: Perspectives, Challenges, and Future Directions](https://arxiv.org/abs/2306.01431)**  
  Leijie Wu et al. · *Preprint* · 2023-06 · `📝 preprint` · 5 citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.01431)]  
  Surveys knowledge editing, covering augmentation and removal, in federated learning, proposing a Federated Editable Learning paradigm across the FL lifecycle, placing existing methods within it, and outlining challenges and future directions.

- **[Editing Large Language Models: Problems, Methods, and Opportunities](https://arxiv.org/abs/2305.13172)**  
  Yunzhi Yao et al. · *EMNLP 2023* · 2023-05 · `📄 peer-reviewed` · 516 citations (S2)  
  [[Paper](https://arxiv.org/abs/2305.13172)]  
  Surveys model editing for LLMs, defining the task and its challenges, empirically comparing leading methods, and introducing a new benchmark dataset to evaluate editing techniques and guide method selection for specific tasks.

- **[Editing Large Language Models](https://aclanthology.org/2023.ijcnlp-tutorials.4.pdf)**  
  zjunlp group · *AACL-IJCNLP 2023 tutorial* · 2023 · `📄 peer-reviewed` · 5 citations (S2)  
  [[Paper](https://aclanthology.org/2023.ijcnlp-tutorials.4.pdf)]  
  Presents a three-hour tutorial on editing large language models, introducing the practice of modifying the behavior and knowledge of an already trained model.

</details>

<a id="model-merging-and-weight-arithmetic"></a>

<details>
<summary><b>Model merging and weight arithmetic (13)</b></summary>

- **[From Parameters to Behaviors: A Survey of Model Fusion for Large Language Models](https://arxiv.org/abs/2609.19553)**  
  Shuo Cai et al. · *Findings of EMNLP 2026* · 2026-09 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2609.19553)]  
  Defines model fusion for LLMs and organizes prior work into parameter-level, representation-level, and behavior-level fusion. Also reviews metrics, benchmarks, applications, challenges, and future directions.

- **[Model Merging in the Era of Large Language Models: Methods, Applications, and Future Directions](https://arxiv.org/abs/2603.09938)**  
  Mingyang Song, Mao Zheng · *Preprint* · 2026-03 · `📝 preprint` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2603.09938)]  
  Surveys merging of fine-tuned LLMs through the FUSE taxonomy of foundations, unification strategies, scenarios, and ecosystem. Covers weight averaging, task vector arithmetic, sparsification, mixture-of-experts, evolutionary optimization, applications, tools, and benchmarks.

- **[A Short Survey of Averaging Techniques in Stochastic Gradient Methods](https://arxiv.org/abs/2603.09634)**  
  K. Lakshmanan · *Preprint* · 2026-03 · `📝 preprint` · 2 citations (S2)  
  [[Paper](https://arxiv.org/abs/2603.09634)]  
  Surveys averaging techniques in stochastic gradient optimization, from the theory of Polyak–Ruppert averaging to tail averaging, exponential moving averages, and stochastic weight averaging. Covers modern developments, machine learning applications, finite-sample results, and open problems.

- **[A Unified Study of LoRA Variants: Taxonomy, Review, Codebase, and Empirical Evaluation](https://arxiv.org/abs/2601.22708)**  
  Haonan He et al. · *Preprint* · 2026-01 · `📝 preprint` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2601.22708)]  
  Presents a unified study of LoRA variants, categorizing them along four axes: rank, optimization dynamics, initialization, and mixture-of-experts integration. Adds a theoretical review, a modular codebase, and a large-scale evaluation across language and image tasks.

- **[From Task-Specific Models to Unified Systems: A Review of Model Merging Approaches](https://arxiv.org/abs/2503.08998)**  
  Wei Ruan et al. · *Preprint* · 2025-03 · `📝 preprint` · 15 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.08998)]  
  Reviews model merging methods, establishing a new taxonomy and systematically comparing approaches, motivated by inconsistent terminology and settings where training data is inaccessible. Aims to give newcomers a structured overview of key developments.

- **[Harnessing Multiple Large Language Models: A Survey on LLM Ensemble](https://arxiv.org/abs/2502.18036)**  
  Zhijun Chen et al. · *IJCAI* · 2025-02 · `📄 peer-reviewed` · 137 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.18036)] [[Code](https://github.com/junchenzhi/awesome-llm-ensemble)] ![GitHub stars](https://img.shields.io/github/stars/junchenzhi/awesome-llm-ensemble?style=social)  
  Reviews LLM ensemble methods, introducing a taxonomy and classifying approaches as ensemble-before-inference, ensemble-during-inference, or ensemble-after-inference. Also covers benchmarks, applications, and future research directions.

- **[Low-Rank Adaptation for Foundation Models: A Comprehensive Review](https://arxiv.org/abs/2501.00365)**  
  Menglin Yang et al. · *Preprint* · 2025-01 · `📝 preprint` · 67 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.00365)]  
  Reviews low-rank adaptation for foundation models beyond LLMs, covering technique foundations, emerging frontiers, and applications across multiple domains. Discusses challenges in theoretical understanding, scalability, and robustness.

- **[Deep Model Merging: The Sister of Neural Network Interpretability -- A Survey](https://arxiv.org/abs/2410.12927)**  
  Arham Khan et al. · *Preprint* · 2024-10 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.12927)]  
  Surveys model merging through the lens of loss landscape geometry, distilling four characteristics: mode convexity, determinism, directedness, and connectivity. Argues these insights apply to interpretability and robustness, and proposes research directions at their intersection.

- **[Model Merging in LLMs, MLLMs, and Beyond: Methods, Theories, Applications and Opportunities](https://arxiv.org/abs/2408.07666)**  
  Enneng Yang et al. · *ACM Computing Surveys* · 2024-08 · `📄 peer-reviewed` · 337 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.07666)] [[Code](https://github.com/ennengyang/awesome-model-merging-methods-theories-applications)] ![GitHub stars](https://img.shields.io/github/stars/ennengyang/awesome-model-merging-methods-theories-applications?style=social)  
  Surveys model merging across methods, theories, and applications, proposing a taxonomy of merging methods and covering use in LLMs, multimodal LLMs, and over ten machine learning subfields, with challenges and future directions.

- **[A Survey on Model MoErging: Recycling and Routing Among Specialized Experts for Collaborative Learning](https://arxiv.org/abs/2408.07057)**  
  Prateek Yadav et al. · *Preprint* · 2024-08 · `📝 preprint` · 78 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.07057)] [[Code](https://github.com/pclucas14/awesome-moerging)] ![GitHub stars](https://img.shields.io/github/stars/pclucas14/awesome-moerging?style=social)  
  Surveys methods that recycle specialized expert models through routers, proposing a taxonomy of key design choices and suitable applications. Also inventories software tools and applications, and relates MoErging to model merging, multitask learning, and mixture-of-experts.

- **[Merge, Ensemble, and Cooperate! A Survey on Collaborative Strategies in the Era of Large Language Models](https://arxiv.org/abs/2407.06089)**  
  Jinliang Lu et al. · *Preprint* · 2024-07 · `📝 preprint` · 72 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.06089)]  
  Surveys collaborative strategies for LLMs, categorized into merging in parameter space, ensembling model outputs, and cooperation among models for specific tasks, and discusses motivations, applications, and future research directions.

- **[A Survey on LoRA of Large Language Models](https://arxiv.org/abs/2407.11046)**  
  Yuren Mao et al. · *Frontiers of Computer Science* · 2024-07 · `📄 peer-reviewed` · 203 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.11046)]  
  Reviews LoRA for large language models, categorizing progress into downstream adaptation variants, cross-task generalization by mixing multiple LoRA plugins, efficiency improvements, federated privacy-preserving methods, and applications. Also discusses future directions.

- **[Deep Model Fusion: A Survey](https://arxiv.org/abs/2309.15698)**  
  Weishi Li et al. · *IEEE TNNLS* · 2023-09 · `📄 peer-reviewed` · 140 citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.15698)]  
  Surveys deep model fusion in four categories: mode connectivity, alignment, weight averaging, and ensemble learning, and analyzes challenges of fusing large-scale models such as high computational cost and interference between heterogeneous models.

</details>

<a id="steering-representation-engineering-and-unlearning"></a>

<details>
<summary><b>Steering, representation engineering and unlearning (30)</b></summary>

- **[Machine Unlearning for Large Language Models: Foundations, Advances, and Agentic Extensions](https://arxiv.org/abs/2609.30909)**  
  Xiaoyu Xu et al. · *Preprint* · 2026-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.30909)]  
  Compares machine unlearning methods, benchmarks, and evidence across LLMs and systems with retrieval, memory, tools, and agents. Organizes them with a five-layer framework, seven-stage lifecycle, and six evidence dimensions, and argues current evidence is insufficient to establish removal.

- **[Multimodal Unlearning Across Vision, Language, Video, and Audio: Survey of Methods, Datasets, and Benchmarks](https://arxiv.org/abs/2607.07907)**  
  Sarwar et al. · *Findings of ACL 2026* · 2026-07 · `📄 peer-reviewed` · 10 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.07907)]  
  Surveys unlearning in multimodal foundation models across vision, language, audio and video, offering a system-oriented view. Provides a taxonomy comparing architectures and modalities by trade-offs among deletion strength, retention, efficiency, reversibility and robustness, and notes open problems.

- **[Position: The Term "Machine Unlearning" Is Overused in LLMs](https://arxiv.org/abs/2606.27379)**  
  Yoon, Jun, No · *ICML 2026* · 2026-06 · `📄 peer-reviewed` · 5 citations (S2)  
  [[Paper](https://arxiv.org/abs/2606.27379)]  
  Argues that "machine unlearning" is overused in LLM research and should be reserved for dataset-defined deletion approximating retraining without a specified forget set. Contends that refusal, entity removal and suppression need different terminology and evaluations matching their objectives.

- **[Is your algorithm unlearning or untraining?](https://arxiv.org/abs/2604.07962)**  
  Triantafillou et al. · *Preprint* · 2026-04 · `📄 peer-reviewed` · 6 citations (S2)  
  [[Paper](https://arxiv.org/abs/2604.07962)]  
  Argues that "unlearning" is overloaded across two problem formulations, distinguishing untraining, which reverses the influence of a forget set, from unlearning, which removes the broader underlying concept or behaviour. Gives technical definitions and maps literature settings to each.

- **[Unlearning in LLMs: Methods, Evaluation, and Open Challenges](https://arxiv.org/abs/2601.13264)**  
  Tyler Lizzo, Larry Heck · *Preprint* · 2026-01 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2601.13264)]  
  Surveys unlearning methods for LLMs, categorized as data-centric, parameter-centric, architecture-centric, hybrid, and other strategies. Reviews benchmarks, metrics, and datasets, and outlines open problems including efficiency, formal guarantees, multimodal unlearning, and adversarial relearning.

- **[A Survey on Unlearning in Large Language Models](https://arxiv.org/abs/2510.25117)**  
  Ruichen Qiu et al. · *Preprint* · 2025-10 · `📝 preprint` · 7 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.25117)]  
  Reviews over 180 papers on LLM unlearning published since 2021, with a taxonomy by pipeline phase separating parameter modification from parameter selection. Analyzes evaluation, comparing 18 benchmarks and dividing memorization metrics into 10 categories.

- **[A Survey on Training-free Alignment of Large Language Models](https://arxiv.org/abs/2508.09016)**  
  Birong Pan et al. · *Findings of EMNLP 2025* · 2025-08 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.09016)]  
  Reviews training-free alignment of LLMs, categorizing methods by pre-decoding, in-decoding, and post-decoding stages, examined for both LLMs and multimodal LLMs. Identifies key challenges and future directions.

- **[Generative Model Unlearning: A Survey through Target Events, Unlearning Operators, and Evaluation Protocols](https://arxiv.org/abs/2507.19894)**  
  Feng et al. · *Preprint* · 2025-07 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2507.19894)]  
  Reviews generative model unlearning by formulating it as target-constrained distributional projection, where a target event, an unlearning operator and evidence on suppression, preservation and cost define a request. Reorganizes prior studies under this view.

- **[SoK: Machine Unlearning for Large Language Models](https://arxiv.org/abs/2506.09227)**  
  Jie Ren et al. · *Preprint* · 2025-06 · `📝 preprint` · 14 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.09227)]  
  Proposes an intention-oriented taxonomy of LLM unlearning, distinguishing true removal of internal knowledge from suppression of behavioral effects. Examines evaluation limitations and practical challenges such as scalability and sequential unlearning.

- **[Towards Reliable Forgetting: A Survey on Machine Unlearning Verification](https://arxiv.org/abs/2506.15115)**  
  Xue et al. · *ACM Computing Surveys 2026* · 2025-06 · `📄 peer-reviewed` · 19 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.15115)]  
  Surveys methods for verifying machine unlearning, proposing a taxonomy of behavioral verification and parametric verification based on the type of evidence used. Examines assumptions, strengths and limitations of representative methods, identifies deployment vulnerabilities, and lists open problems.

- **[Erasing Concepts, Steering Generations: A Comprehensive Survey of Concept Suppression](https://arxiv.org/abs/2505.19398)**  
  Yiwei Xie, Ping Liu, Zheng Zhang · *Preprint* · 2025-05 · `📝 preprint` · 13 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.19398)]  
  Surveys concept erasure in text-to-image diffusion models, organizing approaches along intervention level, optimization structure, and semantic scope. Discusses evaluation benchmarks, metrics, datasets, trade-offs, and future directions such as adversarial robustness.

- **[A Comprehensive Survey of Machine Unlearning Techniques for Large Language Models](https://arxiv.org/abs/2503.01854)**  
  Jiahui Geng et al. · *Preprint* · 2025-03 · `📝 preprint` · 43 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.01854)]  
  Surveys machine unlearning for LLMs, introducing definitions, paradigms, and a taxonomy of existing studies. Categorizes approaches by strengths and limitations, reviews evaluation metrics and benchmarks, and outlines future research directions.

- **[Taxonomy, Opportunities, and Challenges of Representation Engineering for Large Language Models](https://arxiv.org/abs/2502.19649)**  
  Jan Wehner et al. · *TMLR* · 2025-02 · `📄 peer-reviewed` · 45 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.19649)]  
  Surveys representation engineering for LLMs, which manipulates internal representations to control behavior, framing it as a pipeline of representation identification, operationalization, and control. Compares strengths and weaknesses, identifies challenges, and offers best-practice guidance.

- **[Representation Engineering for Large-Language Models: Survey and Research Challenges](https://arxiv.org/abs/2502.17601)**  
  Lukasz Bartoszcze et al. · *Preprint* · 2025-02 · `📝 preprint` · 29 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.17601)]  
  Formalizes the goals and methods of representation engineering, which uses contrasting inputs to detect and edit high-level concept representations in LLMs. Compares it with mechanistic interpretability, prompt engineering, and fine-tuning, outlines risks, and sets a research agenda.

- **[A Comprehensive Survey on Concept Erasure in Text-to-Image Diffusion Models](https://arxiv.org/abs/2502.14896)**  
  Changhoon Kim, Yanjun Qi · *Preprint* · 2025-02 · `📝 preprint` · 13 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.14896)]  
  Surveys concept erasure in text-to-image diffusion models, categorizing methods as fine-tuning for parameter updates, closed-form edits, or inference-time interventions, and by the architectural components they modify. Also covers adversarial attacks, defenses, datasets, metrics, and benchmarks.

- **[Position: Bridge the Gaps between Machine Unlearning and AI Regulation](https://arxiv.org/abs/2502.12430)**  
  Marino et al. · *NeurIPS 2025* · 2025-02 · `📄 peer-reviewed` · 9 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.12430)]  
  Argues that machine unlearning's usefulness for AI regulation depends on researchers closing gaps between current methods and applications, using the EU AI Act as a case study. Catalogs potential compliance applications and flags the technical gaps for each.

- **[Open Problems in Machine Unlearning for AI Safety](https://arxiv.org/abs/2501.04952)**  
  Barez et al. · *Preprint* · 2025-01 · `📄 peer-reviewed` · 67 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.04952)]  
  Identifies open problems in using machine unlearning for AI safety, focusing on dual-use knowledge in domains such as cybersecurity and CBRN. Covers side effects of removing dangerous knowledge, tensions with existing safety mechanisms, and challenges in evaluation and robustness.

- **[Machine Unlearning Doesn't Do What You Think: Lessons for Generative AI Policy and Research](https://arxiv.org/abs/2412.06966)**  
  Cooper et al. · *NeurIPS 2025* · 2024-12 · `📄 peer-reviewed` · 20 citations (S2)  
  [[Paper](https://arxiv.org/abs/2412.06966)]  
  Argues that machine unlearning does not deliver what policy discussions expect for generative AI, offering a framework for researchers and policymakers. Identifies mismatches between unlearning goals, removing information from parameters or suppressing it in outputs, and feasible implementations.

- **[Position: LLM Unlearning Benchmarks are Weak Measures of Progress](https://arxiv.org/abs/2410.02879)**  
  Thaker et al. · *SaTML 2025* · 2024-10 · `📄 peer-reviewed` · 76 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.02879)]  
  Argues that LLM unlearning benchmarks give an overly optimistic view of method effectiveness. Shows through simple benign modifications to popular benchmarks that supposedly unlearned information remains accessible or retained performance degrades, and recommends cautious interpretation and better future practice.

- **[Controllable Text Generation for Large Language Models: A Survey](https://arxiv.org/abs/2408.12599)**  
  Xun Liang et al. · *Preprint* · 2024-08 · `📝 preprint` · 93 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.12599)] [[Code](https://github.com/iaar-shanghai/ctgsurvey)] ![GitHub stars](https://img.shields.io/github/stars/iaar-shanghai/ctgsurvey?style=social)  
  Reviews controllable text generation for LLMs, dividing tasks into content control and attribute control. Covers retraining, fine-tuning, reinforcement learning, prompt engineering, latent space manipulation, and decoding-time intervention, plus evaluation, applications, and challenges.

- **[Preserving Privacy in Large Language Models: A Survey on Current Threats and Solutions](https://arxiv.org/abs/2408.05212)**  
  Miranda et al. · *TMLR 2025* · 2024-08 · `📄 peer-reviewed` · 33 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.05212)] [[Code](https://github.com/michele17284/awesome-privacy-preserving-llms)] ![GitHub stars](https://img.shields.io/github/stars/michele17284/awesome-privacy-preserving-llms?style=social)  
  Surveys privacy threats to LLMs, reviewing privacy attacks and the memorization of sensitive information. Organizes solutions along the learning pipeline, from dataset anonymization to differential privacy during training or inference and machine unlearning after training.

- **[Machine Unlearning in Generative AI: A Survey](https://arxiv.org/abs/2407.20516)**  
  Zheyuan Liu et al. · *Preprint* · 2024-07 · `📝 preprint` · 77 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.20516)]  
  Surveys machine unlearning in generative AI, spanning language and vision generative models, with a new problem formulation, evaluation methods, and structured discussion of the advantages and limitations of different technique types. Presents challenges and directions.

- **[Digital Forgetting in Large Language Models: A Survey of Unlearning Methods](https://arxiv.org/abs/2404.02062)**  
  Alberto Blanco-Justicia et al. · *Artificial Intelligence Review 58, art.* · 2024-04 · `📄 peer-reviewed` · 74 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.02062)]  
  Surveys digital forgetting in LLMs, covering background, motivations, desired properties, and a detailed taxonomy of machine unlearning methods. Also details datasets, models, and metrics for evaluating forgetting, retention, and runtime, and discusses challenges.

- **[Machine Unlearning for Traditional Models and Large Language Models: A Short Survey](https://arxiv.org/abs/2404.01206)**  
  Yi Xu · *Preprint* · 2024-04 · `📄 peer-reviewed` · 19 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.01206)]  
  Surveys machine unlearning for traditional models and LLMs, covering definitions, classification, evaluation criteria and challenges in different settings. Categorizes unlearning for each model type and proposes ways to measure effectiveness and efficiency.

- **[The Frontier of Data Erasure: Machine Unlearning for Large Language Models](https://arxiv.org/abs/2403.15779)**  
  Qu et al. · *Preprint* · 2024-03 · `📄 peer-reviewed` · 27 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.15779)]  
  Reviews machine unlearning for large language models, presenting methods for targeted forgetting without full retraining. Divides existing research into unlearning from unstructured textual data and from structured classification data, and discusses challenges in preserving model integrity.

- **[Rethinking Machine Unlearning for Large Language Models](https://arxiv.org/abs/2402.08787)**  
  Sijia Liu et al. · *Nature Machine Intelligence* · 2024-02 · `📄 peer-reviewed` · 383 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.08787)]  
  Explores machine unlearning for LLMs across conceptual formulation, methodologies, metrics, and applications, highlighting unlearning scope, data-model interaction, and multifaceted efficacy assessment. Connects it to model editing and influence functions, and outlines an assessment framework.

- **[Eight Methods to Evaluate Robust Unlearning in LLMs](https://arxiv.org/abs/2402.16835)**  
  Lynch et al. · *Preprint* · 2024-02 · `📄 peer-reviewed` · 185 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.16835)]  
  Surveys techniques and limitations of existing LLM unlearning evaluations, then applies a set of robustness tests to the Who's Harry Potter model. Finds extractable knowledge, comparable latent representations and collateral unlearning, arguing for comprehensive rather than ad-hoc evaluation.

- **[Knowledge Unlearning for LLMs: Tasks, Methods, and Challenges](https://arxiv.org/abs/2311.15766)**  
  Nianwen Si et al. · *Preprint* · 2023-11 · `📝 preprint` · 48 citations (S2)  
  [[Paper](https://arxiv.org/abs/2311.15766)]  
  Surveys knowledge unlearning for LLMs, defining the problem and categorizing methods into parameter optimization, parameter merging, and in-context learning. Presents evaluation datasets and concludes with ongoing challenges and future directions.

- **[Right to be Forgotten in the Era of Large Language Models: Implications, Challenges, and Solutions](https://arxiv.org/abs/2307.03941)**  
  Zhang et al. · *AI and Ethics* · 2023-07 · `📄 peer-reviewed` · 117 citations (S2)  
  [[Paper](https://arxiv.org/abs/2307.03941)]  
  Examines how data-erasure rights under the GDPR challenge LLM-based systems, which store and process information differently from search engine indexes. Discusses technical solutions including differential privacy, machine unlearning, model editing and guardrails.

- **[A Survey of Machine Unlearning](https://arxiv.org/abs/2209.02299)**  
  Nguyen et al. · *ACM TIST* · 2022-09 · `📄 peer-reviewed` · 515 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.02299)]  
  Surveys machine unlearning's concepts, scenarios, methods and applications, motivated by right-to-be-forgotten regulation. Covers formulations, design criteria, removal requests and algorithms, and highlights current trends and new research areas.

</details>

<a id="interpretability"></a>

<details>
<summary><b>Interpretability (62)</b></summary>

- **[Sparse Autoencoders for Mechanistic Interpretability in NLP: A Critical Survey of Recoverability, Interpretability, and Utility](https://arxiv.org/abs/2610.20139)**  
  Salima Lamsiyah et al. · *Preprint* · 2026-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.20139)]  
  Surveys 138 studies on sparse autoencoders in NLP, proposing a task-grounded taxonomy that links dictionary design, feature operations and NLP functions, and assessing evidence on recoverability, interpretability, faithfulness and behavioral utility.

- **[Mechanistic Interpretability of LLM Behavior: A Survey](https://doi.org/10.20944/preprints202610.2446.v1)**  
  Virginia Tech · *Preprints.org* · 2026-10 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202610.2446.v1)]  
  Surveys 229 papers across five behavior families (epistemic, linguistic, reasoning, safety, social) and grades mechanistic evidence on five levels, from decodability to generalization.

- **[A Survey on the Linear Representation Hypothesis](https://arxiv.org/abs/2609.22695)**  
  Sewoong Lee et al. · *BlackboxNLP 2026* · 2026-09 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2609.22695)]  
  Analyzes inconsistencies in how the linear representation hypothesis is treated across AI, neuroscience and cognitive science, and proposes a formalization that makes dependencies on model, representation location, feature definition and evaluation dataset explicit, plus open problems.

- **[A Survey on Actionable Interpretability in Large Language Models](https://doi.org/10.24963/ijcai.2026/865)**  
  USC · *IJCAI 2026* · 2026-09 · `📄 peer-reviewed` · 1 citations (S2)  
  [[Paper](https://doi.org/10.24963/ijcai.2026/865)]  
  Reviews attributional and mechanistic interpretability methods by whether they lead to an intervention, and how they support hallucination mitigation, knowledge editing, fairness, safety and efficiency in LLMs and VLMs.

- **[Make Mechanistic Interpretability Auditable: A Call to Develop Guidelines via Continuous Collaborative Reviewing](https://arxiv.org/abs/2606.00033)**  
  Michael Lan et al. · *ACL 2026* · 2026-06 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2606.00033)]  
  Argues that mechanistic interpretability lacks standardized auditing and calls for continuous collaborative reviewing, expert-verified guidelines and protocols, and source-based systems that track the arguments on which claims depend.

- **[Position: Mechanistic Interpretability Must Disclose Identification Assumptions for Causal Claims](https://arxiv.org/abs/2605.08012)**  
  Zezheng Lin, Fengming Liu · *Preprint* · 2026-05 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2605.08012)]  
  Argues that mechanistic interpretability papers should disclose identification assumptions behind causal claims, based on audits of 10 papers across four methodological strands and then 30 papers, and proposes a disclosure norm.

- **[Attention Sink in Transformers: A Survey on Utilization, Interpretation, and Mitigation](https://arxiv.org/abs/2604.10098)**  
  Zunhai Su et al. · *Preprint* · 2026-04 · `📝 preprint` · 11 citations (S2)  
  [[Paper](https://arxiv.org/abs/2604.10098)] [[Code](https://github.com/ZunhaiSu/Awesome-Attention-Sink)] ![GitHub stars](https://img.shields.io/github/stars/ZunhaiSu/Awesome-Attention-Sink?style=social)  
  Surveys attention sink in Transformers, where attention concentrates on a few uninformative tokens, organizing research into fundamental utilization, mechanistic interpretation and strategic mitigation.

- **[Locate, Steer, and Improve: A Practical Survey of Actionable Mechanistic Interpretability in Large Language Models](https://arxiv.org/abs/2601.14004)**  
  Hengyuan Zhang et al. · *Computer Science Review* · 2026-01 · `📄 peer-reviewed` · 28 citations (S2)  
  [[Paper](https://arxiv.org/abs/2601.14004)] [[Code](https://github.com/rattlesnakey/Awesome-Actionable-MI-Survey)] ![GitHub stars](https://img.shields.io/github/stars/rattlesnakey/Awesome-Actionable-MI-Survey?style=social)  
  Surveys mechanistic interpretability as an intervention methodology for LLMs, structured as a pipeline of localizing, steering and improving. Categorizes diagnosis and intervention methods by interpretable object and covers gains in alignment, capability and efficiency.

- **[Towards a Mechanistic Understanding of Large Reasoning Models: A Survey of Training, Inference, and Failures](https://arxiv.org/abs/2601.19928)**  
  Yi Hu et al. · *Preprint* · 2026-01 · `📝 preprint` · 6 citations (S2)  
  [[Paper](https://arxiv.org/abs/2601.19928)]  
  Surveys the mechanistic understanding of large reasoning models, organizing findings into training dynamics, reasoning mechanisms and unintended behaviors, and discusses under-explored challenges including applied interpretability, improved methodologies and a unified theoretical framework.

- **[Mechanistic Interpretability for Understanding Language Abilities in Large Language Models: A Survey](https://doi.org/10.20944/preprints202607.1441.v1)**  
  Xufeng Duan et al. · *Preprint* · 2026 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://doi.org/10.20944/preprints202607.1441.v1)]  
  Surveys mechanistic interpretability work on language abilities in LLMs, covering probing, neuron-level and circuit-level analysis, and causal interventions used to study linguistic competence.

- **[Mechanistic Interpretability for Large Language Model Alignment: Progress, Challenges, and Future Directions](https://doi.org/10.20944/preprints202602.0128.v1)**  
  Usman Naseem · *Preprint* · 2026 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202602.0128.v1)]  
  Reviews mechanistic interpretability for LLM alignment, covering techniques such as circuit discovery, feature visualization, activation steering and causal intervention, along with progress, challenges and future directions.

- **[Interpreting Language Models Through Concept Descriptions: A Survey](https://arxiv.org/abs/2510.01048)**  
  Nils Feldhus, Laura Kopf · *BlackboxNLP 2025* · 2025-10 · `📄 peer-reviewed` · 8 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.01048)]  
  Surveys methods that use generator models to produce natural-language concept descriptions of neurons, attention heads and SAE features, covering generation methods, automated and human evaluation metrics, and underlying datasets. Identifies a need for more rigorous causal evaluation.

- **[A Review of Developmental Interpretability in Large Language Models](https://arxiv.org/abs/2508.15841)**  
  Ihor Kendiukhov · *Preprint* · 2025-08 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.15841)]  
  Reviews developmental interpretability in LLMs, moving from static post-hoc analysis to studying training itself, covering probing, causal tracing and circuit analysis, circuit formation, emergent abilities as phase transitions, parallels with human development, safety implications and open challenges.

- **[Mechanistic Interpretability Needs Philosophy](https://arxiv.org/abs/2506.18852)**  
  Iwan Williams et al. · *Preprint* · 2025-06 · `📝 preprint` · 10 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.18852)]  
  Argues that mechanistic interpretability needs ongoing engagement with philosophy to clarify concepts, refine methods and handle epistemic and ethical complexities, illustrating this with three open problems from the MI literature.

- **[Position: Use Sparse Autoencoders to Discover Unknowns](https://arxiv.org/abs/2506.23845)**  
  Kenny Peng et al. · *ICML 2026* · 2025-06 · `📄 peer-reviewed` · 26 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.23845)]  
  Argues that sparse autoencoders are less effective for acting on known concepts but well suited to discovering unknown ones, a distinction that reconciles negative and positive results, and outlines use cases in interpretability, safety, and social and health sciences.

- **[Towards Transparent AI: A Survey on Explainable Large Language Models](https://arxiv.org/abs/2506.21812)**  
  Avash Palikhe et al. · *Preprint* · 2025-06 · `📝 preprint` · 17 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.21812)]  
  Reviews explainability techniques for LLMs categorized by transformer architecture (encoder-only, decoder-only, and encoder-decoder), then covers their evaluation, practical applications, available resources, open challenges, and future directions.

- **[Position: Mechanistic Interpretability Should Prioritize Feature Consistency in SAEs](https://arxiv.org/abs/2505.20254)**  
  Xiangchen Song et al. · *Preprint* · 2025-05 · `📝 preprint` · 18 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.20254)] [[Code](https://github.com/xiangchensong/sae-feature-consistency)] ![GitHub stars](https://img.shields.io/github/stars/xiangchensong/sae-feature-consistency?style=social)  
  Argues that SAE research should prioritize feature consistency across training runs, proposes the PW-MCC metric to measure it, and reports that TopK SAEs reach high consistency on LLM activations with suitable architectural choices.

- **[LLMs for Explainable AI: A Comprehensive Survey](https://arxiv.org/abs/2504.00125)**  
  Ahsan Bilal, David Ebert, Beiyu Lin · *Preprint* · 2025-04 · `📝 preprint` · 101 citations (S2)  
  [[Paper](https://arxiv.org/abs/2504.00125)]  
  Surveys approaches that use LLMs to turn complex model outputs into understandable narratives, covering evaluation techniques for LLM-generated explanations, challenges and limitations, real-world applications, and future directions.

- **[A Survey on Sparse Autoencoders: Interpreting the Internal Mechanisms of Large Language Models](https://arxiv.org/abs/2503.05613)**  
  Dong Shu et al. · *Findings of EMNLP 2025* · 2025-03 · `📄 peer-reviewed` · 94 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.05613)]  
  Surveys sparse autoencoders for interpreting LLMs, covering their architecture, design improvements and training strategies, input-based and output-based feature explanation methods, structural and functional evaluation metrics, and applications to understanding and manipulating model behavior.

- **[A Survey on Mechanistic Interpretability for Multi-Modal Foundation Models](https://arxiv.org/abs/2502.17516)**  
  Zihao Lin et al. · *Preprint* · 2025-02 · `📝 preprint` · 42 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.17516)]  
  Surveys mechanistic interpretability for multimodal foundation models, including contrastive and generative vision-language models and text-to-image models, covering adaptation of LLM interpretability methods and mechanistic differences from unimodal models, organized in a structured taxonomy of methods.

- **[Open Problems in Mechanistic Interpretability](https://arxiv.org/abs/2501.16496)**  
  Lee Sharkey et al. · *Preprint* · 2025-01 · `📝 preprint` · 218 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.16496)]  
  Discusses, as a forward-facing review, the frontier of mechanistic interpretability and its open problems, spanning conceptual and practical improvements to methods, applying them to specific scientific and engineering goals, and socio-technical challenges.

- **[Explainable and Interpretable Multimodal Large Language Models: A Comprehensive Survey](https://arxiv.org/abs/2412.02104)**  
  Yunkai Dang et al. · *Preprint* · 2024-12 · `📝 preprint` · 95 citations (S2)  
  [[Paper](https://arxiv.org/abs/2412.02104)]  
  Surveys interpretability and explainability of multimodal LLMs, proposing a framework that categorizes research by data, model, and training and inference, and analyzing token-level to embedding-level representations, architecture analysis and design, and transparency-enhancing strategies.

- **[Mechanistic?](https://arxiv.org/abs/2410.09087)**  
  Naomi Saphra, Sarah Wiegreffe · *BlackboxNLP 2024* · 2024-10 · `📄 peer-reviewed` · 62 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.09087)]  
  Distinguishes four uses of the term "mechanistic" in interpretability research, from a narrow causal-claim definition to a broad cultural one. Traces the history of the NLP interpretability community and the mechanistic community, arguing the polysemy reflects a divide.

- **[Attention Heads of Large Language Models: A Survey](https://arxiv.org/abs/2409.03752)**  
  Zifan Zheng et al. · *Patterns 2025* · 2024-09 · `📄 peer-reviewed` · 111 citations (S2)  
  [[Paper](https://arxiv.org/abs/2409.03752)] [[Code](https://github.com/iaar-shanghai/awesome-attention-heads)] ![GitHub stars](https://img.shields.io/github/stars/iaar-shanghai/awesome-attention-heads?style=social)  
  Surveys the roles of attention heads in LLMs through a four-stage framework of Knowledge Recalling, In-Context Identification, Latent Reasoning and Expression Preparation, and divides discovery methods into Modeling-Free and Modeling-Required, alongside evaluation methods and benchmarks.

- **[The Quest for the Right Mediator: Surveying Mechanistic Interpretability Through the Lens of Causal Mediation Analysis](https://arxiv.org/abs/2408.01416)**  
  Aaron Mueller et al. · *Computational Linguistics* · 2024-08 · `📄 peer-reviewed` · 21 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.01416)]  
  Surveys mechanistic interpretability through causal mediation analysis, taxonomizing the field by the types of causal units (mediators) used and the methods for searching over them. Discusses pros and cons of each and recommends new mediators and standardized evaluations.

- **[The Cognitive Revolution in Interpretability: From Explaining Behavior to Interpreting Representations and Algorithms](https://arxiv.org/abs/2408.05859)**  
  Adam Davies, Ashkan Khakzar · *Preprint* · 2024-08 · `📝 preprint` · 21 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.05859)]  
  Grounds mechanistic interpretability in cognitive science, arguing for a shift from explaining behavior to interpreting representations, echoing psychology's move beyond behaviorism. Proposes a taxonomy of semantic interpretation (learned representations) and algorithmic interpretation (operations over them).

- **[A Practical Review of Mechanistic Interpretability for Transformer-Based Language Models](https://arxiv.org/abs/2407.02646)**  
  Daking Rai et al. · *Preprint* · 2024-07 · `📝 preprint` · 160 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.02646)]  
  Surveys mechanistic interpretability for transformer-based language models from a task-centric perspective, organizing its taxonomy around research questions. Outlines objects of study, techniques, evaluation methods and key findings for each task, as a roadmap for newcomers.

- **[XAI meets LLMs: A Survey of the Relation between Explainable AI and Large Language Models](https://arxiv.org/abs/2407.15248)**  
  Erik Cambria et al. · *Preprint* · 2024-07 · `📝 preprint` · 58 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.15248)]  
  Surveys the relation between XAI and LLM research, examining two paths, improving performance through XAI and interpreting models, and covering both peer-reviewed and arXiv preprint papers while advocating balanced progress in both fields.

- **[Position: An Inner Interpretability Framework for AI Inspired by Lessons from Cognitive Neuroscience](https://arxiv.org/abs/2406.01352)**  
  Martina G. Vilas et al. · *ICML 2024* · 2024-06 · `📄 peer-reviewed` · 12 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.01352)]  
  Proposes a conceptual framework for building mechanistic explanations in AI inner interpretability, drawing lessons from cognitive neuroscience, and gives concrete methodological strategies to address recent critiques of the field.

- **[A Primer on the Inner Workings of Transformer-based Language Models](https://arxiv.org/abs/2405.00208)**  
  Javier Ferrando et al. · *Preprint* · 2024-05 · `📝 preprint` · 112 citations (S2)  
  [[Paper](https://arxiv.org/abs/2405.00208)]  
  Introduces techniques for interpreting the inner workings of Transformer-based language models, focusing on decoder-only architectures. Overviews known internal mechanisms these models implement, with connections across popular approaches and active research directions.

- **[Interpretability Needs a New Paradigm](https://arxiv.org/abs/2405.05386)**  
  Madsen et al. · *Preprint* · 2024-05 · `📄 peer-reviewed` · 17 citations (S2)  
  [[Paper](https://arxiv.org/abs/2405.05386)]  
  Argues that interpretability should explore new paradigms while staying vigilant about faithfulness, examining the intrinsic and post-hoc paradigms and presenting three emerging ones: easily measurable faithfulness, optimized faithful explanations, and joint prediction-and-explanation models.

- **[Mechanistic Interpretability for AI Safety -- A Review](https://arxiv.org/abs/2404.14082)**  
  Leonard Bereska, Efstratios Gavves · *TMLR* · 2024-04 · `📄 peer-reviewed` · 579 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.14082)]  
  Reviews mechanistic interpretability for AI safety, which reverse engineers network computations into human-understandable algorithms and concepts. Covers foundational concepts such as features, methodologies for causally dissecting behavior, benefits and risks, and challenges of scalability and automation.

- **[How to use and interpret activation patching](https://arxiv.org/abs/2404.15255)**  
  Stefan Heimersheim, Neel Nanda · *Preprint* · 2024-04 · `📝 preprint` · 253 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.15255)]  
  Provides advice and best practices for applying activation patching, covering the different ways to apply it, how to interpret results as evidence about circuits, and the choice of metric and its pitfalls.

- **[Usable XAI: 10 Strategies Towards Exploiting Explainability in the LLM Era](https://arxiv.org/abs/2403.08946)**  
  Xuansheng Wu et al. · *ACM TKDD* · 2024-03 · `📄 peer-reviewed` · 102 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.08946)]  
  Introduces 10 strategies for using explainability with LLMs, covering how XAI can explain and improve LLM-based systems and how LLMs can improve XAI techniques, with key techniques and associated challenges for each.

- **[An introduction to graphical tensor notation for mechanistic interpretability](https://arxiv.org/abs/2402.01790)**  
  Jordan K. Taylor · *Preprint* · 2024-02 · `📝 preprint` · 11 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.01790)]  
  Introduces graphical tensor notation and applies it first to decompositions such as SVD, CP, Tucker and tensor networks, then to foundational approaches for understanding language models, ending with an induction head circuit example.

- **[Towards Uncovering How Large Language Model Works: An Explainability Perspective](https://arxiv.org/abs/2402.10688)**  
  Haiyan Zhao et al. · *Preprint* · 2024-02 · `📝 preprint` · 34 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.10688)]  
  Reviews how knowledge is composed in LLM parameters via mechanistic interpretability and embedded in representations via probing and representation engineering, then examines training dynamics such as grokking and memorization and applications to editing, pruning, and alignment.

- **[Rethinking Interpretability in the Era of Large Language Models](https://arxiv.org/abs/2402.01761)**  
  Chandan Singh et al. · *Preprint* · 2024-02 · `📝 preprint` · 161 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.01761)] [[Code](https://github.com/csinva/imodelsX)] ![GitHub stars](https://img.shields.io/github/stars/csinva/imodelsX?style=social)  
  Argues that LLMs offer an opportunity to redefine interpretability with broader scope, including auditing LLMs; reviews evaluation of both interpreting LLMs and using LLMs for explanation, and highlights dataset analysis and interactive explanations as priorities.

- **[From Understanding to Utilization: A Survey on Explainability for Large Language Models](https://arxiv.org/abs/2401.12874)**  
  Haoyan Luo, Lucia Specia · *Preprint* · 2024-01 · `📝 preprint` · 66 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.12874)]  
  Surveys explainability for pre-trained Transformer LLMs, classifying methods into local and global analyses, then covering uses in model editing, controlled generation, and model enhancement, along with evaluation metrics and datasets.

- **[Explaining AI through mechanistic interpretability](https://doi.org/10.1007/s13194-024-00614-4)**  
  Lena Kästner, Barnaby Crook · *European Journal for Philosophy of Science* · 2024 · `📄 peer-reviewed` · 49 citations (S2)  
  [[Paper](https://doi.org/10.1007/s13194-024-00614-4)]  
  Offers a philosophy-of-science account of explanation in mechanistic interpretability, treating the field's results as explanations of how AI systems work.

- **[Concept-based Explainable Artificial Intelligence: A Survey](https://arxiv.org/abs/2312.12936)**  
  Eleonora Poeta et al. · *ACM Computing Surveys* · 2023-12 · `📄 peer-reviewed` · 161 citations (S2)  
  [[Paper](https://arxiv.org/abs/2312.12936)]  
  Reviews concept-based explainable AI methods, defining concepts and explanation types, presenting a taxonomy of nine categories with guidelines for choosing one, and reporting common evaluation strategies including metrics, human evaluations, and datasets.

- **[Explainability of Vision Transformers: A Comprehensive Review and New Perspectives](https://arxiv.org/abs/2311.06786)**  
  Rojina Kashefi et al. · *Multimedia Tools and Applications* · 2023-11 · `📄 peer-reviewed` · 34 citations (S2)  
  [[Paper](https://arxiv.org/abs/2311.06786)]  
  Reviews explainability methods for vision transformers, organizing them in a taxonomy by motivations, structures, and application scenarios, and covering evaluation criteria, tools and frameworks, unexplored aspects, and future research directions.

- **[Explainability for Large Language Models: A Survey](https://arxiv.org/abs/2309.01029)**  
  Haiyan Zhao et al. · *ACM TIST 2024* · 2023-09 · `📄 peer-reviewed` · 994 citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.01029)]  
  Introduces a taxonomy of explainability techniques for Transformer-based language models, split by fine-tuning and prompting paradigms, with local and global explanations in each, plus evaluation metrics, uses for debugging, and open challenges.

- **[Interpretability in Activation Space Analysis of Transformers: A Focused Survey](https://arxiv.org/abs/2302.09304)**  
  Soniya Vijayakumar · *CEUR-WS CIKM 2022 Workshops* · 2023-02 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2302.09304)]  
  Reviews interpretability methods that examine the activation space formed by neuron activations in transformer feed-forward layers, discussing each work in detail and pointing to future research directions given limited existing research.

- **[Causal Abstraction: A Theoretical Foundation for Mechanistic Interpretability](https://arxiv.org/abs/2301.04709)**  
  Atticus Geiger et al. · *JMLR 2025* · 2023-01 · `📄 peer-reviewed` · 245 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.04709)]  
  Presents causal abstraction as a theoretical foundation for mechanistic interpretability, generalizing it to arbitrary mechanism transformation and formalizing concepts such as polysemantic neurons and the linear representation hypothesis. Unifies methods including activation patching, circuit analysis, sparse autoencoders and steering.

- **[Towards Faithful Model Explanation in NLP: A Survey](https://arxiv.org/abs/2209.11326)**  
  Qing Lyu, Marianna Apidianaki, Chris Callison-Burch · *Computational Linguistics 2024* · 2022-09 · `📄 peer-reviewed` · 268 citations (S2)  
  [[Paper](https://arxiv.org/abs/2209.11326)]  
  Reviews over 110 NLP model explanation methods through the lens of faithfulness, covering its definition and evaluation, and groups approaches into five categories: similarity-based, model-internal structure analysis, backpropagation-based, counterfactual intervention, and self-explanatory models.

- **[Toward Transparent AI: A Survey on Interpreting the Inner Structures of Deep Neural Networks](https://arxiv.org/abs/2207.13243)**  
  Tilman Räuker et al. · *IEEE SaTML 2023* · 2022-07 · `📄 peer-reviewed` · 206 citations (S2)  
  [[Paper](https://arxiv.org/abs/2207.13243)]  
  Reviews over 300 works on inner interpretability of deep neural networks. Organizes methods by which network part they explain (weights, neurons, subnetworks or latent representations) and whether they are intrinsic or post hoc, and links interpretability to adjacent fields.

- **[Interpreting Deep Learning Models in Natural Language Processing: A Review](https://arxiv.org/abs/2110.10470)**  
  Xiaofei Sun et al. · *Preprint* · 2021-10 · `📝 preprint` · 55 citations (S2)  
  [[Paper](https://arxiv.org/abs/2110.10470)]  
  Reviews interpretation methods for neural NLP models, organized into training-based, test-based, and hybrid approaches, with sub-categories such as influence-function, KNN-based, attention-based, saliency-based, and perturbation-based methods, and points out deficiencies and future directions.

- **[Neuron-level Interpretation of Deep NLP Models: A Survey](https://arxiv.org/abs/2108.13138)**  
  Hassan Sajjad, Nadir Durrani, Fahim Dalvi · *TACL 2022* · 2021-08 · `📄 peer-reviewed` · 111 citations (S2)  
  [[Paper](https://arxiv.org/abs/2108.13138)]  
  Surveys neuron-level analysis of deep NLP models, covering methods to discover and understand neurons, evaluation methods, major findings including cross-architecture comparisons, applications such as controlling models and domain adaptation, and open issues.

- **[Post-hoc Interpretability for Neural NLP: A Survey](https://arxiv.org/abs/2108.04840)**  
  Andreas Madsen, Siva Reddy, Sarath Chandar · *ACM Computing Surveys 55:155, 2022* · 2021-08 · `📄 peer-reviewed` · 336 citations (S2)  
  [[Paper](https://arxiv.org/abs/2108.04840)]  
  Categorizes recent post-hoc interpretability methods for neural NLP by how they communicate explanations to humans, discusses each method in depth, and examines how the explanations are validated.

- **[Probing Classifiers: Promises, Shortcomings, and Advances](https://arxiv.org/abs/2102.12452)**  
  Yonatan Belinkov · *Computational Linguistics 2022* · 2021-02 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/2102.12452)]  
  Reviews the probing classifiers framework, in which a classifier predicts linguistic properties from model representations, and critically examines its promises, methodological shortcomings and advances.

- **[A Survey on Neural Network Interpretability](https://arxiv.org/abs/2012.14261)**  
  Yu Zhang et al. · *IEEE TETCI 5:726–742* · 2020-12 · `📄 peer-reviewed` · 976 citations (S2)  
  [[Paper](https://arxiv.org/abs/2012.14261)]  
  Reviews neural network interpretability research, clarifying definitions and proposing a three-dimensional taxonomy by engagement type (passive versus active), explanation type, and local-to-global focus, then summarizes evaluation methods and research directions.

- **[Explainable Deep Learning: A Field Guide for the Uninitiated](https://arxiv.org/abs/2004.14545)**  
  Gabrielle Ras et al. · *JAIR* · 2020-04 · `📄 peer-reviewed` · 618 citations (S2)  
  [[Paper](https://arxiv.org/abs/2004.14545)]  
  Offers a field guide for newcomers to explainable deep learning, introducing three dimensions that define foundational methods, discussing evaluation of explanations, relating explainability to adjacent research areas, and covering user-oriented explanation design and future directions.

- **[A Primer in BERTology: What we know about how BERT works](https://arxiv.org/abs/2002.12327)**  
  Anna Rogers, Olga Kovaleva, Anna Rumshisky · *TACL* · 2020-02 · `📄 peer-reviewed` · 2.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2002.12327)]  
  Surveys over 150 studies of BERT, covering what information the model learns and how it is represented, modifications to training objectives and architecture, overparameterization, and compression approaches, before outlining future research directions.

- **[On Interpretability of Artificial Neural Networks: A Survey](https://arxiv.org/abs/2001.02522)**  
  Fenglei Fan et al. · *IEEE TRPMS* · 2020-01 · `📄 peer-reviewed` · 437 citations (S2)  
  [[Paper](https://arxiv.org/abs/2001.02522)]  
  Reviews studies on understanding the mechanisms of neural networks under a comprehensive taxonomy, describes applications of interpretability especially in medicine, and discusses future directions such as links to fuzzy logic and brain science.

- **[Zoom In: An Introduction to Circuits](https://doi.org/10.23915/distill.00024.001)**  
  Chris Olah et al. · *Distill* · 2020 · `📄 peer-reviewed` · 853 citations (S2)  
  [[Paper](https://doi.org/10.23915/distill.00024.001)]  
  Lays out a foundational agenda for the circuits research programme, framing neural network understanding around features, circuits and universality.

- **[Analysis Methods in Neural Language Processing: A Survey](https://arxiv.org/abs/1812.08951)**  
  Yonatan Belinkov, James Glass · *TACL 2019* · 2018-12 · `📄 peer-reviewed` · 692 citations (S2)  
  [[Paper](https://arxiv.org/abs/1812.08951)]  
  Surveys analysis methods for neural language processing models, categorizing them by prominent research trends, and highlights existing limitations and potential directions for future work.

- **[Explaining Explanations: An Overview of Interpretability of Machine Learning](https://arxiv.org/abs/1806.00069)**  
  Leilani H. Gilpin et al. · *IEEE DSAA 2018* · 2018-06 · `📄 peer-reviewed` · 2.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/1806.00069)]  
  Defines explainability and uses that definition to classify existing interpretability literature, discusses why current explanatory methods for deep neural networks are insufficient, and suggests future research directions for explanatory AI.

- **[Visual Interpretability for Deep Learning: a Survey](https://arxiv.org/abs/1802.00614)**  
  Quanshi Zhang, Song-Chun Zhu · *Frontiers of IT & EE* · 2018-02 · `📄 peer-reviewed` · 939 citations (S2)  
  [[Paper](https://arxiv.org/abs/1802.00614)]  
  Reviews studies on understanding CNN representations and learning interpretable, disentangled middle-layer representations, covering visualization, diagnosis of pre-trained CNNs, disentanglement, middle-to-end learning, and prospective trends in explainable AI.

- **[A Survey Of Methods For Explaining Black Box Models](https://arxiv.org/abs/1802.01933)**  
  Riccardo Guidotti et al. · *ACM Computing Surveys* · 2018-02 · `📄 peer-reviewed` · 5.6k citations (S2)  
  [[Paper](https://arxiv.org/abs/1802.01933)]  
  Classifies the main problems addressed in black-box explanation literature by the notion of explanation and the type of black box system, helping researchers find relevant proposals and placing open research questions in perspective.

- **[Methods for Interpreting and Understanding Deep Neural Networks](https://arxiv.org/abs/1706.07979)**  
  Grégoire Montavon, Wojciech Samek, Klaus-Robert Müller · *Digital Signal Processing* · 2017-06 · `📄 peer-reviewed` · 2.7k citations (S2)  
  [[Paper](https://arxiv.org/abs/1706.07979)]  
  Introduces techniques for interpreting deep neural networks and explaining their predictions as an entry-level tutorial, with theory, practical tricks, recommendations for use on real data, and a discussion of applications.

- **[Towards A Rigorous Science of Interpretable Machine Learning](https://arxiv.org/abs/1702.08608)**  
  Doshi-Velez, Kim · *Preprint* · 2017-02 · `📄 peer-reviewed` · 5.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/1702.08608)]  
  Argues for a more rigorous science of interpretable machine learning by defining interpretability, describing when it is needed, suggesting a taxonomy for rigorous evaluation, and exposing open questions.

- **[The Mythos of Model Interpretability](https://arxiv.org/abs/1606.03490)**  
  Lipton · *CACM/Queue* · 2016-06 · `📄 peer-reviewed` · 4.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/1606.03490)]  
  Examines the diverse and sometimes discordant motivations for interpretability and the model properties and techniques thought to confer it, contrasting transparency with post-hoc explanation and questioning claims that linear models are interpretable while deep networks are not.

</details>

<a id="rule-extraction-and-neural-symbolic-integration"></a>

<details>
<summary><b>Rule extraction and neural-symbolic integration (30)</b></summary>

- **[Neuro-Symbolic Artificial Intelligence: A Task-Directed Survey in the Black-Box Models Era](https://arxiv.org/abs/2603.03177)**  
  Giovanni Pio Delvecchio, Lorenzo Molfetta, Gianluca Moro · *IJCAI 2025* · 2026-03 · `📄 peer-reviewed` · 9 citations (S2)  
  [[Paper](https://arxiv.org/abs/2603.03177)]  
  Surveys task-specific advances in neuro-symbolic methods, especially in natural language processing and computer vision, examining how symbolic systems can improve explainability and reasoning. Provides reproducibility details and per-paper comments in an accompanying repository.

- **[Neuro-Symbolic AI in 2024: A Systematic Review](https://arxiv.org/abs/2501.05435)**  
  Brandon C. Colelough, William Regli · *LNSAI@IJCAI* · 2025-01 · `📄 peer-reviewed` · 108 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.05435)]  
  Reviews neuro-symbolic AI research from 2020 to 2024 using the PRISMA methodology, analyzing 167 papers selected from 1,428 candidates. Maps coverage across learning, reasoning, knowledge representation, explainability and meta-cognition, and identifies gaps.

- **[Rule-Extraction Methods From Feedforward Neural Networks: A Systematic Literature Review](https://arxiv.org/abs/2312.12878)**  
  Sara El Mekkaoui, Loubna Benabbou, Abdelaziz Berrado · *Preprint* · 2023-12 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2312.12878)]  
  Reviews systematically the rule-extraction methods for feedforward neural networks, covering two decades of approaches mostly suited to shallow networks with recent developments for deep learning, limited to supervised learning and crisp rules.

- **[Neurosymbolic AI and its Taxonomy: a survey](https://arxiv.org/abs/2305.08876)**  
  Wandemberg Gibaut et al. · *Preprint* · 2023-05 · `📝 preprint` · 15 citations (S2)  
  [[Paper](https://arxiv.org/abs/2305.08876)]  
  Surveys recent research on models that combine symbolic processing with neural networks, presented as a route toward AGI beyond scaling data and model size. Classifies and compares the models and their applications.

- **[Towards Data-and Knowledge-Driven Artificial Intelligence: A Survey on Neuro-Symbolic Computing](https://arxiv.org/abs/2210.15889)**  
  Wenguan Wang, Yi Yang, Fei Wu · *IEEE TPAMI* · 2022-10 · `📄 peer-reviewed` · 86 citations (S2)  
  [[Paper](https://arxiv.org/abs/2210.15889)]  
  Provides a systematic overview of neuro-symbolic computing, from its history and background to a categorization of recent approaches by neural-symbolic integration, knowledge representation, knowledge embedding and functionality, with applications, benchmarks on three tasks and open problems.

- **[Neuro-symbolic approaches in artificial intelligence](https://doi.org/10.1093/nsr/nwac035)**  
  Pascal Hitzler et al. · *National Science Review* · 2022 · `📄 peer-reviewed` · 194 citations (S2)  
  [[Paper](https://doi.org/10.1093/nsr/nwac035)]  
  Gives an overview of neuro-symbolic approaches in AI, describing how they combine neural network learning with symbolic methods and representations.

- **[The Third AI Summer: AAAI Robert S. Engelmore Memorial Lecture](https://doi.org/10.1002/aaai.12036)**  
  Henry Kautz · *AI Magazine* · 2022 · `📄 peer-reviewed` · 218 citations (S2)  
  [[Paper](https://doi.org/10.1002/aaai.12036)]  
  Presents a memorial lecture laying out an agenda for AI's third summer, and is the origin of a six-type taxonomy of neural-symbolic system designs.

- **[A review of some techniques for inclusion of domain-knowledge into deep neural networks](https://doi.org/10.1038/s41598-021-04590-0)**  
  Tirtharaj Dash et al. · *Scientific Reports* · 2022 · `📄 peer-reviewed` · 198 citations (S2)  
  [[Paper](https://doi.org/10.1038/s41598-021-04590-0)]  
  Reviews ways of injecting prior domain knowledge into deep networks, grouped by whether the knowledge alters the inputs, the loss, or the model.

- **[A Survey on Neural-symbolic Learning Systems](https://arxiv.org/abs/2111.08164)**  
  Dongran Yu et al. · *Neural Networks 2023* · 2021-11 · `📄 peer-reviewed` · 138 citations (S2)  
  [[Paper](https://arxiv.org/abs/2111.08164)]  
  Surveys neural-symbolic learning systems, which combine neural perception with symbolic cognition, from four perspectives: challenges, methods, applications and future directions.

- **[From Statistical Relational to Neurosymbolic Artificial Intelligence: a Survey](https://arxiv.org/abs/2108.11451)**  
  Giuseppe Marra et al. · *Artificial Intelligence* · 2021-08 · `📄 peer-reviewed` · 155 citations (S2)  
  [[Paper](https://arxiv.org/abs/2108.11451)]  
  Surveys the integration of learning and reasoning in neurosymbolic and statistical relational AI, characterizing systems along seven shared dimensions such as logical inference, syntax, semantics, learning scope, representations and learning tasks.

- **[Neuro-Symbolic Artificial Intelligence: Current Trends](https://arxiv.org/abs/2105.05330)**  
  Md Kamruzzaman Sarker et al. · *AI Communications* · 2021-05 · `📄 peer-reviewed` · 155 citations (S2)  
  [[Paper](https://arxiv.org/abs/2105.05330)]  
  Provides a structured overview of current neuro-symbolic AI trends by categorizing recent publications from key conferences, intended as a starting point for research on the topic.

- **[Neuro-Symbolic Artificial Intelligence: The State of the Art](https://doi.org/10.3233/FAIA342)**  
  Pascal Hitzler, Md Kamruzzaman Sarker (eds.) · *IOS Press FAIA* · 2021 · `📄 peer-reviewed` · 130 citations (S2)  
  [[Paper](https://doi.org/10.3233/FAIA342)]  
  Compiles an edited volume of chapters presenting the state of the art in combining symbolic methods with neural networks.

- **[Neurosymbolic AI: The 3rd Wave](https://arxiv.org/abs/2012.05876)**  
  Artur d'Avila Garcez, Luís C. Lamb · *Artificial Intelligence Review 2023* · 2020-12 · `📄 peer-reviewed` · 714 citations (S2)  
  [[Paper](https://arxiv.org/abs/2012.05876)]  
  Relates early and recent neurosymbolic research that integrates neural learning with symbolic knowledge representation and logical reasoning, drawing on 20 years of work to identify key ingredients and challenges for the next decade.

- **[Extracting Relational Explanations From Deep Neural Networks: A Survey From a Neural-Symbolic Perspective](https://doi.org/10.1109/TNNLS.2019.2944672)**  
  Joe Townsend, Thomas Chaton, João M. Monteiro · *IEEE TNNLS* · 2020 · `📄 peer-reviewed` · 70 citations (S2)  
  [[Paper](https://doi.org/10.1109/TNNLS.2019.2944672)]  
  Surveys work connecting rule extraction with neural-symbolic integration, covering how relational explanations can be obtained from deep neural networks.

- **[Neural-Symbolic Computing: An Effective Methodology for Principled Integration of Machine Learning and Reasoning](https://arxiv.org/abs/1905.06088)**  
  Artur d'Avila Garcez et al. · *FLAP / Journal of Applied Logics* · 2019-05 · `📄 peer-reviewed` · 433 citations (S2)  
  [[Paper](https://arxiv.org/abs/1905.06088)]  
  Surveys recent neural-symbolic computing work as a principled way to integrate machine learning and reasoning, outlining the methodology's main characteristics and its role in building explainable, accountable AI systems.

- **[Informed Machine Learning -- A Taxonomy and Survey of Integrating Knowledge into Learning Systems](https://arxiv.org/abs/1903.12394)**  
  Laura von Rueden et al. · *IEEE TKDE* · 2019-03 · `📄 peer-reviewed` · 957 citations (S2)  
  [[Paper](https://arxiv.org/abs/1903.12394)]  
  Introduces a taxonomy of approaches that integrate prior knowledge into machine learning, classifying them by knowledge source, representation, and integration point in the pipeline. Surveys papers covering representations such as algebraic equations, logic rules and simulation results.

- **[Neural-Symbolic Learning and Reasoning: A Survey and Interpretation](https://arxiv.org/abs/1711.03902)**  
  Tarek R. Besold et al. · *Preprint* · 2017-11 · `📝 preprint` · 519 citations (S2)  
  [[Paper](https://arxiv.org/abs/1711.03902)]  
  Surveys neural-symbolic learning and reasoning through the views of several researchers, in three parts: scope and theoretical foundations, systems and applications, and challenges with directions for future research.

- **[Rule Extraction Algorithm for Deep Neural Networks: A Review](https://arxiv.org/abs/1610.05267)**  
  Tameru Hailesilassie · *IJCSIS 14:371–381* · 2016-10 · `📄 peer-reviewed` · 106 citations (S2)  
  [[Paper](https://arxiv.org/abs/1610.05267)]  
  Reviews rule extraction algorithms for deep neural networks, classifying them as decompositional, pedagogical or eclectic and evaluating them by the network structure each targets, and finds limited study of deep-network extraction.

- **[Rule extraction from neural networks — A comparative study](https://doi.org/10.1109/ICPRIME.2012.6208380)**  
  M. Gethsiyal Augasta, T. Kathirvalavakumar · *PRIME-2012, IEEE* · 2012 · `📄 peer-reviewed` · 55 citations (S2)  
  [[Paper](https://doi.org/10.1109/ICPRIME.2012.6208380)]  
  Compares existing rule-extraction methods for neural networks side by side, contrasting how the approaches differ and perform, without proposing a new method.

- **[Rule extraction from support vector machines: A review](https://doi.org/10.1016/j.neucom.2010.02.016)**  
  Nahla Barakat, Andrew P. Bradley · *Neurocomputing* · 2010 · `📄 peer-reviewed` · 224 citations (S2)  
  [[Paper](https://doi.org/10.1016/j.neucom.2010.02.016)]  
  Reviews rule extraction from support vector machines, a model family adjacent to neural networks, and reuses the ADT taxonomy to categorize the extraction approaches.

- **[Rule Extraction from Support Vector Machines](https://doi.org/10.1007/978-3-540-75390-2)**  
  Joachim Diederich (ed.) · *Studies in Computational Intelligence* · 2008 · `📄 peer-reviewed` · 223 citations (S2)  
  [[Paper](https://doi.org/10.1007/978-3-540-75390-2)]  
  Collects edited chapters on rule extraction from support vector machines, covering methods for deriving comprehensible rules from trained SVM models.

- **[Neural-Symbolic Cognitive Reasoning](https://doi.org/10.1007/978-3-540-73246-4)**  
  Artur S. d'Avila Garcez, Luís C. Lamb, Dov M. Gabbay · *Springer Cognitive Technologies* · 2008 · `📄 peer-reviewed` · 249 citations (S2)  
  [[Paper](https://doi.org/10.1007/978-3-540-73246-4)]  
  Presents a book-length treatment of reasoning in neural-symbolic systems, combining connectionist learning with logic for cognitive reasoning and learning.

- **[Perspectives of Neural-Symbolic Integration](https://doi.org/10.1007/978-3-540-73954-8)**  
  Barbara Hammer, Pascal Hitzler (eds.) · *Studies in Computational Intelligence* · 2007 · `📄 peer-reviewed` · 98 citations (S2)  
  [[Paper](https://doi.org/10.1007/978-3-540-73954-8)]  
  Collects edited chapters on neural-symbolic integration, spanning approaches to combining connectionist learning with symbolic knowledge representation and reasoning.

- **[Rule Extraction from Recurrent Neural Networks: A Taxonomy and Review](https://doi.org/10.1162/0899766053630350)**  
  Henrik Jacobsson · *Neural Computation* · 2005 · `📄 peer-reviewed` · 185 citations (S2)  
  [[Paper](https://doi.org/10.1162/0899766053630350)]  
  Reviews methods for extracting finite-state machines and rules from recurrent neural networks, organizing them within a taxonomy of extraction approaches.

- **[Dimensions of Neural-symbolic Integration — A Structured Survey](https://arxiv.org/abs/cs/0511042)**  
  Sebastian Bader, Pascal Hitzler · *We Will Show Them! Essays in Honour of Dov Gabbay* · 2005 · `📄 peer-reviewed` · 161 citations (S2)  
  [[Paper](https://arxiv.org/abs/cs/0511042)]  
  Surveys neural-symbolic integration, covering how connectionist systems handle symbolic knowledge and the logics involved, and classifies systems by their architectures and abilities along several dimensions.

- **[Neural-Symbolic Learning Systems: Foundations and Applications](https://doi.org/10.1007/978-1-4471-0211-3)**  
  Artur S. d'Avila Garcez, Krysia B. Broda, Dov M. Gabbay · *Springer Perspectives in Neural Computing* · 2002 · `📄 peer-reviewed` · 348 citations (S2)  
  [[Paper](https://doi.org/10.1007/978-1-4471-0211-3)]  
  Introduces the CILP approach of translating logic programs into neural networks, alongside knowledge extraction, as a book-length treatment of neural-symbolic learning foundations and applications.

- **[Neuro-fuzzy rule generation: survey in soft computing framework](https://doi.org/10.1109/72.846746)**  
  Sushmita Mitra, Yoichi Hayashi · *IEEE Transactions on Neural Networks* · 2000 · `📄 peer-reviewed` · 790 citations (S2)  
  [[Paper](https://doi.org/10.1109/72.846746)]  
  Surveys fuzzy-rule extraction and generation from neural and neuro-fuzzy models, treating how rule bases are obtained from such networks within a soft computing framework.

- **[Knowledge-Based Neurocomputing](https://doi.org/10.7551/mitpress/4070.001.0001)**  
  Ian Cloete, Jacek M. Zurada (eds.) · *MIT Press* · 2000 · `📄 peer-reviewed` · 74 citations (S2)  
  [[Paper](https://doi.org/10.7551/mitpress/4070.001.0001)]  
  Compiles an edited volume of chapters on knowledge-based neural computing, addressing how knowledge is combined with neural network models.

- **[Using neural networks for data mining](https://doi.org/10.1016/S0167-739X(97)00022-8)**  
  Mark W. Craven, Jude W. Shavlik · *Future Generation Computer Systems* · 1997 · `📄 peer-reviewed` · 302 citations (S2)  
  [[Paper](https://doi.org/10.1016/S0167-739X(97)00022-8)]  
  Surveys approaches that make trained neural networks comprehensible through rule extraction, focusing on the TREPAN-era methods used in data mining.

- **[Combining Symbolic and Neural Learning](https://doi.org/10.1007/BF00993982)**  
  Jude W. Shavlik · *Machine Learning* · 1994 · `📄 peer-reviewed` · 2 citations (S2)  
  [[Paper](https://doi.org/10.1007/BF00993982)]  
  Surveys approaches that combine symbolic and neural learning, giving an overview of how the two paradigms are integrated.

</details>

<a id="weight-space-learning-parameter-generation-and-hypernetworks"></a>

<details>
<summary><b>Weight-space learning, parameter generation and hypernetworks (8)</b></summary>

- **[Position: Weight Space Should Be a First-Class Generative AI Modality](https://arxiv.org/abs/2605.18632)**  
  Zhangyang Wang, Peihao Wang, Kai Wang · *ICML 2026* · 2026-05 · `📄 peer-reviewed` · 8 citations (S2)  
  [[Paper](https://arxiv.org/abs/2605.18632)]  
  Argues that model checkpoints should be treated as a first-class data modality and that generative modeling in weight space should become a core primitive. Organizes existing methods into a five-stage pipeline, surveys practical applications, and clarifies current limits.

- **[Symmetry in Neural Network Parameter Spaces](https://arxiv.org/abs/2506.13018)**  
  Bo Zhao, Robin Walters, Rose Yu · *TMLR* · 2025-06 · `📄 peer-reviewed` · 39 citations (S2)  
  [[Paper](https://arxiv.org/abs/2506.13018)]  
  Surveys symmetries in neural network parameter spaces, meaning transformations that leave the network function unchanged, and how they shape loss landscapes and learning dynamics. Summarizes the literature, links symmetry to learning theory, and identifies gaps.

- **[Where Do We Stand with Implicit Neural Representations? A Technical and Performance Survey](https://arxiv.org/abs/2411.03688)**  
  Amer Essakine et al. · *TMLR 2025* · 2024-11 · `📄 peer-reviewed` · 72 citations (S2)  
  [[Paper](https://arxiv.org/abs/2411.03688)]  
  Reviews implicit neural representation methods, which model data as continuous functions using multilayer perceptrons, under a taxonomy of activation functions, position encoding, combined strategies and network structure optimisation. Includes an experimental comparison across tasks and discusses limitations.

- **[Model Lakes](https://arxiv.org/abs/2403.02327)**  
  Koyena Pal, David Bau, Renée J. Miller · *EDBT 2025* · 2024-03 · `📄 peer-reviewed` · 8 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.02327)]  
  Introduces the concept of model lakes, inspired by data lakes, for finding, differentiating and understanding collections of deep learning models. Formalizes tasks including attribution, versioning, search and benchmarking, and discusses research challenges and applicable data management techniques.

- **[Learning from models beyond fine-tuning](https://arxiv.org/abs/2310.08184)**  
  Hongling Zheng et al. · *Nature Machine Intelligence 7:6–17* · 2023-10 · `📄 peer-reviewed` · 121 citations (S2)  
  [[Paper](https://arxiv.org/abs/2310.08184)]  
  Reviews methods that adapt foundation models through the model interface without access to raw training data, grouped into five areas: model tuning, distillation, reuse, meta learning and model editing. Closes with open issues and future directions.

- **[Implicit Neural Representation in Medical Imaging: A Comparative Survey](https://arxiv.org/abs/2307.16142)**  
  Molaei et al. · *ICCVW 2023* · 2023-07 · `📄 peer-reviewed` · 196 citations (S2)  
  [[Paper](https://arxiv.org/abs/2307.16142)]  
  Surveys implicit neural representation models in medical imaging, covering reconstruction, segmentation, registration, novel view synthesis and compression. Discusses advantages, limitations, data-related challenges and future directions, and compiles cited studies with open-source implementations.

- **[A Brief Review of Hypernetworks in Deep Learning](https://arxiv.org/abs/2306.06955)**  
  Vinod Kumar Chauhan et al. · *Artificial Intelligence Review 57* · 2023-06 · `📄 peer-reviewed` · 215 citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.06955)]  
  Reviews hypernetworks, which generate weights for a target network, and categorizes them by five design criteria: inputs, outputs, variability of inputs and outputs, and architecture. Covers applications across deep learning problem settings and open challenges.

- **[Dynamic Neural Networks: A Survey](https://arxiv.org/abs/2102.04906)**  
  Yizeng Han et al. · *Preprint* · 2021-02 · `📝 preprint` · 1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2102.04906)]  
  Reviews dynamic networks that adapt their structure or parameters to each input, divided into instance-wise, spatial-wise and temporal-wise categories. Covers architecture design, decision-making schemes, optimization techniques, applications and open problems.

</details>

<a id="meta-learning-learned-optimizers-and-fast-weights"></a>

<details>
<summary><b>Meta-learning, learned optimizers and fast weights (14)</b></summary>

- **[Fast weight programming and linear transformers: from machine learning to neurobiology](https://arxiv.org/abs/2508.08435)**  
  Kazuki Irie, Samuel J. Gershman · *TMLR 2025* · 2025-08 · `📄 peer-reviewed` · 8 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.08435)]  
  Reviews Fast Weight Programmers, recurrent networks with matrix-form hidden states whose fast weights are programmed by a trained network, covering technical foundations, computational characteristics, links to transformers and state space models, and synaptic plasticity models in the brain.

- **[Efficient Attention Mechanisms for Large Language Models: A Survey](https://arxiv.org/abs/2507.19595)**  
  Yutao Sun et al. · *Patterns 7, per S2* · 2025-07 · `📄 peer-reviewed` · 33 citations (S2)  
  [[Paper](https://arxiv.org/abs/2507.19595)]  
  Surveys efficient attention for large language models, split into linear attention (kernel approximations, recurrent formulations, fast-weight dynamics) and sparse attention (fixed patterns, block-wise routing, clustering), covering algorithms, hardware considerations, and pretrained models using efficient or hybrid local-global attention designs.

- **[Learning to optimize: A tutorial for continuous and mixed-integer optimization](https://arxiv.org/abs/2405.15251)**  
  Xiaohan Chen, Jialin Liu, Wotao Yin · *Science China Mathematics* · 2024-05 · `📄 peer-reviewed` · 23 citations (S2)  
  [[Paper](https://arxiv.org/abs/2405.15251)]  
  Introduces learning-to-optimize techniques that use machine learning to accelerate optimization algorithms, estimate solutions quickly, or reshape the problem itself. Considers prerequisites for successful application and problem structure, as a guide for practitioners and researchers.

- **[Meta-learning approaches for few-shot learning: A survey of recent advances](https://arxiv.org/abs/2303.07502)**  
  Hassan Gharoun et al. · *Preprint* · 2023-03 · `📝 preprint` · 244 citations (S2)  
  [[Paper](https://arxiv.org/abs/2303.07502)]  
  Surveys meta-learning approaches for few-shot learning after a brief introduction, organizing recent methods into metric-based, memory-based and learning-based families. Discusses current challenges and directions for future research.

- **[Annotated History of Modern AI and Deep Learning](https://arxiv.org/abs/2212.11279)**  
  Jürgen Schmidhuber · *Preprint* · 2022-12 · `📝 preprint` · 53 citations (S2)  
  [[Paper](https://arxiv.org/abs/2212.11279)]  
  Presents a timeline of significant events in the history of neural networks, machine learning, deep learning, AI and mathematics, crediting foundational contributors from the chain rule onward. Frames machine learning as credit assignment and supplements an earlier deep learning survey.

- **[Tutorial on amortized optimization](https://arxiv.org/abs/2202.00665)**  
  Brandon Amos · *Foundations and Trends in Machine Learning* · 2022-02 · `📄 peer-reviewed` · 130 citations (S2)  
  [[Paper](https://arxiv.org/abs/2202.00665)] [[Code](https://github.com/facebookresearch/amortized-optimization-tutorial)] ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/amortized-optimization-tutorial?style=social)  
  Introduces the foundations of amortized optimization, which uses learning to predict solutions to repeated, similar problems. Overviews applications in variational inference, sparse coding, meta-learning, control, reinforcement learning, convex optimization, optimal transport and deep equilibrium networks.

- **[Learning to Optimize: A Primer and A Benchmark](https://arxiv.org/abs/2103.12828)**  
  Tianlong Chen et al. · *JMLR 23:1–59, 2022* · 2021-03 · `📄 peer-reviewed` · 404 citations (S2)  
  [[Paper](https://arxiv.org/abs/2103.12828)]  
  Presents the first comprehensive survey and benchmark of learning to optimize for continuous optimization, setting up taxonomies and categorizing existing works and directions. Benchmarks many approaches on representative problems and releases the Open-L2O software package.

- **[Meta-learning in natural and artificial intelligence](https://arxiv.org/abs/2011.13464)**  
  Jane X. Wang · *Current Opinion in Behavioral Sciences* · 2020-11 · `📄 peer-reviewed` · 170 citations (S2)  
  [[Paper](https://arxiv.org/abs/2011.13464)]  
  Reviews meta-learning across biological and artificial intelligence, recasting research from cognitive science, psychology and neuroscience within a common framework. Discusses recent points of interaction between AI and neuroscience and new directions arising from this perspective.

- **[A Survey of Deep Meta-Learning](https://arxiv.org/abs/2010.03522)**  
  Mike Huisman, Jan N. van Rijn, Aske Plaat · *Artificial Intelligence Review* · 2020-10 · `📄 peer-reviewed` · 442 citations (S2)  
  [[Paper](https://arxiv.org/abs/2010.03522)]  
  Surveys deep meta-learning after laying a theoretical foundation, categorizing key methods as metric-based, model-based or optimization-based techniques. Identifies open challenges such as evaluation on heterogeneous benchmarks and reducing computational cost.

- **[Meta-Learning in Neural Networks: A Survey](https://arxiv.org/abs/2004.05439)**  
  Timothy M. Hospedales et al. · *IEEE TPAMI* · 2020-04 · `📄 peer-reviewed` · 2.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/2004.05439)]  
  Describes the contemporary meta-learning landscape, defining the field and positioning it relative to transfer learning and hyperparameter optimization. Proposes a new taxonomy of methods, surveys applications such as few-shot and reinforcement learning, and discusses challenges.

- **[Generalizing from a Few Examples: A Survey on Few-Shot Learning](https://arxiv.org/abs/1904.05046)**  
  Wang et al. · *ACM Computing Surveys* · 2019-04 · `📄 peer-reviewed` · 2.2k citations (S2)  
  [[Paper](https://arxiv.org/abs/1904.05046)]  
  Surveys few-shot learning from a formal definition, distinguishing it from related problems and arguing the core issue is unreliable empirical risk. Categorizes methods by how prior knowledge is used: data, model or algorithm, and discusses pros, cons and future directions.

- **[Meta-Learning: A Survey](https://arxiv.org/abs/1810.03548)**  
  Joaquin Vanschoren · *Automated Machine Learning* · 2018-10 · `📄 peer-reviewed` · 851 citations (S2)  
  [[Paper](https://arxiv.org/abs/1810.03548)]  
  Provides an overview of meta-learning, the practice of learning from how machine learning approaches perform across many tasks in order to learn new tasks faster. Covers its use in designing pipelines and architectures and replacing hand-engineered algorithms.

- **[Deep Learning in Neural Networks: An Overview](https://arxiv.org/abs/1404.7828)**  
  Jürgen Schmidhuber · *Neural Networks* · 2014-04 · `📄 peer-reviewed` · 18k citations (S2)  
  [[Paper](https://arxiv.org/abs/1404.7828)]  
  Reviews the history of deep learning, distinguishing shallow from deep learners by the depth of their credit assignment paths. Covers supervised learning including the history of backpropagation, unsupervised learning, reinforcement learning, evolutionary computation, and indirect search for short programs encoding large networks.

- **[A Perspective View and Survey of Meta-Learning](https://doi.org/10.1023/A:1019956318069)**  
  Ricardo Vilalta, Youssef Drissi · *Artificial Intelligence Review* · 2002 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://doi.org/10.1023/A:1019956318069)]  
  Surveys meta-learning from a classical perspective that frames the field as dynamic bias selection, and presents an early overview of the area.

</details>

<a id="neuroevolution-and-gradient-free-search"></a>

<details>
<summary><b>Neuroevolution and gradient-free search (17)</b></summary>

- **[Neuroevolution: Harnessing Creativity in AI Agent Design](https://neuroevolutionbook.com)**  
  Sebastian Risi et al. · *MIT Press* · 2025 · `📄 peer-reviewed`  
  [[Paper](https://neuroevolutionbook.com)]  
  Presents a textbook on neuroevolution rather than a survey, including a chapter on indirect encodings spanning developmental, grammatical, and hypernetwork approaches, HyperNEAT, and self-attention viewed as a dynamic indirect encoding.

- **[Bridging Evolutionary Algorithms and Reinforcement Learning: A Comprehensive Survey on Hybrid Algorithms](https://arxiv.org/abs/2401.11963)**  
  Pengyi Li et al. · *IEEE TEVC* · 2024-01 · `📄 peer-reviewed` · 118 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.11963)] [[Code](https://github.com/yeshenpy/awesome-evolutionary-reinforcement-learning)] ![GitHub stars](https://img.shields.io/github/stars/yeshenpy/awesome-evolutionary-reinforcement-learning?style=social)  
  Surveys hybrids of evolutionary algorithms and reinforcement learning in three directions: EA-assisted optimization of RL, RL-assisted optimization of EA, and synergistic optimization, analyzing research branches in each, the problems they address, and open challenges.

- **[Evolutionary Reinforcement Learning: A Survey](https://arxiv.org/abs/2303.04150)**  
  Hui Bai, Ran Cheng, Yaochu Jin · *Intelligent Computing* · 2023-03 · `📄 peer-reviewed` · 117 citations (S2)  
  [[Paper](https://arxiv.org/abs/2303.04150)]  
  Surveys methods integrating evolutionary computation into reinforcement learning, categorized by RL research field: hyperparameter optimization, policy search, exploration, reward shaping, meta-RL, and multi-objective RL, then discusses future directions in efficient methods, benchmarks, and scalable platforms.

- **[Survey on Evolutionary Deep Learning: Principles, Algorithms, Applications and Open Issues](https://arxiv.org/abs/2208.10658)**  
  Nan Li et al. · *ACM Computing Surveys* · 2022-08 · `📄 peer-reviewed` · 145 citations (S2)  
  [[Paper](https://arxiv.org/abs/2208.10658)]  
  Analyzes evolutionary deep learning through an AutoML lens, introducing a taxonomy of what and how to evolve across the pipeline from feature engineering and model generation to deployment, with focus on solution representation and search paradigms.

- **[Lights and Shadows in Evolutionary Deep Learning: Taxonomy, Critical Methodological Analysis, Cases of Study, Learned Lessons, Recommendations and Challenges](https://arxiv.org/abs/2008.03620)**  
  Aritz D. Martinez et al. · *Information Fusion* · 2020-08 · `📄 peer-reviewed` · 33 citations (S2)  
  [[Paper](https://arxiv.org/abs/2008.03620)]  
  Reviews and critically examines bio-inspired optimization combined with deep learning along three axes: a taxonomy with historical perspective, a methodological critique with two case studies and recommendations, and challenges for future research.

- **[A Survey on Evolutionary Neural Architecture Search](https://arxiv.org/abs/2008.10937)**  
  Yuqiao Liu et al. · *IEEE TNNLS* · 2020-08 · `📄 peer-reviewed` · 630 citations (S2)  
  [[Paper](https://arxiv.org/abs/2008.10937)]  
  Reviews over 200 papers on evolutionary computation methods for neural architecture search, organized by core components, discussing their design principles and justifications, and outlining current challenges and future research.

- **[Neuroevolution in Deep Neural Networks: Current Trends and Future Challenges](https://arxiv.org/abs/2006.05415)**  
  Edgar Galván, Peter Mooney · *IEEE Transactions on AI* · 2020-06 · `📄 peer-reviewed` · 183 citations (S2)  
  [[Paper](https://arxiv.org/abs/2006.05415)]  
  Reviews evolutionary algorithms used for architectural configuration and training of deep neural networks, evaluating strengths and limitations, and identifying current issues, challenges, and promising future research directions.

- **[A Primer on Zeroth-Order Optimization in Signal Processing and Machine Learning](https://arxiv.org/abs/2006.06224)**  
  Sijia Liu et al. · *IEEE Signal Processing Magazine* · 2020-06 · `📄 peer-reviewed` · 362 citations (S2)  
  [[Paper](https://arxiv.org/abs/2006.06224)]  
  Reviews zeroth-order optimization, which uses only function evaluations through gradient estimation, descent direction computation, and solution update, covering underlying intuition, optimization principles, convergence analysis advances, and applications such as black-box robustness evaluation, explanation generation, and sensor management.

- **[Evolution strategies for continuous optimization: A survey of the state-of-the-art](https://doi.org/10.1016/j.swevo.2020.100694)**  
  Zhenhua Li et al. · *Swarm and Evolutionary Computation 56:100694* · 2020 · `📄 peer-reviewed` · 89 citations (S2)  
  [[Paper](https://doi.org/10.1016/j.swevo.2020.100694)]  
  Reviews the state of the art in evolution strategies, a family of evolutionary algorithms for optimizing over continuous search spaces, as a survey of methods developed in this area.

- **[Derivative-free optimization methods](https://arxiv.org/abs/1904.11585)**  
  Jeffrey Larson, Matt Menickelly, Stefan M. Wild · *Acta Numerica* · 2019-04 · `📄 peer-reviewed` · 139 citations (S2)  
  [[Paper](https://arxiv.org/abs/1904.11585)]  
  Reviews derivative-free, or zeroth-order, optimization for black-box objectives, categorizing methods by assumed properties of the function and method features: deterministic methods, randomized methods, structured objectives, stochastic oracles, and constraint handling.

- **[Designing neural networks through neuroevolution](https://doi.org/10.1038/s42256-018-0006-z)**  
  Kenneth O. Stanley et al. · *Nature Machine Intelligence 1:24–35* · 2019 · `📄 peer-reviewed` · 597 citations (CR)  
  [[Paper](https://doi.org/10.1038/s42256-018-0006-z)]  
  Surveys neuroevolution at deep-learning scale, covering evolution strategies and genetic algorithms for weights, HyperNEAT and CPPN encodings, novelty search, and open-endedness.

- **[The CMA Evolution Strategy: A Tutorial](https://arxiv.org/abs/1604.00772)**  
  Nikolaus Hansen · *Preprint* · 2016-04 · `📝 preprint` · 1.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/1604.00772)]  
  Introduces CMA-ES, a stochastic method for real-parameter optimization of non-linear, non-convex functions, motivating and deriving the algorithm from intuitive concepts and from requirements of continuous-domain search.

- **[Neuroevolution in Games: State of the Art and Open Challenges](https://arxiv.org/abs/1410.7326)**  
  Sebastian Risi, Julian Togelius · *IEEE TCIAIG* · 2014-10 · `📄 peer-reviewed` · 152 citations (S2)  
  [[Paper](https://arxiv.org/abs/1410.7326)]  
  Surveys neuroevolution applied to games, analysing work along five axes: the role neuroevolution plays in a game, network types, how networks are evolved, how fitness is determined, and input types, plus open challenges.

- **[Neuroevolution: from architectures to learning](https://doi.org/10.1007/s12065-007-0002-4)**  
  Dario Floreano, Peter Dürr, Claudio Mattiussi · *Evolutionary Intelligence 1:47–62* · 2008 · `📄 peer-reviewed` · 775 citations (S2)  
  [[Paper](https://doi.org/10.1007/s12065-007-0002-4)]  
  Reviews neuroevolution from evolving architectures to evolving learning, contrasting direct and developmental encodings and covering the evolution of plasticity rules.

- **[A Taxonomy for Artificial Embryogeny](https://doi.org/10.1162/106454603322221487)**  
  Kenneth O. Stanley, Risto Miikkulainen · *Artificial Life* · 2003 · `📄 peer-reviewed` · 511 citations (S2)  
  [[Paper](https://doi.org/10.1162/106454603322221487)]  
  Organizes indirect and developmental encodings into a taxonomy with five dimensions, providing a framework for classifying and comparing approaches that grow solutions rather than specifying them directly.

- **[Evolution strategies – A comprehensive introduction](https://doi.org/10.1023/A:1015059928466)**  
  Hans-Georg Beyer, Hans-Paul Schwefel · *Natural Computing* · 2002 · `📄 peer-reviewed` · 2.9k citations (S2)  
  [[Paper](https://doi.org/10.1023/A:1015059928466)]  
  Introduces evolution strategies, providing a comprehensive introductory overview of this family of evolutionary optimization algorithms and serving as a general entry point to the topic.

- **[Combinations of genetic algorithms and neural networks: a survey of the state of the art](https://doi.org/10.1109/COGANN.1992.273950)**  
  J. David Schaffer, L. Darrell Whitley, Larry J. Eshelman · *COGANN-92 workshop* · 1992 · `📄 peer-reviewed` · 647 citations (S2)  
  [[Paper](https://doi.org/10.1109/COGANN.1992.273950)]  
  Reviews early work in which genetic algorithms set neural network weights, architectures, and learning parameters, giving a state-of-the-art overview of the combination.

</details>

<a id="pruning-and-compression"></a>

<details>
<summary><b>Pruning and compression (20)</b></summary>

- **[A Survey of Low-bit Large Language Models: Basics, Systems, and Algorithms](https://arxiv.org/abs/2409.16694)**  
  Ruihao Gong et al. · *Preprint* · 2024-09 · `📝 preprint` · 50 citations (S2)  
  [[Paper](https://arxiv.org/abs/2409.16694)]  
  Surveys low-bit quantization for large language models from basic, system and algorithm perspectives: data formats and concepts, frameworks across hardware platforms, and techniques and toolkits for low-bit training and inference.

- **[A Survey on Efficient Inference for Large Language Models](https://arxiv.org/abs/2404.14294)**  
  Zixuan Zhou et al. · *Preprint* · 2024-04 · `📝 preprint` · 280 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.14294)]  
  Surveys efficient LLM inference, analyzing causes of inefficiency such as model size, quadratic attention and autoregressive decoding, and organizing the literature into data-level, model-level and system-level optimization, with comparative experiments on representative methods.

- **[A Survey of Lottery Ticket Hypothesis](https://arxiv.org/abs/2403.04861)**  
  Bohan Liu et al. · *Preprint* · 2024-03 · `📝 preprint` · 33 citations (S2)  
  [[Paper](https://arxiv.org/abs/2403.04861)]  
  Examines research on the Lottery Ticket Hypothesis, the claim that dense networks contain sparse winning subnetworks, from several perspectives, discusses issues in existing work such as efficiency and scalability, and lists directions for further exploration.

- **[Model Compression and Efficient Inference for Large Language Models: A Survey](https://arxiv.org/abs/2402.09748)**  
  Wenxiao Wang et al. · *Preprint* · 2024-02 · `📝 preprint` · 113 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.09748)]  
  Investigates compression and efficient inference for large language models from an algorithmic view, categorizing methods into quantization, pruning, distillation, compact architecture design and dynamic networks, distinguishing medium from large models, and introducing inference frameworks.

- **[A Survey on Transformer Compression](https://arxiv.org/abs/2402.05964)**  
  Yehui Tang et al. · *Preprint* · 2024-02 · `📝 preprint` · 93 citations (S2)  
  [[Paper](https://arxiv.org/abs/2402.05964)]  
  Reviews compression methods for Transformer-based language and vision models, categorized into pruning, quantization, knowledge distillation and efficient architecture design such as Mamba, RetNet and RWKV, and examines relations among the methods.

- **[A Comprehensive Survey of Compression Algorithms for Language Models](https://arxiv.org/abs/2401.15347)**  
  Seungcheol Park et al. · *ACM Computing Surveys* · 2024-01 · `📄 peer-reviewed` · 25 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.15347)]  
  Surveys language-model compression algorithms spanning pruning, quantization, knowledge distillation, low-rank approximation, parameter sharing and efficient architecture design, summarizing overall trends, analyzing representative algorithms in depth, and proposing future research topics.

- **[Efficient Large Language Models: A Survey](https://arxiv.org/abs/2312.03863)**  
  Zhongwei Wan et al. · *Preprint* · 2023-12 · `📝 preprint` · 276 citations (S2)  
  [[Paper](https://arxiv.org/abs/2312.03863)]  
  Reviews efficient large language model research through a taxonomy of three categories: model-centric, data-centric and framework-centric approaches. Links to a maintained repository that organizes the featured papers.

- **[A Survey on Deep Neural Network Pruning-Taxonomy, Comparison, Analysis, and Recommendations](https://arxiv.org/abs/2308.06767)**  
  Hongrong Cheng, Miao Zhang, Javen Qinfeng Shi · *IEEE TPAMI* · 2023-08 · `📄 peer-reviewed` · 626 citations (S2)  
  [[Paper](https://arxiv.org/abs/2308.06767)] [[Code](https://github.com/hrcheng1066/awesome-pruning)] ![GitHub stars](https://img.shields.io/github/stars/hrcheng1066/awesome-pruning?style=social)  
  Reviews pruning in a four-part taxonomy: universal or specific speedup, when to prune, how to prune, and fusion with other compression; compares eight pairs of contrast settings and covers LLM and multimodal model pruning.

- **[A Survey on Model Compression for Large Language Models](https://arxiv.org/abs/2308.07633)**  
  Xunyu Zhu et al. · *TACL* · 2023-08 · `📄 peer-reviewed` · 554 citations (S2)  
  [[Paper](https://arxiv.org/abs/2308.07633)]  
  Surveys model compression techniques for large language models, covering quantization, pruning and knowledge distillation, along with benchmarking strategies and evaluation metrics for assessing compressed models.

- **[Structured Pruning for Deep Convolutional Neural Networks: A survey](https://arxiv.org/abs/2303.00566)**  
  Yang He, Lingao Xiao · *IEEE TPAMI* · 2023-03 · `📄 peer-reviewed` · 447 citations (S2)  
  [[Paper](https://arxiv.org/abs/2303.00566)] [[Code](https://github.com/he-y/awesome-pruning)] ![GitHub stars](https://img.shields.io/github/stars/he-y/awesome-pruning?style=social)  
  Surveys structured pruning of deep convolutional networks, comparing techniques by filter ranking, regularization, dynamic execution, neural architecture search, the lottery ticket hypothesis, and applications, while contrasting them with unstructured pruning and outlining research opportunities.

- **[A Survey on Model Compression and Acceleration for Pretrained Language Models](https://arxiv.org/abs/2202.07105)**  
  Canwen Xu, Julian McAuley · *AAAI 2023* · 2022-02 · `📄 peer-reviewed` · 104 citations (S2)  
  [[Paper](https://arxiv.org/abs/2202.07105)]  
  Reviews compression and acceleration of Transformer-based pretrained language models, focusing on the inference stage and covering benchmarks, metrics and methodology within the broader context of efficient NLP.

- **[A Survey of Quantization Methods for Efficient Neural Network Inference](https://arxiv.org/abs/2103.13630)**  
  Amir Gholami et al. · *Low-Power Computer Vision* · 2021-03 · `📄 peer-reviewed` · 1.8k citations (S2)  
  [[Paper](https://arxiv.org/abs/2103.13630)]  
  Surveys approaches to quantizing numerical values in deep neural network computations, covering the advantages and disadvantages of current methods and presenting a snapshot of this active research area for efficient inference.

- **[Sparsity in Deep Learning: Pruning and growth for efficient inference and training in neural networks](https://arxiv.org/abs/2102.00554)**  
  Torsten Hoefler et al. · *JMLR 22:1–124* · 2021-02 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2102.00554)]  
  Surveys sparsity in deep learning and provides a tutorial on sparsification for inference and training, distilling more than 300 papers on removing and adding network elements, training strategies, and exploiting sparsity on hardware, plus open problems.

- **[Pruning and Quantization for Deep Neural Network Acceleration: A Survey](https://arxiv.org/abs/2101.09671)**  
  Tailin Liang et al. · *Neurocomputing* · 2021-01 · `📄 peer-reviewed` · 1.1k citations (S2)  
  [[Paper](https://arxiv.org/abs/2101.09671)]  
  Surveys pruning and quantization for accelerating deep networks, separating static from dynamic pruning and comparing element-, channel-, shape-, filter-, layer- and network-wise granularities. Covers quantization to 8-bit and lower, including binary networks, and offers practical guidance.

- **[A Survey on Deep Neural Network Compression: Challenges, Overview, and Solutions](https://arxiv.org/abs/2010.03954)**  
  Rahul Mishra, Hari Prabhat Gupta, Tanima Dutta · *Preprint* · 2020-10 · `📝 preprint` · 112 citations (S2)  
  [[Paper](https://arxiv.org/abs/2010.03954)]  
  Reviews DNN compression literature aimed at reducing storage and computation for resource-constrained IoT devices, dividing approaches into network pruning, sparse representation, bit precision, knowledge distillation and miscellaneous categories, with challenges per category and future directions.

- **[An Overview of Neural Network Compression](https://arxiv.org/abs/2006.03669)**  
  James O'Neill · *Preprint* · 2020-06 · `📝 preprint` · 126 citations (S2)  
  [[Paper](https://arxiv.org/abs/2006.03669)]  
  Reviews older and current compression techniques for deep networks, including pruning, quantization, tensor decomposition, knowledge distillation and their combinations, mostly in the context of recurrent, convolutional and self-attention architectures.

- **[Knowledge Distillation: A Survey](https://arxiv.org/abs/2006.05525)**  
  Jianping Gou et al. · *IJCV* · 2020-06 · `📄 peer-reviewed` · 4.9k citations (S2)  
  [[Paper](https://arxiv.org/abs/2006.05525)]  
  Surveys knowledge distillation, in which a small student model learns from a large teacher, organized by knowledge categories, training schemes, teacher-student architectures, distillation algorithms, performance comparison and applications, plus open challenges and future directions.

- **[What is the State of Neural Network Pruning?](https://arxiv.org/abs/2003.03033)**  
  Davis Blalock et al. · *MLSys 2020* · 2020-03 · `📄 peer-reviewed` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/2003.03033)]  
  Presents a meta-analysis of pruning literature, aggregating results across 81 papers and controlled pruning of hundreds of models, finding a lack of standardized benchmarks and metrics, and introducing ShrinkBench, an open-source evaluation framework.

- **[Model Compression and Hardware Acceleration for Neural Networks: A Comprehensive Survey](https://doi.org/10.1109/JPROC.2020.2976475)**  
  Lei Deng et al. · *Proceedings of the IEEE* · 2020 · `📄 peer-reviewed` · 1k citations (S2)  
  [[Paper](https://doi.org/10.1109/JPROC.2020.2976475)]  
  Surveys techniques for compressing neural networks and the hardware used to accelerate them, treating algorithmic model compression and hardware acceleration as the two main areas of coverage.

- **[A Survey of Model Compression and Acceleration for Deep Neural Networks](https://arxiv.org/abs/1710.09282)**  
  Yu Cheng et al. · *Preprint* · 2017-10 · `📝 preprint` · 1.3k citations (S2)  
  [[Paper](https://arxiv.org/abs/1710.09282)]  
  Reviews techniques for compacting and accelerating DNN models in four categories: parameter pruning and quantization, low-rank factorization, transferred or compact convolutional filters, and knowledge distillation, analyzing each, with evaluation metrics, datasets, benchmark efforts, and future challenges.

</details>

<a id="backdoors-and-weight-level-attacks"></a>

<details>
<summary><b>Backdoors and weight-level attacks (30)</b></summary>

- **[Open Technical Problems in Open-Weight AI Model Risk Management](https://arxiv.org/abs/2608.07514)**  
  Stephen Casper et al. · *TMLR 2026* · 2026-08 · `📄 peer-reviewed` · 21 citations (S2)  
  [[Paper](https://arxiv.org/abs/2608.07514)]  
  Presents 16 open technical challenges for open-weight model safety across training data, training algorithms, evaluations, deployment and ecosystem monitoring, arguing that openness about research and evaluations is key.

- **[Rethinking Reasoning: A Survey on Reasoning-based Backdoors in LLMs](https://arxiv.org/abs/2510.07697)**  
  Man Hu et al. · *Findings of ACL 2026* · 2025-10 · `📄 peer-reviewed` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.07697)]  
  Reviews reasoning-based backdoor attacks in LLMs, proposing a taxonomy that groups them into associative, passive and active attacks, and covers defense strategies, current challenges and future research directions.

- **[Backdoor Attacks and Defenses in Computer Vision Domain: A Survey](https://arxiv.org/abs/2509.07504)**  
  Bilal Hussain Abbasi et al. · *Preprint* · 2025-09 · `📝 preprint` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2509.07504)]  
  Reviews computer-vision backdoor attacks and defenses using a multi-dimensional taxonomy by injection stage, trigger type, labeling strategy, representation stage and target task, and discusses where defenses succeed or fail and gaps such as supply-chain and hardware threats.

- **[Architectural Backdoors in Deep Learning: A Survey of Vulnerabilities, Detection, and Defense](https://arxiv.org/abs/2507.12919)**  
  Victoria Childress, Josh Collyer, Jodie Knapp · *Preprint* · 2025-07 · `📝 preprint` · 4 citations (S2)  
  [[Paper](https://arxiv.org/abs/2507.12919)]  
  Consolidates research on architectural backdoors embedded in a model's computational graph, spanning compiler-level manipulations, tainted AutoML pipelines and supply-chain vulnerabilities, and assesses detection and defense strategies such as static graph inspection, dynamic fuzzing and partial formal verification.

- **[A Comprehensive Survey in LLM(-Agent) Full Stack Safety: Data, Training and Deployment](https://arxiv.org/abs/2504.15585)**  
  Kun Wang et al. · *Preprint* · 2025-04 · `📝 preprint` · 145 citations (S2)  
  [[Paper](https://arxiv.org/abs/2504.15585)]  
  Surveys LLM and agent safety across the full lifecycle of data preparation, pre-training, post-training, deployment and commercialization, drawing on over 800 papers to organize security issues holistically.

- **[Data Poisoning in Deep Learning: A Survey](https://arxiv.org/abs/2503.22759)**  
  Pinlong Zhao et al. · *Preprint* · 2025-03 · `📝 preprint` · 38 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.22759)]  
  Reviews data poisoning attacks in deep learning, categorizing them from multiple perspectives, extending the discussion to poisoning of large language models, and outlining open challenges and research directions.

- **[A Survey on Backdoor Threats in Large Language Models (LLMs): Attacks, Defenses, and Evaluations](https://arxiv.org/abs/2502.05224)**  
  Yihe Zhou et al. · *Transactions on Artificial Intelligence 2025* · 2025-02 · `📄 peer-reviewed` · 41 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.05224)]  
  Surveys backdoor threats to large language models, adapting a general machine-learning attack taxonomy to training-time white-box backdoor attacks, and covers corresponding defense methods as a guideline for future research.

- **[Safety at Scale: A Comprehensive Survey of Large Model and Agent Safety](https://arxiv.org/abs/2502.05206)**  
  Xingjun Ma et al. · *Preprint* · 2025-02 · `📝 preprint` · 82 citations (S2)  
  [[Paper](https://arxiv.org/abs/2502.05206)] [[Code](https://github.com/xingjunm/awesome-large-model-safety)] ![GitHub stars](https://img.shields.io/github/stars/xingjunm/awesome-large-model-safety?style=social)  
  Reviews safety research on vision foundation, language, vision-language and diffusion models and model-powered agents, with a taxonomy of threats from adversarial and backdoor attacks to jailbreaks and extraction, plus defenses, benchmarks and open challenges.

- **[On Evaluating the Durability of Safeguards for Open-Weight LLMs](https://arxiv.org/abs/2412.07097)**  
  Xiangyu Qi et al. · *venue unverified* · 2024-12 · `📄 peer-reviewed` · 68 citations (S2)  
  [[Paper](https://arxiv.org/abs/2412.07097)]  
  Argues that evaluating durable safeguards for open-weight LLMs against adversarial fine-tuning is difficult, using case studies to show evaluation pitfalls and urging claims limited to well-defined, rigorously examined threat models.

- **[Harmful Fine-tuning Attacks and Defenses for Large Language Models: A Survey](https://arxiv.org/abs/2409.18169)**  
  Tiansheng Huang et al. · *ACM Computing Surveys 2026* · 2024-09 · `📄 peer-reviewed` · 107 citations (S2)  
  [[Paper](https://arxiv.org/abs/2409.18169)] [[Code](https://github.com/git-disl/awesome_llm-harmful-fine-tuning-papers)] ![GitHub stars](https://img.shields.io/github/stars/git-disl/awesome_llm-harmful-fine-tuning-papers?style=social)  
  Reviews harmful fine-tuning attacks and defenses for LLMs, formulating the threat model and organizing the literature by attack setting, defense design and evaluation methodology, with a curated companion paper list.

- **[A Survey of Trojan Attacks and Defenses to Deep Neural Networks](https://arxiv.org/abs/2408.08920)**  
  Lingxin Jin et al. · *Preprint* · 2024-08 · `📝 preprint` · 7 citations (S2)  
  [[Paper](https://arxiv.org/abs/2408.08920)]  
  Surveys Trojan attacks on deep networks and countermeasures, tracing the concept from traditional Trojans to neural network Trojans, comparing attack and defense strategies, and assessing the feasibility of such attacks in real-world scenarios.

- **[A Survey on Failure Analysis and Fault Injection in AI Systems](https://arxiv.org/abs/2407.00125)**  
  Guangba Yu et al. · *ACM TOSEM 2025* · 2024-07 · `📄 peer-reviewed` · 42 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.00125)]  
  Surveys failure analysis and fault injection approaches across six layers of AI systems, analyzing 160 papers and repositories to build a taxonomy of failures and assess what faults injection tools can simulate.

- **[Open Problems in Technical AI Governance](https://arxiv.org/abs/2407.14981)**  
  Anka Reuel et al. · *TMLR 2025* · 2024-07 · `📄 peer-reviewed` · 94 citations (S2)  
  [[Paper](https://arxiv.org/abs/2407.14981)]  
  Introduces technical AI governance and presents a taxonomy and incomplete catalog of its open problems, as a resource for technical researchers and funders seeking to contribute to AI governance.

- **[A Survey of Recent Backdoor Attacks and Defenses in Large Language Models](https://arxiv.org/abs/2406.06852)**  
  Shuai Zhao et al. · *TMLR* · 2024-06 · `📄 peer-reviewed` · 59 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.06852)]  
  Surveys backdoor attacks and defenses in large language models from a fine-tuning perspective, classifying attacks into full-parameter fine-tuning, parameter-efficient fine-tuning and no fine-tuning, and discussing future directions such as attacks without fine-tuning and more covert algorithms.

- **[Unique Security and Privacy Threats of Large Language Models: A Comprehensive Survey](https://arxiv.org/abs/2406.07973)**  
  Shang Wang et al. · *ACM Computing Surveys 2025* · 2024-06 · `📄 peer-reviewed` · 79 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.07973)]  
  Surveys privacy and security threats unique to large language models across four scenarios: pre-training, fine-tuning, deployment and LLM-based agents, and analyzes potential countermeasures for each scenario.

- **[Backdoor Attacks and Countermeasures in Natural Language Processing Models: A Comprehensive Security Review](https://arxiv.org/abs/2309.06055)**  
  Pengzhou Cheng et al. · *IEEE TNNLS 2025* · 2023-09 · `📄 peer-reviewed` · 76 citations (S2)  
  [[Paper](https://arxiv.org/abs/2309.06055)]  
  Reviews backdoor attacks and countermeasures for language models, organizing attacks into four categories by attacker capability and affected stage, and countermeasures into sample inspection and model inspection, with benchmark datasets and comparative evaluations.

- **[A Comprehensive Overview of Backdoor Attacks in Large Language Models within Communication Networks](https://arxiv.org/abs/2308.14367)**  
  Haomiao Yang et al. · *IEEE Network 2024* · 2023-08 · `📄 peer-reviewed` · 90 citations (S2)  
  [[Paper](https://arxiv.org/abs/2308.14367)]  
  Surveys backdoor attacks on large language models in communication networks, proposing a taxonomy of input-triggered, prompt-triggered, instruction-triggered and demonstration-triggered attacks, and analyzes benchmark datasets and open challenges.

- **[Attacks in Adversarial Machine Learning: A Systematic Survey from the Life-cycle Perspective](https://arxiv.org/abs/2302.09457)**  
  Baoyuan Wu et al. · *International Journal of Computer Vision 2026* · 2023-02 · `📄 peer-reviewed` · 40 citations (S2)  
  [[Paper](https://arxiv.org/abs/2302.09457)]  
  Reviews adversarial machine learning attacks from a life-cycle perspective, proposing a unified mathematical framework and taxonomy covering backdoor attacks, weight attacks and adversarial attacks, and clarifying connections and differences among these paradigms.

- **[Backdoor Learning for NLP: Recent Advances, Challenges, and Future Research Directions](https://arxiv.org/abs/2302.06801)**  
  Marwan Omar · *Preprint* · 2023-02 · `📝 preprint` · 20 citations (S2)  
  [[Paper](https://arxiv.org/abs/2302.06801)]  
  Surveys backdoor learning for NLP, covering attack techniques, applications, defenses and mitigation methods, plus evaluation metrics, benchmark datasets, threat models and open challenges, with a continually updated companion paper list.

- **[A Survey of Bit-Flip Attacks on Deep Neural Network and Corresponding Defense Methods](https://doi.org/10.3390/electronics12040853)**  
  Qian et al. · *Electronics 12:853* · 2023 · `📄 peer-reviewed` · 49 citations (S2)  
  [[Paper](https://doi.org/10.3390/electronics12040853)]  
  Surveys bit-flip attacks on deep neural networks and corresponding defense methods, covering fault-injection techniques such as RowHammer, clock glitching and laser injection.

- **[A Survey on Backdoor Attack and Defense in Natural Language Processing](https://arxiv.org/abs/2211.11958)**  
  Xuan Sheng et al. · *IEEE QRS 2022* · 2022-11 · `📄 peer-reviewed` · 32 citations (S2)  
  [[Paper](https://arxiv.org/abs/2211.11958)]  
  Reviews backdoor attacks and defenses in natural language processing, where attackers manipulate training to inject triggers, and summarizes benchmark datasets and open issues for building systems that resist such attacks.

- **[A Survey of Neural Trojan Attacks and Defenses in Deep Learning](https://arxiv.org/abs/2202.07183)**  
  Jie Wang, Ghulam Mubashar Hassan, Naveed Akhtar · *Preprint* · 2022-02 · `📝 preprint` · 31 citations (S2)  
  [[Paper](https://arxiv.org/abs/2202.07183)]  
  Reviews techniques for devising Trojan attacks on deep learning and their defenses, organizing recent literature systematically and explaining key concepts with minimal assumed background, including risks from outsourced training or data annotation.

- **[An Overview of Backdoor Attacks Against Deep Neural Networks and Possible Defences](https://arxiv.org/abs/2111.08429)**  
  Wei Guo, Benedetta Tondi, Mauro Barni · *IEEE Open Journal of Signal Processing 2022* · 2021-11 · `📄 peer-reviewed` · 117 citations (S2)  
  [[Paper](https://arxiv.org/abs/2111.08429)]  
  Reviews published work on training-time backdoor attacks against deep networks and their defenses, classifying them by the attacker's control over training and the defender's ability to verify training data integrity and monitor the network.

- **[Exploiting Vulnerabilities in Deep Neural Networks: Adversarial and Fault-Injection Attacks](https://arxiv.org/abs/2105.03251)**  
  Faiq Khalid, Muhammad Abdullah Hanif, Muhammad Shafique · *Preprint* · 2021-05 · `📝 preprint` · 12 citations (S2)  
  [[Paper](https://arxiv.org/abs/2105.03251)]  
  Overviews vulnerabilities of deep neural networks in cyber-physical systems, covering adversarial and fault-injection attacks, challenges in practical implementation, and prospective approaches toward robust, resilient DNN-based systems.

- **[Security of Neural Networks from Hardware Perspective: A Survey and Beyond](https://doi.org/10.1145/3394885.3431639)**  
  Qian Xu, Md Tanvir Arafin, Gang Qu · *ASP-DAC 2021* · 2021 · `📄 peer-reviewed` · 49 citations (S2)  
  [[Paper](https://doi.org/10.1145/3394885.3431639)]  
  Surveys hardware-level security threats to deep neural networks, including fault injection, and discusses directions beyond the surveyed work.

- **[Dataset Security for Machine Learning: Data Poisoning, Backdoor Attacks, and Defenses](https://arxiv.org/abs/2012.10544)**  
  Micah Goldblum et al. · *IEEE TPAMI 2023* · 2020-12 · `📄 peer-reviewed` · 445 citations (S2)  
  [[Paper](https://arxiv.org/abs/2012.10544)]  
  Categorizes dataset vulnerabilities and exploits in machine learning, covering poisoning and backdoor threat models, defenses and open problems, and develops a unified taxonomy of the threat models and the relationships among them.

- **[Artificial Neural Networks and Fault Injection Attacks](https://arxiv.org/abs/2008.07072)**  
  Shahin Tajik, Fatemeh Ganji · *LNCS book chapter 2022* · 2020-08 · `📄 peer-reviewed` · 13 citations (S2)  
  [[Paper](https://arxiv.org/abs/2008.07072)]  
  Examines security assessment of neural network accelerators under fault injection attacks, comparing their assets with those of cryptographic systems to define threat models, and explores fault attacks mounted on such platforms.

- **[Backdoor Learning: A Survey](https://arxiv.org/abs/2007.08745)**  
  Yiming Li et al. · *IEEE TNNLS* · 2020-07 · `📄 peer-reviewed` · 909 citations (S2)  
  [[Paper](https://arxiv.org/abs/2007.08745)]  
  Surveys backdoor attacks and defenses in deep learning, categorizing existing work, offering a unified framework for analyzing poisoning-based attacks, relating backdoors to adversarial attacks and data poisoning, and summarizing benchmark datasets.

- **[Backdoor Attacks and Countermeasures on Deep Learning: A Comprehensive Review](https://arxiv.org/abs/2007.10760)**  
  Yansong Gao et al. · *Preprint* · 2020-07 · `📝 preprint` · 305 citations (S2)  
  [[Paper](https://arxiv.org/abs/2007.10760)]  
  Organizes backdoor attacks into six categories by attacker capability and pipeline stage and defenses into four classes, comparing their strengths and weaknesses and covering beneficial uses such as intellectual property protection, honeypots and data deletion verification.

- **[A Survey on Impact of Transient Faults on BNN Inference Accelerators](https://arxiv.org/abs/2004.05915)**  
  Navid Khoshavi, Connor Broyles, Yu Bi · *Preprint* · 2020-04 · `📝 preprint` · 9 citations (S2)  
  [[Paper](https://arxiv.org/abs/2004.05915)]  
  Examines the impact of soft errors on binarized neural network inference accelerators, using fault injection on image classifiers trained on CIFAR-10 and MNIST to show drastic accuracy drops.

</details>

<a id="llms-as-optimizers-and-self-improving-agents"></a>

<details>
<summary><b>LLMs as optimizers and self-improving agents (32)</b></summary>

- **[Weights or Skills? A Survey of Robot-Learning Techniques: from Action-Predicting Weights to Robots that Write their Own Skills](https://arxiv.org/abs/2608.01851)**  
  Gaytri Jena et al. · *arXiv* · 2026-08 · `📝 preprint` · 1 citations (S2)  
  [[Paper](https://arxiv.org/abs/2608.01851)]  
  Organizes robot learning by whether competence lives in frozen policy weights (VLA models) or in executable skills that agents write and refine as code. It ranks code-as-policy methods by degree of self-improvement across 77 systems and notes that only the code sense of skill improves without gradient updates.

- **[Self-Improvements in Modern Agentic Systems: A Survey](https://arxiv.org/abs/2607.13104)**  
  Zhe Ren et al. · *Preprint* · 2026-07 · `📝 preprint` · 24 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.13104)] [[Code](https://github.com/selfimproving-agent/awesome-Self-Improving-Agents)] ![GitHub stars](https://img.shields.io/github/stars/selfimproving-agent/awesome-Self-Improving-Agents?style=social)  
  Frames modern self-improving agents as a foundation model coupled with a scaffold of prompts, memory, tools and control logic, formalizes self-improvement as a self-induced update operator, and organizes prior work by update target and driving signal.

- **[Recursive Self-Improvement in AI: From Bounded Self-Refinement to Autonomous Research Loops](https://arxiv.org/abs/2607.07663)**  
  Mingguang Chen, Licheng Wang, Bo Qu · *Preprint* · 2026-07 · `📝 preprint` · 49 citations (S2)  
  [[Paper](https://arxiv.org/abs/2607.07663)]  
  Surveys 1,250 arXiv papers from 2024–2026 along two axes: what the system improves and the degree of loop closure, separating bounded self-refinement from open-ended recursive self-improvement and ordering evaluator signals into a verification hierarchy.

- **[Large Language Models as Optimizers: A Survey of Direct vs. Tool-Augmented Approaches and Their Performance Frontiers](https://arxiv.org/abs/2606.15577)**  
  Roko Peran et al. · *MIPRO 2026* · 2026-06 · `📄 peer-reviewed` · 3 citations (S2)  
  [[Paper](https://arxiv.org/abs/2606.15577)]  
  Surveys LLMs used as optimizers across three paradigms: direct optimization via iterative prompting, tool-augmented optimization that orchestrates external solvers, and tool-creating optimization that discovers reusable algorithms. Describes benchmark-based performance frontiers and argues for trade-offs between direct and tool-augmented approaches.

- **[Safety in Self-Evolving LLM Agent Systems: Threats, Amplification, and Case Studies](https://arxiv.org/abs/2606.23075)**  
  Ruixiao Lin et al. · *Preprint* · 2026-06 · `📝 preprint` · 12 citations (S2)  
  [[Paper](https://arxiv.org/abs/2606.23075)]  
  Analyzes security and privacy threats in self-evolving LLM agent systems using a matrix of five functional modules by five lifecycle stages, identifying seven amplification effects and comparing two open-source frameworks in case studies.

- **[Position: Agentic Evolution is the Path to Evolving LLMs](https://arxiv.org/abs/2602.00359)**  
  Minhua Lin et al. · *Preprint* · 2026-02 · `📝 preprint` · 19 citations (S2)  
  [[Paper](https://arxiv.org/abs/2602.00359)] [[Code](https://github.com/A-EVO-Lab/A-EVOLVE)] ![GitHub stars](https://img.shields.io/github/stars/A-EVO-Lab/A-EVOLVE?style=social)  
  Argues that agentic evolution, in which an autonomous evolver agent drives deployment-time adaptation, is the future of LLM adaptation, introduces the A-Evolve framework, and proposes an evolution-scaling hypothesis tying adaptation capacity to evolution compute.

- **[A Comprehensive Survey on LLM-Guided Evolutionary Search](https://doi.org/10.20944/preprints202610.1122.v1)**  
  Dongbin Zhao et al. · *Preprint* · 2026 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202610.1122.v1)]  
  Surveys LLM-guided evolutionary search, exemplified by AlphaEvolve, and presents itself as the first survey dedicated to this research direction.

- **[Recursive Self-Improvement in AI: A Survey](https://doi.org/10.20944/preprints202609.2680.v1)**  
  Hao Wu et al. · *Preprint* · 2026 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202609.2680.v1)]  
  Surveys recursive self-improvement in AI, contrasting approaches that automate the design of AI infrastructure with those that repair existing systems.

- **[AI4AI Survey: From Long-Horizon Agents to Recursive Self-Improvement—Definitions, Reliable Horizons, and Open Problems](https://doi.org/10.20944/preprints202608.2108.v1)**  
  Kai Wu et al. · *Preprint* · 2026 · `📝 preprint`  
  [[Paper](https://doi.org/10.20944/preprints202608.2108.v1)]  
  Surveys the progression from long-horizon agents to recursive self-improvement, covering definitions, reliable horizons and open problems, with a section on self-modifying systems and a thesis about a composition gap.

- **[A Survey of AI Scientists](https://arxiv.org/abs/2510.23045)**  
  Guiyao Tie, Pan Zhou, Lichao Sun · *Preprint* · 2025-10 · `📝 preprint` · 10 citations (S2)  
  [[Paper](https://arxiv.org/abs/2510.23045)]  
  Surveys AI scientist systems through a six-stage framework spanning literature review, idea generation, experimental preparation, experimental execution, scientific writing and paper generation, and traces the field's evolution from foundational modules to closed-loop systems and current scalability work.

- **[A Systematic Survey on Large Language Models for Evolutionary Optimization: From Modeling to Solving](https://arxiv.org/abs/2509.08269)**  
  Yisong Zhang et al. · *IEEE Computational Intelligence Magazine 2026* · 2025-09 · `📄 peer-reviewed` · 19 citations (S2)  
  [[Paper](https://arxiv.org/abs/2509.08269)]  
  Reviews large language models for evolutionary optimization through a workflow of optimization modeling and optimization solving, splitting solving into stand-alone optimizers, embedded low-level components, and high-level managers for algorithm selection and generation, plus benchmarks and applications.

- **[Large Language Model-based Data Science Agent: A Survey](https://arxiv.org/abs/2508.02744)**  
  Ke Chen et al. · *TMLR 2026* · 2025-08 · `📄 peer-reviewed` · 30 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.02744)]  
  Reviews LLM-based agents for data science from two perspectives: agent design principles covering roles, execution, knowledge and reflection, and data science processes such as preprocessing, model development, evaluation and visualization, linked by a dual-perspective framework.

- **[A Comprehensive Survey of Self-Evolving AI Agents: A New Paradigm Bridging Foundation Models and Lifelong Agentic Systems](https://arxiv.org/abs/2508.07407)**  
  Jinyuan Fang et al. · *Preprint* · 2025-08 · `📝 preprint` · 222 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.07407)] [[Code](https://github.com/EvoAgentX/Awesome-Self-Evolving-Agents)] ![GitHub stars](https://img.shields.io/github/stars/EvoAgentX/Awesome-Self-Evolving-Agents?style=social)  
  Reviews self-evolving AI agents through a unified feedback-loop framework of system inputs, agent system, environment and optimisers, surveying techniques targeting each component, domain-specific strategies in biomedicine, programming and finance, and evaluation, safety and ethics.

- **[From AI for Science to Agentic Science: A Survey on Autonomous Scientific Discovery](https://arxiv.org/abs/2508.14111)**  
  Jiaqi Wei et al. · *Preprint* · 2025-08 · `📝 preprint` · 102 citations (S2)  
  [[Paper](https://arxiv.org/abs/2508.14111)] [[Code](https://github.com/AgenticScience/Awesome-Agent-Scientists)] ![GitHub stars](https://img.shields.io/github/stars/AgenticScience/Awesome-Agent-Scientists?style=social)  
  Reviews autonomous scientific discovery across life sciences, chemistry, materials science and physics, unifying process-, autonomy- and mechanism-oriented perspectives in a framework with five core capabilities and a four-stage discovery workflow.

- **[A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence](https://arxiv.org/abs/2507.21046)**  
  Huan-ang Gao et al. · *TMLR 01/2026* · 2025-07 · `📄 peer-reviewed` · 182 citations (S2)  
  [[Paper](https://arxiv.org/abs/2507.21046)] [[Code](https://github.com/CharlesQ9/Self-Evolving-Agents)] ![GitHub stars](https://img.shields.io/github/stars/CharlesQ9/Self-Evolving-Agents?style=social)  
  Reviews self-evolving agents along three dimensions: what to evolve across agent components such as models, memory, tools and architecture, when to adapt by stage, and how, plus benchmarks, applications in coding, education and healthcare, and open challenges.

- **[AI4Research: A Survey of Artificial Intelligence for Scientific Research](https://arxiv.org/abs/2507.01903)**  
  Qiguang Chen et al. · *Science China Information Sciences 2026* · 2025-07 · `📄 peer-reviewed` · 66 citations (S2)  
  [[Paper](https://arxiv.org/abs/2507.01903)]  
  Surveys AI for scientific research with a systematic taxonomy of five mainstream tasks, identifies research gaps and future directions on rigor, scalability and societal impact, and compiles applications, data corpora and tools.

- **[Large Language Models and Evolutionary Computation: A Critical Review of Bidirectional Interaction, Automated Algorithm Design, and Co-Adaptive Systems](https://arxiv.org/abs/2505.15741)**  
  Dikshit Chauhan et al. · *Computer Science Review* · 2025-05 · `📄 peer-reviewed` · 10 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.15741)]  
  Reviews the bidirectional interaction between LLMs and evolutionary computation, covering EC improving LLM systems via prompt optimization and architecture search, LLMs improving EC via metaheuristic and heuristic design, and co-adaptive feedback-loop frameworks.

- **[From Automation to Autonomy: A Survey on Large Language Models in Scientific Discovery](https://arxiv.org/abs/2505.13259)**  
  Tianshi Zheng et al. · *EMNLP 2025* · 2025-05 · `📄 peer-reviewed` · 131 citations (S2)  
  [[Paper](https://arxiv.org/abs/2505.13259)] [[Code](https://github.com/hkust-knowcomp/awesome-llm-scientific-discovery)] ![GitHub stars](https://img.shields.io/github/stars/hkust-knowcomp/awesome-llm-scientific-discovery?style=social)  
  Surveys LLMs in scientific discovery through a three-level taxonomy of Tool, Analyst and Scientist that reflects escalating autonomy across the research lifecycle, and identifies challenges including robotic automation, self-improvement and ethical governance.

- **[Towards Scientific Intelligence: A Survey of LLM-based Scientific Agents](https://arxiv.org/abs/2503.24047)**  
  Shuo Ren et al. · *Preprint* · 2025-03 · `📝 preprint` · 129 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.24047)]  
  Reviews LLM-based scientific agents, covering their architectures, design, benchmarks, applications and ethical considerations, and how they differ from general-purpose agents in tasks from hypothesis generation to experiment design, data analysis and simulation.

- **[Agentic AI for Scientific Discovery: A Survey of Progress, Challenges, and Future Directions](https://arxiv.org/abs/2503.08979)**  
  Mourad Gridach et al. · *Preprint* · 2025-03 · `📝 preprint` · 129 citations (S2)  
  [[Paper](https://arxiv.org/abs/2503.08979)]  
  Surveys agentic AI for scientific discovery, categorizing existing systems and tools and their progress in chemistry, biology and materials science, and covering evaluation metrics, implementation frameworks, datasets, challenges such as reliability and ethics, and human-AI collaboration directions.

- **[LLM4SR: A Survey on Large Language Models for Scientific Research](https://arxiv.org/abs/2501.04306)**  
  Ziming Luo et al. · *Preprint* · 2025-01 · `📝 preprint` · 110 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.04306)] [[Code](https://github.com/du-nlp-lab/LLM4SR)] ![GitHub stars](https://img.shields.io/github/stars/du-nlp-lab/LLM4SR?style=social)  
  Surveys the roles of LLMs across four stages of the research cycle: hypothesis discovery, experiment planning and implementation, scientific writing and peer reviewing, covering task-specific methods, evaluation benchmarks, challenges and future directions.

- **[Large Language Models for Constructing and Optimizing Machine Learning Workflows: A Survey](https://arxiv.org/abs/2411.10478)**  
  Yang Gu et al. · *ACM TOSEM 2026* · 2024-11 · `📄 peer-reviewed` · 39 citations (S2)  
  [[Paper](https://arxiv.org/abs/2411.10478)]  
  Reviews how LLMs construct and optimize machine learning workflows, organized around data and feature engineering, model selection and hyperparameter optimization, and workflow evaluation, with discussion of advantages, limitations, open challenges and future directions.

- **[Deep Insights into Automated Optimization with Large Language Models and Evolutionary Algorithms](https://arxiv.org/abs/2410.20848)**  
  He Yu, Jing Liu · *Preprint* · 2024-10 · `📝 preprint` · 24 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.20848)]  
  Reviews LLM use in optimization, focusing on LLMs as solution generators and algorithm designers, and proposes an LLM-EA paradigm analyzed through individual representation, variation operators and fitness evaluation.

- **[A Systematic Survey on Large Language Models for Algorithm Design](https://arxiv.org/abs/2410.14716)**  
  Fei Liu et al. · *Preprint* · 2024-10 · `📝 preprint` · 141 citations (S2)  
  [[Paper](https://arxiv.org/abs/2410.14716)]  
  Surveys LLMs for algorithm design with a taxonomy of LLM roles as optimizers, predictors, extractors and designers, synthesizing literature across three pipeline phases and applications, and outlining open challenges.

- **[Open-Endedness is Essential for Artificial Superhuman Intelligence](https://arxiv.org/abs/2406.04268)**  
  Edward Hughes et al. · *Preprint* · 2024-06 · `📝 preprint` · 97 citations (S2)  
  [[Paper](https://arxiv.org/abs/2406.04268)]  
  Argues that open-endedness, formally defined through novelty and learnability, is essential for artificial superhuman intelligence, outlines a path via open-ended systems built on foundation models, and examines safety implications.

- **[Exploring the Improvement of Evolutionary Computation via Large Language Models](https://arxiv.org/abs/2405.02876)**  
  Jinyu Cai et al. · *GECCO 2024 Companion* · 2024-05 · `📄 peer-reviewed` · 11 citations (S2)  
  [[Paper](https://arxiv.org/abs/2405.02876)]  
  Offers a forward-looking overview of how LLMs can improve evolutionary computation, focusing on the algorithms themselves, population design and additional enhancements.

- **[When Large Language Model Meets Optimization](https://arxiv.org/abs/2405.10098)**  
  Sen Huang et al. · *Swarm and Evolutionary Computation 2024* · 2024-05 · `📄 peer-reviewed` · 76 citations (S2)  
  [[Paper](https://arxiv.org/abs/2405.10098)]  
  Reviews the combination of LLMs and optimization algorithms, covering how LLMs support modeling and decision-making in optimization and how optimization algorithms refine LLM architectures and output quality.

- **[A Survey on Self-Evolution of Large Language Models](https://arxiv.org/abs/2404.14387)**  
  Zhengwei Tao et al. · *Preprint* · 2024-04 · `📝 preprint` · 100 citations (S2)  
  [[Paper](https://arxiv.org/abs/2404.14387)]  
  Surveys self-evolution of LLMs as iterative cycles of experience acquisition, experience refinement, updating and evaluation, categorizes evolution objectives for LLMs and LLM-based agents, and gives a taxonomy and insights for each module.

- **[Evolutionary Computation in the Era of Large Language Model: Survey and Roadmap](https://arxiv.org/abs/2401.10034)**  
  Xingyu Wu et al. · *IEEE TEVC 2025* · 2024-01 · `📄 peer-reviewed` · 254 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.10034)]  
  Surveys the interplay of evolutionary algorithms and LLMs, categorizing work into LLM-enhanced EA and EA-enhanced LLM, with integrated methods spanning code generation, software engineering and neural architecture search, plus a roadmap.

- **[When Large Language Models Meet Evolutionary Algorithms: Potential Enhancements and Challenges](https://arxiv.org/abs/2401.10510)**  
  Chao Wang et al. · *Research 2025* · 2024-01 · `📄 peer-reviewed` · 48 citations (S2)  
  [[Paper](https://arxiv.org/abs/2401.10510)]  
  Reviews conceptual parallels between LLMs and evolutionary algorithms at a micro level, then analyzes interdisciplinary research at a macro level, focusing on evolutionary fine-tuning and LLM-enhanced evolutionary algorithms.

- **[AutoML in the Age of Large Language Models: Current Challenges, Future Opportunities and Risks](https://arxiv.org/abs/2306.08107)**  
  Alexander Tornede et al. · *TMLR 2024* · 2023-06 · `📄 peer-reviewed` · 53 citations (S2)  
  [[Paper](https://arxiv.org/abs/2306.08107)]  
  Explores the symbiosis of AutoML and LLMs, surveying existing work on enhancing AutoML with LLMs and on using AutoML to improve LLMs, and critically assessing the risks of integrating the two fields.

- **[AI-GAs: AI-generating algorithms, an alternate paradigm for producing general artificial intelligence](https://arxiv.org/abs/1905.10985)**  
  Jeff Clune · *Preprint* · 2019-05 · `📝 preprint` · 163 citations (S2)  
  [[Paper](https://arxiv.org/abs/1905.10985)]  
  Argues that the AI-generating algorithm approach, built on three pillars of meta-learning architectures, meta-learning learning algorithms and generating learning environments, deserves more research investment than the manual approach to general AI, and discusses safety and ethics.

</details>

<a id="verification-and-policy-reuse"></a>

<details>
<summary><b>Verification and policy reuse (15)</b></summary>

- **[Combining Trained Models in Reinforcement Learning](https://arxiv.org/abs/2605.02159)**  
  Ujjwal Patil, Javad Ghofrani · *Preprint* · 2026-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2605.02159)]  
  Presents a PRISMA-guided systematic review of pretrained knowledge reuse in deep reinforcement learning, narrowing 589 retrieved records to 15 empirical studies. Analyzes them by source-target similarity, diversity of reused models, and fairness of comparisons against from-scratch baselines.

- **[Neural Network Verification is a Programming Language Challenge](https://arxiv.org/abs/2501.05867)**  
  Lucas C. Cordeiro et al. · *ESOP 2025* · 2025-01 · `📄 peer-reviewed` · 17 citations (S2)  
  [[Paper](https://arxiv.org/abs/2501.05867)]  
  Argues that neural network verification challenges should be formulated as programming language challenges, and suggests possible future solutions drawing on insights from the programming language community.

- **[Model checking deep neural networks: opportunities and challenges](https://doi.org/10.3389/fcomp.2025.1557977)**  
  Sbai · *Frontiers in Computer Science* · 2025 · `📄 peer-reviewed` · 3 citations (S2)  
  [[Paper](https://doi.org/10.3389/fcomp.2025.1557977)]  
  Takes a model-checking perspective on deep neural networks, outlining the opportunities and challenges of applying that approach to them.

- **[First Three Years of the International Verification of Neural Networks Competition (VNN-COMP)](https://arxiv.org/abs/2301.05815)**  
  Christopher Brix et al. · *STTT 25 329–339* · 2023-01 · `📄 peer-reviewed` · 118 citations (S2)  
  [[Paper](https://arxiv.org/abs/2301.05815)]  
  Summarizes and meta-analyzes the first three annual neural network verification competitions, held in 2020, 2021, and 2022, covering processes, rules, results, and observed trends across problem classes such as image classification, neural control, and reinforcement learning.

- **[Adversarial Robustness of Deep Neural Networks: A Survey from a Formal Verification Perspective](https://arxiv.org/abs/2206.12227)**  
  Mark Huasong Meng et al. · *IEEE TDSC 2024* · 2022-06 · `📄 peer-reviewed` · 99 citations (S2)  
  [[Paper](https://arxiv.org/abs/2206.12227)]  
  Surveys 39 works on adversarial robustness verification for neural networks, analyzing how robustness is formulated and which verification techniques are used. Classifies techniques by property specification, problem reduction, and reasoning strategies.

- **[A Survey of Zero-shot Generalisation in Deep Reinforcement Learning](https://arxiv.org/abs/2111.09794)**  
  Robert Kirk et al. · *JAIR 76:201–264* · 2021-11 · `📄 peer-reviewed` · 323 citations (S2)  
  [[Paper](https://arxiv.org/abs/2111.09794)]  
  Surveys zero-shot generalisation in deep reinforcement learning, using a unifying formalism to categorise existing benchmarks and methods. Offers a critical discussion with recommendations, including building benchmarks in underexplored settings such as offline RL and reward-function variation.

- **[Introduction to Neural Network Verification](https://arxiv.org/abs/2109.10317)**  
  Aws Albarghouthi · *Foundations and Trends in Programming Languages 2021* · 2021-09 · `📄 peer-reviewed` · 122 citations (S2)  
  [[Paper](https://arxiv.org/abs/2109.10317)]  
  Introduces foundational ideas from formal verification and their adaptation to reasoning about the safety, security, correctness, and robustness of neural networks and deep learning, in book-length form.

- **[A Review of Formal Methods applied to Machine Learning](https://arxiv.org/abs/2104.02466)**  
  Caterina Urban, Antoine Miné · *Preprint* · 2021-04 · `📝 preprint` · 81 citations (S2)  
  [[Paper](https://arxiv.org/abs/2104.02466)]  
  Reviews formal methods for verifying machine learning systems, first recalling established methods in avionic software. Notes most methods target trained neural networks using SMT, optimization, or abstract interpretation, and also covers support vector machines and decision tree ensembles.

- **[Towards Continual Reinforcement Learning: A Review and Perspectives](https://arxiv.org/abs/2012.13490)**  
  Khimya Khetarpal et al. · *JAIR 2022* · 2020-12 · `📄 peer-reviewed` · 486 citations (S2)  
  [[Paper](https://arxiv.org/abs/2012.13490)]  
  Reviews formulations and approaches to continual reinforcement learning, offering taxonomies of formulations, based on scope and driver of non-stationarity, and of methods. Covers evaluation benchmarks and metrics, and open problems linking the field to neuroscience.

- **[SoK: Certified Robustness for Deep Neural Networks](https://arxiv.org/abs/2009.04131)**  
  Linyi Li, Tao Xie, Bo Li · *IEEE S&P 2023* · 2020-09 · `📄 peer-reviewed` · 171 citations (S2)  
  [[Paper](https://arxiv.org/abs/2009.04131)]  
  Systematizes certifiably robust approaches for deep neural networks, providing a taxonomy of robustness verification and robust training methods and discussing their strengths, limitations, and connections. Includes an open-source unified platform evaluating more than 20 representative approaches.

- **[Transfer Learning in Deep Reinforcement Learning: A Survey](https://arxiv.org/abs/2009.07888)**  
  Zhuangdi Zhu et al. · *IEEE TPAMI 2023* · 2020-09 · `📄 peer-reviewed` · 960 citations (S2)  
  [[Paper](https://arxiv.org/abs/2009.07888)]  
  Surveys transfer learning approaches in deep reinforcement learning, proposing a framework that categorizes them and analyzes their goals, methodologies, compatible reinforcement learning backbones, and practical applications. Also connects transfer learning to related topics and outlines future challenges.

- **[Algorithms for Verifying Deep Neural Networks](https://arxiv.org/abs/1903.06758)**  
  Changliu Liu et al. · *Foundations and Trends in Optimization 2021* · 2019-03 · `📄 peer-reviewed` · 502 citations (S2)  
  [[Paper](https://arxiv.org/abs/1903.06758)]  
  Surveys methods for soundly verifying input-output properties of deep neural networks, drawing on reachability analysis, optimization, and search. Discusses connections between algorithms and provides pedagogical implementations compared on benchmark problems.

- **[A Survey of Safety and Trustworthiness of Deep Neural Networks: Verification, Testing, Adversarial Attack and Defence, and Interpretability](https://arxiv.org/abs/1812.08342)**  
  Xiaowei Huang et al. · *Computer Science Review 2020* · 2018-12 · `📄 peer-reviewed` · 456 citations (CR)  
  [[Paper](https://arxiv.org/abs/1812.08342)]  
  Reviews research on making deep neural networks safe and trustworthy, organized around four aspects: verification, testing, adversarial attack and defence, and interpretability. Covers 202 papers, most published after 2017.

- **[Towards Verified Artificial Intelligence](https://arxiv.org/abs/1606.08514)**  
  Sanjit A. Seshia, Dorsa Sadigh, S. Shankar Sastry · *Preprint* · 2016-06 · `📝 preprint` · 220 citations (S2)  
  [[Paper](https://arxiv.org/abs/1606.08514)]  
  Considers verified AI, meaning systems with provable correctness assurances, from a formal methods perspective. Describes five challenges for achieving it and five corresponding principles for addressing them.

- **[Transfer Learning for Reinforcement Learning Domains: A Survey](https://www.jmlr.org/papers/v10/taylor09a.html)**  
  Matthew E. Taylor, Peter Stone · *JMLR 10:1633–1685* · 2009 · `📄 peer-reviewed` · 2.2k citations (S2)  
  [[Paper](https://www.jmlr.org/papers/v10/taylor09a.html)]  
  Surveys the literature on transfer learning in classical reinforcement learning domains, giving an overview of how the topic has been studied.

</details>

<a id="weight-space-programming"></a>

<details>
<summary><b>Weight-space programming (1)</b></summary>

- **[Weight-Space Programming: A Survey and Roadmap](https://github.com/Abelo9996/weight-space-programming-survey)**  
  University of Georgia · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Code](https://github.com/Abelo9996/weight-space-programming-survey)] ![GitHub stars](https://img.shields.io/github/stars/Abelo9996/weight-space-programming-survey?style=social)  
  Survey of 93 weight-space programming studies posted up to 2026-11-25. Gives a four-axis taxonomy with six branches, a reliability agenda with a retention-ratio protocol, and eleven open problems. The repo has reading notes for 101 records and a recount of the original edit's 89.7M-token cost from released logs.

</details>

## Legend

`📄 peer-reviewed` · `📝 preprint` · `💻 code / results` · `💬 post only`

Click a section's list to open it. Entries are newest first within each section, except historical sections, which read oldest first. Summaries report the source's own numbers and settings. Evidence labels say what kind of source backs an entry, not whether its claims hold. Citation counts, where shown, are from Semantic Scholar (S2), OpenAlex (OA) or Crossref (CR) at the time the entry was added; the sources are not comparable, so read them as orders of magnitude.

## How This List Is Maintained

An automated sweep (daily) checks arXiv, GitHub and the Hugging Face Hub for new work. Entries need to do weight-space programming or be direct groundwork for it. On-topic papers are listed whatever their traction; repositories are listed once they show traction or come from an organization, and young ones are kept on a watch list and re-checked. Categories grow as the field does: a new section opens when work no longer fits the existing ones. Corrections are welcome as issues or pull requests.

## Related Lists

- [Awesome Weight Space Learning](https://github.com/Zehong-Wang/Awesome-Weight-Space-Learning): learning on and generating weights.
- [Awesome Weight-Space Learning (ege-erdogan)](https://github.com/ege-erdogan/awesome-weight-space-learning)
- [Knowledge Editing Papers](https://github.com/zjunlp/KnowledgeEditingPapers): editing facts in LLMs.
- [Awesome LLM Interpretability](https://github.com/JShollaj/awesome-llm-interpretability)
- [Awesome VLA & WAM](https://github.com/DravenALG/awesome-vla-wam): robot foundation models.
- [awesome-weight-space-programming (brighterr)](https://github.com/brighterr/awesome-weight-space-programming): another list on the same topic.

## Contributing

Contributions are welcome. To add a work, open a pull request that adds one object to [`data/entries.json`](data/entries.json) in the same style as the existing entries, then run `python3 scripts/build.py`. Each pull request is reviewed, and it is merged once its relevance is confirmed. **If you are an author of the work, say so** in the pull request and include the details: affiliation, status (preprint, under review or accepted, and where), links to code and data, and the headline result with its setting. See [CONTRIBUTING.md](CONTRIBUTING.md) for the fields and inclusion rules.

## Citation

```bibtex
@misc{awesome-weight-space-programming,
  author       = {Pakdamansavoji, Sajjad},
  title        = {Awesome Weight-Space Programming},
  year         = {2026},
  howpublished = {\url{https://github.com/SajjadPSavoji/awesome-weight-space-programming}}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SajjadPSavoji/awesome-weight-space-programming&type=Date)](https://star-history.com/#SajjadPSavoji/awesome-weight-space-programming&Date)
