# The Bitter Lesson of Biology — Explained in Simple English

**For a 15-year-old beginner who is new to biology and AI**

> **Source:** Aaron Feller, “The Bitter Lesson of Biology: Compute doesn’t always win,” *Latent Spaces* (Substack), December 2, 2026. [Original article](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology).  
> **Important:** This is an opinion essay. It uses facts and links, but its main claim is an argument about the future, not a proved result.  
> **How this guide was made:** The full article was converted to CSV and read row by row before this guide was written.

---

## Main-1: The Big Idea in Simple English

### One-sentence takeaway

**AI may speed up biology, but it is unlikely to cure most or all human disease in 5–10 years just by using more computing power, because biological data is scarce, noisy, and must come from real experiments.**

### What the article says

Two well-known AI leaders, Dario Amodei and Demis Hassabis, suggested that AI could do 100 years of biology work in the next 5–10 years and cure most, if not all, human disease. Aaron Feller does not think that timeline is realistic. His essay explains why.

The essay starts with an influential idea called **The Bitter Lesson**. In 2019, AI researcher Rich Sutton argued that general AI methods using **compute** — mainly **search** and **learning** — beat rules written by human experts in the long run. This seemed true in chess, in the game Go, and in **natural language processing (NLP)**, the AI field that works with human language.

Feller argues that biology follows a different rule. He calls it **The Bitter Lesson of Biology**: in biology, compute does not always win. His reasons are:

- We still do not know what many human genes and biological pathways do.
- Biological data is limited, noisy, and depends on context. A result in a clean test tube may fail in a living cell.
- Computer **simulations** cannot replace real experiments. They can make predictions faster, but they cannot create new facts about real cells.
- The big scaling successes the article discusses — protein language models (AI trained on protein sequences) and AlphaFold 3 (an AI that predicts molecular shapes) — happened where huge datasets already existed.
- Real progress needs **wet-lab** experiments, better measurements, careful data work, and expensive human clinical trials.

Feller is not saying AI is useless. He says AI can help a lot, but it cannot simply read the internet, scale up, and solve all of biology. Progress will take real experiments, patience, and respect for what we still do not know.

### Key words in plain English

| Word | Simple meaning |
|---|---|
| **AI (artificial intelligence)** | Computer systems that can do tasks that normally need human thinking, such as recognising patterns, writing, answering questions, or making predictions. |
| **Machine learning (ML)** | A way to build AI by showing a computer many examples and letting it adjust itself, instead of writing every rule by hand. |
| **Compute** | Computer power: the chips, time, and electricity used to run calculations. More compute lets a computer try more things and train bigger models. |
| **Model** | A trained computer system that makes predictions or creates outputs from input. A **foundation model** is a large model trained on huge amounts of data and then adapted to many tasks. |
| **Parameters** | Numbers inside a model that training adjusts. More parameters usually means a bigger model, but bigger does not always mean better. |
| **Data** | Facts, measurements, or examples. In biology, this includes DNA sequences, lab measurements, images, and patient results. |
| **Wet lab** | A real laboratory where people handle liquids, cells, or animals and run physical tests. It is not computer-only work. |
| **Gene** | A section of DNA that carries an instruction. Many genes tell a cell how to make proteins. Some genes make RNA that is not turned into protein. |
| **Protein** | A molecule built from a chain of amino acids. Proteins do most of the work in living things, such as speeding up chemical reactions, moving molecules, and building structures. |
| **The Bitter Lesson** | Rich Sutton’s 2019 argument that, in the long run, general AI methods using compute (mainly search and learning) beat human-written expert rules. |
| **Domain knowledge / prior** | Expert knowledge about one field, such as physics or biology. A **prior** is knowledge a model uses as a starting assumption before seeing new data. |
| **Simulation** | A computer model of a real system, such as atoms moving or a molecule binding. Its answers depend on its assumptions. |
| **Clinical trial** | A controlled test of a treatment in humans, usually done in phases, to check safety and whether it works. |
| **In vitro / in vivo / in silico** | **In vitro** = in a lab dish or tube. **In vivo** = inside a living organism. **In silico** = by computer simulation. |
| **Low-N** | A small number of data points. “N” is the sample size. |

