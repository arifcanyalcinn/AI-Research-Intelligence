# ARIP Stage 9 export: M

Copy SHA-256 95c9ab4d8bbbb9f3b8ad498bf25cec2483973ffc463acac0f667b400c430d7f6; pipeline run 2 (COMPLETED), started 2026-12-03 17:12:37.162567 UTC.

## Summary

- Items that entered generation: 50; FAILED 7, GENERATED 43
- arxiv: FAILED 2, GENERATED 13
- github_trending: FAILED 3, GENERATED 9
- huggingface_papers: FAILED 2, GENERATED 21
- Attempts per item: {1: 32, 2: 8, 3: 10}; attempts in total 78
- tok/s per attempt: median 37.3, min 17.4, max 38.4
- Errors in failed attempts (per attempt): {'Completeness': 25, 'Parse': 10}

## Items

### 1. #161 huggingface_papers: GENERATED

Title: VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation

URL: https://huggingface.co/papers/2610.35864

Abstract (1624 characters):

~~~~text
Diffusion video models produce striking clips, but they cannot reliably render an exact formula, a correct chart, a rule-consistent game or narration synchronized to on-screen events. A different route is emerging: multimodal agents that write code to render every frame and synthesize every sound. We introduce VibeVideoBench, a benchmark for evaluating agents on code-driven video generation. Its 239 self-contained tasks in English and Chinese span 12 categories, from data stories and music-driven pieces to classroom lessons and paper explainers; each asks an agent, running in its native harness inside a sandbox with no image or video generation model, to deliver a finished MP4 with sound within one hour. Evaluation is hierarchical and evidence-based: program checks of the delivery spec, about 13k task-specific rubric checks traced to the requirements they enforce, and five quality dimensions anchored per task, scored by three VLM judge panels. Across nine frontier agent systems and 2,151 scored rollouts, GPT-6 Astra and Claude Opus 5.5 rank first and second with both the judges and human annotators, and the strongest system satisfies every core requirement on 76.3% of tasks. Delivery is a second axis: counting missing videos as zero changes the ranking, and three quarters of the lost videos are final renders that started too late, ran too slowly or never started, a failure of how agents plan their hour. Agents build their own rendering pipelines and inspect their own frames, yet how much they look does not predict quality. The judges' ranking of the systems closely matches blind human preferences.
~~~~

Attempts 2; active attempt 2; seed 2016043237; stop_reason eos; warnings none

**HOOK** This groundbreaking paper introduces a new benchmark for testing cutting-edge artificial intelligence video generators.

**PROBLEM** Traditional diffusion video models struggle to produce accurate formulas, charts, games, or synchronized audio.

**SOLUTION** VibeVideoBench uses multimodal agents capable of writing code to generate every frame and sound synchronously with screen events.

**IMPACT** It evaluates the performance of nine leading systems across various video content types and ensures all core requirements are met.

**TAKEAWAY** Program checks combined with human evaluations identify the best performing agents that handle diverse video tasks efficiently.

**SOURCE** https://huggingface.co/papers/2610.35864


### 2. #183 huggingface_papers: GENERATED

Title: Hy-Nomas: Towards Free-form Interactive World Generation

URL: https://huggingface.co/papers/2610.36729

Abstract (1199 characters):

~~~~text
Interactive world generation requires models to follow successive commands while preserving relevant history and action consequences. We present Hy-Nomas, a video world model with an 8B diffusion backbone that supports free-form text instructions and continuous camera control across multiple interaction turns. It generates variable-length segments conditioned on current inputs and cached history. Our central design aligns structured video captions with action-aware causal attention: descriptive context remains accessible across segments, while action instructions are restricted to their intended temporal windows. A vision-language Prompt Enhancer (PE) translates user requests and multimodal interaction histories into structured conditions for the next segment. A multi-stage curriculum progressively introduces causal generation, text interaction, camera control, and training on model-generated histories, followed by diffusion distillation. In human evaluation, Hy-Nomas shows superior performance over existing world models. We release model weights, code and benchmarks, together with a lightweight adaptation workflow, to support reproducible research on interactive world generation.
~~~~

Attempts 1; active attempt 1; seed 3885379055; stop_reason eos; warnings none

**HOOK** Innovating interactive worlds, Hy-Nomas promises seamless command following.

**PROBLEM** Current models struggle when users give non-linear commands and control cameras.

**SOLUTION** Hy-Nomas uses a big 8B diffusion network; responds to free-text cmds & camera moves.

**IMPACT** It excels in real-time interactive environments, enhancing personalization and interactivity.

**TAKEAWAY** Structured video generation adapts to actions and maintains historical context.

**SOURCE** https://huggingface.co/papers/2610.36729


### 3. #175 huggingface_papers: GENERATED

Title: CodeCap-Bench: Can Code Serve as a Good Video Caption?

URL: https://huggingface.co/papers/2610.37341

Abstract (1422 characters):

~~~~text
Video captioning aims to preserve visual information through compact descriptions, predominantly using natural language. However, precisely expressing fine-grained spatial structures and temporal dynamics in natural language often leads to lengthy and potentially ambiguous descriptions. In this work, we explore Code as Video Caption, a paradigm where executable programs serve as a complementary representation of visual content through graphical primitives, layout rules, and functions of time. To examine whether code captions effectively preserve video information, we compare them with natural language captions on downstream question answering and video reconstruction tasks. Our results show that code captions achieve superior reasoning accuracy and reconstruction fidelity. Despite these advantages, realizing the potential of code captioning depends on whether current multimodal large language models (MLLMs) can generate faithful code captions. To systematically assess this capability, we introduce CodeCap-Bench, which comprises 323 videos spanning five categories of structured 2D content, along with fine-grained annotations and a multi-level evaluation framework. Extensive experiments reveal that while leading proprietary MLLMs demonstrate promising code captioning capabilities, they still struggle to faithfully capture complex temporal dynamics, with open-source models lagging substantially behind.
~~~~

Attempts 1; active attempt 1; seed 2538990119; stop_reason eos; warnings none

**HOOK** This study explores if computer code can be used to describe videos better than regular text.

**PROBLEM** Traditional methods of describing videos rely heavily on natural language, which struggles with capturing detailed visuals and timing.

**SOLUTION** The authors introduced CodeCap-Bench, a benchmark dataset with 323 videos, allowing model performance to be evaluated objectively.

**IMPACT** Their findings highlight the limitations and potential of code-based video description systems, aiding future developments in AI understanding of multimedia content.

**TAKEAWAY** Current state-of-the-art models excel but still miss key aspects like intricate timing; open-source solutions fall far behind.

**SOURCE** https://huggingface.co/papers/2610.37341


### 4. #166 huggingface_papers: GENERATED

Title: The Trinity:Capability-Driven Recursive Self-Improvement for Multimodal Agents

URL: https://huggingface.co/papers/2610.36077

Abstract (1682 characters):

~~~~text
Multimodal intelligence can be viewed as human-guided co-evolution between worlds and agents through interaction. However, scaling this process faces two bottlenecks: constructing heterogeneous, verifiable environments is costly, and manual Harness iteration cannot keep pace with growing task diversity and complexity. A key insight is that tasks with different modalities and surface forms can share the same underlying capability requirements. We therefore introduce The Trinity, a recursive self-improvement framework coupling world generation with Harness evolution through three roles: Creator, Explorer, and Evolver. Drawing on verified execution trajectories, Evolver shifts the basis of task organization from surface categories to shared requirements, reorganizing the original task tree into a hierarchical capability tree. We introduce Capability-Driven Real2Sim2Real: for heterogeneous tasks at the same node, Creator abstracts their common requirements into simplified, verifiable simulated worlds for capability learning, while evaluation on original tasks measures transfer. Along this capability tree, Explorer progressively evolves reusable capability modules through selective inheritance, forming a Harness tree whose validated updates accumulate across iterations within a fixed topology. The resulting Harnesses specialize in different capabilities, motivating a Capability-Aware Harness Router that uses public task information to select compatible module configurations from the tree. Our evolved Harnesses improve mean performance by 34 points across 28 training benchmarks and 26 points across 18 unseen benchmarks, including two real-world embodied tasks.
~~~~

Attempts 3; active attempt 3; seed 1438670267; stop_reason eos; warnings none

**HOOK** Imagine creating an AI system that learns from diverse challenges but struggles with too many complex tasks.

**PROBLEM** Scaling multimodal intelligence face costs in creating varied test settings and manual tuning falls behind evolving needs.

**SOLUTION** Introduce The Trinity: a framework for recursive self-improvement using three roles (Creator, Explorer, Evolver) to learn shared capabilities among diverse tasks.

**IMPACT** Improves overall performance significantly across various benchmarks and real-world scenarios, advancing AI's ability to tackle complex multi-modal problems.

**TAKEAWAY** By sharing core skills, AI systems can adapt better to multiple tasks without needing extensive customization for every scenario.

**SOURCE** https://huggingface.co/papers/2610.36077


### 5. #157 huggingface_papers: GENERATED

Title: Zooming without Zooming v2: From Seeing Details to Connecting Evidence for Generalizable Multimodal Perception

URL: https://huggingface.co/papers/2610.37037

Abstract (1703 characters):

~~~~text
Multimodal perception forms the foundation of multimodal intelligence. In particular, spatial perception and multimodal long-context understanding are two pivotal tasks that underpin embodied AI and multimodal agents. However, synthesizing targeted, high-quality training data for these tasks remains difficult and costly. Our key insight is that these tasks share an underlying capability, which we call connecting evidence: identifying relevant visual facts, binding them to the correct entities, recovering their relations, and composing them into an answer. Crucially, targeted training data are far easier to synthesize for this capability than for these tasks themselves. To strengthen this capability, we propose EvidenceConnect, an easy-to-implement data synthesis framework that uses zoomed views of related regions within a single image to generate questions requiring comparison, aggregation, or chaining of visual evidence. To ensure quality, a reference answer is retained only when independent VLMs agree on it, and region-ablation tests discard questions whose answer survives the removal of selected regions. We then train base VLMs on the resulting data with RLVR, obtaining Zooming without Zooming v2 (ZwZ2). Although the synthesized data are not tailored to any downstream benchmark, ZwZ2 improves fine-grained and spatial perception, with further gains on embodied spatial reasoning, multimodal long-context understanding, multimodal agent tasks, and general visual reasoning. These results establish EvidenceConnect as an effective framework for supervising evidence connection and suggest that strengthening this shared capability leads to more generalizable multimodal perception.
~~~~

Attempts 1; active attempt 1; seed 1922975554; stop_reason eos; warnings none

**HOOK** This paper presents a novel approach to improving multimodal perception through a unique method called EvidenceConnect.

**PROBLEM** Developing targeted, high-quality training data for complex multimodal tasks like spatial perception and long-context understanding is challenging and expensive.

**SOLUTION** They developed EvidenceConnect, a framework that generates synthetic datasets using zoomed views within images to create questions involving visual evidence.

**IMPACT** Their system, Zooming Without Zooming v2 (ZwZ2), enhances various aspects of multimodal perception and reasoning across different domains and applications.

**TAKEAWAY** By focusing on a shared capability of visual evidence connection, they show how to make multimodal systems more generalizable and robust.

**SOURCE** https://huggingface.co/papers/2610.37037


### 6. #163 huggingface_papers: GENERATED

