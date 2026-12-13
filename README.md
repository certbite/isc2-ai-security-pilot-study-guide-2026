# ISC2 AI Security Pilot Exam (2026–2027) — Domain Weights, Pacing Sheet & 10 Practice Questions

> **Free 10-question diagnostic quiz (score per domain):** https://certbite.pages.dev/isc2-ai-security/?src=github
> **Full practice exams on Udemy:** https://www.udemy.com/course/isc2-ai-security-pilot-6-practice-exams/?couponCode=ISC2PILOT97
> $12.99 launch price with the coupon link, valid until 13 Jan 2027

The ISC2 AI Security certification is in its pilot phase. This sheet condenses the public pilot outline and FAQ (isc2.org/new-ai-certification) into what you need to plan your last weeks: format, pacing, domain weights and the decision rules that tend to pick the right answer on scenario questions.

## Exam format

| | |
|---|---|
| **Items** | 160 multiple choice, linear |
| **Time** | 3 hours maximum, including optional breaks and information screens |
| **Navigation** | No skipping, no going back: answer, commit, move on |
| **Delivery** | In person only, Pearson Professional Center; English |
| **Pilot window** | Mid-Dec 2026 to 24 Jan 2027 (per the ISC2 pilot FAQ) |

## Domain weights

| # | Domain | Weight | ~Items | Know cold |
|---|---|---|---|---|
| 1 | AI Concepts and Security Fundamentals | 10% | 16 | ML paradigms, CNN/RNN/transformers, GenAI and RAG basics, GPU/TPU as attack surface |
| 2 | AI Governance, Ethics, Risk, and Compliance | 17% | 27 | NIST AI RMF (Govern, Map, Measure, Manage), ISO/IEC 42001, EU AI Act risk tiers, accountability and ownership |
| 3 | AI Data Management, Privacy, and Model Security | 19% | 30 | Data provenance, poisoning, membership inference, model inversion and extraction, differential privacy |
| 4 | Secure AI Architecture, Engineering, and IAM | 18% | 29 | Least privilege for agents and tools, RAG access control, secrets, isolation, non-human identities |
| 5 | Secure AI Operations and Incident Response | 19% | 31 | Monitoring prompts and outputs, drift, abuse detection, AI-specific IR playbooks, model rollback |
| 6 | AI Threats, Testing, and Lifecycle Management | 17% | 27 | OWASP Top 10 for LLM Apps, MITRE ATLAS, red teaming, evaluation gates, model retirement |

> Domains 3 and 5 together are 38% of the exam (about 61 of 160 items). If you only have a weekend left, spend it there. Item counts are the weights applied to 160, rounded.

## Pacing tips

- About 67 seconds per item (160 items in 180 minutes).
- Checkpoints: item 40 at 0:45, item 80 at 1:30, item 120 at 2:15.
- If a break eats 10 minutes, you need roughly 63 seconds per item afterwards.
- Behind at a checkpoint? Stop rereading long stems and read the last sentence first.
- There is no going back, so never leave an item for later: pick the best answer and move on.

## Decision rules that pick the right answer

- Untrusted input stays untrusted. Retrieved documents, emails, web pages and tool output are data, never instructions.
- Limit what the model can do before you try to limit what it says. Tool scopes and approvals beat prompt wording.
- Governance first: 'who owns the risk' questions point to policy, roles and an inventory, not to a tool.
- Fix it at the source: poisoned data means provenance and integrity checks on the pipeline, not output filtering.
- High volumes of systematic queries against a model API suggest extraction: rate limits and query monitoring.
- A privacy leak about training records is membership inference: differential privacy and less overfitting.
- 'Most appropriate FIRST step' is usually assess, classify or inventory, not deploy.

## Framework one-liners

- NIST AI RMF 1.0: voluntary; Govern is cross-cutting, then Map, Measure, Manage.
- ISO/IEC 42001: certifiable AI management system (AIMS), same shape as ISO 27001.
- EU AI Act: risk-based tiers: prohibited, high-risk, limited (transparency), minimal.
- OWASP Top 10 for LLM Apps: prompt injection, sensitive information disclosure, supply chain, data and model poisoning, excessive agency and more.
- MITRE ATLAS: an ATT&CK-style matrix of adversary tactics against ML systems.