---

## Main-2: Two Practical Ways to Use This Idea

### Example 1 — A student’s science-fair experiment

**Situation:** A 15-year-old student wants to test an AI-suggested natural fertiliser on bean plants for a science fair. The AI says that a mixture of compost, coffee grounds, and a mineral solution will make the plants grow faster.

**Issue:** An AI prediction, or a test in pure water, does not prove that the mixture works in real soil with living plants. The mixture might burn the roots, work only at a certain soil acidity, or give a lucky result in one pot. A single measurement can be noise.

**Solution:** Use the AI answer as a **hypothesis** (a testable idea), not as a result. Run a controlled experiment: one group gets water only, one gets a standard fertiliser, and other groups get different doses of the AI recipe. Keep light, water, pot size, and soil the same. Use several plants in each group. Measure plant height, number of leaves, dry weight, soil pH, signs of harm, and cost. Repeat the test and keep careful records. The student can use AI to analyse the data and suggest explanations, but the real plants and real measurements decide whether the recipe works. This reflects the article’s point: **the wet lab is the source of truth**.

### Example 2 — A small biotech team designing a medicine

**Situation:** A small biotech team has 5,000 AI-generated **antibody** designs (immune proteins that stick to a target) for a cancer treatment. The team wants to choose the best ones quickly, and investors want human trials as soon as possible.

**Issue:** The AI model predicts which antibodies bind strongly to the cancer target. But binding is only one requirement. A real medicine must also enter the right cells, avoid healthy tissue, stay stable in blood, avoid toxic side effects, and be possible to manufacture. Many molecules that look promising on a computer or in a clean lab dish fail in cells, animals, and humans. Human trials are also slow and expensive.

**Solution:** Use AI as a **filter** to rank candidates, not as proof. Combine the predictions with physics-based checks and carefully cleaned data. Test the top candidates in real cell assays, then in animal studies, and finally in human clinical trials. At each stage, measure several properties at once: binding strength, selectivity, stability, safety, and manufacturing cost. Stop weak candidates early instead of spending all the money on one. Keep data from failures so future models can learn from them. Pair AI experts with lab biologists and doctors, and plan a realistic budget using the article’s cost ranges — not a promise that a cure will arrive in ten years. This is how AI can help while still respecting real biology.

---

## Detail-1: The Whole Argument, Step by Step

### 1. The Bitter Lesson: what it says, and what it does not say

In 2019, AI researcher Rich Sutton wrote a short essay called **The Bitter Lesson**. His argument is simple: AI methods that use **compute** — especially **search** and **learning** — tend to beat systems built from human expert rules in the long run.

- **Search** means trying many possible moves or answers and keeping the better ones. A chess program, for example, can look at many possible future moves.
- **Learning** means showing a computer many examples and letting it adjust its internal numbers, called **parameters**, instead of writing out every rule.
- **Hand-engineered domain knowledge** means rules that human experts write for a specific field. An old chess program might be told by a human to “control the centre of the board.” In old NLP systems, humans wrote grammar rules and hand-made features for understanding text.

The Bitter Lesson says that these human-crafted rules and **inductive biases** (built-in assumptions) help at first, but eventually more general methods catch up because they can use more compute and more data. This happened in chess and Go, where computers learned by playing huge numbers of games. It also seems to be happening in modern **large language models**, which learn from huge amounts of text instead of hand-written grammar rules.

For a computer scientist, this is a comforting story: get enough **GPUs** (special chips that do many calculations in parallel), remove human assumptions, make the models bigger, and let the data do the work.

But Feller points out that this is a trend seen in certain kinds of problems, not a law that must hold everywhere. It works best when the rules are exact and clear, when data is easy to collect, and when practice or feedback is fast. Biology is not like that. His counter-claim — **The Bitter Lesson of Biology** — is that in biology, compute does not always win.

### 2. A real-life analogy: the cooking video game and the real kitchen

Imagine trying to master cooking by playing a perfect cooking video game. The game has exact rules. You can replay any recipe millions of times for free. A score tells you whether you won. This is like chess or Go: practice is cheap, and there is a clear winner.

