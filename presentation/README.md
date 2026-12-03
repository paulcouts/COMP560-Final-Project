# Presentation and demo

- [Slides.pdf](Slides.pdf): the final four-slide presentation.
- [Demo recording — COMP560 Project Demo](https://www.youtube.com/watch?v=uaEskzFjyVU): also linked from the final slide.
- [Application setup and controls](../README.md#run-the-application).

## Five-minute presentation guide

Choose one team member to present. Use this timing guide to rehearse; the five-minute limit includes the demo.

| Time | Material | Main point |
| --- | --- | --- |
| 0:00–0:30 | Slide 1 | Ask how much stronger admissible heuristics improve optimal cube search within a fixed budget. |
| 0:30–1:15 | Slide 2 | Explain the cube problem, IDA*, the controlled comparison, and verified playback. |
| 1:15–2:15 | Slide 3 | Explain `g + h`, H0–H3, the maximum of lower bounds, and 120 states with three repetitions. |
| 2:15–3:30 | Slide 4 | Report coverage 41/65/86/87, the two-phase reference's 120 solves, and the shared-state comparison. |
| 3:30–4:40 | Live application or recording excerpt | Generate the default six-turn scramble with seed 560, solve with H3, play the verified solution, then step through the recorded search trace. |
| 4:40–5:00 | Conclusion | Orientation tables provide most of the coverage gain; none of the custom methods solves a length-12 state in all three runs. |

Start the application and load the recording before presenting. Use a short recording excerpt if the live demo is unavailable. The rehearsal guide does not imply that the full recording fits in the demo slot.

The slide's **148×** value is the median H0/H3 expansion ratio on **41 shared successes**. The paper's **4.3×** value compares H1/H3 on **65 shared successes**; these are different comparisons. H2 and H3 combine their component bounds by taking a maximum, not by summing them. The two-phase reference is verified but is not guaranteed shortest. Methods and third-party code are credited in the [paper](../paper/Paper.pdf) and [credits](../THIRD_PARTY.md).