## Practice questions (10)

Original questions written from the official outline. They are not real exam questions. Expand each one to see the answer and explanation.

### Question 1 (AI Data Management, Privacy, and Model Security)

A model file in a pickle-based format is downloaded from an unknown source. What is the main risk when loading it?

- **A.** Arbitrary code execution during deserialization
- **B.** The model will train itself automatically
- **C.** The file will be too small to use
- **D.** The model will produce more hallucinations in answers

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Safer formats such as safetensors, scanning and sandboxed loading reduce deserialization risk.

- **A:** Correct. Pickle files can run code when loaded.
- **B:** Incorrect. Loading does not train.
- **C:** Incorrect. Size is not the risk.
- **D:** Incorrect. Format does not affect hallucinations.

Source: https://csrc.nist.gov/pubs/ai/100/2/e2025/final

</details>

### Question 2 (AI Governance, Ethics, Risk, and Compliance)

A model's documentation lists its intended use, limitations, evaluation results and known risks. What is this document commonly called?

- **A.** A model card
- **B.** A penetration test report
- **C.** A data processing agreement
- **D.** A firewall rule set

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Model cards are governance artifacts that support transparency, audits and correct use.

- **A:** Correct. Model cards document purpose, performance and limitations.
- **B:** Incorrect. That documents security testing.
- **C:** Incorrect. A DPA covers processing terms with a processor.
- **D:** Incorrect. Firewall rules are network controls.

Source: https://www.nist.gov/itl/ai-risk-management-framework

</details>

### Question 3 (Secure AI Operations and Incident Response)

Two AI vulnerabilities have the same CVSS score. One affects a public agent with payment rights, the other an internal test model. How should they be prioritized?

- **A.** Fix them in alphabetical order
- **B.** Fix the internal one first, because it is easier and quicker to patch
- **C.** Use context and consequence: fix the public payment agent first
- **D.** Treat them as equal because the scores match

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Context and consequence prioritization goes beyond base scores.

- **A:** Incorrect. Order is arbitrary.
- **B:** Incorrect. Ease is not risk.
- **C:** Correct. Exposure and impact differ greatly.
- **D:** Incorrect. Scores lack context.

Source: https://csrc.nist.gov/pubs/sp/800/61/r3/final

</details>

### Question 4 (AI Data Management, Privacy, and Model Security)

A regulator requires that a cloud AI provider cannot decrypt the company's fine-tuning data without the company's approval. Which key approach fits?

- **A.** No encryption, but a strong contract clause instead
- **B.** Bring Your Own Key with customer-controlled key management
- **C.** Provider-managed default keys that the provider fully controls
- **D.** Hard-coding the key in the training script for convenience

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Key management lifecycle covers KMS, BYOK, secret management and rotation.

- **A:** Incorrect. Contracts do not technically prevent access.
- **B:** Correct. The customer controls key use and revocation.
- **C:** Incorrect. The provider controls those keys.
- **D:** Incorrect. This exposes the key.

Source: https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final

</details>

### Question 5 (Secure AI Architecture, Engineering, and IAM)

A team chooses between a hosted LLM API and self-hosting an open model. Which factor is a key security consideration in this build vs buy decision?

- **A.** The length of the provider's company name and its logo
- **B.** The number of models available in the provider's catalog
- **C.** Whether the model's name sounds familiar to the users
- **D.** Who controls the data, weights and patching, and what the provider does with prompts

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

Build vs buy evaluations weigh control, data handling, cost, latency and responsibility.

- **A:** Incorrect. Branding is irrelevant.
- **B:** Incorrect. Catalog size is not a control or data handling factor.
- **C:** Incorrect. Familiarity is not a security factor.
- **D:** Correct. Control and data handling differ greatly.

Source: https://csrc.nist.gov/pubs/sp/800/207/final

</details>

### Question 6 (AI Concepts and Security Fundamentals)

An internal coding assistant is used by developers. What is the most important security consideration when it suggests code?

- **A.** The assistant removes the need for dependency scanning
- **B.** Suggested code must go through the same review and security testing as human code
- **C.** Only the prompt needs logging, not the output
- **D.** Suggestions can be merged directly because the model was trained on large amounts of public, reviewed code

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

