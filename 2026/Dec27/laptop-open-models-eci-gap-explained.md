# AI on a Laptop: What Epoch AI's New Report Really Says

**A simple-English guide for a 15-year-old beginner**

> **Source:** Avery Yen, "Frontier AI performance arrives in laptop-sized open models approximately 11 months later", Epoch AI Data Insight, published 22 December 2026. Data as of 21 December 2026.  
> **How this guide was made:** The full article page was converted to CSV and read row by row first. That includes the hidden "Data", "Analysis", and "Assumptions and limitations" sections, plus the tables. The three downloadable data tables were also checked.

---

## Main-1: The Big Idea in Simple English

### The one-sentence takeaway

**Small AI models that can run on a laptop are now useful, but they trail the best cloud AI by about a year on average — and the gap has grown to about 16 months because cloud AI is improving faster.**

### The short explanation

AI companies build **AI models** (computer programs trained on lots of examples so they can write, code, answer questions, and more). The best models at any moment are called **frontier models** (the current leaders). Most frontier models are too big to run on a normal laptop. People use them through the internet by sending requests to a company's computers. That connection is called an **API** (a way for one computer program to ask another program for help).

Epoch AI studied a different kind of model: **open-weight models** (models whose learned numbers are public, so anyone can download and run them). It focused on open-weight models with **fewer than 40 billion parameters** (the learned numbers inside a model; fewer numbers usually means a smaller model) that can fit on a laptop with 48 GB of memory. The report calls these "laptop-sized" models. It compared them with frontier models using the **Epoch Capabilities Index, or ECI** (one score made by combining results from many AI tests).

The main result: since January 2024, the best laptop-sized open models have matched each old frontier level **11.2 months later on average**. But that average hides a moving target. The frontier improves faster — about **17.2 ECI points per year**, versus about **13.5 points per year** for the small open models. So the time gap grew from **6.3 months in January 2024** to **16.2 months in December 2026**. Laptop models are still improving steadily; the leaders are just improving faster.

The newest laptop-sized record at the time of writing is Meta's **Muse Glimmer 1.5** (30 billion parameters, released 18 December 2026) with an ECI score of **156.3**. That is about the level the best cloud models had in late 2025. Epoch AI predicts that, if the trend continues, a laptop-sized open model will match **Claude Fable 5** (ECI 163.6, June 2026) around the middle of 2027, with a 90% confidence range of May to November 2027.

The gap also depends on the skill:

- On **agentic coding and STEM reasoning**, small open models are roughly **5 to 7 months** behind.
- On **offline factual recall** (answering facts from memory without internet search), they are about **28.5 months** behind.

Finally, Epoch AI tested the three top laptop-sized models on a real coding-agent task on a 48 GB MacBook Pro. All three finished the coding part within the one-hour limit and could use at least **256,000 tokens of context** — a very large amount of text to keep in view at once.

### Key words in plain English

| Word | Simple meaning |
|---|---|
| AI model | A computer program trained on many examples so it can do tasks such as writing, coding, or answering questions. |
| Open-weight model | A model whose learned numbers ("weights") are published. Anyone can download and run it on their own computer. |
| Frontier model | The most capable model available at a given time. Usually closed and run in big data centres. |
| Parameter | One learned number inside a model. A 30-billion-parameter model has 30 billion such numbers. More parameters usually give more capacity, but not always more skill. |
| ECI (Epoch Capabilities Index) | One score that combines results from many AI tests. Higher is better. It is recalculated as new test results are added. |
| Benchmark | A standard test for AI, like a school exam for a model. |
| Agent / agentic coding | An agent is an AI that can take several steps by itself, use tools, edit files, and run tests. Agentic coding means doing programming work in this way. |
| STEM | Science, Technology, Engineering, and Mathematics. |
| Token / context window | A token is a small piece of text, about three quarters of an English word. The context window is how much text a model can keep in view at one time. 256,000 tokens is roughly two to three full novels. |
| RAM / VRAM / SSD | RAM is short-term working memory. VRAM is memory used by the graphics chip (on a Mac, memory is shared). SSD is long-term storage, like a fast hard drive. |
| Inference engine | Software that runs an AI model and produces answers. Examples in the article: Splash, llama.cpp, vLLM, and muse-inference. |
| Quantization | Compressing a model's weights so it uses fewer bits and less memory, usually with little loss in quality. |
| Trend / 90% confidence interval | A trend is a straight line drawn through data to show its direction. A 90% confidence interval is a range that is likely to contain the true value. It shows uncertainty, not a guarantee. |

