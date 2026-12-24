# Conceptual Network Architecture

## 1. Purpose

This document describes a conceptual architecture for studying the circulation of accounts of human experience. It is not a production-system specification. The architecture should first be used to clarify constructs and design simulations.

## 2. Main entities

### Human participant
A person or group that may create, receive, interpret, contest, or share an account. A participant retains control over whether to engage and what response to make.

### Experience account
A communicable representation of an event or lived experience. It may contain:
- source-authored narrative or observation;
- context supplied by the source;
- expressed uncertainty;
- consent and sharing scope;
- provenance and version history.

The account is not the underlying subjective experience itself.

### Relationship / communication edge
A potentially directed, time-varying connection between participants. Attributes may include frequency, trust, accessibility, channel, and whether the relationship is reciprocal.

### Encounter
An event in which a participant receives or views an account. Exposure does not imply comprehension.

### Interpretation
The recipient's understanding of the account, including uncertainty, questions, and possible reframing. Interpretation should not be silently substituted for the source's original account.

### Response
A recipient-selected response: acknowledge, empathize, ask, verify, disagree, reject, ignore, share, or act. These are not a single linear ladder and need not be mutually exclusive.

### Feedback
A response or interpretation that returns to the source or reaches another relevant participant.

## 3. Conceptual lifecycle

1. A participant chooses whether to create an account.
2. The participant selects its audience and sharing permissions.
3. The account becomes available through one or more communication links.
4. Recipients may or may not encounter it.
5. Each recipient interprets it in their own context.
6. Recipients choose whether and how to respond.
7. If permitted, the account or a clearly attributed derivative may be shared onward.
8. Feedback may return to the source.
9. The source may revise, clarify, retain, or withdraw the account.
10. The process may contribute to individual learning, shared knowledge, or voluntary action—or may end without further circulation.

## 4. AI assistance boundary

Potential assistance:
- translation and accessibility transformations;
- source-attributed summaries;
- terminology explanations;
- context prompts and comparison aids;
- provenance tracking and version comparison.

Prohibited design assumptions:
- AI decides whose experience is valid;
- AI assigns final moral value to accounts or people;
- AI chooses the network's collective response;
- AI silently rewrites source accounts;
- AI treats inferred emotion as ground truth;
- AI optimizes for virality or emotional intensity without explicit, accountable governance.

Every AI transformation should be identifiable, reviewable, and rejectable. The source account should remain distinguishable from machine-generated summaries or translations.

## 5. Three outcome layers

| Layer | Research meaning | Example observable indicators |
|---|---|---|
| Unity of experience | Awareness of experiences beyond one's own | recognition, perspective-taking, reported empathy |
| Unity of knowledge | Shared, revisable understanding | comprehension, recall, evidence integration, calibrated uncertainty |
| Unity of action | Voluntary coordination | participation in a chosen joint task or coordinated response |

These indicators are examples, not validated scales. The layers must be measured separately.

## 6. Key design principles

- **Human agency:** participation, interpretation, sharing, and action remain voluntary.
- **Pluralism:** disagreement and minority accounts are not automatically treated as defects.
- **Provenance:** preserve source attribution and transformation history.
- **Context preservation:** do not detach a statement from essential context without warning.
- **Privacy by design:** minimize data and restrict access according to informed consent.
- **Contestability:** people can challenge, correct, or withdraw their own accounts where feasible.
- **Transparency:** distinguish source material, human interpretation, and AI-generated transformations.
- **Non-optimization for virality:** reach is not a proxy for truth or value.

## 7. Threat model

Potential adversarial or systemic failures include coordinated amplification, synthetic accounts, impersonation, selective quotation, context stripping, harassment, coercive disclosure, ranking bias, and re-identification. These risks should be analysed before any real-world deployment.

## 8. Open architecture questions

- What is the smallest meaningful unit: account, claim, narrative, or encounter?
- Should an account be represented as a single object or a versioned set of claims?
- How should consent propagate to summaries, translations, and onward shares?
- How can withdrawal work after an account has been copied?
- How can the network preserve disagreement without rewarding harassment?
- Which functions, if any, require central infrastructure, and how can that power be audited?