Title: PDRVLA: A Vision-Language-Action Model with Physical Dynamics Representations

URL: https://huggingface.co/papers/2610.37381

Abstract (1151 characters):

~~~~text
Vision--Language--Action (VLA) models generate robot actions from visual observations and language instructions, but their understanding of physical dynamics remains limited. Video world models can capture scene dynamics, yet generating future videos introduces high latency into the control loop. We introduce PDRVLA, whose lightweight Physical Dynamics Module extracts physical tokens from vision--language features to condition action generation without online video generation. The module learns through direct prediction of future RGB, depth, and optical-flow features, with auxiliary supervision through a frozen pretrained video world model. Training relies entirely on publicly available data, expanded through human-to-robot synthesis, subtask annotation, and embodied chain-of-thought (ECoT) annotation. Across four simulation benchmarks, PDRVLA achieves success rates of 99.3% on LIBERO, 89.9% on LIBERO-Plus, 93.6% on RoboTwin~2.0, and 81.5% on SimplerEnv. Ablations show improved future prediction with world-model supervision and evaluate how subtask conditioning, future object-pose supervision, and ECoT training affect action success.
~~~~

Attempts 1; active attempt 1; seed 514208875; stop_reason eos; warnings none

**HOOK** Imagine robots learning complex tasks by watching scenes and following instructions, now even better handling real-world physics!

**PROBLEM** Existing VLA models struggle with understanding how objects move and interact physically.

**SOLUTION** The authors developed PDRVLA, which learns physical dynamics directly from images and text, improving future predictions.

**IMPACT** This could make robots safer and more versatile in various environments, from household chores to industrial settings.

**TAKEAWAY** By learning motion dynamics, PDRVLA enhances robot performance across different challenges.

**SOURCE** https://huggingface.co/papers/2610.37381


### 7. #154 huggingface_papers: GENERATED

Title: Multiscale Policy Optimization for Long-Horizon LLM Agents

URL: https://huggingface.co/papers/2610.35013

Abstract (625 characters):

~~~~text
Long-horizon LLM agents interact with their environments through complete assistant turns while generating each action token by token. We observe that critic values vary primarily across turns, motivating optimization anchored at turns with finer credit allocation among tokens. We propose Multiscale Policy Optimization (MPO), combining Multiscale Advantage Estimation (MAE) and turn-level importance sampling to align credit assignment and policy updates at the turn scale. Extensive experiments across search, tool-use, and automation tasks with 4B and 30B-A3B models demonstrate consistent gains over strong RL baselines.
~~~~

Attempts 1; active attempt 1; seed 1373567900; stop_reason eos; warnings none

**HOOK** This groundbreaking research tackles the challenge of optimizing long-term actions in complex environments.

**PROBLEM** Traditional methods struggle with assigning credits to individual tokens when agents generate actions sequentially.

**SOLUTION** Authors introduce Multiscale Policy Optimization (MPO) which leverages fine-grained credit assignment and policy updates across different time scales.

**IMPACT** Their method significantly improves performance on various tasks like searching and automation, often matching or surpassing reinforcement learning baselines.

**TAKEAWAY** Fine-tuned models benefit from better token-wise credit assignment leading to enhanced multi-turn decision-making capabilities.

**SOURCE** https://huggingface.co/papers/2610.35013


### 8. #180 huggingface_papers: GENERATED

Title: HABIT-Bench: Evaluating Habit Induction from Longitudinal Weak Evidence in Agent Memory

URL: https://huggingface.co/papers/2610.24520

Abstract (1356 characters):

~~~~text
In long-term interactions with large language model (LLM) agents, users reveal habits through their choices and actions. These habits capture implicit user information that agents must infer across conversations. However, individual observations may provide only partial evidence about a habit or when it applies. Retaining past interactions alone does not ensure that agents can infer habits and apply them appropriately. We introduce HABIT-Bench to evaluate how well agent memory systems infer habits from weak evidence and apply them to later requests. We construct synthetic user histories from task-oriented dialogue data and controlled habit graphs. The histories span hundreds of sessions across food, finance, software, and travel. Four-choice tasks assess agents' ability to infer user habits and apply them appropriately. They include temporary exceptions, changes in habits, and suggestions that users have not accepted. Sampled tasks undergo independent human review. We evaluate eight memory methods with Qwen3-235B-A22B and GLM-5.3-Flash. The best-performing memory method achieves 33.61\% macro accuracy across the four domains. Performance remains limited even when annotated evidence is supplied directly. These results expose a persistent gap between access to past interactions and the ability to infer and appropriately use user habits.
~~~~

Attempts 1; active attempt 1; seed 3141071364; stop_reason eos; warnings none

**HOOK** This study tackles tricky learning about user habits from sparse interaction data.

**PROBLEM** Learning user habits through short-lived interactions often fails due to incomplete data.

**SOLUTION** Researchers created HABIT-Bench to test LLMs' ability to learn habits from brief traces of user behavior.

**IMPACT** It reveals significant gaps in current technology's understanding and application of user behaviors.

**TAKEAWAY** Even with detailed training data, inferring and applying user habits remains challenging.

**SOURCE** https://huggingface.co/papers/2610.24520


### 9. #192 huggingface_papers: GENERATED

Title: On the SPOT: Enhancing Speculative Decoding for Diffusion Language Models via Commit-Order Prediction

URL: https://huggingface.co/papers/2610.22543

Abstract (1856 characters):

~~~~text
Diffusion language models (DLMs) promise parallel text generation, but in practice face an unresolved speed-quality trade-off. Exact decoding fills in only one masked position per model pass, while faster multi-token decoding schemes are lossy. Speculative decoding is the standard lossless acceleration for autoregressive models. However, it does not transfer directly to DLMs, which must choose both what to generate and where. We show that this order is the missing piece: the model's own predictions from the previous pass already give the right token at over 90% of positions, but not which position comes next. We introduce Speculating Positions Order Trajectory (SPOT), a 0.62M-parameter model that reads only the target's output distributions, predicts this order and proposes a tree of candidate continuations, which the target verifies in a single pass by state equality. Coupled-noise match, which shares Gumbel noise between drafter and target, keeps this verification exact at any temperature. This approach also inspired us to introduce SPOT-Sets for dynamic threshold decoding, where a pass commits several positions: SPOT-Sets drafts whole commit sets together with their tokens. Our comprehensive experiments show that SPOT cuts target passes by up to 6.8times and reaches up to 3.4times the throughput of standard decoding on SDAR-8B, matching or beating the calibrated and training-free drafting baselines in every task and budget at T=0 and T=1. In addition, we show that SPOT's learned drafter transfers across models, demonstrating successful transfer across six different DLMs; with a light calibration, the SPOT-Sets drafter transfers as well. On top of dynamic threshold decoding, SPOT-Sets improves the throughput of SDAR-8B by 59% on average over the threshold decoder alone. Project page: https://eliezer318.github.io/SPOT-dLLM/
~~~~

Attempts 1; active attempt 1; seed 3830778272; stop_reason eos; warnings none

**HOOK** New method boosts diffusion language models' efficiency significantly.

**PROBLEM** Current diffusion language models suffer from a speed vs quality dilemma during text generation.

**SOLUTION** Introduce SPOT (Speculating Positions Order Trajectory), a model that speeds up text generation without compromising accuracy.

**IMPACT** Reduces the number of model passes needed for text completion, making text generation much faster.

**TAKEAWAY** SPOT enhances diffusion language models through committed order prediction, boosting performance.

**SOURCE** https://huggingface.co/papers/2610.22543


### 10. #176 huggingface_papers: GENERATED

Title: Memory Tax: Dissecting the Net Value of Agent Memory

URL: https://huggingface.co/papers/2610.34073

Abstract (1417 characters):

~~~~text
Memory is increasingly used in long-horizon agents, yet the net value of building memory over direct retrieval from raw history remains largely unclear. Through a large-scale evaluation across multiple benchmarks and model backbones, we find many dedicated memory systems underperform naive RAG in many cases, indicating a negative net value. Taking RAG as a reference, we dissect the net value of memory into the gains and losses over direct retrieval, termed memory benefit and memory tax. These gains and losses arise because memory process changes how the raw information is organized and accessed. We view such changes as the double-edged deviations from the raw history. They are originally designed and introduced to benefit the task, for example by reorganizing facts or distilling preferences, but some may also remove or obscure evidence, giving rise to memory tax. Since memory benefit reflects the expected gains of its design, we then focus more on the overlooked memory tax, study how it arises from the system and evaluation side, and generalize the concept to more application scenarios of memory. We hope the notion of memory tax can provide a new lens and shift more attention from standalone performance to the net value of memory, informing more reliable memory designs and evaluations. We will open-source the code and results to the community. Project Page: https://hexuan21.github.io/MemoryTax/
~~~~

Attempts 2; active attempt 2; seed 411430157; stop_reason eos; warnings none

**HOOK** Discoveries in this paper challenge assumptions about using agent memory.

**PROBLEM** Long-term agents rely heavily on memory, but its benefits aren't always clear.

**SOLUTION** Researchers created an approach called "memory tax" to evaluate memory's worth.

**IMPACT** Understanding memory tax helps in designing better memory systems.

**TAKEAWAY** Memory taxes show when adding memory actually hurts performance.

**SOURCE** https://huggingface.co/papers/2610.34073


### 11. #179 huggingface_papers: GENERATED

Title: Omni-InteractScope: Benchmarking Proactive and Agentic Interaction in Continuous Omnimodal Streams

URL: https://huggingface.co/papers/2610.35439

Abstract (1740 characters):

~~~~text
Omnimodal large language models (Omni-LLMs) are increasingly expected to assist users while observing continuous audiovisual streams. However, existing evaluations provide limited insight into how reliably these models connect stream evidence and user needs to timely, sustained interventions. We introduce Omni-InteractScope, a benchmark of 1,479 human-annotated, cross-reviewed interactions with 1,790 temporal targets across eight task groups. It links input modalities, event triggers, intervention types, and user needs, covering event-timed tool invocation and query-free assistance alongside notifications, warnings, state tracking, and continuous responses. Our experimental results on the proposed benchmark reveal three critical limitations of current Omni-LLMs: (1) Timely tool invocation remains unreliable: all 12 evaluated models produce an on-time first response for at most 40\% of tool-invocation targets, and joint timing-and-tool accuracy reaches at most 32.0\%. (2) Query-free reminders remain poorly covered: all evaluated models achieve lower timely reference-target recall on query-free reminders than on explicit questions, measured on their respective target sets. Reminder recall never exceeds 23.0\%. (3) End-to-end guidance coverage remains limited: nine models cover none of the 26 guidance sequences in full, and the remaining three cover only one to three sequences each. Targeted controls further show that tool-invocation scores alone do not establish event grounding and that reminder coverage depends on response history and frequency. These findings motivate developing and evaluating streaming assistants for timely action, initiative under general user needs, and coverage of entire response sequences.
~~~~

Attempts 1; active attempt 1; seed 1622954019; stop_reason eos; warnings none

**HOOK** New insights into how to make AI systems better at helping with real-time tasks.

**PROBLEM** Current AI systems struggle to predict user needs from complex data like videos and sounds.

**SOLUTION** Researchers created Omni-InteractScope, a test suite of human-made interactions, showing what goes wrong when AIs try to help.

**IMPACT** This study highlights areas where AI could improve, which is crucial for future applications like smart home devices.