Now imagine cooking for real people in a real kitchen. Ingredients are different every day. Some food may have gone bad. One friend has a nut allergy. The oven is hotter at the back. You must consider taste, safety, cost, and time. You cannot replay the dinner for free; you must buy ingredients and cook a real meal. This is more like biology.

A simulator can make you faster at planning. But if the simulator thinks every oven is perfect and every ingredient is fresh, the real meal may still fail. An AI trained on simulated recipes will copy the simulator’s assumptions. In biology, the cell is the real kitchen, and a wet-lab experiment is the real taste test. The analogy is not perfect because cells are far more complicated than kitchens, but it shows the main idea: **fast computer predictions are not the same as evidence from reality**.

### 3. Point 1: biology’s parts are still largely unmapped

A **gene** is a section of DNA that carries an instruction. **Protein-coding genes** carry instructions for building proteins. **Non-coding RNA genes** produce RNA molecules that are not made into proteins; many help control the cell, but a great number are still poorly understood.

The article cites research showing that humans have roughly **19,000–20,000 protein-coding genes**. Scientists focus heavily on only about **2,000** of them. Thousands of others — along with tens of thousands of non-coding RNA genes — are poorly characterised. In 2000, before the human genome was fully sequenced, scientists did not even know how many proteins make a human. There has been real progress since then, including AlphaFold and fast next-generation sequencing, but the map is still incomplete.

We also do not know all the diseases that exist. For the diseases we do know, the maps of **metabolism** (the chemical reactions that turn food into energy and building blocks) and cellular processes are large, complicated, and full of loops. A loop means that one change feeds back and affects another part of the system. A drug that hits one part may cause unexpected effects elsewhere.

A **foundation model** can produce a plausible guess about an unknown connection, but a plausible sentence is not a measurement. The author warns against expecting **emergent intelligence** — abilities that appear in a big model without being programmed directly — to “fill in the blanks.” He is sceptical that such abilities can discover facts about biology that nobody has measured. The problem is not just that the model is not smart enough; the problem is that the answer key is still missing.

### 4. Point 2: biology is messy, noisy, and tied to experiments

The Bitter Lesson works when computation can be separated from physical reality. In Go, the rules are exact and self-play is free. In NLP, you can scrape recorded human text from the internet. Biology gives you neither a clean rulebook nor a free, unlimited supply of data.

Biology is **multi-scale**: molecules, cells, tissues, and whole bodies affect each other. It is also highly **context-dependent**. The same thing can behave differently depending on the surroundings:

- A molecule can bind tightly to its target in a clean **buffer** (a simple lab liquid), then fail inside a real cell. It may not reach the target, may bind other things, or may be blocked by membranes.
- A **peptide** (a short chain of amino acids) may cross the **lipid bilayer** (the oily outer membrane of a cell), but then **proteases** (enzymes that cut proteins) may destroy it, or it may get trapped inside an **endosome** (a small membrane bubble).
- A **mutation** (a change in a gene) that makes a protein more stable can still destroy its function. Proteins often need to move or change shape to work; making one too stiff can stop it.
- Results change with the membrane, the **pH** (acidity), the **cell line** (a type of lab-grown cell), and the **assay** (the lab test used to measure something).

Even the **ground truth** — the trusted answer used to judge whether a model is right — is shaky. Two labs can run the same experiment and get different numbers. **High-throughput screens** test huge numbers of molecules or gene variants at once. Examples include **deep mutational scanning** (making many versions of a gene or protein and measuring their effects) and **DNA-encoded libraries** (large collections of small molecules, each attached to a DNA tag for identification). These methods give millions of measurements, but they are often **noisy proxies** for one isolated property. A proxy is an indirect stand-in, not the final truth.

A real medicine must do many things at once. The article calls this “threading a needle across ten competing properties.” For example, it must bind the right target strongly, avoid binding the wrong targets, enter the right cells, dissolve properly, stay stable in the body, not harm the liver or heart, be safe, be manufacturable, and be affordable. A high-throughput screen that measures only one of these properties leaves most of the problem unsolved.

This is why the article says: if the goal of **oncology** (the study and treatment of cancer) were curing cancer in mice, we would have succeeded decades ago. Fewer than **8%** of promising **preclinical** oncology drugs — those that looked good in lab and animal tests before human trials — succeed in humans.