---

## Main-2: Two Practical Ways to Use This Idea

### Example 1 — A student who needs a private coding tutor without internet

**Situation with an issue:** A 15-year-old student is learning Python in a place with slow or no internet. She wants an AI helper to explain errors, suggest code, and test small programs. She does not want to pay for an API or upload her personal project to a cloud company.

**Solution:** She downloads a small open-weight model (under 40 billion parameters) in a 4-bit compressed format once, when she has internet, onto a laptop with 48 GB of memory. She runs it with a local inference engine and a coding agent. After that, the AI works fully offline, costs nothing per request, and keeps her files on her own machine. Coding is one of the areas where these small models are closest to the frontier, so it can help with many learning tasks. For rare facts, she should check her textbook or class notes instead of trusting the model's memory.

### Example 2 — A small clinic or law office that must protect private documents

**Situation with an issue:** A small office handles private records such as health notes or contracts. Staff want AI to summarise documents, draft emails, and pull details from long forms. Sending private data to an outside cloud company may break privacy rules, and the internet may not always be reliable.

**Solution:** The office installs a 4-bit open-weight model on one powerful computer with 48 GB of memory. They choose a model with a long context window (the ones tested in the article handled at least 256,000 tokens). For a task, staff paste the exact document into that context window and ask for a summary or draft. The model does not need to "remember" facts from training, because the facts are right there in the prompt. For the hardest jobs, or when privacy rules allow it, the office can still send that one task to a large cloud model. The local model gives privacy, offline use, and no per-request API bill. The cloud model gives the highest ability and more up-to-date knowledge.

---

## Detail-1: The Details, Explained Step by Step

### 1. What Epoch AI measured

Epoch AI looked at **record-setting models** since January 2024: models that set a new highest ECI score in their category when they came out. It made two groups:

1. All record-setting models, which shows the **frontier**.
2. Record-setting open-weight models with fewer than 40 billion parameters that can run on a 48 GB MacBook Pro.

It drew a **linear trend line** (a straight line showing the general direction) through each group. Then, for each day, it asked: "How many months later does the laptop-model trend reach the ECI level the frontier had on this day?" The average answer across the period is **11.2 months** (90% confidence interval: 9.8 to 12.2 months).

Two important points about that number:

- **11.2 months is an average of a changing gap.** The gap was small at the start and larger at the end. The average of 6.3 and 16.2 is about 11.25, which matches the 11.2 headline. So if you ask "how far behind is a laptop model today?", the report's trend estimate is about **16 months**, not 11.2.
- **The forecast uses the same idea.** To predict when a laptop model reaches Claude Fable 5's level, the report follows the laptop-model trend forward. The "mid-2027" date is what the trend line reaches, not a promise that every future model will follow the line exactly.

#### The laptop-sized record, step by step

These are all the record-setting open-weight models under 40 billion parameters on the ECI table:

| Release date | Model | Organization | Parameters (billions) | ECI score |
|---|---|---|---|---:|
| 2024-04-23 | phi-3-small 7.4B | Microsoft | 7.4 | 116.1 |
| 2024-06-24 | Gemma 2 27B | Google DeepMind | 27.0 | 119.0 |
| 2024-12-12 | Phi-4 | Microsoft Research | 14.0 | 129.7 |
| 2025-03-05 | QwQ-32B | Alibaba | 32.5 | 136.4 |
| 2025-04-29 | Qwen3-32B | Alibaba | 32.8 | 136.7 |
| 2025-07-30 | Qwen3-30B-A3B-Thinking (Jul 2025) | Alibaba | 30.0 | 138.1 |
| 2026-02-24 | Qwen3.5-35B-A3B | Alibaba | 35.0 | 143.9 |
| 2026-04-02 | Gemma 4 31B IT | Google DeepMind | 31.0 | 145.9 |
| 2026-04-22 | Qwen3.6 27B | Alibaba | 27.0 | 146.7 |
| 2026-08-14 | Qwen 3.8 27B | Alibaba | 27.0 | 150.7 |
| 2026-11-20 | Inkling 2 Mini | Thinking Machines | 26.4 | 151.0 |
| 2026-12-18 | Muse Glimmer 1.5 | Meta AI | 30.0 | 156.3 |