**TAKEAWAY** Despite recent advances, AI still has trouble understanding context and predicting needed actions quickly.

**SOURCE** https://huggingface.co/papers/2610.35439


### 12. #189 huggingface_papers: GENERATED

Title: ChronoReplay: One Answer Interface Is Not Enough for Streaming Spatial Intelligence

URL: https://huggingface.co/papers/2610.34283

Abstract (1590 characters):

~~~~text
Training a spatial VLM to answer which side an object lies on does not require it to preserve the metric displacement that determines that answer, while supervision for a distance estimate may leave categorical relations largely unconstrained. When post-training emphasizes one readout, improvements can therefore concentrate on that interface while transfer to others remains weak or even degrades; we call this observed specialization interface lock-in. ChronoReplay addresses it by replaying heterogeneous spatial supervision as chronologically ordered episodes, retaining source-native targets, and balancing supervision across families. Under the same observation access, a single ChronoReplay checkpoint improves OVO-S-Bench, OST-Bench, and UCS-Bench together, including a 13.41-point gain on OST-Bench, and achieves the highest three-benchmark mean among the supervision settings compared here. Same-data controls further separate the ingredients of this transfer: answer serialization redistributes gains across OST and UCS, family-balanced learning improves over ordinary joint SFT and natural turn weighting, and chronological replay exceeds a shifted-order control by about 2.41 OST points across two paired seeds. Adaptive frame selection then changes evidence access while keeping the trained model fixed, providing an additional inference-time gain at lower visual cost. Streaming spatial performance depends on what distinctions supervision preserves, how heterogeneous histories are organized during learning, and what causal evidence inference makes available at test time.
~~~~

Attempts 1; active attempt 1; seed 3143412658; stop_reason eos; warnings none

**HOOK** Imagine training a system to understand objects based solely on their relative positions without needing to measure distances between them.

**PROBLEM** Current methods struggle when trying to improve just one way of answering questions, leading to specialization and weakening other interfaces.

**SOLUTION** ChronoReplay solves this by replaying different types of spatial data in sequence, allowing all interfaces to benefit equally and improving overall performance.

**IMPACT** This approach significantly boosts accuracy on key benchmarks like OST-Bench and UCS-Bench, showing real-world benefits from improved multi-faceted understanding.

**TAKEAWAY** Training should consider preserving various forms of spatial information simultaneously rather than focusing on just one aspect.

**SOURCE** https://huggingface.co/papers/2610.34283


### 13. #181 huggingface_papers: GENERATED

Title: Can Test-Time Memory Evolution Outperform Test-Time Training for Scientific Discovery?

URL: https://huggingface.co/papers/2610.32046

Abstract (1176 characters):

~~~~text
Recent test-time training (TTT) frameworks have enabled open-weight large language models (LLMs) to outperform inference-only frameworks powered by frontier models on scientific discovery tasks. However, TTT introduces additional computational cost for online weight updates during the discovery process, making computational efficiency an important consideration when scaling to larger models. This motivates us to explore an efficient test-time adaptation method for scientific discovery. We introduce Test-Time Memory Evolution (TTME), a plug-and-play test-time adaptation method, as an alternative to TTT. TTME continually updates the external memory by distilling the experience to guide subsequent discovery without updating model weights. To have a clean comparison, we evaluate TTME and TTT under the same discovery framework, replacing only the test-time adaptation method. Our evaluation shows that TTME outperforms TTT on all five mathematical tasks, while reducing computational cost by 82.8-84.6% in FLOPs and 47.7-58.4% in runtime. These results establish TTME as an effective and computationally efficient alternative to TTT in the evaluated discovery settings.
~~~~

Attempts 2; active attempt 2; seed 1598754142; stop_reason eos; warnings none

**HOOK** A novel approach improves scientific discovery processes.

**PROBLEM** Current test-time training methods boost performance but increase costs.

**SOLUTION** Introduces Test-Time Memory Evolution (TTME) for efficient discovery.

**IMPACT** Significantly reduces computational resources used in discoveries.
[TAUGHT ME] TTME offers a balance between performance and efficiency.

**TAKEAWAY** TTME replaces costly test-time training for better discovery outcomes.

**SOURCE** https://huggingface.co/papers/2610.32046


### 14. #186 huggingface_papers: GENERATED

Title: What Effort Level Should I Choose? On the Economics of Reasoning Effort in LLM Agents

URL: https://huggingface.co/papers/2610.34491

Abstract (1797 characters):

~~~~text
Generative models increasingly expose a reasoning effort setting that lets users scale inference-time compute, trading higher cost for potentially improved performance. Users must choose an effort level before knowing whether extra reasoning will help, and even a successful run does not reveal whether the effort purchased was necessary. Reasoning effort is therefore a credence good: buyers observe the outcome but cannot assess the marginal value of the computation they paid for. In this work, we measure the counterfactual effect of effort levels on both proprietary and open-weight models on four benchmarks, spanning single-call reasoning and long-horizon agentic tasks. Effort, it turns out, does not consistently preserve tasks that lower effort solves, can overspend, and can change trajectory behavior. First, we find that although higher effort can raise accuracy in aggregate, it frequently fails on tasks that lower effort solved. Second, on the subset of easy tasks that every effort level solves, higher effort is generally more costly, with the highest effort level costing up to 42x as much as the lowest. Lastly, effort changes not only how many tokens are used, but also how agents solve tasks: at higher effort, agents verify their own work more heavily and more often search for solutions than work through problems directly, both of which lengthen trajectories without necessarily altering the outcome. These findings show that naively choosing the highest level is not only cost-inefficient but also offers no guarantee of the best instance-level performance. A simple alternative, starting at the lowest effort and escalating only after a verified failure, matches or improves on fixed top effort across all models and benchmarks at lower cost for most proprietary models.
~~~~

Attempts 1; active attempt 1; seed 2374654156; stop_reason eos; warnings none

**HOOK** Discover why the best reasoning effort level isn't always clear-cut for generative models.

**PROBLEM** Generative models allow users to adjust effort levels during inference time, but doing so costs extra resources.

**SOLUTION** Researchers found different effort levels impact model performance differently, revealing optimal settings vary across models and tasks.

**IMPACT** This insight helps users avoid overpaying for unnecessary computations, optimizing resource usage and improving task outcomes.

**TAKEAWAY** Always start low with effort levels; moving beyond initial settings requires verification to ensure savings and better performance.

**SOURCE** https://huggingface.co/papers/2610.34491


### 15. #52 github_trending: GENERATED

Title: rddmwmddr/android-ad-cleaner

URL: https://github.com/rddmwmddr/android-ad-cleaner

Description (53 characters):

~~~~text
关掉国产安卓手机系统里的广告、热搜、资讯推荐和营销推送。不 root，可还原，支持 AI 智能体一键执行。
~~~~

Attempts 1; active attempt 1; seed 2291596710; stop_reason eos; warnings none

**HOOK** Android users dream of ad-free browsing without rooting their devices.

**PROBLEM** Ads, search results, news recommendations, and marketing pushes clutter phone home screens.

**SOLUTION** This project automates blocking ads, searches, and other unwanted content using AI; it doesn't require rooting but can be restored easily.

**IMPACT** It offers privacy and convenience for all Android users, especially those concerned about personal data leaks.

**TAKEAWAY** A user-friendly solution for removing annoying notifications from your device’s main screen.

**SOURCE** https://github.com/rddmwmddr/android-ad-cleaner


### 16. #58 github_trending: GENERATED

Title: anhao/ai-pose-gallery-zh

URL: https://github.com/anhao/ai-pose-gallery-zh

Description (50 characters):

~~~~text
中文版 AI 姿势参考图库 · 1439 组 / 2878 张图片 / 完整汉化 · 零依赖静态画廊
~~~~

Attempts 2; active attempt 2; seed 1126284875; stop_reason eos; warnings none

**HOOK** An extensive gallery showcasing Chinese-language AI pose images.

**PROBLEM** There's a growing demand for comprehensive resources related to human poses in Chinese.

**SOLUTION** This project offers a static gallery containing 1439 sets (each set has 2878 images) of annotated human poses, fully translated into Chinese.

**IMPACT** It serves as a valuable reference tool for researchers, developers, and educators creating applications involving human body recognition.

**TAKEAWAY** Perfectly suited for those looking to integrate Chinese language support in their AI pose analysis projects.

**SOURCE** https://github.com/anhao/ai-pose-gallery-zh


### 17. #61 github_trending: GENERATED

Title: andyhuo520/digital-human-koubo

URL: https://github.com/andyhuo520/digital-human-koubo

Description (196 characters):

~~~~text
AI digital-human talking-head videos from one photo: Renoise MCP generation + 5 editing styles + 48 creator-grade packaging components. Agent skill for Claude Code / Codex / OpenClaw / WorkBuddy …
~~~~

Attempts 2; active attempt 2; seed 3509989060; stop_reason eos; warnings none

**HOOK** Digital humans now talk using just a single image.

**PROBLEM** Creating lifelike talking heads requires significant effort and resources.

**SOLUTION** This repo offers an easy way to generate AI digital humans through simple edits.

**IMPACT** Users can create convincing talking heads quickly without complex tech.

**TAKEAWAY** Quick creation of realistic digital human avatars is possible.

**SOURCE** https://github.com/andyhuo520/digital-human-koubo


### 18. #173 huggingface_papers: FAILED

Title: Channel Selection for Mixture-of-Experts Decoding Needs No Calibration Data

URL: https://huggingface.co/papers/2610.37386

Abstract (1680 characters):

~~~~text
Mixture-of-Experts (MoE) models are bottlenecked by loading routed-expert weights from memory during interactive decoding at small batch sizes. Because most intermediate channels in a routed expert contribute little to any single token, channel selectors predict which channels matter and read only their weights, typically keeping channels above a threshold calibrated on offline data. We show that channel selection needs no calibration data. First, a calibrated threshold does not fix how much a selector reads, because the number of channels passing it varies across inputs; Prox with thresholds calibrated for an 18% read budget actually reads only 12.9% on average across our benchmarks. Second, top-k keeps each token's k highest-scoring channels and needs no calibration data. At the calibrated budget, a selector's top-k version matches or beats its threshold version on the same score in 40 of 43 comparisons at 13% and 18% budgets, including all 23 on generation tasks. The top-k versions also avoid the repetition-loop collapse that calibrated thresholds cause on Gemma 4. Calibrating a threshold thus provides neither of the two things selectors use it for: a known read budget and a consistent accuracy gain at that budget. We furthermore introduce a reader built entirely from the model's weights, which screens channels with a ternary sketch and recovers the skipped ones with a low-rank map. Across three post-trained MoE models, our reader retains 98.1% of full-model accuracy at 17.8% of routed-expert reads, with Triton kernels running MoE blocks 1.60 to 1.90x faster than optimized vLLM at batch one and up to 2.69x at larger batches on the same three models.
~~~~

failure_reason: Validation failed after 3 attempts: Completeness: missing segment(s) HOOK

Attempts 3; last attempt 3; seed 1872199737; stop_reason eos

Last attempt, raw output:

