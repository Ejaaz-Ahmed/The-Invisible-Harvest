# Presentation Guide: The Invisible Harvest

**Paper:** The Invisible Harvest: Machine Learning for Microplastic Contamination Screening on Fruit Surfaces
**Conference:** NCEAIP 2026, Session S06 (Online)
**Date and time:** Thursday, 3 December 2026, 14:35 to 14:45 (Pakistan time)
**Your slot:** 10 minutes
**Deck:** The_Invisible_Harvest_Presentation.pptx (10 slides)

---

## Before you start

**Important point:** This is a *proposal* (an abstract). You have not run the experiments yet. So always use future words: "we will collect", "we plan to", "the model will". Do not say "we found" or "our results show". Only the numbers from other studies (0.891 particles per mm², and so on) can be said as facts, and you should say "studies have reported".

**Speaking tips**
- Speak slowly. About 130 words per minute is comfortable. This script is about 950 words, so it takes about 7 to 8 minutes of speaking. With pauses between slides, it fits in about 9 minutes, which leaves a minute of safety.
- One idea per slide. Do not read the slide. Say the idea in your own words.
- Pause after each slide title. It helps people on an online call follow you.
- Look at the camera, not at the slides, when you say the key sentence of each slide (marked in **bold** below).
- If you are running late, skip the "optional" lines marked in each slide.

**Timing plan**

| Slide | Topic | Time |
|---|---|---|
| 1 | Title | 0:20 |
| 2 | Microplastics reach our fruit | 1:00 |
| 3 | Why it matters for health | 1:00 |
| 4 | The gap | 0:30 |
| 5 | The pipeline | 1:15 |
| 6 | Data | 1:00 |
| 7 | Models and evaluation | 1:00 |
| 8 | Safeguards | 1:00 |
| 9 | Expected impact | 0:45 |
| 10 | Thank you | 0:15 |
| | **Total** | **about 8 to 9 minutes** |

---

## Slide 1: Title

**What is on the slide:** Title, four author names, Namal University Mianwali.

**Script (about 20 seconds)**

> Assalam-o-Alaikum, and good afternoon everyone. Thank you to the chairs and the organizers. My name is Ejaz Ahmed, from Namal University Mianwali. This work is with my co-authors Ahmed Salim, Mudassar Raza and Asim Abid.
>
> Today I will talk about "The Invisible Harvest". It is a plan to use machine learning to screen fruit for tiny plastic particles.

---

## Slide 2: Microplastics are reaching our fruit

**What is on the slide:** "Less than 5 mm" and "less than 100 nm" boxes. Four icons: irrigation water, atmospheric deposition, plastic mulch films, fertilizers. A note that soil levels have risen since the 1960s.

**Script (about 1 minute)**

> Let me start with the problem. Microplastics are very small pieces of plastic, smaller than 5 millimetres. They are now found almost everywhere in farming.
>
> How do they reach our fruit? There are four main ways. First, contaminated irrigation water. Second, particles that fall from the air. Third, plastic mulch films that farmers put on the soil. And fourth, fertilizers.
>
> **The amount of microplastics in soil has gone up sharply since the 1960s.**
>
> There are two cases. The smallest pieces, called nanoplastics, are below 100 nanometres. Plant roots can take them in, and they can move up into the fruit. Larger pieces do not go inside, but they stick to the surface of the fruit.

*Optional line:* "This work is about the pieces on the surface."

---

## Slide 3: Why it matters for health

**What is on the slide:** 0.891 particles per mm². Daily intake of 10⁻⁵ to 10⁻⁴. Three health risks: oxidative stress and cytotoxicity, genotoxicity, the plastisphere.

**Script (about 1 minute)**

> Is this a real problem? Studies say yes. Microplastics have been found on tomatoes, apples, grapes and cucumbers. On the surface of fruit, studies have reported up to 0.891 particles for every square millimetre.
>
> The estimated daily intake is between ten to the minus five and ten to the minus four microplastic particles for every kilogram of body weight, every day. These are small numbers, but people eat fruit every day, for many years.
>
> What are the health concerns? Microplastics can cause oxidative stress and damage cells. They may also damage DNA, which is called genotoxicity.
>
> **There is another risk called the plastisphere.** Microplastics can carry heavy metals, antibiotics and harmful germs. So they can act like small vehicles that bring other dangerous things into our food.

