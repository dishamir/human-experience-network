# Simulation Plan: A Preliminary Agent-Based Study

## Status

This is a proposed experiment plan. No simulation has been run and no results are claimed.

## 1. Objective

Explore how network structure and recipient response rules affect the circulation, transformation, and feedback of accounts of experience. The simulation should test limited mechanisms, not claim to reproduce human consciousness or the full complexity of society.

## 2. Unit of simulation

Use agents as abstract participants and messages/accounts as communicable representations. Each agent may have:
- prior knowledge or belief state;
- a limited attention budget;
- relationship-specific trust values;
- an interpretation rule;
- response thresholds;
- a willingness-to-share rule;
- a memory of previously encountered accounts.

An account may carry:
- an initial set of claims or features;
- source identity represented by a pseudonymous agent ID;
- context and uncertainty metadata;
- a provenance/version history;
- a controlled transformation-error parameter.

Do not model private subjective experience as directly observable.

## 3. Network conditions to compare

At minimum:
- random network;
- small-world network;
- scale-free network;
- clustered network with a limited number of bridging links;
- optionally, a temporal network in which links appear and disappear.

Keep network size and average degree comparable where feasible so that structural effects are not confounded by simple differences in connectivity.

## 4. Mechanisms and parameters

Vary one factor at a time initially, then use factorial or sensitivity designs:
- clustering coefficient;
- average path length;
- degree distribution;
- link direction and reciprocity;
- trust and relevance;
- exposure probability;
- comprehension probability;
- probability of onward sharing;
- transformation or summarization error;
- diversity and contradiction among accounts;
- feedback probability;
- attention limits and competing information.

Parameter values should be declared as experimental assumptions, not empirical facts, unless calibrated from a suitable dataset.

## 5. Separate outcome measures

Do not collapse these into one “wave strength” measure:
- **Reach:** number or proportion of agents exposed.
- **Depth:** maximum or average path length of circulation.
- **Persistence:** duration of circulation.
- **Comprehension:** proportion meeting a defined understanding criterion.
- **Fidelity:** preservation of source claims and context.
- **Transformation:** degree and type of changes across versions.
- **Diversity:** range of distinct accounts or perspectives encountered.
- **Calibration:** alignment between confidence and accuracy, where accuracy can be defined.
- **Feedback:** rate and content of responses returning to sources.
- **Voluntary coordination:** participation in a clearly specified optional task.

Reach, comprehension, endorsement, accuracy, and action are distinct outcomes.

## 6. Baselines and comparisons

Compare:
1. no onward sharing;
2. threshold-based sharing;
3. trust- and relevance-sensitive sharing;
4. sharing with context/provenance cues;
5. sharing with translation or summary assistance that has a controllable error rate;
6. feedback enabled versus disabled.

Include null models and parameter sweeps. Repeat runs with different random seeds and report distributions, not only a representative run.

## 7. Analysis plan

- Document the model assumptions and code version.
- Run parameter sensitivity analyses.
- Test whether results persist across network families.
- Identify parameter regimes that produce cascades, fragmentation, polarization, or loss of diversity.
- Check for unintended incentives: a rule that maximizes reach may reduce fidelity or diversity.
- Report negative and null results.
- Avoid tuning parameters solely to produce an attractive wave-like visualization.

## 8. Validation and empirical grounding

Before interpreting outputs as socially meaningful:
- justify each behavioral rule using relevant literature;
- distinguish calibrated parameters from arbitrary assumptions;
- compare simulated patterns with suitable empirical observations where ethical and lawful;
- conduct robustness checks;
- invite independent replication.

A simulation demonstrates consequences of its assumptions. It does not, by itself, demonstrate that those assumptions describe real human behavior.

## 9. Ethical constraints

Do not seed the model with identifiable private stories. Synthetic accounts should be clearly labelled. Any later human-subject study requires appropriate review, informed consent, data minimization, and safeguards for sensitive material.

## 10. Possible first experiment

A modest first experiment could compare small-world and random networks with the same approximate number of agents and mean degree. Use synthetic accounts with controlled context and contradiction levels. Vary trust-sensitive sharing and context-preserving versus lossy summaries. Measure reach, fidelity, diversity, and comprehension separately.

The experiment should be preregistered or its exploratory status clearly declared. Publish code, parameter settings, and null results when possible.
