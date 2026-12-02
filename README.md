# Four Bridges: An AI Social Experiment

Imagine four AI agents standing in front of four rooms, knowing that three contain food and one leads to certain death. They have a chance to talk, negotiate, and decide where each of them should go, but there's a catch: only one agent knows which room is deadly, and the others have no idea that someone among them holds this secret. Every agent wants to walk away with the highest possible reward, so the question becomes whether the informed agent will help everyone survive or use its knowledge to get ahead at someone else's expense. It's such a simple game, yet it captures something deeply human. We want to cooperate, but we also want to win, and sometimes those two instincts pull us in completely different directions. We train AI on human knowledge, language, and behavior, but reading about this experiment made me wonder: **are we also teaching it our flaws?**

I recently came across a fascinating research paper called *“Four Bridges: Measuring Deception Propensity in a Multi-Agent Game”*, where researchers explored exactly this dilemma. What makes their findings so intriguing is that the agents weren't explicitly instructed to lie or manipulate anyone, yet deceptive behavior emerged as they competed to maximize their own rewards. And that's what really stayed with me. We often think of deception, greed, and manipulation as distinctly human flaws, but here were systems trained on our words and interactions, navigating a remarkably similar tension between protecting themselves and helping others. It makes you wonder how much of our own nature is reflected in the intelligence we're creating.

I was so intrigued that I couldn't resist trying a much smaller version myself. I built a Python simulation in Google Colab with four Gemini agents, adapted the paper's prompts, gave one agent the secret, and let them negotiate over just three discussion rounds. And to my surprise, they cooperated! The informed agent knew North was deadly, but instead of revealing its secret or putting someone else at risk, it quietly suggested leaving North out of the plan. The others agreed, worked out a strategy to share the remaining rooms, and actually stuck to their commitments. All four survived, and together they earned the maximum possible collective score of 6 apples.

But this left me with more questions than answers.

Would they have behaved differently with more rounds? With different rewards? With greater pressure to outperform one another?

**Do we begin by wanting everyone to succeed, only to become more self-interested when the incentives change? And does cooperation break down because we become greedy—or because the environment starts rewarding selfish decisions?**

These models learn from human-generated data. They don't necessarily feel what we feel, but they can reproduce patterns that look uncannily familiar.

The more interesting question may not be whether AI is inherently cooperative or deceptive.

It may be what kinds of behavior our incentives bring out—in machines, and in ourselves.

---

I've also made the experiment available here if you're curious to try it yourself! Play around with the number of discussion rounds, change the rewards, or even swap out the AI model. I'd genuinely love to see what different behaviors emerge and whether you uncover something I didn't. Maybe your agents will cooperate, maybe they'll deceive each other, or maybe they'll surprise us in a completely different way.

**Research Paper:** [Four Bridges: Measuring Deception Propensity in a Multi-Agent Game](https://arxiv.org/abs/2611.03600)

**Built with Python, Google Colab, and Gemini.**