For comparison, the frontier record rose from **GPT-4 Turbo at 125.0** (January 2024) to **GPT-Ada at 177.4** (21 December 2026). **Claude Fable 5**, the model used for the future target, scored **163.6** in June 2026. Since January 2026, only four model families have held the under-40-billion record: Google's Gemma, Alibaba's Qwen, Thinking Machines' Inkling Mini, and Meta's Muse Glimmer.

#### Why the gap grew even though laptop models improved

Both groups are getting better:

- Frontier models gain about **17.2 ECI points per year** (90% CI: 16.6 to 17.8).
- Under-40-billion open models gain about **13.5 ECI points per year** (90% CI: 10.9 to 14.9). This estimate is less certain because there are fewer record-setting models in this group.

The frontier gains about **3.7 more points each year**. So the distance between them grows. A simple picture: two runners are moving up a hill. Both are getting higher, but the faster runner pulls ahead. The slower runner still passes the places the faster runner passed earlier — just later and later. That is why laptop models can keep reaching old frontier levels while the lag in months still becomes larger.

#### The mid-2027 forecast

If the trends continue, a laptop-sized open model should reach **Claude Fable 5's level (ECI 163.6)** around the middle of 2027. The 90% confidence interval for that date is **May to November 2027**.

This does **not** mean laptop models will equal the best AI available in mid-2027. It means they will match what Claude Fable 5 could do in June 2026. The frontier will have moved on. The forecast is also conditional: it says "if this trend holds". A confidence interval is a range of uncertainty, not a fixed appointment.

### 2. Why some skills lag much more than others

The ECI is one number for overall ability. When Epoch AI looked at individual benchmarks, the picture split sharply.

| Benchmark | What it tests, in simple words | Best laptop-sized model | Lag | Matched old frontier model |
|---|---|---|---:|---|
| Terminal-Bench 4.1 | Agentic coding: completing tasks in a computer terminal | Muse Glimmer 1.5 | 6.4 months | Claude Opus 4.8 (May 2026) |
| FrontierCode 2.0 | Coding and software tasks | Muse Glimmer 1.5 | 5.0 months* | GPT-5.6 Terra (July 2026) |
| CritPt v2 | STEM reasoning | Qwen4 35B-A3B | 6.7 months* | GPT-5 (August 2025) |
| SimpleQA Verified | Offline factual recall: short fact questions without web search | Qwen4 35B-A3B | 28.5 months | Claude 3 Opus (February 2024) |

\* **Lower bound.** Some frontier models were never tested on that benchmark, so the matched model is the best one with a published score at that time. The real lag could be longer.

#### How the lag is counted

The "lag" is not simply "today minus the release date of the matched model". Epoch AI uses a **last-qualifying-day** method:

1. Find the best available laptop-sized model today.
2. Find an old frontier model that the laptop model now matches or beats on that benchmark.
3. Find the last day that old frontier model was still the best available on that benchmark.
4. Count the months from that day to 21 December 2026.

That is why the table has a separate "age of matched record" column in the original article. The age is counted from the old model's release date. The lag is counted from the last day it was still on top. For example, Claude 3 Opus came out in February 2024, and GPT-4o made a large jump to 26.0% on SimpleQA in August 2024. So the lag is 28.5 months, even though Claude 3 Opus is 33.7 months old.

#### What the four benchmarks tell us

