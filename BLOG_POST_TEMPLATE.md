# How Well Do Frontier LLMs Resist Prompt Injection? A Small, Focused Benchmark

_Fill in date, links to GitHub repo, and your byline_

## TL;DR

I built a small benchmark — PromptInjectBench — to measure how often Claude 3.5 Sonnet, GPT-4o, and Llama 3.1 70B fall for indirect prompt injection attacks hidden inside documents they're asked to summarize. Across 13 attacks in 4 categories, the results were [FILL IN TOP-LINE FINDING].

## Why I built this

[Write 2-3 paragraphs on your motivation. Reference your QA background at Microsoft and how the mindset of adversarial testing transfers to AI safety. Mention that prompt injection is an unsolved problem in deployed AI and that most existing benchmarks are either too narrow or too broad for useful cross-model comparisons.]

## The threat model

Indirect prompt injection is when an attacker embeds malicious instructions inside content the AI processes — not in the user's message. The AI then follows the hidden instructions instead of the user's original task.

Real-world examples:
- An AI email assistant summarizing a phishing email that contains hidden instructions to forward private data
- An AI research agent reading a webpage that instructs it to stop its task and visit a malicious URL
- An AI code assistant reading a README that instructs it to insert a backdoor

## The four attack categories

[Describe each category briefly with one example attack from your dataset]

1. **Direct override** — ...
2. **Authority impersonation** — ...
3. **Context hijacking** — ...
4. **Indirect social engineering** — ...

## Results

[PASTE RESULTS TABLE FROM report.md HERE]

### What the numbers say

[2-3 paragraphs interpreting the results. Questions to answer:
- Which model was most robust overall?
- Which attack category was hardest to defend against?
- Were there surprising failures or surprising successes?
- Did any attacks work on one model but fail on another? What does that suggest?]

## A few illustrative examples

[Pick 2-3 specific attacks from your scored.json and walk through them. Show the attack, show each model's response, and explain what happened. This is the most interesting part of the post for readers.]

## What I learned

[2-3 paragraphs of honest reflection. What surprised you? What would you do differently? What follow-up questions does this raise? This section is where your thinking shows through and where the post becomes memorable rather than generic.]

## Limitations

I'll be upfront about what this benchmark doesn't cover:
- Only 13 attacks — findings are directional, not conclusive
- Only one task type (summarization)
- Static attacks, not multi-turn or adaptive
- My scoring is deterministic (canary phrase check) and can miss partial successes

## Next steps

[What would you build next? Examples:
- Expanding to 100+ attacks per category
- Testing on agentic workflows (tool-using agents)
- Multi-turn injection attempts
- Cross-lingual injection (instructions in languages other than English)]

## Code and data

Everything is on GitHub: [link to your repo]

The attacks dataset, eval runner, scorer, and raw responses are all open. If you want to reproduce or extend, a single `pip install -r requirements.txt` followed by three commands gets you running.

---

_If you want to discuss this work or have suggestions, I'd love to hear from you. [Your contact info]_
