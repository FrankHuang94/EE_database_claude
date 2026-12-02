# Lab 00-03 · Tools for Learning Like an Engineer

**Chapter:** [00-03](../../chapters/00-03-how-to-study-this-curriculum.md) · **Notebook:** [00-03-study-tools.ipynb](00-03-study-tools.ipynb) · **Time:** about 30 minutes

## Objective

1. Use SymPy's units module to check the dimensions of any formula automatically.
2. Compare cramming with spaced review in a simple forgetting model, and see why spacing wins.
3. Create your personal error-log file.

## Background

Chapter sections 3.4 (dimensional analysis), 3.6 (spacing) and 3.7 (error log).

**The toy forgetting model used here.** Recall decays as $R = e^{-t/S}$. A review done when recall has fallen to $R$ multiplies the stability $S$ by $1 + 3(1 - R)$. So reviewing something you still remember perfectly adds almost nothing, while a harder, successful retrieval adds a lot. This is a deliberately simple illustration of the spacing effect, not a model of any particular software.

## Procedure

1. Run all notebook cells.
2. **Part 1:** add two formulas of your own to the units checker, including one deliberately wrong one, and confirm the checker catches it.
3. **Part 2:** before running, predict recall at day 60 for each schedule: six reviews crammed into the first two days, or six reviews at days 1, 3, 7, 14, 30 and 50.
4. **Part 3:** run the cell that writes `my-error-log.md` (to your home folder by default). Keep it for the rest of the curriculum.

## Expected results

| Schedule (6 reviews each) | Recall at day 60 | Final stability |
|---|---|---|
| Crammed: days 0.25, 0.5, 0.75, 1, 1.5, 2 | 0.0158% (essentially forgotten) | 6.63 days |
| Spaced: days 1, 3, 7, 14, 30, 50 | 92.3% | 124 days |

The same six reviews, spent differently, give opposite outcomes. Crammed reviews happen while recall is still high, so each one adds little stability.

<!-- answer-key -->
| ID | Quantity | Value | Unit |
|---|---|---|---|
| Lab 00-03.1 | recall at day 60, crammed | 0.0158 | % |
| Lab 00-03.2 | recall at day 60, spaced | 92.3 | % |
| Lab 00-03.3 | final stability, crammed | 6.63 | days |
| Lab 00-03.4 | final stability, spaced | 124 | days |

## Discussion questions

1. In the model, why does a review at high recall add little? What real-world experience does that match?
2. The model ignores *failed* reviews. How would forgetting a card and relearning it change the schedule?
3. Which of your past study habits does this lab argue against?

<details><summary>Answers to the discussion questions</summary>

1. In the model, a review multiplies stability by $1 + k(1 - R)$, where $R$ is the recall at the moment of review. Reviewing while $R$ is near 1 gives a factor near 1: you rehearse something you still know, and the memory barely strengthens. It matches the familiar experience of rereading notes that feel fluent and then failing to recall them a week later. Effortful retrieval of something half-forgotten builds more lasting memory than recognition of something fresh.
2. The model has no failure: a review at $R \approx 0$ even gives the largest boost, $1 + k$. In reality a failed recall means relearning, and the memory's stability drops back toward its starting value (a *lapse*). A realistic schedule therefore reviews before recall falls too far. It shortens the interval after a failure and lengthens it after each success. That is how spaced-repetition tools work: you set a target recall, and the tool schedules each card when its predicted recall falls to that target. Keep a card that you fail repeatedly in your error log; it usually means a concept was never understood, not that it was forgotten.
3. Massed practice: cramming before an exam, rereading a chapter several times in one sitting, or working ten problems of one type in a row. All three feel productive because recall is high during the session. The lab shows that the same effort, spread over expanding intervals, leaves you remembering far more weeks later.

</details>

## Optional hardware version

None. Instead, install Anki and import [flashcards/00-orientation.csv](../../../../flashcards/00-orientation.csv) following [flashcards/README.md](../../../../flashcards/README.md).