You cannot scrape the internet for **cell permeability** (ability to enter cells), **binding kinetics** (how fast and strongly molecules bind), or **in vivo toxicity** (harm inside a living organism). Every real data point must be physically **synthesised** (made in a lab) and measured in a wet lab. When you train a very large model on a small, noisy dataset, the model may **memorise the noise** — it learns accidental errors in the data instead of the real biological pattern. This is called **overfitting**.

### 5. Point 3: the simulation trap — and the opposite trap

If biological data is scarce, why not generate more data with computer simulations? Physics gives us rules, and computers are fast. Why not run **molecular dynamics** (simulating how atoms move over time), **DFT** (density functional theory, a quantum-mechanics method for calculating electrons and energies), or **free energy perturbation** (a computational method for estimating energy differences, such as how strongly a molecule binds), produce millions of synthetic data points, and train a model on them?

The author’s answer is that this can be useful, but it has a trap. A model trained on simulated data is an **amortized surrogate** of the simulator. “Surrogate” means a stand-in. “Amortized” means you pay a big cost once — during training — and then get answers cheaply and quickly. The model may be much faster than the simulator, which is genuinely valuable, but **it does not create new biology**. It inherits the simulator’s approximations:

- The simulator may use a simplified model of water.
- Its **sampling bias** may mean it explores only some possible molecular shapes or events and misses rare but important ones.
- It may be unable to simulate more than a handful of small molecules at the same time, let alone a whole living cell.

You cannot scale your way past a simulator that does not know how a real cell works. Running a flawed simulation a million times gives you a million fast copies of the same flawed assumptions. If a weather simulator ignores a mountain range, an AI trained on its forecasts will also miss how the mountains change the rain — and running it many times will not put the mountain back.

There is also an opposite trap. Some machine-learning purists treat physical constraints as disposable human guesses. They think all hand-crafted knowledge should be removed so that scale can do everything. In computer vision, this sometimes made sense: early systems used hand-designed feature detectors such as **SIFT** to find useful points in images. When deep learning had enough labelled images, it learned better features directly from the data, so many hand-crafted features were no longer needed.

But **thermodynamics** (the rules about energy, heat, and what can happen spontaneously) and **stereochemistry** (the 3D arrangement of atoms, including left-handed and right-handed forms) are not human guesses. They are tested rules of the physical world. A drug molecule and its mirror image have the same atoms but different shapes, and one may work while the other does not. These rules should be built into models as **physical priors** — starting assumptions based on physics.

This matters most in a **low-N regime**, meaning a situation with very few data points. With little data, a huge flexible model can easily fit noise. Physical priors are not a ceiling that stops scale from working; in low-data biology, they are one of the few things that keep a model close to reality. The practical lesson is not “simulations are useless” or “physics is enough.” It is that models should be paired with real measurements and physical constraints.

### 6. Point 4: why protein AI and AlphaFold 3 are exceptions

Scaling has worked in two corners of biology, and the author is honest about it.

- **Protein language models.** These AI models are trained on billions of **evolutionary sequences** — protein sequences collected from many species over billions of years of evolution. They learn useful **representations**, meaning internal patterns that help predict things about proteins. Natural selection has effectively run a three-billion-year experiment, and modern sequencing lets us read the results.
- **AlphaFold 3.** AlphaFold predicts the 3D shapes of proteins and other molecules. AlphaFold 2 relied on a lot of **equivariant machinery** — built-in maths that keeps 3D rotations and shifts consistent. AlphaFold 3 removed much of that machinery in favour of a more general **diffusion architecture**, which starts with noisy coordinates and gradually refines them into a likely 3D structure, somewhat like an image generator turning noise into a picture. It worked.

These are impressive results, but Feller says they are exceptions that prove his rule. Both happened where massive datasets already existed. Evolution supplied billions of sequences, and structural biologists spent about fifty years filling the **PDB** (the Protein Data Bank, a public collection of 3D molecular structures). The tasks also matched the data: the models were asked to learn statistical patterns of evolution and predict largely static structures. Here, more data and more compute really did help.