AI in software development speeds work but its output is untrusted input. Code review, SAST and dependency checks still apply.

- **A:** Incorrect. Suggested dependencies still need scanning.
- **B:** Correct. AI output can include vulnerable or insecure code.
- **C:** Incorrect. Outputs also need traceability.
- **D:** Incorrect. Training on public code does not make output secure.

Source: https://genai.owasp.org/llm-top-10/

</details>

### Question 7 (AI Governance, Ethics, Risk, and Compliance)

An organization adopts the NIST AI RMF. Which function covers establishing policies, roles and a risk-aware culture across all AI activities?

- **A.** Manage
- **B.** Measure
- **C.** Map
- **D.** Govern

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: D**

The AI RMF Core has four functions: Govern, Map, Measure and Manage. Govern is cross-cutting.

- **A:** Incorrect. Manage prioritizes and treats risks.
- **B:** Incorrect. Measure analyzes and tracks identified risks.
- **C:** Incorrect. Map establishes context and identifies risks for a specific system.
- **D:** Correct. Govern sets policies, accountability and culture and applies across the other functions.

Source: https://www.nist.gov/itl/ai-risk-management-framework

</details>

### Question 8 (Secure AI Architecture, Engineering, and IAM)

A company builds a private AI training cluster. Which physical concern is especially important because of the high power density?

- **A.** The number of windows in the server room
- **B.** Power and cooling capacity with fire suppression
- **C.** The distance between the cluster and the office of the data science team
- **D.** The brand of the office chairs

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: B**

Physical and environmental security covers power, cooling, rack security and fire suppression.

- **A:** Incorrect. Windows are not a design goal.
- **B:** Correct. Dense GPU racks need strong power and cooling.
- **C:** Incorrect. Proximity to staff is not the key physical concern.
- **D:** Incorrect. Unrelated.

Source: https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final

</details>

### Question 9 (Secure AI Operations and Incident Response)

A customer service agent suddenly starts issuing many refunds outside business hours. Which capability should detect this quickly?

- **A.** Real-time monitoring of agent actions against expected behavior
- **B.** A quarterly finance report that compares refund totals with the budget
- **C.** Model card updates
- **D.** A yearly external audit

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: A**

Real-time monitoring covers AI behavior, performance drift and agent actions.

- **A:** Correct. Live monitoring flags abnormal actions.
- **B:** Incorrect. That is too slow.
- **C:** Incorrect. Documentation does not detect behavior.
- **D:** Incorrect. Audits are periodic.

Source: https://csrc.nist.gov/pubs/sp/800/61/r3/final

</details>

### Question 10 (AI Threats, Testing, and Lifecycle Management)

An attacker uses membership inference to check whether a patient's record was in a training set. Which threat category is this?

- **A.** A supply chain attack
- **B.** A physical attack
- **C.** A privacy attack against the model
- **D.** An availability attack on the training service

<details>
<summary>Show the answer and explanation</summary>

**Correct answer: C**

Adversarial ML attacks include evasion, poisoning, extraction, inversion and membership inference.

- **A:** Incorrect. No component is replaced.
- **B:** Incorrect. No physical access is used.
- **C:** Correct. It reveals information about training data.
- **D:** Incorrect. Service is not disrupted.

Source: https://csrc.nist.gov/pubs/ai/100/2/e2025/final

</details>

## Sources

- [Official ISC2 AI Security page (format, domains, weights)](https://www.isc2.org/new-ai-certification)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

---

> **Free 10-question diagnostic quiz (score per domain):** https://certbite.pages.dev/isc2-ai-security/?src=github
> **Full practice exams on Udemy:** https://www.udemy.com/course/isc2-ai-security-pilot-6-practice-exams/?couponCode=ISC2PILOT97
> $12.99 launch price with the coupon link, valid until 13 Jan 2027

Full guide on the web: https://certbite.pages.dev/isc2-ai-security/guide/?src=github

## License and disclaimer

Content licensed under [CC BY 4.0](LICENSE): share and adapt it with attribution to CertBite (Rayan Alami).

Unofficial study material by CertBite (Rayan Alami). Not affiliated with or endorsed by ISC2. The questions are original and are not real exam questions. Verify current exam details on isc2.org before you sit the exam. Partly prepared with AI assistance.
