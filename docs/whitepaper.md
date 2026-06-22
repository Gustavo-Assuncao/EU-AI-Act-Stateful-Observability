The Architectural Dimension of the EU AI Act

Reconciling the legislator's intent with the dynamicity of Artificial Intelligence systems backed by persistent memory
By Gustavo Henrique de Assunção Data Protection Officer (DPO) & AI Governance Expert

There is a dangerous translation gap at the heart of the EU AI Act. The Law speaks of “use cases” and “human oversight”; Engineering speaks of “persistent state” and “concept drift”. Until these two glossaries speak to one another without interpreters, we will be regulating ghosts, not systems.

The current guidance on risk classification under Article 6 of the AI Act provides a solid baseline by anchoring the qualification of High-Risk systems to their intended purpose and application area, with reference to Annex III. However, this strictly use-case-centric approach becomes technically insufficient when AI architectures evolve from essentially stateless (transactional, memoryless) models to stateful architectures backed by persistent memory, vector databases, and multi-agent orchestration.

Ex-ante alignment techniques, such as RLHF, and traditional documentation tools evaluated solely at the design phase, are not, in and of themselves, sufficient to ensure continuous compliance in production. Without clear requirements for continuous algorithmic observability, the practical effectiveness of Article 14 (human oversight) and Article 15 (robustness, accuracy, and cybersecurity) is significantly impaired.

This reflection underpins the interpretive recommendations I have formally submitted to the European Commission's AI Office in response to the public consultation on Section IV of the Article 6(2) Guidelines (Contribution ID: 89f420d9-1ca6-41cd-8017-2bab9c7cd007), aiming to make governance technically enforceable and resilient over time.

1. The Emerging Risk of Stateful and Multi-Agent Architectures
Article 6(2) links High-Risk status to the use cases listed in Annex III—covering, for instance, recruitment and screening in employment. Yet, for the exact same use case, the risk profile can be significantly altered and amplified depending on the underlying technical architecture of the system.

Stateless models, which process a single input (such as an isolated resume) and discard context and memory retention between calls, tend to present a more contained systemic risk, as they neither accumulate nor combine data over time.

In contrast, stateful systems equipped with persistent memory—operating via vector databases, cross-session user memory, or autonomous multi-agent orchestration—accumulate data and context cumulatively. This ongoing aggregation introduces dynamic, emergent risks, such as:

Silent Concept Drift and Data Drift: Post-deployment shifts in data distribution that degrade model performance without triggering standard operational alarms;
Indirect Biases and Discrimination: The emergence of secondary discriminatory patterns affecting protected groups, unobservable during initial laboratory testing;
Indirect PII Re-identification: The potential to re-identify personally identifiable information through the cross-referencing and recombination of historical accumulated session contexts.

In practical terms, two systems designed for the exact same Annex III scenario possess diametrically opposed risk profiles depending on their topology. A stateful system renews its potential to infringe fundamental rights at every operational cycle. This “architectural risk amplification” must be recognized as a core interpretive element.

2. Limitations of "Ex-Ante" Approaches in Dynamic Systems
The obligations of the AI Act presume that the provider demonstrates compliance throughout the entire lifecycle of the system. However, in models that learn or adjust based on real-world data, actual risk emerges and transforms as a living entity after the development phase.

Static compliance checklists and audits based exclusively on initial documentation (such as traditional DPIAs) serve as excellent baseline snapshots, but become insufficient to handle behavioral deviations arising from the ongoing interaction between multiple AI agents or live production data.

In the absence of an algorithmic observability infrastructure, the provider loses the technical capability to monitor these shifts in a timely manner. Consequently, the ability to produce auditable evidence of compliance is compromised—a critical failure point for supervisory authorities and harmonized enforcement.

3. Practical Recommendations for the Article 6 Guidelines
To offer providers and deployers tangible compliance metrics without altering the consolidated text of the law, we proposed three operational clarifications:

3.1. Architectural Clarification on “Significant Risk”
The Guidelines should clarify that the use of persistent cross-session memory and/or autonomous multi-agent orchestration must be considered an aggravating factor in impact assessments. When these architectural factors are present, reinforced risk management and oversight measures are presumably necessary to meet regulatory obligations.

3.2. Algorithmic Observability as a Mechanism for Oversight and Robustness
The Guidelines should explicitly reference continuous technical telemetry practices as legitimate examples of "appropriate technical and organizational measures" (Articles 14 and 15):

Continuous Drift Monitoring: The adoption of statistical thresholds established during development, where significant deviations in data distribution trigger automatic alerts for human review;
Immutable Audit Logs (WORM): The implementation of Write Once, Read Many trails covering inputs, outputs, and relevant memory contexts, allowing the system's decision history to be reliably reconstructed;
Integration with SIEM/SOAR and SOC: Integrating algorithmic telemetry with Security Operations Centers, allowing AI incidents and anomalous behaviors to be handled in near real-time by cybersecurity teams.

3.3. Governance and Observability by Design
Explicitly encourage that systems be built from inception to generate relevant telemetry for drift detection, facilitating a clear allocation of responsibilities between the Provider and the Deployer.

4. The Epistemic Challenge: Translating between Norm and Telemetry
The practical implementation of these observability recommendations hits an invisible, yet brutal barrier: the historical incompatibility of professional disciplines.

For Observability by Design to function as the genuine mechanism of human oversight demanded by Article 14, the Machine Learning engineer will have to start viewing statistical drift not merely as an infrastructure performance metric, but as a legal trigger for liability. They will need to design systems architected to produce digitally admissible expert evidence—requiring mastery over log cryptography, chain of custody, and counterfactual traceability.

Conversely, the regulator, the auditor, and the DPO will have to step out of the comfort zone of purely textual checklists and learn to read the topology of data architectures. It will be mandatory to understand that a persistent vector database or an extended context window are not "mere IT implementation details", but dynamic multipliers of systemic risk that can transmute a standard application into a data re-identification and algorithmic discrimination liability.

The EU AI Act will not reach its full potential solely through the rigidity of its written letter, but through its capacity to force this double literacy between the technical and legal ecosystems. Continuous compliance in frontier AI is, fundamentally, an exercise in proof engineering.

5. Conclusion
The European market has the historic opportunity to lead the transition from a governance model based predominantly on static initial documentation to a living compliance model, sustained by continuous telemetry and algorithmic observability.

The inclusion of explicit references to architectural factors (stateful, multi-agent) and continuous monitoring mechanisms in the final Article 6(2) Guidelines will provide greater legal certainty to providers and deployers. More than that, it will ensure that the protection of citizens' health, safety, and fundamental rights remains effective throughout the entire software lifecycle.

High-Risk Artificial Intelligence systems operating with persistent memory and autonomy can only be declared and maintained in compliance if they are, strictly and uninterruptedly, observable.

The fundamental question facing professionals and regulators in this new era is clear: Are we prepared to audit not just the impact report, but the architecture and the continuous flow of data?

Editorial note: The interpretive technical proposal that originated this article was formally submitted to the European Commission's AI Office under Contribution ID: 89f420d9-1ca6-41cd-8017-2bab9c7cd007).

Conteúdo do artigo