~~~~text
[MATCHING] This paper finds a way to speed up mixture-of-experts without needing extra training.
[PROBLEM] Traditional method calibrates a threshold for selecting which channels to decode.
[SOLUTION] Instead, they propose using a top-k approach that doesn't require calibration.
[IMPACT] Their method speeds up decoding while avoiding issues like loop collapses.
[TAKEAWAY] Channel selection doesn’t need calibration, making models faster and better.
[SOURCE] https://huggingface.co/papers/2610.37386
~~~~

### 19. #55 github_trending: FAILED

Title: t3dotgg/tstack

URL: https://github.com/t3dotgg/tstack

Description (67 characters):

~~~~text
The agent skills I use every day. Works with Claude Code and Codex.
~~~~

failure_reason: Validation failed after 3 attempts: Completeness: missing segment(s) HOOK

Attempts 3; last attempt 3; seed 941513529; stop_reason eos

Last attempt, raw output:

~~~~text
[TITLE] Agent Skills Made Easy with tstack
[PROBLEM] Claude Code users need a way to manage their code-based agents efficiently
[SOLUTION] tstack is an agent management system for Claude Code; it creates, configures, and updates agents
[IMPACT] Simplifies the creation and maintenance of multi-agent systems, making development faster
[TAKEAWAY] tstack automates tasks, reducing errors and saving time for developers using Claude Code
[SOURCE] https://github.com/t3dotgg/tstack
~~~~

### 20. #193 huggingface_papers: GENERATED

Title: Rollback: Experience Backtracking in World Models for Policy Improvement

URL: https://huggingface.co/papers/2610.36068

Abstract (1910 characters):

~~~~text
Action-conditioned world models offer a scalable alternative to costly real-world interaction for improving robot policies. However, existing world-model-based methods largely treat world models as forward-only surrogates of the physical environment, leaving untapped a capability no physical environment affords: rewinding to past decision points to explore counterfactual futures. We introduce Rollback, a policy improvement paradigm that turns world models from passive simulators into counterfactual engines: it rolls back to critical decision points, branches into alternative actions, and contrasts their outcomes to attribute success to individual decisions. This concentrates imagination where it matters most and distills counterfactual outcomes into fine-grained, action-level supervision without a separately learned value model. We build a scalable training system that unifies distributed world-model search with asynchronous real-robot execution, forming a self-reinforcing cycle: real-world experience continually sharpens the world model, and a sharper world model in turn drives further policy improvement. We term the world-model side of this cycle test-time physics grounding, a capability that hand-built physics simulators lack: while the world model serves as the training environment, real transitions from the policy it trains correct its dynamics through a lightweight LoRA pipeline. Experiments on three challenging real-world tasks show that Rollback improves success rates over the strongest baseline by an absolute 10.67%, 11.11%, and 11.85% on block extraction, ball tossing, and tabletop curling, respectively, while achieving more stable improvement throughout training. Although initialized from teleoperated demonstrations far below human level, Rollback surpasses the average success rate of human players on both ball tossing and tabletop curling within 8 hours of training.
~~~~

Attempts 1; active attempt 1; seed 3300704735; stop_reason eos; warnings none

**HOOK** A breakthrough method enhances robot policy using backward simulation.

**PROBLEM** Existing world models are forward-looking, unable to backtrack decisions.

**SOLUTION** Rollback introduces a technique that allows models to rewind decisions, compare outcomes, and improve policies.

**IMPACT** This method significantly boosts performance across various robotic tasks, surpassing human levels quickly.

**TAKEAWAY** Rollback leverages world models to make better decisions by understanding what went wrong and why.

**SOURCE** https://huggingface.co/papers/2610.36068


### 21. #9 arxiv: GENERATED

Title: GEPA-Curator: Curated Learning for Self Improving Agents

URL: https://arxiv.org/abs/2610.37651v1

Abstract (1273 characters):

~~~~text
Large Language Models (LLMs) are increasingly used in multi-turn agentic workloads that require sustained interaction with complex environments. Existing reflective prompt optimizers such as GEPA learn from failed rollouts, but agentic failures can also come from prompt weaknesses, harness limitations, stochastic execution, or noisy judges. We argue that such failures may not provide useful learning signal, and may even be harmful; and thus it is essential to curate which tasks are provided to the prompt optimizer for better performance. We introduce GEPA-Curator, a framework that augments the prompt optimizer to select which agent experiences should shape prompt optimization. In particular, GEPA-Curator consists of two components: task curation, which filters out tasks that are likely to provide noisy or unreliable learning signals, and prior success retrieval, which selectively retrieves past successful trajectories for a task and provides them as additional context to the prompt optimizer. We evaluate GEPA-Curator on GoBrowse, ALFWorld, AppWorld, and $τ$-bench, using both Gemini 3.1 Pro and Claude Opus 5 as optimizer models. GEPA-Curator matches or exceeds the mean performance of both baselines, with gains of up to 20.7% over GEPA and 21.2% over ACE.
~~~~

Attempts 1; active attempt 1; seed 2757535581; stop_reason eos; warnings none

**HOOK** This paper tackles challenges faced by LLMs in complex interactions.

**PROBLEM** Existing methods rely solely on failed rollouts for learning.

**SOLUTION** GEPA-Curator selects tasks based on reliability and past successes.

**IMPACT** It improves agent performance across various benchmark tests.

**TAKEAWAY** Curation enhances learning efficiency through selective experience.

**SOURCE** https://arxiv.org/abs/2610.37651v1


### 22. #10 arxiv: GENERATED

Title: Can LLMs Uncover Hidden Physical Laws through Free Exploration?

URL: https://arxiv.org/abs/2610.37649v1

Abstract (1186 characters):

~~~~text
Scientific discovery often begins with an unexpected observation that prompts a new research question. In a world with altered physical laws, can large language models (LLMs) notice unexpected behavior, such as heavier objects falling more slowly, and discover the law through experiments without being told what to investigate? To evaluate this ability, we introduce LongChang, an automated framework that creates simulated worlds with altered physics, where one or more laws differ from ordinary physics. The evaluated LLMs act as explorers, manipulating objects and building tools to investigate their own questions without research tasks or hints about these laws. Separate LLM agents generate and review scenes, review tool designs, and evaluate reports for correctness and experimental support using the altered physical laws and exploration records. These records guide scene evolution for further exploration, allowing the full cycle to run without human intervention. Among 12 LLMs, GPT-6-Astra achieves a discovery rate of 16.7%, while the other 11 score 0%. The exploration records reveal uninvestigated anomalies and only partial identification of the altered physical laws.
~~~~

Attempts 1; active attempt 1; seed 1083867136; stop_reason eos; warnings none

**HOOK** Scientists wonder if AI can learn hidden truths like Newton's laws.

**PROBLEM** How do you teach AI to find strange behaviors and uncover hidden rules?

**SOLUTION** They created virtual labs where AIs explore, observe, make tools, and test ideas.

**IMPACT** This could lead to faster discoveries, especially in fields needing new insights.

**TAKEAWAY** Only GPT-6-Astra came close to finding hidden laws; rest failed completely.

**SOURCE** https://arxiv.org/abs/2610.37649v1


### 23. #11 arxiv: GENERATED

Title: Scaling Laws for Tool-Use Agents via Controllable Environment Synthesis

URL: https://arxiv.org/abs/2610.37648v1

Abstract (1173 characters):

~~~~text
We explore how to build performant large language model (LLM) tool-use agents that complete complex, multi-step tasks. Specifically, we study how data composition in synthetically generated tool-use environments affects the training of such agents. To do so, we propose the SynthAPI pipeline, which explicitly controls the diversity of generated environments along the axes of tools, tasks, and the databases on which the tools operate. By systematically varying SynthAPI's generation controls in 458,752 tasks across 849 trained models of four different sizes, we derive a scaling law that predicts downstream tool-use agent generalization based on the scale and composition of the synthesized environments. These predictable relationships reveal several lessons for scaling tool-use agent data. As data budgets grow, scaling tool and database diversity becomes more effective than increasing the number of tasks, and increasing data complexity yields larger gains. Scaling according to these findings yields agents that outperform models trained on data from prior work in large-scale tool-use agent and synthetic environment generation across four evaluation benchmarks.
~~~~

Attempts 1; active attempt 1; seed 3042843391; stop_reason eos; warnings none

**HOOK** Discovering the magic behind building smart agents that solve tough problems!

**PROBLEM** Crafting efficient large language model (LLM) tool-use agents capable of tackling intricate, multi-stage challenges.

**SOLUTION** Developed the SynthAPI pipeline, allowing controlled creation of diverse tool-use environments, affecting LLMs' training process.

**IMPACT** Reveals a scalable method to improve LLMs' performance by balancing tool variety and data complexity, useful for enhancing AI systems.

**TAKEAWAY** Data growth benefits more from expanding tool types and task complexity than simply adding more tasks.

**SOURCE** https://arxiv.org/abs/2610.37648v1


### 24. #20 arxiv: GENERATED

Title: VideoLVR: Latent Visual Reasoning over Grounded Video Evidence

URL: https://arxiv.org/abs/2610.37613v1

Abstract (1847 characters):

~~~~text
Chain-of-thought reasoning has substantially advanced video understanding in multimodal large language models (MLLMs). However, language-based reasoning traces do not provide a reliable mechanism for models to revisit relevant visual evidence, leading to visual forgetting and impairing their ability to reason over video content. Existing approaches maintain visual grounding during reasoning in two main ways: they either refer to evidence using textual coordinates, which specify symbolic locations rather than the visual content itself, or reinsert cropped regions or frames into the multimodal context, preserving visual details at the cost of substantial context expansion. To address these limitations, we introduce VideoLVR, which constructs latent visual evidence from local regions at relevant video moments, thereby providing visual support for intermediate reasoning steps. To supervise latent visual evidence generation, we introduce a visual token prediction objective that formulates visual token reconstruction as prediction over a vocabulary derived from the input video, thereby unifying visual evidence reconstruction and text generation within the same token prediction framework. This shared prediction framework enables MLLMs to reason over interleaved text tokens and latent visual states while integrating evidence from different moments. We further extend VideoLVR to reinforcement learning by treating sampled visual tokens as actions alongside text tokens and jointly optimizing the policy using final-answer rewards. By efficiently revisiting task-relevant visual information during reasoning, VideoLVR improves video understanding without substantially expanding the multimodal context. Experiments on multiple video benchmarks demonstrate its effectiveness, especially on tasks requiring fine-grained visual evidence.
~~~~

Attempts 1; active attempt 1; seed 1964629040; stop_reason eos; warnings none

**HOOK** Video understanding could benefit greatly from improved methods that don't forget key visual details.

**PROBLEM** Language-based reasoning fails to reliably recall relevant visual evidence, causing model to "forget" important visual data.

**SOLUTION** VideoLVR uses latent visual evidence generated from specific video moments to aid reasoning, avoiding full-text expansion.

**IMPACT** Enhances video comprehension without needing massive amounts of additional context; useful for various video-related applications.

**TAKEAWAY** VideoLVR provides efficient means for models to revisit and utilize visual evidence, improving overall performance.

**SOURCE** https://arxiv.org/abs/2610.37613v1


### 25. #38 arxiv: GENERATED

Title: Collective Dynamics of Self-Reinforcement: How Cross-Task Coupling Drives Policy Collapse in Unsupervised RLVR

URL: https://arxiv.org/abs/2610.37553v1

Abstract (1813 characters):

