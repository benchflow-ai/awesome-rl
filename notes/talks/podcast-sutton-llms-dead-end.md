# Notes — "Richard Sutton – Father of RL thinks LLMs are a dead end"
**Speaker/Guest:** Richard Sutton (University of Alberta, Keen Technologies; 2024 Turing Award), with Dwarkesh Patel · **Venue:** Dwarkesh Podcast, 2025-09-26 · **Type:** podcast · **URL:** https://www.dwarkesh.com/p/richard-sutton (video: https://www.youtube.com/watch?v=21EYKqUsPfg)

Transcript used: the full transcript published on the episode page (speaker turns carry `hh:mm:ss` timestamps).

## Summary
A 66-minute argument between the field's founding RL theorist and an interviewer who represents the "RL on top of a pretrained LLM" consensus. Sutton's position: intelligence is the ability to achieve goals from a stream of sensation, action and reward; LLMs learn "what a person would say", have no goal and no ground truth, and so cannot serve as a prior for experiential learning. He rejects the claim that IMO-gold math RL generalises to the empirical world, says gradient descent gives no pressure toward good generalisation (catastrophic interference is the evidence), and lays out his alternative: a continual learner with four parts (policy, TD-learned value function, state representation, transition model) that learns mostly from sensation, with reward as "a small, crucial part". The useful tension for LLM-RL practitioners is between his TD-learning answer to sparse, decade-long rewards and today's outcome-reward RLVR, which uses no value function at all.

## Key points
- **Mimicry versus world models.** LLMs "have the ability to predict what a person would say. They don't have the ability to predict what will happen", and are not surprised or updated by what follows their actions [00:01:38].
- **No goal, no ground truth.** Next-token prediction is not a goal because "it doesn't change the world"; without a definition of the right thing to say there is no truth for a prior to approximate, while in RL the right action is the one that gets reward [00:03:12, 00:07:29].
- **Math RL is a special case.** Proof search is closer to "standard planning" with a given goal; learning the consequences of actions in the empirical world is a different problem [00:08:27].
- **Bitter Lesson applied to LLMs.** LLMs scale with compute but also load in human knowledge; historically the human-knowledge-first approach gets "their lunch eaten by the methods that are truly scalable" [00:09:41, 00:11:58].
- **No imitation in animal learning.** He argues supervised learning "is not something that happens in nature"; the basic processes are prediction and trial-and-error control [00:16:20].
- **TD learning for sparse, long-horizon rewards.** A value function predicts the long-term outcome; an increase in that prediction "immediately reinforces the move" (chess piece capture, startup milestones) [00:27:43].
- **The big-world hypothesis.** Agents become useful on the job because the world is too big to anticipate; continual learning puts that knowledge "into the weights", not a context window [00:29:27, 00:31:04].
- **Reward is a small part of the signal.** "We don't just learn from the reward. We learn from all the data"; the transition model is learned from all sensation [00:31:41, 00:32:06].
- **Generalisation is unsolved.** "Gradient descent will not make you generalize well"; good generalisation in today's systems is sculpted by researchers, and catastrophic interference is "exactly bad generalization" [00:36:42].
- **AlphaGo did not use TD; AlphaZero did.** He places AlphaGo as a scaled-up TD-Gammon plus search [00:44:28].

## Verified quotes
- "Reinforcement learning is about understanding your world, whereas large language models are about mimicking people, doing what people say you should do." — [00:00:33]
- "They have the ability to predict what a person would say. They don't have the ability to predict what will happen." — [00:01:38]
- "In reinforcement learning, there is a right thing to say, a right thing to do, because the right thing to do is the thing that gets you reward." — [00:03:12]
- "Then that increase in your belief immediately reinforces the move that led to taking the piece." — [00:27:43]
- "We don't just learn from the reward. We learn from all the data." — [00:31:41]
- "Gradient descent will not make you generalize well." — [00:36:42]
- "AlphaGo actually didn't use TD learning. It waited to see the final outcomes. But AlphaZero used TD." — [00:44:28]

## Why it matters for RL practitioners
Listen to it as the strongest dissent from the paradigm this list documents, and as a pointer to what LLM RL still lacks: value functions that give dense credit along long trajectories, learning during deployment, and a world model trained on consequences, not on human text. His claims are not empirical here (no experiments are discussed), and practitioners will dispute the "no prior" argument, since RLVR works precisely because the pretrained model gets some answers right. Pair it with Karpathy's episode (which responds to it directly), Dwarkesh's follow-up essay "Some thoughts on the Sutton interview", and Ilya Sutskever's episode on value functions.

## Themes
1 (why RL, the dissent) · 2 (value functions, TD vs outcome reward) · 4a (long-horizon credit assignment) · 5 (experience and environments)
