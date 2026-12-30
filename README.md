# Math Expert

A browser-based, rule-based math study chatbot for Integrated Mathematics 1, 2 and 3 (IM1, IM2, IM3). It is a single static HTML file with no backend, build step or API key.

It is **not** a generative AI model. It matches messages against prewritten lessons using keywords and regular expressions.

## Features

- Lessons by section: 69 (IM1), 74 (IM2) and 58 (IM3)
- "Why" explanations and practice questions
- Chapter practice tests and course finals with randomized numeric questions
- Arithmetic, equation solving, factoring and basic calculus
- Canvas graphing of functions and circles
- Limited typo tolerance (Levenshtein edit distance on topic words)

## Running

Open `index.html` in a modern browser. An internet connection is needed to load the math libraries from jsDelivr:

| Library | Version | Used for |
|---|---|---|
| [math.js](https://mathjs.org/) | 11.8.0 | evaluation, simplification, graph functions |
| [nerdamer](https://nerdamer.com/) | 1.1.13 | solving, factoring, expanding, derivatives, integrals |

For CodeHS, paste the file into your project's `index.html`.

## Commands

| Input | Result |
|---|---|
| `IM1`, `IM2`, `IM3` | switch course (default: IM1) |
| `3.3` | open a section |
| `next`, `why`, `answer` | continue, explain, check the practice question |
| `chapter 3`, `topics` | list sections |
| `practice test chapter 3`, `final` | generate a test |
| `answers` | show the test key |
| `solve x^2 - 9 = 0` | solve an equation |
| `factor x^2 - 9`, `expand (x+1)^2` | algebra |
| `derivative of x^3`, `integrate 2x` | calculus |
| `graph y = x^2, y = 2x` | plot up to three functions |
| `graph circle 1 2 3` | circle with center (1, 2), radius 3 |

## Architecture

Everything is in `index.html`.

- **Data:** `book` and `guided` (IM1), `m2` and `m3` (IM2, IM3). `m1` adapts the IM1 data to the same lesson format.
- **Routing:** `getReply()` detects the course, then `m2Reply()` handles lessons and tests for all three courses. Unhandled input falls through to the earlier handlers and `mathReply()`.
- **Tests:** `G` holds question generators, `testPlan` maps them to chapters and `makeTest()` assembles a test.
- **Graphing:** `drawGraph()` renders to a 300×300 canvas over x, y ∈ [−10, 10].

To add a question type, add a function to `G` that returns `[question, answer]`, then list its name in `testPlan`.

## Limitations

- Cannot interpret word problems or arbitrary questions.
- Lessons are brief summaries and do not cover every textbook subtopic.
- Tests are not auto-graded, and some bank questions repeat.
- No inequality shading, scatter plots, geometry diagrams or vertical lines.
- Nothing is saved between page loads.
- Some older handlers are now partly unused and could be refactored.

## Testing

There is no automated test suite in the repository. Lesson routing and test generation were spot-checked in Node with the browser and math libraries stubbed or absent. Browser rendering, graphing and symbolic math have not been verified.

## Disclaimer

Independent study project. Not affiliated with or endorsed by Big Ideas Learning. Verify important answers.