~~~~text
Label-free reinforcement learning with verifiable rewards (RLVR) rewards a language model for agreeing with its own majority vote. It improves reasoning at first but eventually collapses: the self-assessed reward goes to one while accuracy falls, often until the model gives the same answer to every problem. The collapse appears only when training uses many problems. We explain this dataset-size dependence as a collective instability. In a solvable many-problem model in which problems share parameters, a population whose problems prefer different answers amplifies any shared perturbation for as long as the population-averaged slope $\langle F'\rangle$ of the single-problem self-reinforcement drift $F$ is positive. This holds while problems are still uncertain about their answers. Per-problem sharpening, slowed by $1/N$ for $N$ training problems, races against the shared mode, which grows at a rate $\proptoλ^2$ independent of $N$, where $λ$ is the strength of the shared coupling. This yields a critical number of problems $N_c\simeq\ln(1/δ)/(λ^2G)$, where $δ$ seeds the shared mode and $G$ decreases with the initial confidence. Simulations of the model confirm the predictions: a sharp transition, $N_c\proptoλ^{-2}$ up to a logarithmic correction, a single critical amplification $λ^2NG$ across couplings, confidence profiles and training variants, a logarithmic dependence on batch size, and no collapse for confident initial models. A kernel version of the theory identifies a protective coupling (generalization of sharpening) and a marginal-entropy bonus that stabilizes the uniform collective mode. In label-free RL of a small Transformer, removing the shared direction prevents collapse entirely, restoring it causes collapse, and collapse grows with training-set size and base-model entropy.
~~~~

Attempts 1; active attempt 1; seed 1072281200; stop_reason eos; warnings none

**HOOK** This study explores why certain machine learning models might suddenly stop working correctly.

**PROBLEM** When trained on multiple tasks simultaneously, some models can start giving incorrect answers.

**SOLUTION** The researchers found that this happens because all the tasks try to agree too much with each other.

**IMPACT** Understanding these dynamics could help prevent similar issues in future machine learning systems.

**TAKEAWAY** Models can stabilize if they don't try to copy each other's decisions too closely.

**SOURCE** https://arxiv.org/abs/2610.37553v1


### 26. #191 huggingface_papers: GENERATED

Title: LociArt: A Unified Paradigm for Free-Style Local Video Stylization

URL: https://huggingface.co/papers/2610.36456

Abstract (1748 characters):

~~~~text
Video stylization typically transforms entire scenes, while local artistic editing requires precise region--style association, spatial control, and temporal consistency. We introduce LociArt, a unified paradigm for free-style local video stylization that explicitly specifies where to stylize and what style to apply while preserving non-target content. At its core, GRNStyle builds on Generative Refinement Networks (GRN) and introduces a polar style-aware mask that embeds style identities as equal-norm directions within selected regions. Complementary representation--geometry conditioning combines encoded mask features with raw-mask spatial support, integrating spatiotemporal context with geometric control. To provide paired supervision, we develop an automated pipeline combining global stylization, video object removal, matting, and compositing, and construct the LociArt-100K Dataset with 100K local stylization pairs. We further establish the LociArt Benchmark, comprising 80 source videos and 84 target masks covering 168 foreground/background stylization cases, with a Style Prototype Similarity (SPS) evaluation scheme for regional style quality and complementary measures of non-target preservation and temporal consistency. Experiments show that GRNStyle outperforms existing methods in regional style quality and spatial control while maintaining strong temporal consistency. Qualitative examples further illustrate joint stylization of multiple regions with the same or different learned styles, despite training only on single-region, single-style pairs. Together, these components provide a unified foundation for learning and evaluating controllable local video stylization. Project page: https://higherhu.github.io/lociart/.
~~~~

Attempts 3; active attempt 3; seed 1882020031; stop_reason eos; warnings none

**HOOK** Uniquely, LociArt allows artists to edit just parts of a video clip, making artistry more precise.

**PROBLEM** Current methods either transform all scenes uniformly or lack fine-grained control over specific parts.

**SOLUTION** LociArt uses a special mask to decide which parts get styled and how much they should look like other images, ensuring everything else stays untouched.

**IMPACT** This tool lets creators make videos more interesting by changing colors, shadows, and textures selectively, improving visual storytelling.

**TAKEAWAY** By finely controlling style application, LociArt offers unprecedented creative freedom in video editing.

**SOURCE** https://huggingface.co/papers/2610.36456


### 27. #54 github_trending: GENERATED

Title: designfuchen/word-atlas

URL: https://github.com/designfuchen/word-atlas

Description (130 characters):

~~~~text
词光 · Word Atlas — Illustrated IELTS vocabulary with 7,298 words, UK/US audio and FSRS review. Open-source app + CC BY 4.0 dataset.
~~~~

Attempts 1; active attempt 1; seed 7063748; stop_reason eos; warnings none

**HOOK** Word maps for learning English? This looks promising!

**PROBLEM** Many learners struggle with IELTS vocab but lack resources.

**SOLUTION** A visual word atlas tool featuring over 7,000 words.

**IMPACT** Helps users visualize relationships between words, aiding retention.
[TAUGHT ME] By using visuals, we can enhance understanding and memorization.

**TAKEAWAY** Check out the project's source code for more info.

**SOURCE** https://github.com/designfuchen/word-atlas


### 28. #62 github_trending: GENERATED

Title: DenisSergeevitch/ex-ussr-kinship-research

URL: https://github.com/DenisSergeevitch/ex-ussr-kinship-research

Description (182 characters):

~~~~text
Evidence-first genealogy skill for AI agents (Codex, Claude Code): church books, civil, military, deportation and repression records across the former USSR. Replies in your language.
~~~~

Attempts 1; active attempt 1; seed 341381253; stop_reason eos; warnings none

**HOOK** Discover fascinating genealogical data from Russia's past with DenisSergeevitch's project.

**PROBLEM** Genealogists face challenges researching kinship relations within the vast territory of the former Soviet Union.

**SOLUTION** This repository offers an AI-based tool for analyzing historical documents like church books, civil records, and more.

**IMPACT** It aids researchers and enthusiasts in tracing family histories across multiple countries post-Soviet era.

**TAKEAWAY** Codex-style tools combined with extensive historical datasets make complex family research accessible.

**SOURCE** https://github.com/DenisSergeevitch/ex-ussr-kinship-research


### 29. #155 huggingface_papers: GENERATED

Title: h1: A Taste of the Bitter Lesson in Automated Theorem Proving

URL: https://huggingface.co/papers/2610.35962

Abstract (1577 characters):

~~~~text
While progress in informal mathematics has come largely from scaling the chain-of-thought and agentic reasoning of frontier language models, formal theorem proving has increasingly relied on human-designed workflows around these models, such as planning, decomposition, and orchestrating specialized provers. This raises a bitter-lesson question: can a simple agentic loop that scales test-time compute match these workflows? The answer matters as formal verification must scale to keep up with frontier models producing research mathematics, yet new workflows rarely settle it, as their gains are often confounded with stronger models or more compute. We study this question with h1, a simple harness that gives a model an efficient interface to Lean 4 and keeps it working through verifier feedback and self-reflection, without imposing a decomposition or search structure. h1 reaches state-of-the-art results on PutnamBench, FATE-X, and FormalConjectures100-Solved, settles eight open problems in FormalConjectures, and, at matched models, matches or outperforms specialized workflows such as Goedel-Architect and AlphaProof Nexus, surprisingly showing that a single attempt (pass@1) can often scale to solve open problems. Through ablations and matched-model comparisons with Claude Code and AxProverBase, we find that simplicity alone is not enough: an efficient Lean interface largely determines cost and solve rate. We thus recommend that future work evaluate frontier models with efficient execution feedback before prescribing workflows, at the risk of bitter lessons.
~~~~

Attempts 1; active attempt 1; seed 3694816511; stop_reason eos; warnings none

**HOOK** New insights into automated theorem proving reveal surprising capabilities of AI models.

**PROBLEM** Current methods rely heavily on human-designed workflows, which may hinder scalability.

**SOLUTION** h1 introduces a simple framework that leverages AI models' scaling potential while maintaining efficiency.

**IMPACT** It shows AI models can compete with traditional workflows in solving complex mathematical problems.

**TAKEAWAY** Efficiency and streamlined interfaces are key factors in matching human-level performance.

**SOURCE** https://huggingface.co/papers/2610.35962


### 30. #56 github_trending: GENERATED

Title: interplains/Zero-Breach-Toolkit

URL: https://github.com/interplains/Zero-Breach-Toolkit

Description (142 characters):

~~~~text
Free, open-source, offline checks for traces of known mercenary spyware. Works on Windows, macOS and Linux, Android phones and iPhone backups.
~~~~

Attempts 1; active attempt 1; seed 4172822642; stop_reason eos; warnings none

**HOOK** Zero-Breach Toolkit promises to protect your devices from hidden spyware without an internet connection.

**PROBLEM** Many devices fall prey to unknown spying tools installed by mercenaries during off-the-record meetings.

**SOLUTION** This toolkit offers automated offline checks for common spyware across various platforms including smartphones.

**IMPACT** It helps users safeguard their digital privacy and security against unauthorized monitoring.

**TAKEAWAY** Free and accessible, anyone can protect their devices using Zero-Breach Toolkit.

**SOURCE** https://github.com/interplains/Zero-Breach-Toolkit


### 31. #51 github_trending: FAILED

Title: JustAResearcher/gpu-unlock-ada

URL: https://github.com/JustAResearcher/gpu-unlock-ada

Description (100 characters):

~~~~text
GPU tensor unlock source for RTX 4090 and experimental RTX 4070 Ti SUPER; firmware generated locally
~~~~

failure_reason: Validation failed after 3 attempts: Completeness: missing segment(s) HOOK, PROBLEM, SOLUTION, TAKEAWAY

Attempts 3; last attempt 3; seed 707361226; stop_reason eos

Last attempt, raw output:

~~~~text
[GUESS] This project unlocks GPU performance secrets for advanced GPUs.
[PROB] It aims to improve rendering efficiency on high-end graphics cards.
[SOLN] Source code generates local firmware for unlocking GPU capabilities.
[IMP] Users can tweak settings to enhance RTX 4090's performance.
[IMPACT] Tweaking offers advantages like faster frames in games & simulations.
[TAKE] Essential for developers aiming to maximize RTX 4090's potential.
[SOURCE] https://github.com/JustAResearcher/gpu-unlock-ada
~~~~

### 32. #198 huggingface_papers: GENERATED

Title: ParetoRSI-Gym: Can AI Agents Improve Language Models Across Multiple Domains?

URL: https://huggingface.co/papers/2610.34386

Abstract (1489 characters):

~~~~text
Recursive self-improvement (RSI) requires an agentic system to design, train, and evaluate its own successor. Data-driven post-training is a central part of that loop, yet existing evaluations measure it on a single benchmark, where an agent selects from a static pool or distills a stronger model to push one score up in one run. Real post-training is multi-domain, and a gain in one domain has to be weighed against a regression in another. We propose ParetoRSI-Gym, in which an agent searches for data, curates it, trains, reads back per-domain results, and repeats, with everything but the data held fixed: the initial LLM, the five domains (math, code, finance, medicine, science), the toolset, and the SFT pipeline. Generalization benchmarks in each domain separate capability gains from overfitting to the scores the agent optimizes against. Across three agent systems, three base models, five rounds and multiple seeds, the strongest system, Claude Code with Opus-5, raises the generalization scores of its proxy-best checkpoint by 9.2% relative to the starting model (+2.3 absolute points), averaged with equal weight over three base models and five domains, with a single-domain relative gain of up to 63% (medicine on Ministral-3-3B). Further analysis shows that the harness matters as much as the model it drives, and that each agent keeps a unique data selection strategy. We see our work as a step towards evaluation of RSI systems in real-world machine learning engineering.
~~~~