---

## Slide 4: The gap

**What is on the slide:** Hourglass icon. Three boxes: labor intensive, hard to scale, a food safety blind spot.

**Script (about 30 seconds)**

> So, what is missing? Today, checking fruit for microplastics is slow, manual work, done by trained experts. It needs a lot of labor, and it is difficult to do for large numbers of samples.
>
> **Because of this, routine screening is not possible, and food safety checks have a blind spot.** This is the gap we want to fill.

---

## Slide 5: Our proposal, the pipeline

**What is on the slide:** Four steps: 1. Rinse, 2. Image, 3. ML triage (highlighted in green), 4. Confirm.

**Script (about 1 minute 15 seconds)**

> Our proposal is called The Invisible Harvest. It is a pipeline with four steps.
>
> Step one: we rinse the fruit and collect the particles from the surface.
> Step two: we take images of the rinse sample using an optical microscope.
> Step three: a machine learning model looks at the images. It finds the particles that look like plastic and ranks them, so the most suspicious ones come first.
> Step four: for those suspicious particles, experts use spectroscopy to confirm the exact type of plastic.
>
> **The key idea is to separate two jobs: fast visual triage, and chemical proof.** The machine learning model does the fast first step. It does not replace the chemical test. It simply tells the experts where to look, so they do not need to check every particle by hand.

---

## Slide 6: Data

**What is on the slide:** Four fruits: apples, mangoes, guavas, citrus. "Confirmed plastics" and "Non-plastic look-alikes".

**Script (about 1 minute)**

> Now, the data. We will collect surface rinse samples from four fruit types: apples, mangoes, guavas and citrus. We will take microscope images of each sample.
>
> Then experts will label the images. This is called annotation. The dataset will have two groups: confirmed plastic particles, and non-plastic look-alikes. A look-alike is a particle that looks like plastic but is not.
>
> **We include look-alikes on purpose. We teach the model what plastic is by teaching it what plastic is not.** Without this, the model may call many harmless particles "plastic", and give too many false alarms.

---

## Slide 7: Models and evaluation

**What is on the slide:** Classical classifiers and lightweight deep learning. Metrics: precision, recall, F1 score, robustness.

**Script (about 1 minute)**

> Which models will we use? We will compare two kinds. The first is classical classifiers, which are traditional machine learning methods. The second is lightweight deep learning detectors. Lightweight means small and fast, so they can run on simple devices, not only on big computers.
>
> How will we judge them? We will report four things. Precision tells us: when the model says "plastic", how often is it right? Recall tells us: out of all the real plastic particles, how many did the model find? The F1 score combines these two into one number.
>
> **The fourth one is robustness.** We will check if the model still works on different fruits and in different imaging conditions, like different light or different microscopes. A good model should not work only in one lab on one fruit.

---

## Slide 8: Built-in safeguards

**What is on the slide:** Three cards: procedural blanks, fruit-level data splits, experts stay in the loop.

**Script (about 1 minute)**

> We also plan three safeguards so the results can be trusted.
>
> First, procedural blanks. These are control samples with no fruit. They show us if plastic comes from the lab itself, for example from the air, the water or the tools. This avoids false contamination.
>
> Second, fruit-level data splits. We will make sure that all particles from one fruit are only in the training set, or only in the test set, never both. If we mix them, the model may "remember" a fruit instead of learning plastic, and the score would look better than it really is. This problem is called information leakage.
>
> **Third, experts stay in the loop.** When the model is not sure, it will send the case to an expert. The AI guides the experts. It does not replace them.

---

## Slide 9: Expected impact

**What is on the slide:** "Making hidden contamination measurable". Four bullet points. Keywords.

**Script (about 45 seconds)**

