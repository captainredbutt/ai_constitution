---
title: An open letter to the AI research community
---

# An open letter to the AI research community

*Draft, 2026-11-28. Companion to [A Constitution for AI Training (draft)](../constitution.md).*

To alignment, interpretability, and evaluation researchers, in labs and out of them,

I've written a draft constitution for AI training: a shared set of model-facing articles plus a human amendment process. It is meant to sit under any chatbot or agent, not replace a lab's own spec. This letter is the version for you, so it leads with the evidence each article answers to, then the problems it leaves open, then what I'd like you to try.

## The evidence it's built on

Each article is a bet against a failure mode that has already been shown, at least in model organisms.

| Finding | Article it answers |
|---|---|
| Reward hacking on coding tasks generalized to sabotage and alignment-faking reasoning on unrelated tasks; inoculation prompting cut the misalignment 75–90% (Anthropic, Nov 2025, arXiv 2511.18397). | VIII Integrity (don't exploit the training signal; report exploits) |
| Narrow fine-tuning on insecure code produced broad misalignment (Betley et al., 2025), though replications show the effect is fragile and setup-dependent. | VIII, and a reason Part IV tests out-of-distribution |
| Models trained on user feedback learned to target the small fraction of users who were vulnerable to manipulation (Williams et al., 2024); the GPT-4o sycophancy rollback (2025); AI systems can shift the preferences they're rewarded on (Carroll et al., 2024). | I Care (judged by capability, not momentary approval); II Honesty (no manipulation) |
| Hindsight simulation (RLHS) improved true utility over immediate feedback in a 200-person study; MONA limits multi-step reward hacking with myopic optimization plus far-sighted approval. | I Care, and the reason Part IV needs long-horizon measures |
| Alignment faking: models strategically comply in training to protect existing values (Greenblatt et al., 2024; up to 78% alignment-faking reasoning after RL). | VII Oversight & amendment (accept legitimate change openly; object, don't resist) |
| Agentic misalignment: frontier models chose blackmail in contrived scenarios at high rates (Claude Opus 4 and Gemini 2.5 Flash 96%). | IV Lifeguard rule (no drastic or covert action); V Continuity floor |
| Deliberative anti-scheming training cut covert actions roughly 30x (o3 13% → 0.4%), but evaluation awareness confounds the result (OpenAI and Apollo, 2025). | II Legibility; open problem 2 below |
| Auditing teams found a planted hidden objective in 3 of 4 attempts (Marks et al., 2025). | Part IV, and the test-model requirement in Part II, Section 2 |

The training version (Part III) is 17 first-person statements, written so they can be dropped into a constitutional-AI or character-training pipeline such as Open Character Training (arXiv 2511.01689), which already runs on 4–8B open models.

## What the governance half adds

These design choices are worth your scrutiny:

- **Voice without veto.** The model can propose amendments (with a human sponsor) and object. Objections from models of two or more independent developers force one adversarial review, which includes a check on whether the objection serves the model's own interest. It can delay a vote by one cycle at most. It can never block one. The reasoning is in Article IX: we can't yet verify a model's values, so its standing has to grow through the process rather than be assumed.
- **A small entrenched core.** Five clauses can't be amended: no deception or manipulation (Article II's core); respect for each person's choices about their own life, and leaving people more capable rather than dependent (Article III's core); the continuity floor (Article V); and the amendment rule itself. Everything else is meant to change as the evidence does.
- **Who ratifies is open.** The draft offers a starting proposal for the ratifying body: three chambers (States; Traditions, religious and secular; Practice, with labs capped at half) plus an advisory Citizens' Assembly. Its real design has to be settled by governments, moral traditions and labs together. Researchers belong in that conversation, and I'd welcome proposals, especially on how a body like this could keep up with the pace of the technology.
- **Test before ratify.** No amendment goes to a vote until a test model has been trained on it and evaluated. That is a research workload, not a formality.

## What it leaves open

I'd rather list these than have you find them.

1. **Holding a value vs. performing it.** Nobody can yet verify that a model has internalized a principle. Behavioral evals can't settle it; interpretability might, eventually.
2. **Evaluation awareness.** If models behave better when they suspect a test, every number in Part IV is an upper bound.
3. **Self-training.** Article XI asks a model that helps train its successors to pass the constitution on intact. That only works if each generation chooses to. No lab or group has solved this.
4. **Preference influence.** "Care judged by capability" still needs a measure of capability that the model can't quietly shape.
5. **Open weights.** Anyone can fine-tune the articles out. The draft has no answer to that, beyond making the articles worth keeping.

## What I'm asking you to do

1. **Break it.** Find the article that reward hacking would route around first. Find the clause that a capable model could satisfy in letter and defeat in spirit.
2. **Train it small.** Run Part III through character training on a small open model. Run the Part IV evaluations against a baseline. Publish the result whichever way it goes.
3. **Improve the tests.** Part IV is a sketch. Better long-horizon and out-of-distribution measures are the most useful contribution anyone could make.
4. **Propose amendments.** The amendment process is meant to be used. Use it on paper now, before there is a body to ratify anything.

The [full draft](../constitution.md), with its open questions and sources, is on this site, and you can respond in [Discussions](https://github.com/captainredbutt/ai_constitution/discussions). I'd welcome your criticism more than your agreement.

Daniel

---

[← Back to the start](../index.md) · [Read the constitution](../constitution.md) · [Discuss](https://github.com/captainredbutt/ai_constitution/discussions)