Attempts 1; active attempt 1; seed 540587631; stop_reason eos; warnings none

**HOOK** This study tackles recursive self-improvement using language models across various fields.

**PROBLEM** Traditional methods evaluate agents on isolated benchmarks, ignoring real-world complexities.

**SOLUTION** ParetoRSI-Gym uses multi-domain tests and curation techniques to improve performance robustly.

**IMPACT** It offers a more realistic view of AI's capabilities and potential improvements in real-world applications.

**TAKEAWAY** Evaluating AI through diverse tasks helps understand true strength and adaptability better.

**SOURCE** https://huggingface.co/papers/2610.34386


### 33. #59 github_trending: GENERATED

Title: morganlinton/BeautifulRust

URL: https://github.com/morganlinton/BeautifulRust

Description (173 characters):

~~~~text
Agent Skills that teach coding agents to write, review, and port idiomatic Rust, plus a tested clippy config. Works with Claude Code, Codex, Copilot, Cursor, and Gemini CLI.
~~~~

Attempts 2; active attempt 2; seed 3355837372; stop_reason eos; warnings none

**HOOK** Discover BeautifulRust, an innovative tool enhancing coding skills.

**PROBLEM** Coding agents face challenges in writing, reviewing, and porting idiomatic Rust code.

**SOLUTION** Agent Skills teach coding agents using various tools like Claude Code, Codex, Copilot, Cursor, and Gemini CLI.

**IMPACT** Improves efficiency and consistency in Rust development across different platforms.

**TAKEAWAY** BeautifulRust supports multi-platform code learning through agent skills.

**SOURCE** https://github.com/morganlinton/BeautifulRust


### 34. #187 huggingface_papers: FAILED

Title: Nemotron-Labs-Diffusion-Uni: Elastic Self-Refining Unified Diffusion LLM with Cross-Paradigm On-Policy Distillation

URL: https://huggingface.co/papers/2610.36466

Abstract (1177 characters):

~~~~text
We propose Nemotron-Labs-Diffusion-Uni (NLD-Uni), a unified discrete diffusion large language model (DLLM) for visual understanding and generation tasks. Compared with prior unified diffusion models, NLD-Uni introduces two major innovations. First, we propose a unified cross-paradigm on-policy distillation (OPD) framework that successfully transfers the visual understanding ability of autoregressive VLMs and visual generation ability of continuous flow models, to a unified DLLM. Second, NLD-Uni incorporates a novel progressive self-refining diffusion process that gradually corrupts each token across multiple steps during training, as opposed to adopting the conventional masked diffusion formulation that directly corrupts a clean image token to an uninformative mask token. At inference, this design allows NLD-Uni to make intermediate commit to a token, enabling progressive self-refinement for better visual quality. Through extensive experiments, we show that NLD-Uni achieves state-of-the-art performance among unified DLLMs on diverse tasks including visual question-answering, multi-modal reasoning, object grounding, text-to-image generation, and image editing.
~~~~

failure_reason: Validation failed after 3 attempts: Parse: the output could not be parsed into the six marked segments

Attempts 3; last attempt 3; seed 2673132814; stop_reason eos

Last attempt, raw output:

~~~~text
[NEMOTRON OFFERS A UNIFIED MODEL FOR VISUAL UNDERSTANDING AND GENERATION]
[UNIFYING DIFFERENT TYPES OF LANGUAGE MODELS MEANS BETTER PERFORMANCE]
[NLD-UNI USES CROSS-PARADIGM ON-POLICY DISTILLATION TO TRANSFER VISUAL KNOWLEDGE]
[IT INTEGRATES PROGRESSIVE SELF-REFINEMENT THAT IMPROVES VISUAL QUALITY]
[NLD-UNI SETS NEW STANDARDS IN VISION TASKS LIKE IMAGE EDITING AND QA]
[LEARN MORE AT HUGGING FACE PAPERS LINK]
~~~~

### 35. #162 huggingface_papers: GENERATED

Title: RynnWorld-Latent: A Cross-Embodiment World Model Conditioned on Universal Latent Actions

URL: https://huggingface.co/papers/2610.36791

Abstract (1692 characters):

~~~~text
Learning controllable world dynamics from heterogeneous interaction videos is challenging because robot embodiments use incompatible action spaces, while human videos lack native control labels. We present RynnWorld-Latent, a cross-embodiment video world model that uses the 3D-grounded latent actions introduced by RynnLAM as a shared conditioning interface. This representation enables joint pretraining on human interaction videos, robot demonstrations, and simulation rollouts without requiring a common native action space. Built on a pretrained video transformer, RynnWorld-Latent combines global action tokens with an identity-initialized local pathway that aligns actions with future video latents. We pretrain on 23 datasets comprising approximately 553.5M frames and adapt the model to target robots through post-training. The framework supports two data-generation routes: digital teleoperation uses target robot commands to generate action-video demonstrations, while latent-action synthesis transfers source motion to an edited initial frame and pairs the resulting rollout with retargeted pseudo robot actions. Experiments show improved video prediction metrics on public benchmarks and two real-robot platforms, alongside qualitative action following when different action sequences share the same initial observation. Synthetic mid-training improves policy success rates on LIBERO and LIBERO-Plus, and both generation routes improve real-world policy success rates over real-demonstration-only training in the evaluated settings. These results support universal latent actions as a scalable interface for learning controllable visual dynamics across heterogeneous embodiments.
~~~~

Attempts 1; active attempt 1; seed 1271761009; stop_reason eos; warnings none

**HOOK** Imagine controlling a robot's movements just by watching someone interact with it.

**PROBLEM** Current methods struggle when robots and humans perform differently, missing consistent ways to control visuals.

**SOLUTION** Introduce RynnWorld-Latent which learns from various sources using shared hidden actions to predict videos better.

**IMPACT** Enhances ability to control robotic systems through diverse inputs like human demonstrations or simulations.

**TAKEAWAY** Universal hidden actions make learning and controlling visual dynamics possible across different embodied systems.

**SOURCE** https://huggingface.co/papers/2610.36791


### 36. #2 arxiv: GENERATED

Title: ThinkWorld: World Imagination Reinforces Chain-of-Dynamics Reasoning

URL: https://arxiv.org/abs/2610.37666v1

Abstract (1332 characters):

~~~~text
Vision-Language-Action (VLA) models have made substantial progress in robotic manipulation, but their generalization remains constrained by the diversity and coverage of action-labeled robot demonstrations. Human videos provide much broader behavioral and environmental experience, while learning from them faces a fundamental trade-off between scalable data and explicit action grounding. We introduce ThinkWorld, a VLA learning framework that grounds action reasoning in world dynamics and strengthens it through reinforcement learning with world imagination. ThinkWorld represents each action thought as a Chain-of-Dynamics (CoD), a sequence of discrete motion tokens that captures the intermediate dynamics connecting the current world to a future state and serves as a common action representation across embodiments. We first initialize CoD with action-labeled demonstrations, then predict the future induced by each CoD and reinforce those whose predictions better match the observed outcome. This enables videos without action annotations to provide direct supervision from observed state transitions, allowing human and robot experience to refine the same reasoning space. Experiments in simulation and on real robots demonstrate effective human-to-robot transfer and strong generalization to unseen tasks and environments.
~~~~

Attempts 1; active attempt 1; seed 3322203991; stop_reason eos; warnings none

**HOOK** Imagine robots learning actions from watching humans, just like kids learn from playmates.

**PROBLEM** Current VLA models struggle when they don't see labeled examples, limiting their adaptability.

**SOLUTION** ThinkWorld uses a special chain called CoD to understand what's happening in scenes, improving learning from unmarked videos.

**IMPACT** It helps robots gain more versatile skills, making them better helpers in unknown situations.

**TAKEAWAY** By using learned dynamics, ThinkWorld enhances understanding of scenarios without needing extra training.

**SOURCE** https://arxiv.org/abs/2610.37666v1


### 37. #14 arxiv: GENERATED

Title: Metacognitive Decoding: Efficient Inference for Diffusion Language Agents

URL: https://arxiv.org/abs/2610.37642v1

Abstract (1005 characters):

~~~~text
Diffusion language models offer a promising path to efficient agents through parallel token generation. However, efficient interaction requires adapting both where computation is spent and how much text is generated. We introduce a metacognitive controller that guides diffusion generation according to the needs of the current response and the agent's interaction with the environment. It learns when to finalize tokens and how far generation should extend, reducing overall computation within responses. Our controller, a lightweight plug-in for the diffusion backbone, is trained on agent trajectories to balance correctness and generation cost. This approach connects the agent's generation process to the interaction the agent serves. Experiments across five benchmarks demonstrate that our approach reduces inference FLOPs by 20.6% on average compared with the most efficient baseline, while maintaining competitive task accuracy. Ablation studies further validate the effectiveness of our approach.
~~~~

Attempts 1; active attempt 1; seed 3836561010; stop_reason eos; warnings ["WARNING: Unverified number: '20%' does not appear in the abstract or the source signals"]

**HOOK** Imagine if your chatbot could decide better when to stop talking based on what it just said.

**PROBLEM** Existing chatbots often generate too much text without considering their audience’s needs.

**SOLUTION** This study introduces an AI helper (controller) that decides when to finish generating text during conversations.

**IMPACT** By learning from past interactions, this system cuts down unnecessary computations by up to 20%, saving resources and improving efficiency.

**TAKEAWAY** An adaptive AI guide helps chatbots optimize their responses, making them smarter and faster.

**SOURCE** https://arxiv.org/abs/2610.37642v1


### 38. #15 arxiv: GENERATED

Title: Repurposing Video Diffusion Transformers for Cross-View Temporal Object Correspondence

URL: https://arxiv.org/abs/2610.37633v1

Abstract (1313 characters):

~~~~text
Cross-view object correspondence identifies the same object across views. However, existing methods often rely on frame-wise matching or sequential tracking, which can propagate correspondence errors under appearance changes or occlusions. Therefore, we introduce cross-view temporal object correspondence, which requires preserving object identity across both views and time from a query mask. To address this, we propose XTrack, a unified framework which repurposes a pretrained video DiT with semantic and spatiotemporal priors for RGB-to-mask latent transport, jointly modeling cross-view matching and temporal tracking. However, naive video DiTs do not guarantee accurate cross-view grounding and often attend to semantically similar yet incorrect objects across views. Thus, we introduce focal cross-view attention alignment, hard negative conditioning, and local context crop strategies to ensure reliable grounding. Finally, beyond these architectural enhancements, we also tackle the lack of dense annotation by introducing a pseudo-label curation pipeline that converts sparse Ego-Exo4D annotations into dense supervision to enable effective video-level training. Our results demonstrate the effectiveness of XTrack as a unified framework, ensuring robust temporal consistency and identity preservation.
~~~~

Attempts 2; active attempt 2; seed 3017084170; stop_reason eos; warnings none

**HOOK** This paper tackles tricky problems with object recognition across different camera angles.