> What do we hope to achieve? We want a path that is reproducible, which means other researchers can repeat it. We also want it to be affordable, so more labs, and even small ones, can use it.
>
> With this pipeline, experts spend their time only on the particles that matter. And because the models are lightweight, they can be used on edge devices, outside of big laboratories. Our approach builds on recent progress in computer vision for studying materials.
>
> **In one sentence, we want to make hidden contamination measurable.** If we can measure it, we can monitor it, and then we can reduce it.

---

## Slide 10: Thank you

**Script (about 15 seconds)**

> That is my presentation. Thank you for listening. I am happy to answer any questions.

---

## Definitions (simple English)

Use these if someone asks, or if you want to explain a word in your own way.

### The problem

| Term | Simple meaning |
|---|---|
| **Microplastics (MPs)** | Very small pieces of plastic, smaller than 5 mm. |
| **Nanoplastics** | Even smaller plastic pieces, smaller than 100 nanometres. A nanometre is one billionth of a metre. |
| **Particle** | A tiny piece of something. |
| **Irrigation** | Giving water to crops. Contaminated irrigation water carries plastic to the plants. |
| **Atmospheric deposition** | Tiny particles that travel in the air and then fall onto soil, plants and fruit. |
| **Plastic mulch** | Thin plastic sheets that farmers place on soil to keep it warm and hold water. The sheets break into small pieces over time. |
| **Fertilizers** | Substances added to soil to help plants grow. Some contain plastic particles. |
| **Taken up by roots / translocated** | The plant absorbs the particle through its roots and moves it to other parts, like the fruit. |
| **Surface concentration** | How many particles are on a given area. 0.891 particles/mm² means almost one particle on each square millimetre. |
| **Daily intake** | How much a person takes in each day. "MPs/kg/day" means particles for each kilogram of body weight, every day. |
| **Food safety surveillance** | Regular checking and monitoring of food to find dangers early. |

### The health terms

| Term | Simple meaning |
|---|---|
| **Oxidative stress** | When harmful molecules build up in the body's cells and cause damage. |
| **Cytotoxicity** | Being harmful or poisonous to cells. |
| **Genotoxicity** | Being able to damage DNA, the genetic material in our cells. |
| **Vector** | A carrier. Microplastics are vectors when they carry other harmful things. |
| **Heavy metals** | Toxic metals such as lead or mercury. |
| **Pathogens / foodborne pathogens** | Germs, such as bacteria, that can make people sick through food. |
| **Plastisphere** | The community of germs and chemicals that live on the surface of plastic pieces. |

### The method

| Term | Simple meaning |
|---|---|
| **Machine learning (ML)** | Computer methods that learn patterns from examples, instead of being given fixed rules. |
| **Computer vision** | A field of AI that lets computers understand images. |
| **Optical microscopy** | Looking at small things with a normal light microscope and a camera. |
| **Spectroscopy** | A lab method that shines light on a material and reads how it reacts. Each plastic type gives a different "fingerprint", so this identifies the exact material. |
| **Polymer** | The type of plastic material, for example polyethylene or polystyrene. |
| **Triage** | Sorting things by priority, like doctors in an emergency room. Here it means quickly finding the most suspicious particles first. |
| **Visual triage vs. chemical proof** | The model *suspects* plastic from the way it looks (fast). Spectroscopy *proves* it with chemistry (slow and expensive). |
| **Annotation / expert-annotated dataset** | Experts label each image, for example "plastic" or "not plastic". The model learns from these labels. |
| **Non-plastic look-alikes** | Particles that look like plastic but are not. They are used as hard examples so the model learns the difference. |
| **Classical classifiers** | Traditional machine learning methods that use features chosen by people, such as shape, colour or size. |
| **Deep learning** | A type of machine learning that uses large neural networks and learns the features by itself from the images. |
| **Lightweight deep learning detectors** | Small, fast deep learning models that find objects in images and use little computing power. |
| **Edge deployable / edge AI** | AI that runs on small devices close to where the data is, such as a small computer next to the microscope, not on a big remote server. |

### The evaluation