- **Coding and technical reasoning are close to the frontier.** Terminal-Bench, FrontierCode, and CritPt all show about a five- to seven-month lag. These tasks reward step-by-step reasoning, tool use, and practice. A small model can learn these skills well.
- **Offline factual recall is far behind.** The best small open model, Qwen4 35B-A3B, scores **12.9%** on SimpleQA Verified. That is just above Claude 3 Opus at **12.6%** from February 2024, and far below GPT-4o's **26.0%** jump in August 2024. The small model is matching a frontier level from almost three years earlier.
- **Factual recall grows with model size, not much with release date.** Across 29 published open-weight models, the logarithm of total parameter count explains about **73%** of the differences in SimpleQA scores (r = 0.86, R² = 0.73). Release date explains about **2%** (r = -0.13, R² = 0.02). "Logarithm" here is a size scale where equal steps mean equal multiplication, such as 10 to 20 and 20 to 40. In plain words: bigger models tend to know more facts, while newer small models do not automatically know more facts. The result stayed the same even when n-gram lookup tables were counted or not counted as parameters.
- **Muse Glimmer 1.5 later did better on CritPt v2.** As of 22 December 2026, it scored **62.0%** on CritPt v2 and beat Qwen4 35B-A3B. But no frontier model from the matching period had a published score, so the table keeps Qwen4 35B-A3B for the lag calculation.

### 3. How a 30-billion-parameter model fits in a laptop

A parameter is a number stored inside the model. In **FP16** (16-bit floating point, a normal "full precision" format), each parameter uses 2 bytes. A 30-billion-parameter model therefore needs about **60 GB** just to store its weights. That is larger than 48 GB before we even add the context window and working memory.

In a **4-bit** format, each parameter uses half a byte. The same 30-billion-parameter model needs about **15 GB** for its weights. Now it can fit in 48 GB with room for the rest of the job. (One byte is 8 bits, so 4 bits is half a byte.)

Compression alone is not enough. The model also has to handle long text without running out of memory or time. The article names five techniques that help:

| Technique | What it means in simple words | Why it helps on a laptop |
|---|---|---|
| Multi-token prediction | The model guesses several tokens at once instead of one at a time. | Faster text generation. |
| Offloaded n-gram lookup tables | An n-gram is a short group of tokens. A lookup table stores common groups for quick checking. It is moved out of VRAM into SSD or normal RAM. | Frees VRAM for the model weights and context. |
| Sparse and linear attention | Attention is how the model decides which earlier words matter. Sparse attention checks only some connections. Linear attention uses a cheaper rule. | Cuts memory and computing cost for long prompts, so a 256,000-token context is practical. |
| Layer looping | Reuse the same layers (processing stages) more times. | Gives the model more time to "think" without adding memory. |
| Mixture-of-experts (MoE) | The model has many specialist parts ("experts"). For each token, only a few experts switch on. | Fewer calculations per token. |

A simple picture: laptop memory is a small desk. Compression makes the books thinner. Offloading moves rarely used index cards into a drawer. Sparse attention lets you check only the pages you need. Layer looping reuses the same worker for extra rounds. Mixture-of-experts calls only the right specialist. Every trick saves space or work so the whole job can fit on the desk.

#### Compression words you will see in the report

| Term | Simple meaning |
|---|---|
| FP16 / full precision / native | Normal 16-bit weights. Best quality, but uses the most memory. |
| INT4 / 4-bit | Weights stored with 4 bits each. About one quarter the size of FP16. |
| QAT (quantization-aware training) | The model is trained knowing that it will later be compressed. |
| PTQ (post-training quantization) | The model is compressed after training, without a special compressed training stage. |
| QAD (quantization-aware distillation) | A compressed model is trained with help from a bigger "teacher" model. Meta used this for Muse Glimmer 1.5's INT4 weights. |
| GGUF / Q4_K_M | GGUF is a file format used by llama.cpp. Q4_K_M is a common 4-bit compressed version in that format. |

### 4. Does compression hurt quality?

Epoch AI checked three models head-to-head. Two had official ECI scores:

| Model | Full precision | Compressed version | Difference |
|---|---:|---:|---:|
| Gemma 4 31B IT | 145.9 | 145.4 (4-bit QAT) | -0.5 |
| Muse Glimmer 1.5 | 156.3 | 154.7 (INT4 QAD) | -1.6 |

Muse Glimmer's 1.6-point drop is within the uncertainty of the two scores. So the compressed model is not clearly worse.

Qwen3.8 27B had no official ECI score for a third-party compression, so Epoch AI compared five benchmark scores instead. The full-precision model ran on vLLM, and the 4-bit model ran on llama.cpp, because GGUF files are not designed for vLLM:

