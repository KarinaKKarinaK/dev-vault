# Rules of Machine Learning, compressed

Credit: Martin Zinkevich, [Rules of Machine Learning: Best Practices for ML
Engineering](https://developers.google.com/machine-learning/guides/rules-of-ml), Google.
This is a compressed version of his 43 rules, from a summary card shared online; the
rules and the examples are his.

## Launch before you learn

- Launch without ML if a heuristic gets you there. ML needs data you don't have yet.
- Build metrics before the model. Log anything you might want to slice later.
- Replace a heuristic with ML once the heuristic gets complicated, not before.
- Act like the great engineer you are, not the ML expert you aren't.

## Your first model is an infra test

- Keep model #1 simple. Most of the early work is getting the pipelines right.
- Test the infrastructure apart from the model: known data in, check what comes out.
- Google Play had a table stale for 6 months. Refreshing it alone gave +2% installs.
- Know how fast your model rots: a day stale, a week stale, a quarter stale.

## Pick a boring objective

- Don't overthink the objective. Early on, every metric moves up together.
- Choose something simple, observable and attributable: did the user click.
- Keep spam filtering and quality ranking in separate layers, not one model.

## Features beat algorithms

- Most gains come from great features, not great learning algorithms.
- Start with directly observed signals (clicks, installs) before learned embeddings.
- Turn old heuristics into features instead of throwing them away.
- Give every feature column an owner. Delete the ones nobody uses.

## Kill training/serving skew

- Log the features you computed at serving time and train on those logs.
- Share code between the training and serving pipelines wherever you can.
- Tables you join can change between training and serving. Snapshot them.
- Train on data up to Jan 5, test on Jan 6 onward. Time leaks hide in random splits.

## Don't trust offline wins

- Measure the delta between the new model and production before you launch.
- Usefulness beats predictive power. Better log loss that ranks worse is a loss.
- You are not a typical user. Use raters or live experiments, not your own feed.
- Identical short-term metrics can hide very different long-term behavior.

## Ranking has its own traps

- Position creates feedback loops. Train with positional features, serve without them.
- Importance-weight sampled data instead of arbitrarily dropping it.
- Diversity and relevance correlate with popularity less than you'd expect.
- Your friends carry across products. Your interests mostly don't.

## When you plateau

- Look for qualitatively new sources of signal, not tweaks to the signals you have.
- If the objective and launch decisions disagree, new features won't fix it.
- Launch decisions proxy long-term goals, so they stay a judgment call.
- Keep ensembles simple: a model is either an input or a base model, never both.
