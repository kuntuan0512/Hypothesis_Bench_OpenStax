# Hypothesis Bench

A browser game for the OpenStax *Biology 2e* textbook. The student chooses an experiment that can tell two ideas apart, predicts its result, runs it on simulated data, and commits to a verdict that is judged against their own evidence.
ELEC 631 (Fall 2026), team Hypotheticals (Group 3).

**Play online:** <https://yashvakilna.github.io/Hypothesis_Bench_OpenStax/> (GitHub Pages, served from the `main` branch of the fork `yashvakilna/Hypothesis_Bench_OpenStax`).

## Motivation

<p align="center">
  <img src="design/figures/fig-1-6-scientific-method.jpg" width="300" alt="Flowchart of the scientific method: make an observation; ask a question; form a hypothesis that answers the question; make a prediction based on the hypothesis; do an experiment to test the prediction; analyze the results. Hypothesis is supported or not supported. If not supported, try again by forming a new hypothesis. Either way, report results.">
</p>
<p align="center"><sub><b>Figure 1.6</b> The scientific method consists of a series of well-defined steps. If a hypothesis is not supported by experimental data, one can propose a new hypothesis. <i>Biology 2e</i>, §1.1, p. 14. OpenStax, CC BY-NC-SA 4.0 (not covered by this repo's MIT license). Image unchanged; it is the same figure the Broken toaster plot is built on.</sub></p>

- **Opportunity.** *Biology 2e* draws the scientific method as one pipeline (Fig. 1.6, above). The book then invites students to use it on open questions. Under Fig. 1.6 (p. 15), it asks the reader to "propose some alternative hypotheses" for a toaster that won't toast. Under Fig. 12.5 (p. 319), it asks: a test cross gives three plants, all with round peas; is the round parent *RR* or *Rr*? Exams rarely test this kind of reasoning: only 7% of 4,337 lower-division biology exam items asked students to use a scientific practice (Uminski et al., 2024). The game gives students a place to practice this reasoning.

- **Two steps the game adds to the figure.** The flowchart says to do an experiment. The game adds the choice of which experiment is worth doing. The flowchart ends at "supported" or "not supported". The game adds the question of how strongly the data support that call. The book states both ideas in the text: experiments are "designed to eliminate one or more of the hypotheses", and science "does not claim to 'prove' anything" (p. 13). The game turns them into steps 1 and 5 of its loop:
  
  | Step in the game                                                                       | Fig. 1.6 box (p. 14)                                                                                       |
  | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
  | Given: the observation, the question and the rival ideas                               | "Make an observation" · "Ask a question" · "Form a hypothesis that answers the question"                   |
  | **1 Choose** a test that the ideas disagree about                                      | Not in the figure. Added by Hypothesis Bench: a test whose result is the same under every idea is flagged. |
  | **2 Predict** the result under each idea, before any data appear                       | "Make a prediction based on the hypothesis"                                                                |
  | **3 Run** the test on simulated data                                                   | "Do an experiment to test the prediction"                                                                  |
  | **4 Commit** to a verdict                                                              | "Analyze the results" → "Hypothesis is SUPPORTED" / "Hypothesis is NOT SUPPORTED"                          |
  | **5 Feedback**: did the verdict claim more, or less, than the student's own data show? | Not in the figure. Added by Hypothesis Bench. The nearest box is "Try again..."                            |

- **Goal.** Students practice two skills: picking an experiment whose result differs under each idea.

- **One loop, several chapters.** The pipeline is not specific to genetics, so the same five steps run in §1.1 (toaster), §6.5 (enzyme inhibitors), §12.2 (test cross), §13.1 (linked genes in fruit flies) and §14.3 (DNA copying). The first-visit intro, "Find the hidden pea", runs the same five steps with no biology. Whether the skill transfers from one chapter to another is the project's biggest open question. This version does not test it.

- **Course standard: the learner thinks more, not less.** The game never shows a result before the student has committed to a prediction, and it gives hints, not answers. Withholding results until the student commits applies what Buçinca et al. (2021) call a cognitive forcing function. Their study was about AI advice, so this use is an analogy.

- **No AI model at run time.** Unguided AI help can raise practice scores and still lower learning: high-school students who practised with plain GPT-4 scored 17% lower on a closed-book exam than students without AI (Bastani et al., 2025). Here, every scored answer comes from a fixed key with a *Biology 2e* page reference. Offspring, enzyme, fruit-fly and DNA-tube readings are simulated from fixed rules.

## Built so far, compared with the project proposal

| Proposal                                                               | This version                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 4 cases: hidden genotype, 2:1 ratio, reciprocal fly cross, pedigree    | Only the hidden-genotype case (test cross) is built. The 2:1 curly-wing case is a design only ([design/GAME2.md](design/GAME2.md)). The reciprocal cross and the pedigree are not in this game; they were in the earlier Cross Examiner prototype, which is not in this repo. |
| Verdict with a confidence rating and a written reason                  | Removed. There is no typing; the verdict is one of three cards.                                                                                                                                                                                                               |
| Further chapters                                                       | Four more activities, ported from prototypes: §1.1 (broken toaster), §6.5 (enzyme inhibitors), §13.1 (linked genes in fruit flies) and §14.3 (DNA copying). The linked-genes case is not one of the 4 proposed cases. There is also a no-biology intro, "Find the hidden pea". |
| One engine; each chapter is a data "pack"                              | Not built. Each activity is its own block of code with its own rules and screens. There is no shared pack format.                                                                                                                                                             |
| Orchestrator connection: shared content IDs, one standard event record | Not built. The only output is the JSON answer log.                                                                                                                                                                                                                            |
| A/B learning test                                                      | Not reported here. The game saves each student's answers as a JSON file that such a study could use ([design/EXPORT.md](design/EXPORT.md)).                                                                                                                                   |

## Run it

Play it online at <https://yashvakilna.github.io/Hypothesis_Bench_OpenStax/>. The root address redirects to `hypothesis-bench.html`. Switches work there too, e.g. <https://yashvakilna.github.io/Hypothesis_Bench_OpenStax/hypothesis-bench.html?farm>.

Or open `hypothesis-bench.html` in a web browser. There is no install and no build step.

- The page loads three.js r128 (from cdnjs, for the 3D farm) and the Fredoka font (Google Fonts). Offline, the farm becomes a flat card with the same buttons, and the text uses the system font.
- Development checks ran on a local server: run `python3 -m http.server` in this folder and open <http://localhost:8000/hypothesis-bench.html>. The Save download was not checked from a file opened directly (`file://`).

Add switches to the address, e.g. `hypothesis-bench.html?farm&test`:

| Switch   | Effect                                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `?farm`  | Skips the first round. Starts on the farm with 200 sun points and no tour.                                                                     |
| `?test`  | Tester mode. A TEST bar and the ← → keys move one screen back or forward and fill in default answers. Logged events are marked `"test": true`. |
| `?map2d` | Forces the flat farm (no 3D).                                                                                                                  |

## What the student does

On the first visit, the student plays one intro round, "Find the hidden pea". A pea is under a green cup or a blue cup. The student has 2 tests (lift the green cup, lift the blue cup, or shake the table) and learns the 5 steps and the controls. There is no biology in it. They then get 200 sun points and a 4-step spotlight tour, and the 3D farm becomes the home screen.

The farm has 5 places. Signs and taps move the student between them:

- **Home farm** (Chapter 12.2): the test cross and Inside the pea.
- **Village** (Chapter 1.1): the Broken toaster.
- **Lab hill** (Chapter 6.5, across the bridge): the Enzyme lab.
- **Orchard** (Chapter 13.1): Linked genes.
- **Research station** (Chapter 14.3, across the bridge): DNA copying.

Each activity is a plot in one of these places.

| Activity (place on the farm)                 | *Biology 2e*                                  | The student…                                                                                                                                                                            | Design                                                         |
| -------------------------------------------- | --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Test cross (pea plot)                        | §12.2, pp. 318–319                            | finds out whether a round-pea plant is *RR* or *Rr*: picks a partner (*rr*, *RR* or itself), predicts the result for both genotypes, grows seeds from a 60-seed budget, gives a verdict | [TECHNICAL.md](TECHNICAL.md#game-1-test-cross)                 |
| Inside the pea (greenhouse)                  | pp. 316–318, 328; fruit fly Fig. 13.3, p. 344 | builds genotypes and predicts their phenotypes, sees gametes form, fills a Punnett square, predicts the wrinkled share, grows 40 seeds                                                  | [design/PLOT-inside-the-pea.md](design/PLOT-inside-the-pea.md) |
| Broken toaster (kitchen, "Chapter 1.1" yard) | §1.1, pp. 13–15                               | finds which of 3 ideas explains a toaster that won't toast, with at most 3 tests                                                                                                        | [design/PLOT-toaster.md](design/PLOT-toaster.md)               |
| Enzyme lab ("Chapter 6.5" yard)              | §6.5, p. 177                                  | finds whether a drug is a competitive or a noncompetitive inhibitor, with at most 8 test wells                                                                                          | [design/PLOT-enzyme.md](design/PLOT-enzyme.md)                 |
| Linked genes (orchard)                       | §13.1, pp. 343–345 (also §12.3, p. 329)       | finds whether two fruit-fly genes are linked or assort independently: picks a cross (× *aabb*, × *AABB* or *AaBb* × *AaBb*), predicts the offspring, raises up to 1000 offspring in batches of 50 to 1000, gives a verdict (95% support needed) | `hypothesis-bench.html` (no design file yet)                   |
| DNA copying (research station)               | §14.3, pp. 370–371                            | finds how a microbe copies its DNA (conservative, semi-conservative or dispersive): picks a generation to sample, predicts the bands in the centrifuge tube, spins at most 4 tubes, marks which ideas the tubes rule out | `hypothesis-bench.html` (no design file yet)                   |

All activities follow the same 5 steps: **Choose → Predict → Run → Commit → Feedback**. Each plot gives +50 sun points the first time it is finished. Sun points buy pets in the pet shop, and tapping a pet shows a fact from *Biology 2e* with its figure number.

## Design rules

1. **Predict before the result.** No data appear until the prediction is locked, and a locked prediction can't be changed. In the intro, toaster, enzyme, linked-genes and DNA plots, Back is hidden after locking. In the test cross, Back is hidden once the verdict is locked, so the student can't grow more seeds after deciding.
2. **A hint, not the answer.** In the test cross, hints get stronger over 3 tries (list the gametes → empty Punnett grids → "count the boxes with an *R*") and never fill in the fraction. In the intro, toaster, enzyme, linked-genes and DNA plots, the 1st wrong try gets a hint and the 2nd shows the answer.
3. **Uninformative experiments are flagged.** Crossing with *RR*, a toaster test whose result is the same under every idea still possible, low substrate in the enzyme lab, crossing the fly with *AABB*, and a DNA tube that can't change what the data already show can't tell the ideas apart. The game says so and asks for another choice.
4. **The verdict is judged against the evidence.** Feedback says whether the verdict matches what the student's own data support (or claims more or less than that). The hidden truth is shown separately, because chance can produce misleading data.
5. **No typing.** Every answer is a tap or a click. The layout was checked at phone-sized windows in a desktop browser, not on a real phone.

## Data

The game logs each answer and screen change in the browser (localStorage). On the farm, **Save** downloads `hypothesis-bench-answers-YYYY-MM-DD.json`. No name or student ID is recorded. Format: [design/EXPORT.md](design/EXPORT.md).

## Files

| File                         | Contents                                                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `hypothesis-bench.html`      | The whole game: HTML, CSS and JavaScript in one file                                                                                     |
| [TECHNICAL.md](TECHNICAL.md) | Code structure, scoring rules, simulations, how it was checked, known limits                                                             |
| [NOTES.md](NOTES.md)         | Development log by screen: what was built, checked and not checked                                                                       |
| [design/](design/)           | Design files for Inside the pea, the Broken toaster and the Enzyme lab, the 2:1 design, the answer-file format, check scripts, and `figures/` (Fig. 1.6 from *Biology 2e*, used in the Motivation). The intro, Linked genes and DNA copying have no design file yet. |

## Code availability

The source code for Hypothesis Bench, which includes the game, is publicly available at <https://github.com/yashvakilna/Hypothesis_Bench_OpenStax>. A playable version is hosted at <https://yashvakilna.github.io/Hypothesis_Bench_OpenStax/hypothesis-bench.html>. Content from OpenStax *Biology 2e* is used under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC BY-NC-SA 4.0). The three-dimensional farm environment uses the three.js library (release r128).

## License

The code in this repository is released under the MIT License. See [LICENSE](LICENSE). Content quoted, adapted or reproduced from *Biology 2e* (text and figures, including Fig. 1.6) stays under CC BY-NC-SA 4.0. The MIT License does not cover it.

## Credits and sources

- Team Hypotheticals (Group 3): Vivian Zhu, Qichang Lei, Thomas Duong, Yash Vakilna.
- The Broken toaster and Enzyme lab plots port Yash's Toaster Bench and Enzyme Bench prototypes; their rules, answer keys and simulation are unchanged.
- The Linked genes and DNA copying plots port the Linkage Bench and Replication Bench prototypes of teammates. The code copies their settings, answer keys and engines.
- Fig. 1.6 (`design/figures/fig-1-6-scientific-method.jpg`) is reproduced unchanged from *Biology 2e*, §1.1, p. 14, under CC BY-NC-SA 4.0. It was extracted from the PDF edition for the Toaster Bench prototype.
- Content quoted or adapted from Clark, M. A., Choi, J., & Douglas, M. (2018). *Biology 2e*. OpenStax. <https://openstax.org/details/books/biology-2e>, licensed CC BY-NC-SA 4.0.
- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences, 122*(26), Article e2422633122. <https://doi.org/10.1073/pnas.2422633122>
- Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). To trust or to think: Cognitive forcing functions can reduce overreliance on AI in AI-assisted decision-making. *Proceedings of the ACM on Human-Computer Interaction, 5*(CSCW1), Article 188. <https://doi.org/10.1145/3449287>
- Uminski, C., Burbach, S. M., & Couch, B. A. (2024). Undergraduate biology lecture courses predominantly test facts about science rather than scientific practices. *CBE—Life Sciences Education, 23*(2), Article ar19. <https://doi.org/10.1187/cbe.23-12-0244>
- Libraries: three.js r128 and the Fredoka font, both loaded from the web at run time.