Even so, the largest protein language models still struggle on real-world **protein engineering** benchmarks — standard tests for designing proteins with a desired job, such as an **industrial enzyme** that works at high temperature. Structure models still fail on **orphan proteins** (proteins with no known close family, so there is little related data) and on **intrinsically disordered domains** (parts of a protein that do not hold one fixed 3D shape).

Knowing what evolution tolerated in the past does not automatically tell you how to engineer a new enzyme for a factory or design a drug that survives human **metabolism** — the body’s full set of chemical reactions, which may break the drug down or turn it into something harmful. Predicting a static shape is not the same as treating a living patient.

### 7. Point 5: the actual game — experiments, better data, and patience

In every field where the Bitter Lesson held, researchers could trade compute for reality: chess and Go had exact rules, and NLP had recorded text. In biology, reality always comes back. The article calls the wet lab the only true **oracle** — the only source of reliable truth.

This does not mean “do not use AI.” It means progress will look different from simply **stacking more H100s** in a data centre. An **H100** is a powerful Nvidia chip used for AI; “stacking” them means adding more computing power. Instead, the author argues for:

- **Better assays**: lab tests that measure the properties that really matter, more accurately.
- **Painstaking data curation**: checking, cleaning, labelling, and organising data so errors do not fool the model.
- **Squeezing more signal from small datasets**: finding the true useful pattern while separating it from noise, using careful experimental design and statistics.
- **Pairing models with physics and biology**: using AI together with physical constraints and real biological knowledge, not as a replacement for them.

A recent **$1.8 billion** investment in the Biohub Virtual Biology Initiative is welcome and may generate valuable lab data. But curing diseases needs **human data**, which is very expensive because it comes from real patients, clinical studies, and long follow-up. The article includes this table to show the scale of the cost:

| Category | Typical range | What it includes |
|---|---:|---|
| **Single successful clinical program** | ~$40M–$150M | Direct Phase 1–3 trial costs for one approved drug. |
| **Out-of-pocket R&D (including failures)** | ~$300M–$1.4B | Preclinical work, failed candidates, and trials without financing costs. |
| **Capitalized R&D (with cost of capital)** | ~$1.0B–$2.6B | Full R&D plus compounded opportunity cost over 10+ years. |

Here, **clinical programs** are organised plans to test a treatment in humans. **Phase 1–3** are the usual stages of human testing: early safety tests in a small group, larger studies to look for benefit and the right dose, and large trials that compare the treatment with existing care. **R&D** means research and development. **Out-of-pocket** means direct money spent. **Capitalized** includes the **cost of capital** — the cost of using money over time — and the **opportunity cost** of what else that money could have earned. “Compounded” means growth on growth over 10 or more years. These are typical ranges cited in the article, not fixed prices for every drug.

The conclusion is not that biology will never be solved by AI. It is that the “cure all disease in ten years” story is too confident. Progress will require real work, patience, and respect for how much we still do not know. If you came to biology hoping to make a transformer (a type of AI model used in modern language systems) bigger and call it a day, the author says, this may be a different kind of bitter lesson.

### 8. Think for yourself: critical thinking, first principles, and inversion

#### Critical thinking: separate evidence from forecast

- **What kind of text is this?** It is an opinion essay on a Substack about biology and AI, not a report of a new experiment. It cites useful facts and sources, but citations do not make every interpretation correct. Its tone is also argumentative: phrases like “kick a dead horse” and “near-religious dogma” show that the author is pushing back against AI hype.
- **What is fact, and what is prediction?** The numbers — roughly 19,000–20,000 protein-coding genes, about 2,000 heavily studied, fewer than 8% success for promising preclinical cancer drugs, and the cost ranges — are evidence-based claims. The statement “this will not happen in 10 years” is a forecast. A forecast cannot be tested until the future arrives. The essay is strongest when explaining why the problem is hard; it is less certain when predicting the exact speed of future technology.
- **Is the scope realistic?** “Cure most, if not all, human disease” is an enormous target. Showing that one disease is hard does not prove the whole optimistic claim false. Showing that one AI system works does not prove all disease can be cured. Ask which specific diseases, which steps, and which timelines are being discussed.
- **What assumptions does the author make?** He assumes that new data will remain slow and expensive to obtain, that simulations will not improve fast enough to replace real tests, and that a cure for most diseases requires a much more complete map of biology. Some of these may be wrong. A good reader asks: “What evidence would change my mind?” and “Is there a way to help many patients without understanding every gene?”

