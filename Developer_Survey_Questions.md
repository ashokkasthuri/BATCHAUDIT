# Developer Survey Questions

This document contains the developer-survey instrument used to study ERC specification understanding, implementation practices, security risks, dependency composition, signature construction, system integration, and future ecosystem evolution.

For agreement-based items, participants indicated their level of agreement using the survey Likert scale.

## Survey Instrument

### A. Developer Background and ERC Experience

#### Q1

How many years of experience do you have with smart contract development ?

#### Q2

Self-assessed skill level: On a scale of 1–5, how would you rate your proficiency with smart contract development?

#### Q3

How frequently do you work with ERC standards in your projects ?

#### Q4

Standards implemented : Which ERC standards have you implemented or interacted frequently, please list all?

### B. ERC Specification Understanding and Implementation Practice

#### Q5_1

ERC specifications: - Specification Clarity: I find ERC standard specifications clear and easy to implement. ERC specifications clearly define the expected behaviour, required functions, events, return values, and edge cases needed for a correct implementation.

#### Q5_2

ERC specifications: - Implementation Guidance: ERC documentation provides enough implementation guidance to help developers avoid common mistakes, ambiguous interpretations, and incomplete implementations.

#### Q5_3

ERC specifications: - Security Guidance: ERC specifications sufficiently explain the security implications of implementation choices, including approvals, hooks, signatures, replay protection, and interoperability assumptions.

#### Q5_4

ERC specifications: - Ambiguity and Interpretation: I have encountered cases where different developers, auditors, tools, wallets, or marketplaces interpret the same ERC requirement differently.

#### Q5_5

ERC specifications: - Compatibility Risk: Ambiguities or missing details in ERC specifications can lead to compatibility issues across wallets, dApps, marketplaces, bridges, or other smart contracts.

#### Q6

Security prioritisation: When selecting or implementing an ERC standard, I explicitly evaluate its security implications, including approval scope, signature/replay risks, receiver-hook behavior, dependency requirements, and interoperability impact, rather than choosing the standard based only on functionality, popularity, or gas efficiency.

#### Q7

Practice: When implementing ERC-based smart contracts, I often rely on existing deployed contracts, widely used code templates as implementation guides, rather than reading all specifications manually from scratch to implement.

### C. Dependency Composition and Interoperability

#### Q8

When implementing ERC-based smart contracts, I explicitly verify that all mandatory standard dependencies are correctly implemented and semantically compatible. For example, ERC-721 and ERC-1155 rely on ERC-165 interface detection to support interoperability with wallets, marketplaces, and other contracts; therefore, missing or incorrect dependency implementation may cause compatibility failures or security-relevant integration errors.

Reference links :

https://eips.ethereum.org/EIPS/eip-1155, 
https://eips.ethereum.org/EIPS/eip-721

#### Q9

Dependency Impact: Correct implementation of EIP dependencies is essential for both interoperability and security. For example, ERC-2612 `permit` depends on EIP-712 domain-separated signing; incorrect construction of the signing domain can turn a compatibility issue into a replay or unauthorized-approval risk.

#### Q10

I have intentionally implemented a partial ERC specification when certain functions, events, interfaces, or dependency requirements were unnecessary for my use case, after assessing that the deviation would not break interoperability or introduce security risks.

#### Q11_1

Dependency Management and Interoperability :
Please indicate your level of agreement with the following statements. - Dependency Discoverability: I find it easy to identify which ERC standards, interfaces, extensions, or EIPs my contract must support in order to remain compliant and interoperable.

#### Q11_2

Dependency Management and Interoperability :
Please indicate your level of agreement with the following statements. - Interoperability Failures: I have encountered interoperability issues due to missing ERC dependencies.

#### Q11_3

Dependency Management and Interoperability :
Please indicate your level of agreement with the following statements. - Multi-Chain Deployment: I have deployed or integrated ERC-based smart contracts across multiple EVM-compatible chains, where differences in chainId, infrastructure, or ecosystem assumptions can affect compatibility and security.

### D. Signature Construction Correctness

#### Q12_1

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - Specification Comprehension Gap: I find it difficult to determine from the EIP specifications alone whether a signature-based authorization implementation correctly handles ECDSA signatures, nonce usage, deadline checks, DOMAIN_SEPARATOR construction, and replay protection.

#### Q12_2

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - When constructing signature-based authorisation, I understand the complete flow from off-chain signature generation to on-chain verification and state update, including how permit, approve, transferFrom, and operator-based approvals interact.

#### Q12_3

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - I understand ERC specifications of ERC-712 and how the ERC-712 DOMAIN_SEPARATOR binds a signature to a specific authorisation domain at the wallet side using fields such as contract name, version, chainId, verifyingContract, and optional salt.

#### Q12_4

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - When implementing ERC-2612 permit logic, I agree that it is hard or require special knowledge to understand that nonce, deadline, spender/operator, token scope, amount, and authorization target are correctly enforced to prevent replay or unintended reuse.

#### Q12_5

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - I understand that signatures or off-chain authorizations may become replayable across chains, contracts, versions, proxies, forks, or deployment contexts if the domain separator is missing, incomplete, stale, or incorrectly constructed.

#### Q12_6

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - Replay Risk: I know the risks involved with cached stored domain separators, incorrect chainId and verifyingContract and its impact will lead to cross-chain and contract replay attacks and loss of money.

#### Q12_7

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - I often consider how wallets, marketplaces, bridges, relayers, and other external protocols interpret the signed message, displayed signing fields, approval scope, and resulting authorisation effect.