| Benchmark | Qwen3.8 27B FP16 (vLLM) | Qwen3.8 27B GGUF Q4_K_M (llama.cpp) | Result |
|---|---:|---:|---|
| GPQA Diamond | 89.2% | 91.9% | Compressed higher |
| SimpleQA Verified | 9.7% | 7.7% | Full higher |
| Mock AIME | 88.3% | 97.8% | Compressed higher |
| Chess Puzzles | 18.0% | 15.0% | Full higher |
| Mystery Game | 17.0% | 17.0% | Tie |

Result: the compressed version won two tests, lost two tests, and tied one. There is **no consistent penalty** from compression in these comparisons.

Two cautions:

- These were different engines and formats, and small score differences can come from noise or software differences. The full-precision model is still the theoretical ceiling. The results do not prove that compression makes a model smarter.
- The evidence is limited to these three comparisons. The Qwen team does not release quantized checkpoints below 8-bit precision, so the 4-bit Qwen build was made by another party. The report says laptop users can plausibly run models near 4-bit precision with little or no loss, but other precisions and schemes were not tested.

### 5. The real laptop test

To show that all this is practical, Epoch AI ran a coding-agent task on a **48 GB MacBook Pro with an M5 Pro chip**. The task took about one hour. Each model ran in its own OhMyPi session:

| Model and format | Inference engine | Wall-clock time | Generated tokens | Generation speed |
|---|---|---:|---:|---:|
| Qwen4 35B QAT | Splash | 3m 56s | 33,531 | 157.4 tokens/s |
| Inkling 2 Mini native | Splash | 16m 16s | 60,417 | 71.9 tokens/s |
| Muse Glimmer 1.5 INT4 (QAD) | muse-inference | 6m 40s | 15,024 | 38.3 tokens/s |

- **Wall-clock time** is the real time that passed while the task ran.
- **Generated tokens** is how many tokens the model produced during the task.
- **Tokens per second (tokens/s)** is the generation speed.
- **Splash** is Inco.AI's inference engine for Apple Silicon. **muse-inference** is Meta's own engine. **OhMyPi** is the coding-agent program that managed the task.
- Qwen4's build was a third-party QAT version optimised for Splash and was used for speed benchmarking only. Inkling 2 Mini used its native weights. Muse Glimmer 1.5 used Meta's own INT4 weights.
- All three models had **at least 256,000 tokens of usable context**, and all three finished the coding portion within the one-hour limit.

For rough comparison, the article mentions that in a 5 December 2026 snapshot, the median provider served **GPT-6.2 Astra at 45 tokens/s** and **Claude Fable 5.2 at 75 tokens/s**. Local speeds in this test ranged from 38.3 to 157.4 tokens/s. One local model was faster than both cloud reference speeds; the other two were slower than the faster cloud figure (75 tokens/s). Speed is not the same as ability: a smaller model can write tokens quickly while being less capable overall. The cloud numbers are also just reference points from different providers, not a controlled race.

The authors warn that these results come from a **single task** and are not representative of every workload.

### 6. Limits, assumptions, and what to watch

- **Snapshot in time.** The ECI data are as of 21 December 2026. ECI scores are recalculated as new test results are added, so numbers may not match earlier or later Epoch AI reports exactly.
- **What counts as an open model.** The study includes only downloadable open-weight models under 40 billion parameters. It excludes privately hosted variants such as "Qwen Flash" models. The frontier includes limited-access models such as GPT-Ada. Removing GPT-Ada changes the average gap only from 11.2 to 11.1 months, so that choice does not drive the result.
- **Third-party tests and missing scores.** Leaderboards run outside Epoch AI may use different conditions or undisclosed weights. FrontierCode 2.0 and CritPt v2 have no published scores for several frontier models, such as GPT-5.6 Sol or Claude Fable 5 on FrontierCode 2.0. That makes those lags lower bounds.
- **Small samples.** The laptop test is one task on one laptop setup. The compression check has only three head-to-head comparisons, and some compare different inference engines and platforms. Other precisions, compression schemes, and third-party re-compressions were not tested.
- **Fixed hardware assumption.** The mid-2027 forecast uses the same hardware idea: a 48 GB laptop that can run an under-40-billion model. The report does not try to predict how much memory future small models will need. Faster or higher-memory laptops, or more efficient models, could bring the ability sooner. Bigger or more demanding models could delay it.
- **Prices.** The MacBook Pro cited costs $3,299, and the same 48 GB M5 Pro chip configuration was also sold in a $2,499 Mac Mini. Epoch AI did not test the Mac Mini. Prices are as of 21 December 2026.