A fair reading is this: Feller makes a strong case that a 10-year cure-all promise is overconfident. He does not prove that AI will not make major contributions to medicine.

#### First principles: what does it take to cure a disease?

Start from the most basic steps. A treatment must be tested as a chain of real events, not just as a sentence in a model.

| Basic step | How AI may help | What still needs real-world checking |
|---|---|---|
| **Find a target** that matters in the disease | Read data, predict interactions, suggest likely mechanisms | Experiments showing that the target really affects the disease |
| **Make a treatment** | Generate molecules, predict which ones bind | Synthesise the molecule and test it in cells |
| **Deliver it safely** | Predict stability, solubility, and possible toxicity | Measure cell entry, side effects, and safety in living systems |
| **Prove it helps humans** | Analyse trial data, choose doses, match patients | Clinical trials with real patients |
| **Make it available** | Optimise manufacturing and supply chains | Factories, regulation, cost, and access |

From first principles, computing speeds up the information steps, but the physical steps still have to happen. Each real experiment creates new data; that data is the bottleneck. This supports the author’s argument. It also shows why AI is still valuable: a smarter model can make each expensive experiment more informative.

#### Inversion: what would have to be true for the optimistic claim?

Instead of asking, “Will AI cure all disease in 10 years?”, turn the question around: **What would have to be true for that to happen?**

1. Most of the biological knowledge needed to understand disease would already exist, or could be learned quickly from existing data.
2. Computer simulations would be accurate enough to replace most real wet-lab tests, or to guide them very precisely.
3. Researchers could collect huge amounts of reliable human data quickly, cheaply, and ethically.
4. AI predictions would generalise to completely new proteins and drugs, not just patterns already seen in training.
5. Clinical trials, regulation, manufacturing, and delivery would become much faster and cheaper without losing safety.
6. Treatments could be made and delivered to patients worldwide.

Right now, several of these conditions are far from true. That does not prove they can never become true. It turns a vague argument into a checklist: if you see real breakthroughs on several of these fronts, you should move toward optimism; if not, the author’s caution looks stronger.

### 9. The opposite idea: maybe the Bitter Lesson will win in biology too

The opposite of Feller’s conclusion is: **AI could really compress a century of biology into 5–10 years and cure most, if not all, human disease, because the bottlenecks he describes are temporary and will be attacked by better technology.**

A supporter of this opposite view would argue:

- **The data bottleneck is temporary.** New measurement tools, robot laboratories, cheaper sequencing, better cell models, and AI-designed experiments could produce far more high-quality data than humans alone. “We do not know these genes today” is not a permanent law.
- **Simulations and AI will improve together.** Instead of relying on a simulator alone, AI could correct physics approximations using real data, and active learning could choose the most useful next experiment. The “amortized surrogate” problem describes a current design choice, not an unavoidable limit.
- **Medicine does not need complete knowledge to save lives.** Some treatments have worked before scientists understood every detail. AI could find useful interventions, choose patients for trials, and speed up drug design even while biology remains partly unmapped. The literal slogan “cure all disease” may be hype, but major progress could still happen.
- **The Bitter Lesson is about the long run.** Human-written constraints can help early, but when data and compute grow, general methods often catch up. Today’s biology failures — orphan proteins, noisy data, failed drugs — may become the training ground for better general models, just as old chess and language systems were replaced.
- **The author may set the bar too high.** Demanding proof in human trials is right for safety, but AI may make trials faster and smarter. Even if the 10-year claim is too optimistic for *all* disease, the opposite view can still win in practice through large progress.

This opposite view is also a prediction, not a proven fact. The real debate is about **how fast** data collection, simulation, and biology can improve — not whether AI is useful.

---

*This guide was written in simple English for a 15-year-old beginner. The full article page was converted to CSV and read row by row before writing. Source: [Aaron Feller, “The Bitter Lesson of Biology,” Latent Spaces, December 2, 2026](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology).*