#### Q12_8

Signature Construction Correctness:
Please rate your agreement with the following statements about signature-based authorisation in smart contracts, including ERC-20, ERC-712, ERC-2612 permit, ERC-1271, ERC-5267, and related mechanisms. - Mitigation: I would benefit from automated tools or audit checklists that specifically verify signature construction correctness, including domain separator fields, nonce/deadline handling, wallet interpretation, proxy behaviour, and replay resistance.

### E. Transfer-Operation Correctness

#### Q13_1

ERC Specifications and Security Considerations : - Security vs Gas Optimisation: When implementing ERC standards, I prioritise specification correctness and security-preserving behaviour over gas optimisation when these goals conflict.

#### Q13_2

ERC Specifications and Security Considerations : - Incorrect Standard Implementation: I have encountered, audited, or fixed security vulnerabilities caused by incorrect, incomplete, or inconsistent implementation of ERC standard requirements.

#### Q13_3

ERC Specifications and Security Considerations : - Batch Transfer Risk: ERC-1155 batch-transfer functions such as safeBatchTransferFrom introduce amplified risk because a single incorrectly implemented call may affect multiple token IDs, balances, receiver checks, and state updates within one transaction.

### F. Authority Boundary and Approval Risks

#### Q14

Delegated Authorisation and Approval Propagation: Please indicate how much you agree or disagree:

When an owner grants approval to a spender or operator through mechanisms such as ERC-20 approve, ERC-2612 permit, or ERC-721/ERC-1155 setApprovalForAll, and this operator" continues to provide further approvals to other operators with or without owners knowledge, do you agree that these delegated approvals authentic and valid cases?"

#### Q15_1

Please indicate your level of agreement with the following statements about approval-based authorisation mechanisms, including ERC-20 `approve`/`transferFrom`, ERC-2612 `permit`, and ERC-721/ERC-1155 `setApprovalForAll`, and their associated security risks. - Gravity of Risk: I believe the security risks posed by approvals are a critical not just a theoretical or edge-case problem. Approval-based mechanisms can expose users to phishing or misleading authorisation risks when permissions are broad, persistent with no deadline, poorly scoped, or difficult for wallets to display clearly.

#### Q15_2

Please indicate your level of agreement with the following statements about approval-based authorisation mechanisms, including ERC-20 `approve`/`transferFrom`, ERC-2612 `permit`, and ERC-721/ERC-1155 `setApprovalForAll`, and their associated security risks. - Protocol-Level Problem: I consider the current approval implementation to be a fundamental misunderstanding risk in the ERC-20/721/1155 standards that should be addressed at the protocol level, not just through user education.

#### Q15_3

Please indicate your level of agreement with the following statements about approval-based authorisation mechanisms, including ERC-20 `approve`/`transferFrom`, ERC-2612 `permit`, and ERC-721/ERC-1155 `setApprovalForAll`, and their associated security risks. - Mitigation - Time-Bound Approvals: Implementing an expiry mechanism for operator approvals (e.g., approveForAll(operator, expiryTimestamp)) would be a highly effective way to mitigate these risks.

#### Q15_4

Please indicate your level of agreement with the following statements about approval-based authorisation mechanisms, including ERC-20 `approve`/`transferFrom`, ERC-2612 `permit`, and ERC-721/ERC-1155 `setApprovalForAll`, and their associated security risks. - Developer Responsibility: Smart contract developers building marketplaces or wallets have a responsibility to implement safeguards (e.g., clear warnings, default expiries) to protect users from this vulnerability.

### G. Receiver Hooks and System Integration

#### Q16_1

Smart Contract Development: Implementing Token Receiver Hooks - Implementation: ERC-721, ERC-1155, ERC-1363, ERC-777: I am aware and agree that for a smart contract to safely receive tokens, it MUST implement a tokensReceived, onERC1155BatchReceived, and onTransferReceived hook as a critical safeguard for the function.

#### Q16_2

Smart Contract Development: Implementing Token Receiver Hooks - Risk - Re-entrancy: I agree that these receiver hooks introduce a major re-entrancy attack vector and must be designed with the checks-effects-interactions pattern in mind.

#### Q16_3

Smart Contract Development: Implementing Token Receiver Hooks - Risk - Token Lock/Loss: I understand that failing to implement receiver hooks functions will result in transferred tokens being permanently locked and unrecoverable in the recipient contract for these standards.

#### Q16_4

Smart Contract Development: Implementing Token Receiver Hooks - Development Diligence: In my own development, I meticulously check the token standard I am integrating and always implement the required receiver interface before deployment.

### H. Future Outlook and Agentic Systems

#### Q17

AI Agents and Agentic Economy:  Please indicate your level of agreement with the following statement:

I am currently using, experimenting with, or planning to support AI-agent-related standards or mechanisms, such as ERC-8004 trustless agents, EIP-7702 account delegation, agent wallets, autonomous transaction execution, or agent-to-agent coordination. I believe these agentic-economy use cases will become increasingly important, but will also introduce new implementation and security challenges, including wallet-agent trust, accountability, and cross-contract interoperability.

#### Q18

The growing number of ERC standards and extensions increases development complexity by making it harder to identify which specifications, dependencies, interfaces, and security assumptions must be implemented together for correct interoperability.

#### Q19

Future Outlook and Adoption: ERC standard development is evolving in a developer-friendly direction and I am confident in adopting to new ERC standards quickly.

## Reporting Note

Valid response counts vary by item because some detailed questions were introduced in the extended survey instrument. Percentages reported in the paper are calculated using item-level valid responses.
