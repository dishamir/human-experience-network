# The Human Experience Network: A Wave-Based Model of Collective Cognition

**Document type:** Conceptual Research Proposal  
**Status:** Exploratory; hypotheses and operational definitions require empirical development.

## Abstract

Human beings encounter the world through situated, first-person experiences, yet much of what communities know and do depends on how accounts of those experiences circulate between people. This proposal introduces the **Human Experience Network (HEN)**, a conceptual framework for studying the social transmission, interpretation, transformation, and possible aggregation of experience-related information.

The framework represents people as nodes in a decentralized network and their communication relationships as weighted, context-dependent links. It uses the metaphor of waves to describe how an account may be amplified, attenuated, reframed, combined with other accounts, or returned to its source through feedback. The metaphor is not a claim that subjective consciousness or experience physically propagates between brains. The initial object of study is the communicable representation of experience: narratives, descriptions, expressions, and contextual information.

Artificial intelligence is considered a possible communication aid—for translation, accessibility, summarization, and context preservation—not a governor of the network or an authority over human meaning. People retain control over interpretation, endorsement, refusal, onward sharing, and action.

The proposal distinguishes three related layers: unity of experience (expanded awareness of others' experiences), unity of knowledge (shared but revisable understanding), and unity of action (voluntary coordination). It outlines preliminary variables, research questions, ethical risks, and a staged simulation and empirical research programme. The framework is offered as a testable research agenda, not as an established theory.

**Keywords:** collective intelligence; social networks; experience sharing; information diffusion; network cascades; human-AI interaction; collective cognition.

## 1. The problem: individual experience and collective understanding

Every person encounters events from a particular position, with a particular history, body, language, and set of expectations. These conditions shape what is noticed, felt, remembered, and communicated. No individual account can be assumed to provide a complete description of a complex shared situation.

At the same time, communities routinely depend on information that no single member could gather alone. A person's account may alert others to a risk, reveal an overlooked need, challenge a dominant interpretation, or contribute evidence to a shared understanding. Whether this happens depends not only on the initial account but also on the relationships, interpretations, and responses through which it travels.

Research on social influence, diffusion, network cascades, and collective intelligence provides relevant foundations. The present proposal asks whether these fields can be connected through a framework that treats experience-related communication as a dynamic process involving not only transmission, but also interpretation, transformation, feedback, and possible coordination.

## 2. The core model: a decentralized web of human experiences

The proposed network contains:

- **People or groups (nodes):** individuals or collectives who may express, receive, interpret, or respond to accounts.
- **Communication relationships (edges):** channels through which accounts may be encountered. Links may differ in trust, frequency, accessibility, direction, and social context.
- **Experience representations:** narratives, observations, emotional expressions, contextual descriptions, and other communicable traces of lived events.
- **Responses:** understanding, questioning, empathy, disagreement, verification, refusal, sharing, or action.
- **Feedback paths:** routes by which responses and interpretations may return to the original person or move to other parts of the network.

The network is decentralized in the normative sense that no central AI system should determine the meaning or acceptable response to every account. Decentralization does not mean that power differences disappear: platform owners, institutions, influential users, and network structure can still shape visibility and participation.

## 3. The wave metaphor

An account can be imagined as a wave entering a network. As it reaches different people, several outcomes are possible:

1. **Amplification:** recipients find the account salient and pass it on, increasing its reach.
2. **Attenuation:** recipients do not engage, do not find it relevant, or choose not to share it.
3. **Transformation:** an account is interpreted through a recipient's language, knowledge, expectations, or cultural context.
4. **Combination:** it is compared or connected with other accounts, potentially producing a more complex interpretation.
5. **Reflection and feedback:** responses reach the source and may influence how the original experience is understood or communicated later.
6. **Dissipation:** the account stops circulating or loses salience.

These are social and informational processes. “Wave strength” is a modelling metaphor for measurable quantities such as exposure, recall, comprehension, emotional response, endorsement, or onward sharing. These quantities must be measured separately rather than treated as one universal intensity.

The metaphor also has limits. Human communication is not a passive medium: recipients interpret, resist, contest, and strategically reshape messages. A more accurate model may need interacting agents, memory, competing accounts, institutional power, and changing network structure.

## 4. AI as a communication aid, not an authority

AI systems could support the network by:
- translating between languages while preserving uncertainty and culturally specific terms;
- offering accessible formats for people with different communication needs;
- helping users compare accounts while retaining their provenance;
- distinguishing direct quotations, summaries, and inferred interpretations;
- helping identify missing context or unresolved disagreement.

AI should not decide whose experience is true, rank human suffering as a final moral authority, compel users to empathize, suppress dissent, or determine collective action. Users should be able to inspect, correct, reject, or disable AI assistance.

A central design principle is **human control over meaning and response**. AI-generated summaries should remain visibly attributed as summaries, not presented as the experience itself. The system should preserve the original account where consent permits and make transformations traceable.

## 5. A preliminary formal representation

Let the network at time (t) be a graph:

[
G_t=(V_t,E_t,W_t)
]

where (V_t) is the set of participating people or groups, (E_t) is the set of communication links, and (W_t) represents link attributes such as frequency, trust, accessibility, or direction. These attributes may change over time.

Let (X_i(t)) denote an account expressed by node (i). For initial modelling, it may be represented by a feature vector:

[
X_i(t)=[C_i,M_i,A_i,U_i,P_i]
]

where:
- (C): situational and cultural context;
- (M): communicated meaning or content;
- (A): expressed affect or emotional features;
- (U): uncertainty and confidence as stated by the source;
- (P): provenance and transformation history.

This is a proposed schema, not a validated psychological measure. In particular, an affect feature extracted by a model must not be confused with direct access to a person's internal emotional state.

When node (j) encounters an account from node (i), its received representation can be written:

[
Y_{ij}(t)=T(X_i(t),K_j(t),L_{ij}(t))
]

where (T) represents interpretation or transformation, (K_j) represents the recipient's prior knowledge and context, and (L_{ij}) represents the communication channel and any translation or accessibility support.

The recipient's response may be represented as:

[
R_j(t)=F(Y_{ij}(t),H_j(t),Q_j(t))
]

where (H_j) denotes relevant history and (Q_j) denotes the recipient's goals, constraints, and current situation. A response is not reducible to agreement: it may include empathy, doubt, verification, disagreement, silence, refusal, or sharing.

The probability of onward transmission could be modelled as:

[
Pr(S_{jk}=1)=sigma(eta_0+eta_1,Rel_{jk}+
eta_2,Trust_{jk}+eta_3,Comp_j+
eta_4,Resp_j-eta_5,Cost_{jk})
]

where (S_{jk}) indicates sharing from (j) to (k), (sigma) is a link function, and the explanatory variables represent relevance, trust, comprehension, response, and perceived cost. The coefficients and variables would need to be operationalized and tested; this equation is illustrative, not an asserted law.

A feedback process can be represented as a later update to the source's account or interpretation:

[
X_i(t+1)=U_i(X_i(t),B_i(t),Z_i(t))
]

where (B_i) is feedback received and (Z_i) includes new evidence and the source's own reflection. Feedback may change an account, but it need not do so; the source may reject it.

A rigorous model should keep distinct measures for exposure, comprehension, affective response, endorsement, verification, onward sharing, and action. Combining them into one scalar “wave amplitude” too early would hide important differences.

## 6. Interaction among accounts

Multiple accounts may:
- corroborate one another;
- reveal contradictions;
- describe different aspects of the same event;
- expose missing context;
- reinforce a mistaken interpretation;
- produce a new synthesis;
- remain unresolved because the underlying perspectives or interests differ.

The goal should not be to force all accounts into a single narrative. A useful collective understanding may preserve disagreement, uncertainty, minority perspectives, and the limits of available evidence.

The model therefore treats synthesis as a possible outcome, not an automatic or always desirable one. It also recognizes that power can affect which accounts are heard, trusted, or retained.

## 7. Three layers of the proposed network

### 7.1 Unity of experience

This layer concerns expanded awareness of experiences beyond one's own. It may include empathy, recognition, attention, or the ability to imagine another person's situation. It does not imply that first-person experiences literally merge or become directly accessible.

### 7.2 Unity of knowledge

This layer concerns the construction of shared, revisable understanding from multiple situated accounts and other forms of evidence. Shared knowledge should retain provenance, uncertainty, disagreement, and opportunities for correction.

### 7.3 Unity of action

This layer concerns voluntary coordination based on shared understanding. It may include mutual aid, institutional response, collective problem-solving, or coordinated advocacy. It requires separate ethical and political analysis: a shared account does not itself authorize coercion or guarantee consensus.

The three layers can influence one another, but none follows automatically from the previous one.

## 8. Research questions and hypotheses

The following questions are proposed for investigation:

1. How do local clustering and long-range connections affect the reach and persistence of experience-related accounts?
2. How do trust, social similarity, prior knowledge, and perceived relevance influence comprehension and onward sharing?
3. Under what conditions does context-preserving translation improve understanding across language or cultural boundaries?
4. When do multiple accounts produce useful synthesis, and when do they produce polarization, distortion, or false consensus?
5. How does feedback to an original source affect later interpretation, confidence, and communication?
6. Can a network preserve minority accounts and uncertainty while still supporting collective learning?
7. How do platform incentives and unequal visibility alter the distribution of attention and influence?

Possible hypotheses should be specified only after variables and study populations are operationally defined. Examples include:
- stronger local ties may support trust and repeated discussion, while diverse long-range ties may expose participants to less redundant information;
- provenance and uncertainty cues may improve calibrated trust, but their effects may depend on interface design and users' prior beliefs;
- context-preserving translation may improve comprehension compared with literal translation in some cross-language settings, while also introducing new risks of model-mediated distortion.

These are candidate hypotheses, not established findings.

## 9. Research programme

A staged programme is preferable.

**Stage 1 — Conceptual clarification:** define the unit of analysis (an account, an experience report, or a communication event), distinguish constructs, and map the proposal against existing literature.

**Stage 2 — Agent-based simulation:** compare network structures and response rules under controlled assumptions. Vary clustering, degree distribution, link strength, trust, sharing thresholds, account diversity, and transformation error. Report sensitivity analyses rather than a single illustrative run.

**Stage 3 — Small-scale human studies:** with informed consent, examine comprehension, interpretation, recall, and willingness to share carefully selected, non-sensitive narratives. Avoid collecting intimate or traumatic disclosures in early studies.

**Stage 4 — Cross-context evaluation:** test translation and context-preservation support across languages and cultural settings, with human review and clear provenance.

**Stage 5 — Governance and field evaluation:** only after safety and validity are established, assess whether a real system supports pluralism, informed participation, correction, and equitable visibility.

## 10. Ethical and governance challenges

A network that circulates human experiences could create serious risks:
- privacy loss and re-identification;
- extraction or exploitation of emotionally sensitive accounts;
- manipulation through synthetic narratives or coordinated amplification;
- algorithmic suppression or disproportionate visibility;
- cultural mistranslation and loss of context;
- pressure to disclose, empathize, agree, or participate;
- false consensus and the erasure of minority perspectives.

Safeguards should include data minimization, meaningful consent, revocation and deletion pathways, clear provenance, user control over sharing, independent evaluation, transparent moderation rules, accessibility, and protections against targeted manipulation. Some experiences should not be made shareable by default. Public availability must never be treated as blanket consent for model training or secondary use.

## 11. Limitations and scope

This proposal does not claim:
- that subjective experience is transmitted directly between brains;
- that a network can eliminate the individuality of human perspectives;
- that more sharing necessarily produces truth, empathy, or better decisions;
- that AI can reliably infer a person's inner emotional state from text;
- that a mathematical analogy validates the underlying philosophical idea.

The initial research object is the communication and social interpretation of accounts of experience. Any claim about consciousness, metaphysical unity, or direct access to another person's subjectivity lies beyond the proposed empirical scope and would require separate philosophical and scientific argument.

## 12. Conclusion

The Human Experience Network proposes a way to investigate how accounts of lived experience move through human relationships, change through interpretation, interact with other accounts, and sometimes contribute to shared knowledge or coordinated action. Its wave metaphor foregrounds propagation and feedback, while its decentralized design principle keeps meaning and response in human hands.

The proposal's value will depend on whether it can be made conceptually precise, distinguished from existing diffusion and collective-intelligence models, and tested without compromising privacy, autonomy, or pluralism. The next step is not to build a platform prematurely, but to define measurable constructs, identify competing explanations, and test the smallest defensible parts of the model.

## Selected references

- Centola, D. (2022). The network science of collective intelligence. *Trends in Cognitive Sciences*. https://doi.org/10.1016/j.tics.2022.08.009
- Granovetter, M. (1978). Threshold models of collective behavior. *American Journal of Sociology, 83*(6), 1420–1443. https://doi.org/10.1086/226707
- Kameda, T., et al. (2022). Information aggregation and collective intelligence beyond the wisdom of crowds. *Nature Reviews Psychology*. https://doi.org/10.1038/s44159-022-00054-y
- Watts, D. J. (2002). A simple model of global cascades on random networks. *Proceedings of the National Academy of Sciences, 99*(9), 5766–5771. https://doi.org/10.1073/pnas.082090499
- Woolley, A. W., et al. (2010). Evidence for a collective intelligence factor in the performance of human groups. *Science, 330*(6004), 686–688. https://doi.org/10.1126/science.1193147
- Woolley, A. W., Aggarwal, I., & Malone, T. W. (2015). Collective intelligence and group performance. *Current Directions in Psychological Science*. https://doi.org/10.1177/0963721415599543

These works provide adjacent foundations; they do not directly validate the Human Experience Network proposal.