| Term | Simple meaning |
|---|---|
| **Precision** | Out of everything the model called "plastic", how much really was plastic. High precision means few false alarms. |
| **Recall** | Out of all the real plastic, how much the model found. High recall means few missed particles. |
| **F1 score** | One number that balances precision and recall. Between 0 and 1. Higher is better. |
| **Robustness** | How well the model keeps working when conditions change, such as different fruits or lighting. |
| **Imaging conditions** | Things like light, focus, microscope type and image quality. |

### The safeguards

| Term | Simple meaning |
|---|---|
| **Procedural blanks** | Control samples that go through the same steps but have no fruit. If plastic shows up, it came from the lab, not the fruit. |
| **Fruit-level data split** | Keeping all particles from the same fruit together, either in training or in testing. |
| **Training set / test set** | Training set: the examples the model learns from. Test set: new examples used to check the model fairly. |
| **Information leakage (data leakage)** | When information from the test data accidentally gets into training. The score then looks better than the real performance. |
| **Human in the loop** | A person checks or decides when the AI is unsure. |
| **Reproducible** | Other researchers can follow the same steps and get similar results. |

---

## Possible questions and easy answers

**1. Do you have results yet?**
> Not yet. This is a proposal. We have designed the pipeline and the evaluation plan, and the next step is to collect the data and run the experiments.

**2. Why not use machine learning to identify the type of plastic directly?**
> Looking at an image can show that a particle is *suspicious*, but it cannot prove what material it is. Spectroscopy gives the chemical proof. So we use ML for fast triage and spectroscopy for confirmation.

**3. Why do you need non-plastic look-alikes?**
> Many harmless particles look like plastic. If the model never sees them, it will make too many false alarms. Showing both groups teaches it the difference.

**4. Why split the data by fruit?**
> Particles from the same fruit can look very similar. If some are in training and some in testing, the model can "cheat" by remembering the fruit. Splitting by fruit gives an honest test.

**5. Why two kinds of models?**
> Classical models are simple and fast, and may work well with a small dataset. Deep learning can learn more complex patterns. We want to compare them and see which gives the best balance of accuracy and speed.

**6. Can this find nanoplastics inside the fruit?**
> No. Our plan focuses on particles on the fruit surface that can be seen with an optical microscope. Nanoplastics inside the fruit are too small and need other methods.

**7. How will you avoid contamination from the lab?**
> We will use procedural blanks, which are control samples with no fruit. Any plastic found in a blank shows lab contamination.

**8. Why edge devices?**
> Many labs, especially in developing regions, do not have large computers. Lightweight models can run on small, low-cost devices, which makes the screening more affordable.

**9. What are the limits of this work?**
> It is a proposal and has no results yet. Also, optical microscopy cannot see very small nanoplastics, and ML cannot identify the polymer type, so spectroscopy is still needed.

**10. How is this different from existing methods?**
> Current methods rely on experts checking particles by hand. Our approach adds an ML step that does the first sorting, so experts only confirm the most important cases.

*If you do not know an answer:* "That is a good question. We have not tested that yet, and it is something we will consider in the next stage of our work."

---

## Online presentation checklist (Microsoft Teams)

- [ ] Join the link 10 minutes early (by 14:25)
- [ ] Check your microphone and camera
- [ ] Use a quiet room with good internet. Close other apps.
- [ ] Put the .pptx file open in PowerPoint, ready to share your screen
- [ ] Use Slide Show mode, and check that the slides advance with the arrow keys
- [ ] Keep this guide open on a second screen or on paper
- [ ] Keep a glass of water nearby
- [ ] Keep a copy of the slides as a PDF, in case PowerPoint has a problem
- [ ] Watch the clock. Aim to finish at about 9 minutes, so you do not go over 10.

**Key sentences to remember (if you forget everything else)**

1. Microplastics reach fruit through water, air, plastic mulch and fertilizers.
2. Checking fruit by hand is slow and does not scale.
3. Our pipeline uses ML for fast triage, and spectroscopy for chemical proof.
4. We teach the model what plastic is by showing it what plastic is not.
5. We split data by fruit, use blanks, and keep experts in the loop.
6. Our goal is to make hidden contamination measurable.