### 7. Other ways to think about the same facts

#### Critical thinking: check which question each number answers

- **"How far behind are laptop models?"** There are three different answers depending on the question: the **11.2-month average** since January 2024, the **16.2-month current trend gap** in December 2026, and the **21.1-point gap** between the latest single record holders (GPT-Ada at 177.4 and Muse Glimmer 1.5 at 156.3). They are not the same measure. Use the average for history, the trend gap for "now", and do not mix ECI points with months.
- **"Behind on what?"** The overall ECI says about a year. The benchmark breakdown says 5 to 7 months for coding and technical reasoning, but 28.5 months for offline facts. For your own use, pick the test that looks like your task.
- **"How strong is the evidence?"** The 90% confidence intervals show real uncertainty. Missing benchmark scores make some lags lower bounds. The laptop test is one task, and the compression check is only three comparisons. The link between parameter count and factual recall is a strong pattern across 29 models (R² = 0.73), but a pattern is not proof that adding parameters alone causes better memory. Training data and training methods also matter.
- **"Is local faster?"** In this test one small model was faster than the cloud reference speeds and two were slower. Even if a local model produces tokens faster, it may be less capable. Speed and intelligence are separate measurements.

#### First principles: what does a laptop really need?

Start from the basic needs. To answer a question on your own computer, you need:

1. **Memory** to hold the model's weights.
2. **Memory** to hold the working text (the context window).
3. **Computing speed** to do the maths quickly enough.
4. **A model trained well enough** for the task.

A laptop is limited on the first three. Compression reduces need 1. Offloading, sparse attention, layer looping, and mixture-of-experts ease the limits on memory or speed (needs 1 to 3). Better training, tools, and step-by-step reasoning improve need 4. This also explains the skill split: remembering a fact is mostly a storage problem, so bigger models do better. Coding and reasoning are more like learned skills, so a small model with good training and tools can get much closer.

#### Inversion: think backwards

Instead of asking "when will laptop models catch up?", ask "what would make the forecast wrong — or change the winner?"

- **Laptop models catch up sooner if:** frontier progress slows down; laptops get more memory or faster chips; compression and model architecture keep improving; privacy or offline needs become more important; or local models rely on search and company documents instead of trying to remember facts.
- **Laptop models lose their advantage if:** cloud AI becomes very cheap, fast, private, and available everywhere; people mostly need the absolute best model; or laptop hardware stays expensive and limited.

This kind of backward thinking shows that the forecast is not a law of nature. It depends on several trends moving as they have in the past.

### 8. The opposite idea

The opposite of the article's main idea would be: **Laptop-sized open models are not the future of AI for most people; cloud AI will stay the practical choice.**

Someone who believes that would argue:

- **The gap is not closing; it is growing.** It went from 6.3 months in January 2024 to 16.2 months in December 2026. If the frontier keeps improving at 17.2 ECI points per year and small open models at 13.5, the lag in months will keep growing, so laptop models will never catch the current leader.
- **The weakest skill is the hardest to fix.** Offline factual recall is about 28.5 months behind and is tied to model size. A small model cannot simply be trained to know everything a giant model knows.
- **Convenience beats ownership.** The tested MacBook Pro costs $3,299, and the Mac Mini version costs $2,499. Setup needs the right engine, file format, and compressed weights. A cloud model can be used from a cheap phone, is updated automatically, and gives access to the strongest model for hard tasks. For most people, that is a better deal than an offline model that is one or two years behind.

The opposite view is not the whole story, because it measures success only by "being the best". The article's point is that **old frontier-level ability is now available locally and privately**, and many everyday tasks do not need the newest or largest model. Tools such as search or local documents can cover the weak factual memory. Still, the opposite view is a useful warning: if cloud access is easy and privacy is not a concern, local AI is a choice, not automatically a better one.

---

*Written in simple English for a 15-year-old beginner. Source: [Epoch AI Data Insight](https://epoch.ai/data-insights/laptop-open-models-eci-gap) by Avery Yen, 22 December 2026. The full page was converted to CSV and read, and its three downloadable CSV data tables were checked before writing this guide.*