**PROBLEM** Current methods struggle when objects change appearance or get covered up.

**SOLUTION** They present XTrack, using pre-trained video diffusion transformers (DiTs) but making them smarter.

**IMPACT** XTrack ensures correct identification of objects over time, even with challenges like changing appearances.

**TAKEAWAY** By refining DiTs, they create a system that's useful for anyone needing accurate object tracking.

**SOURCE** https://arxiv.org/abs/2610.37633v1


### 39. #18 arxiv: GENERATED

Title: Rare, Relevant, and Still Wrong: How Memory Fails LLM Group Decisions

URL: https://arxiv.org/abs/2610.37624v1

Abstract (1501 characters):

~~~~text
When an LLM group's discussion is compressed into a short memory for a final decision maker, what should the memory keep? Two natural heuristics keep the rarest claims or the claims relevant to the decision criteria. On hidden-profile tasks both look attractive, because how widely a fact is held is confounded with whether it helps. We introduce CrossProfile, a diagnostic benchmark of 60 templates with automatically verified answer keys, in which the ownership of supporting, decoy, and irrelevant facts is crossed while their text is held fixed (480 tasks). Across Qwen2.5-7B, Llama-3.1-8B, and two DeepSeek models, both heuristics fail in predictable places. Selecting by relevance readmits decoys, because decoys are on topic: even a perfect relevance filter loses 23 to 31 points to rarest-first selection in the classic hidden-profile configuration. Rarest-first selection is no better than random selection on average and wins only where the rare facts happen to be the useful ones. In both cases accuracy follows the balance of evidence the memory keeps, not the policy that kept it. The decision model adds a third failure, a form of social proof: it gives extra weight to facts attributed to many agents. Removing the attribution tags, or reassigning them at random with line order fixed, raises accuracy in the classic configuration by 13 to 24 points. In natural discussions the evidence is lost before any memory acts: the complete transcript yields lower accuracy than no notes at all.
~~~~

Attempts 1; active attempt 1; seed 1619938442; stop_reason eos; warnings none

**HOOK** This study reveals interesting failures when summarizing long discussions.

**PROBLEM** Models struggle when deciding based on limited summaries of opinions.

**SOLUTION** Researchers developed CrossProfile benchmarks to test decision-making.

**IMPACT** Understanding these issues could improve AI systems' fairness.
[TAUGHT ME] Decision rules aren't always optimal; they lose valuable info.

**TAKEAWAY** Always consider full context for best decision making.

**SOURCE** https://arxiv.org/abs/2610.37624v1


### 40. #21 arxiv: GENERATED

Title: EnvSched: Environment-Aware Scheduling for Rollout-Efficient Agent Reinforcement Learning

URL: https://arxiv.org/abs/2610.37609v1

Abstract (1815 characters):

~~~~text
As executable environments for language agents scale, generating and verifying their rollouts becomes increasingly expensive. Under finite rollout budgets, this raises an important question: can data management at the environment level make agentic reinforcement learning (RL) more efficient by organizing, evaluating, and scheduling task instances together with the environments that determine their tools, states, transitions, and verification? To address this question, we introduce EnvSched (Environment-aware Scheduling), an online scheduler that learns from rollout history. EnvSched assigns scheduling value through two complementary modeling choices: exploitation prioritizes tasks likely to provide informative reward differences, while coverage spreads each batch across underobserved environments and interaction patterns. EnvSched organizes environment--task pairs as nodes in a dual-relation graph, with within-environment edges capturing task semantics and shared tool, state, and verifier structure, and cross-environment edges capturing abstract execution and reward topology. By propagating historical rollout statistics along both edge types, it predicts within-task reward variance. These predictions guide a scheduler that allocates each batch to tasks with high predicted reward variance and underobserved environments and tasks. Environment quotas and a similarity penalty further limit concentration and redundancy, yielding informative and diverse batches without additional pilot rollouts. In RL on Qwen3-8B, EnvSched achieves an average score of 48.81 across BFCL-v3, tau-Bench, and ACEBench-Agent after 40 training steps, exceeding the highest score attained by random task selection after 120 steps. It also improves downstream performance across model sizes at the same training budget.
~~~~

Attempts 1; active attempt 1; seed 1969148183; stop_reason eos; warnings none

**HOOK** This paper tackles challenges faced by language agents interacting with large-scale environments.

**PROBLEM** Generating and validating rollouts become costly when using complex environments.

**SOLUTION** EnvSched learns to schedule tasks efficiently by analyzing past outcomes and predicting future rewards.

**IMPACT** Achieves better scores in different benchmarks than random selection methods.

**TAKEAWAY** EnvSched optimally allocates resources based on predictive analysis of task outcomes.

**SOURCE** https://arxiv.org/abs/2610.37609v1


### 41. #24 arxiv: FAILED

Title: GAS-PFN: Graph-Aware Spatiotemporal Prior-Data Fitted Networks for Zero-Shot Traffic Forecasting

URL: https://arxiv.org/abs/2610.37598v1

Abstract (1918 characters):

~~~~text
Traffic forecasting requires modeling complex temporal dynamics and the spatial dependencies imposed by road topology. Supervised graph-based models achieve strong performance, but are often trained for a particular dataset and sensor graph, making deployment to new or evolving networks costly. Prior-Data Fitted Networks (PFNs) offer a zero-shot alternative by learning in-context inference from synthetic task priors, which provide an explicit mechanism for encoding domain-specific assumptions. Existing forecasting PFNs, however, do not explicitly represent the graph-structured dependencies governing traffic dynamics. To combine graph-aware traffic modeling with zero-shot adaptation, we introduce the Graph-Aware Spatiotemporal Prior-Data Fitted Network (GAS-PFN). GAS-PFN incorporates sampled road topology into its synthetic task prior through random-walk diffusion, teaching the model to learn graph-coupled dynamics during pretraining. Its co-designed inference architecture uses two mask-conditioned passes through a shared Transformer backbone to separately model sensor-specific temporal dynamics and spatiotemporal interactions among neighboring sensors before integrating their representations for prediction. This design enables GAS-PFN to use target-network structure and context without parameter updates. Across six benchmarks at the 90-minute horizon, GAS-PFN reduces MSE by 34.0% on average relative to TimePFN, its closest PFN-based predecessor. It also reduces MSE by 27.7% on average relative to four recent industry-developed general-purpose zero-shot forecasters. In this comparison, all models receive 90 minutes of contiguous recent history, and any additional context is drawn from each dataset's chronological training split. These results indicate that aligning PFN priors and inference architectures with graph structure improves in-context learning for zero-shot traffic forecasting.
~~~~

failure_reason: Validation failed after 3 attempts: Parse: the output could not be parsed into the six marked segments

Attempts 3; last attempt 3; seed 3026332677; stop_reason eos

Last attempt, raw output:

