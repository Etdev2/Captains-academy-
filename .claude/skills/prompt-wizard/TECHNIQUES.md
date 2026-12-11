# Techniques

Read this when a prompt has a problem that clear instructions alone will not fix. Pick by the problem, and add a technique only when you can name the failure it prevents.

The list comes from "A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications" (Sahoo et al., arXiv 2402.07927, v2, March 2025).

| Problem | Technique | What to write in the prompt |
|---|---|---|
| Format, style, or judgment is easier to show than describe | Few-shot | Two to five varied, high-quality examples, including a case the model is likely to get wrong. Models copy flaws and patterns in examples, so check each one. If I gave you none, write samples and ask me to check them. If they must show my own voice or past decisions, put `[FILL IN: two or three real examples]` instead |
| The model keeps making the same reasoning mistake | Contrastive chain-of-thought | A right and a wrong worked example, with the reason the wrong one fails |
| The answer takes several steps of reasoning | Chain-of-thought | Ask it to reason through the steps before answering, or show a worked example with its reasoning. Skip this for models with built-in reasoning |
| Step-by-step reasoning is too long or slow | Chain of Draft | Limit each reasoning step to a few words. Skip this for models with built-in reasoning |
| There are several possible approaches and the first may be poor | Tree-of-Thoughts | Generate several options, judge them against stated criteria, develop the best. The full method explores and backtracks through partial solutions, which takes many model calls |
| Details distract from the underlying principle | Step-Back | State the general principle first, then apply it |
| The user's input will be vague | Rephrase and Respond | Restate and expand the question, then answer it |
| The input is full of irrelevant material | System 2 Attention | Extract the relevant parts first, then answer from those only. Strongest as two separate chats, with only the extract in the second |
| The input is long and chaotic | Thread of Thought | Go through it in sections, summarizing each, then combine |
| Writing or code quality matters more than speed | Self-Refine | Draft, critique against named criteria, revise, and stop at a set point. For code, have it run tests if it can, since self-critique misses errors |
| Made-up facts would do harm | Chain-of-Verification | Draft, write questions that check each claim, answer them independently, correct the draft. Strongest with search or trusted sources, or with the questions answered in a new chat that can't see the draft |
| Answers must come from sources, whether pasted in or found by search (retrieval-augmented generation) | Chain-of-Note | Note what each source says and whether it is relevant and reliable, answer from those that are, say "unknown" when they don't cover it |
| The model has tools and must find things out | ReAct | Say when to use each tool, to update the plan after each result, and when to stop. Current agents already run the loop, so leave out scripted "Thought / Action" formats |
| The task involves real arithmetic or data | Program of Thoughts | Write and run code for the calculation. Needs a code tool |
| The task is analyzing a table | Chain-of-Table | Transform the table one operation at a time, each on the result of the last, then answer. The full method runs each operation as code, so use a code tool when there is one |
| A list must be screened against requirements | Layer-of-Thoughts | Filter by the must-haves first, then rank what is left by the preferences, then check the finalists against the original request |
| The task has many interlocking if-then rules | Code Prompting | Write fixed rules as code, such as Python if statements, or have the model rewrite incoming rules as code. Then have it trace the code. It doesn't need to run it |
| The output is code with complex logic | Structured chain-of-thought | Plan the sequences, branches, and loops before coding |

These methods need the prompt to be run more than once, so offer them as advice alongside it:

- **Self-Consistency.** When a reasoning task ends in a short answer, such as a number or a category, run it several times in new chats so the reasoning varies, and take the most common answer.
- **APE.** When a prompt will be reused heavily and I have test cases, write several versions, score each on the cases, and keep the best. Hold a few cases back to check the winner.
- **OPRO.** Continue from there by using the earlier versions and their scores to write better ones, for a set number of rounds.

Two cautions:

- The survey's results come mostly from older models. Models with built-in reasoning often gain little from techniques that script step-by-step reasoning.
- Describe techniques to me in plain words. I care about what they do, so the name is optional.