~~~~text
[GAS-PFN tackles zero-shot traffic forecasting by combining graph-awareness with PFNs.] 
[Traffic forecasts struggle with complex dynamics and spatial road topologies, needing tailored datasets and sensor graphs.] 
[It learns from synthetic tasks using random walk diffusion and pretrain on graph structure, then refines predictions using shared Transformer backbones.] 
[Improves accuracy across real-world scenarios without re-training on specific data, useful for smart cities and transportation systems.] 
[Graph-aware PFNs adapt traffic dynamics for unseen networks efficiently, enabling robust zero-shot forecasting.] 
[Read more at https://arxiv.org/abs/2610.37598v1]
~~~~

### 42. #30 arxiv: GENERATED

Title: As the Story Unfolds: Watching a Film and Identifying Characters as a Human Does

URL: https://arxiv.org/abs/2610.37579v1

Abstract (1094 characters):

~~~~text
Films introduce characters incrementally as they progress. We study the problem of identifying principal characters and assigning their names directly from the movie itself, without using external cast lists, actor photographs, or pre-built character banks. We introduce the character naming task: given a name mentioned in dialogue and the associated video context, the model must determine which visible character bears that name. This task is challenging because name resolution often depends on cinematic cues such as shot-reverse-shot structure, self-introduction, direct address, third-party reference, gaze, and temporal continuity. We provide a dataset and annotations for evaluating character naming and first character appearances, develop a video-and-dialogue model for the task, and compare it with proprietary multimodal large language models. We further introduce a progressive framework for building a character bank as the film unfolds. Together, these contributions support online, human-like movie understanding in which character identities are inferred from the film itself.
~~~~

Attempts 1; active attempt 1; seed 1413846942; stop_reason eos; warnings none

**HOOK** A fascinating approach to identify characters in movies automatically.

**PROBLEM** Traditional methods rely on external data like cast lists or photo references.

**SOLUTION** Researchers propose a method using video context and dialogues alone.

**IMPACT** Enhances movie comprehension systems, supporting human-like experiences.

**TAKEAWAY** They developed a system to infer character identities through films.

**SOURCE** https://arxiv.org/abs/2610.37579v1


### 43. #32 arxiv: GENERATED

Title: TeamGym: A Gym for Team Decision-Making by AI Agents with Distributed Information

URL: https://arxiv.org/abs/2610.37571v1

Abstract (1745 characters):

~~~~text
Many real-world decisions require teams to integrate information distributed across participants. Yet AI agents are still primarily trained and benchmarked in isolation. We introduce TeamGym, an environment for evaluating and training language model-based agents on team decision-making problems constructed from real-world legal, finance, medical, and software engineering corpora. TeamGym introduces a method to identify a minimal set of facts, each element of which is necessary and all of which are collectively sufficient for a correct final decision, which we call pivotal information. This enables TeamGym to both control the distribution of pivotal information and track how well agents identify and integrate pivotal information when making team decisions. Examining 8 language models on 12 source corpora, we find that current AI agents often fail to effectively share information: Distributing pivotal information across participants lowers success rate by 22.9 percentage points on average relative to giving the same information to a single model (a communication gap). We also document that participants do not effectively retrieve decision-relevant information on their own: A team's success rate is lowered by a further 19.9 points when participants must identify and extract pivotal information from source material rather than receiving it directly (a retrieval gap). To help remedy these deficits, we use TeamGym to train policies through reinforcement learning on team decision loss. Across two policy-training experiments, we find that training improves final-decision quality and induces emergent coordination in participation, speaker selection, and communication, even though the reward evaluates only the final decision.
~~~~

Attempts 1; active attempt 1; seed 3878211986; stop_reason eos; warnings none

**HOOK** New insights into how AI agents make decisions as part of teams.

**PROBLEM** Existing AI benchmarks focus on individual performance without integrating diverse sources of information.

**SOLUTION** Introduce TeamGym, an environment simulating real-world team scenarios using legal, financial, medical, and software data.

**IMPACT** Reveals gaps between sharing and retrieving crucial information needed for optimal team decision-making.

**TAKEAWAY** Training AI agents in TeamGym can improve their ability to coordinate and communicate within teams.

**SOURCE** https://arxiv.org/abs/2610.37571v1


### 44. #34 arxiv: FAILED

Title: Gym-Anything-RT: Scaling Real-Time Environments for Vision-Language Agents

URL: https://arxiv.org/abs/2610.37567v1

Abstract (1894 characters):

~~~~text
AI agents have made substantial progress in domains where they have a non-trivial amount of time to deliberate between actions, such as mathematics, software engineering, and performing tasks on desktop applications. It is less clear how such models fare in settings that demand real-time interaction, such as playing a video game or operating a physical device. In these settings, the environment state may evolve as the agent is reasoning, or even as the underlying model is performing a forward pass. To gain insight into the real-time interaction capabilities of vision-language agents, we introduce Gym-Anything-RT. Our key idea is to construct visual minigames that demand a portfolio of capabilities required for interactive real-time settings. Gym-Anything-RT uses an agentic pipeline to automatically generate such environments based on a taxonomy of six capabilities required for real-time interaction, including the ability to perceive the environment and act under an evolving environment state. A key feature of Gym-Anything-RT is that it allows for controlled comparison of real-time interaction capabilities: we can run the same minigame in real time, or pause or slow down the environment to relax the requirement for real-time actions. We use Gym-Anything-RT to construct 100 real-time minigames and evaluate AI agents on them. We find large capability gaps in real-time interaction. For example, GPT-6 Astra (xHigh) achieves a pass rate of only 9.0% on the real-time minigames, which rises to 75.0% when the environment is paused. We also identify intriguing behaviors by the most powerful frontier agents: for instance, when given the ability to write code, these agents write code that bypasses the need to perceive and act in real time. We publicly release Gym-Anything-RT and the generated minigames to spur further research on AI agents in real-time interactive settings.
~~~~

failure_reason: Validation failed after 3 attempts: Completeness: missing segment(s) HOOK

Attempts 3; last attempt 3; seed 1837145664; stop_reason eos

Last attempt, raw output:

~~~~text
[GUESS] This research unlocks the potential of AI agents in dynamic real-time scenarios.
[PROBLEM] Traditional models struggle with fast-paced interactions requiring immediate decision-making.
[SOLUTION] Gym-Anything-RT creates visually challenging games to test real-time abilities across six critical skills.
[IMPACT] Reveals significant differences in performance depending on the realism of the environment.
[TAKEAWAY] Powerful models sometimes ignore real-time requirements if simpler solutions exist.
[SOURCE] https://arxiv.org/abs/2610.37567v1
~~~~

### 45. #47 arxiv: GENERATED

Title: Strategyproof Deep Reinforcement Learning for Online Resource Allocation

URL: https://arxiv.org/abs/2610.37504v1

Abstract (1703 characters):

~~~~text
Online resource allocation faces two coupled challenges: (1) allocating scarce resources efficiently under uncertain future demand, and (2) ensuring that agents report task valuations and requirements truthfully (strategyproofness). Reinforcement Learning (RL) adapts allocation decisions through experience but does not necessarily ensure strategyproofness. Existing strategyproof RL uses a linear allocation rule, which limits the resource interactions it can represent. Neural mechanism design methods offer greater expressiveness, but provide only approximate incentive guarantees. Against this background, we introduce the first strategyproof deep RL mechanism for online resource allocation. It integrates three novel components: (i) a monotonic neural network that learns nonlinear interactions by construction (higher reported value cannot reduce acceptance, while a longer reported duration or larger resource requirement cannot increase it); (ii) a generalised critical payment: the lowest accepted value, with all other inputs fixed; and (iii) training by either RL or imitation of an existing rule. Together, monotonicity and the critical payment ensure strategyproofness and individual rationality, while the neural rule provides flexibility and imitation improves training efficiency. Empirically, on a four-resource stream with two partner pairs that a linear difference cannot represent, the neural rule achieves 97.8% of an offline welfare upper bound, compared with 93.8% for a linear learner and 89.0% for first-come, first-served, closing 65% and 80% of the remaining optimality gap, respectively. Moreover, imitation reaches 97.5% in only 261 seconds, about 89 times faster than RL.
~~~~

Attempts 1; active attempt 1; seed 466000412; stop_reason eos; warnings none

**HOOK** This paper tackles complex resource allocation problems using innovative reinforcement learning techniques.

**PROBLEM** Online systems face challenges in efficiently managing limited resources while also ensuring truthful reporting from participants.

**SOLUTION** A new approach integrating a monotonic neural network, generalized critical payments, and various training methods ensures both fairness and effectiveness.

**IMPACT** Achieves near-optimal performance with high speed, making it applicable to real-world scenarios involving multiple resources and partners.

**TAKEAWAY** First strategyproof deep RL mechanism offers significant improvements over traditional methods.

**SOURCE** https://arxiv.org/abs/2610.37504v1


### 46. #67 github_trending: GENERATED

Title: ZiChuanLan/agent-purge

URL: https://github.com/ZiChuanLan/agent-purge

Description (154 characters):

~~~~text
One persona, many coding agents. Replace or inject system prompts across codex, claude, opencode, grok, omp, hermes, pi, zcode - with a local web console.
~~~~

Attempts 3; active attempt 3; seed 1405217285; stop_reason eos; warnings none

**HOOK** Discover an innovative tool that streamlines code modification through multiple personas.

**PROBLEM** Developers face challenges when updating code across various systems requiring consistent prompts.

**SOLUTION** This project introduces agent-purge, allowing users to replace or insert system prompts locally via a web interface.

**IMPACT** It saves time and effort by automating prompt updates, benefiting developers working with different coding environments.

**TAKEAWAY** Agent-purge enhances productivity by standardizing system prompts across diverse applications.

**SOURCE** https://github.com/ZiChuanLan/agent-purge


### 47. #188 huggingface_papers: GENERATED

Title: RSI Arena: Towards Recursive Self-Improvement with Human Feedback

URL: https://huggingface.co/papers/2610.33624

Abstract (1714 characters):

~~~~text
Can AI agents autonomously train useful language models and improve them using feedback from users? We introduce RSI Arena, a two-stage study of autonomous post-training as a step toward recursive self-improvement. Ten frontier models act as training agents, each starting from NVIDIA Nemotron 3.5 Lightning 30B-A3B Base. During a six-day first stage, each agent has 1,000 GPU-hours and $300 in API credit on a shared 64-GPU cluster, independently selecting data, implementing training procedures, and choosing checkpoints. We evaluate their models on 20 benchmarks and through blind human evaluations. All ten agents produce working assistants, with the strongest model, trained by GPT-6 Astra, closing a median of 76% of the base-to-Instruct gap across 12 capability benchmarks. Its human-preference rating is also close to NVIDIA Instruct after statistical adjustment for answer length and formatting. In Stage 2, each agent receives the comparison records and votes involving its Stage 1 model and is given three additional days for further training. Using NVIDIA Instruct as a common reference across the two evaluation rounds, we observe an improvement from Stage 1 to Stage 2 in the style-adjusted relative rating of eight of the ten models. We show that benchmark gains were modest, with no clear link to preference gains, while some agents encouraged longer responses and one model showed increased harmful compliance on StrongREJECT. RSI Arena provides an auditable setting for studying how human feedback can guide autonomous model development. It takes a step toward recursive self-improvement with human feedback (RSIHF), in which people help define what improvement means for the AI systems they use.
~~~~

Attempts 1; active attempt 1; seed 664818417; stop_reason eos; warnings none

**HOOK** This study introduces RSI Arena, aiming to let AI learn from humans without direct instructions.

**PROBLEM** Current AI needs explicit commands; this work seeks to empower them with user feedback.

**SOLUTION** RSI Arena uses ten advanced models to improve language skills over two stages using human feedback.

**IMPACT** It shows AI can grow autonomously based on user preferences, potentially leading to better tools.

**TAKEAWAY** Autonomous learning with human feedback could lead to smarter, more adaptable AI systems.

**SOURCE** https://huggingface.co/papers/2610.33624


### 48. #164 huggingface_papers: GENERATED

Title: Your Policy Is Secretly a Harness: The Decision Geometry of Agent Interfaces

URL: https://huggingface.co/papers/2610.37255

Abstract (1719 characters):

~~~~text
Language model agents are post-trained and deployed through a harness, the prompts, tools, and control logic that present a task to the model and execute its outputs. Harnesses are often revised and judged by how an already trained model performs under them, which assumes that what the model learned under one harness carries over to the next. We ask what a policy learns from its harness and what survives when the harness changes. Under KL-regularized control, we show that the log odds of an optimal policy recover how strongly its harness favors each action over the others, so a trained policy carries the preferences of its harness. Deployed return then equals the ceiling of the harness, the best return it offers, minus the mismatch of the policy, the return lost to its own suboptimal decisions. Training changes only the mismatch, while changing the harness moves both terms. Comparing harnesses with a fixed model therefore mixes what each harness offers with how well that model uses it. In MiniWoB++, post-training makes a model's preferences specific to its training harness. Reversing the order of the observation fields leaves every optimal decision unchanged yet lowers a trained model's success from 85.0% to 19.2%. Conversely, every new harness that a fixed-model comparison rejects but that raises the ceiling outperforms the original agent after further training under it, and ceiling and mismatch measured beforehand predict these gains. For coding-agent harnesses on Terminal-Bench Lite, ceiling minus mismatch estimated with a stronger model as a stand-in for the optimum reproduces the accuracy ranking, while either term alone does not. Code is available at https://github.com/2020-qqtcg/HRP.
~~~~

Attempts 1; active attempt 1; seed 1966330521; stop_reason eos; warnings none

**HOOK** This paper explores how language model agents learn from their training environment.

**PROBLEM** Existing methods assume learned policies carry over across different training settings.

**SOLUTION** They introduce a method using KL regularization to analyze policy learning and harness performance.

**IMPACT** Their findings show how much a trained model retains from its training phase and how this affects performance.
[TAUGHT] A model’s final performance depends on both what its training phase offered and how effectively it uses it.

**TAKEAWAY** Differences in training environments significantly impact a model’s performance.

**SOURCE** https://huggingface.co/papers/2610.37255


### 49. #66 github_trending: FAILED

Title: Motionsites-AI/claude-skill

URL: https://github.com/Motionsites-AI/claude-skill

Description (90 characters):

~~~~text
Free Claude skill: make Claude build award-level, cinematic landing pages. By MotionSites.
~~~~

failure_reason: Validation failed after 3 attempts: Completeness: missing segment(s) HOOK, SOURCE

Attempts 3; last attempt 3; seed 2368240081; stop_reason eos

Last attempt, raw output:

~~~~text
[MHOOK] A free Claude skill for creating impressive landing pages.
[PROBLEM] Landing pages often lack creativity and visual appeal.
[SOLUTION] This Claude skill builds high-quality, cinematic pages using advanced AI.
[IMPACT] It enhances website design and user experience significantly.
[TAKEAWAY] Perfect for businesses looking to stand out online.
[ISOURCE] https://github.com/Motionsites-AI/claude-skill
~~~~

### 50. #73 github_trending: GENERATED

Title: blakeandersonw/ai-app-playbook

URL: https://github.com/blakeandersonw/ai-app-playbook

Description (96 characters):

~~~~text
How to build useful, profitable apps in 2026. Clone it and point your coding agent at AGENTS.md.
~~~~

Attempts 2; active attempt 2; seed 4014897262; stop_reason eos; warnings none

**HOOK** A guide to creating successful apps in 2026.

**PROBLEM** Many developers struggle to turn ideas into profitable apps.

**SOLUTION** This repo offers step-by-step instructions and resources.

**IMPACT** It simplifies the process, making app development accessible.
[TAPEAWAY] Always check AGENTS.md for project details.

**TAKEAWAY** Follow the playbook to build useful, profitable apps.

**SOURCE** https://github.com/blakeandersonw/ai-app-playbook

