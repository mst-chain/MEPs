<pre>
  MEP: 1
  Title: Purpose and Guidelines
  Status: Living
  Type: Process
  Created: 2024-10-03
</pre>

# MEP 1: Purpose and Guidelines


- [MEP 1: Purpose and Guidelines](#mep-1-purpose-and-guidelines)
  - [1.  What is MEP?](#1--what-is-mep)
  - [2.  MEP Rationale](#2--mep-rationale)
  - [3.  MEP Types](#3--mep-types)
  - [4.  MEP Workflow](#4--mep-workflow)
  - [5.  MEP Format](#5--mep-format)
  - [6.  Reference](#6--reference)
  - [7.  License](#7--license)


## 1.  What is MEP?

MEP stands for MST Evolution Proposal. Each MEP will be a proposal document providing information to the MST Chain community. The MEP should provide a concise technical specification of the feature or improvement and the rationale behind it. Each MEP proposer is responsible for building consensus within the community and documenting dissenting opinions. Each MEP has a unique index number.

## 2.  MEP Rationale

MEP is the primary mechanism for proposing new features, for collecting community technical input on issues, and for documenting the design decisions that go into MST Chain. Because MEPs are maintained as text files in a versioned repository, their revisions are the historical records of feature proposals.

For MST Chain contributors, it is a convenient way to track the progress of their implementation by MEPs. It will help end users to know the status of a given feature, function or improvement.

##  3.  MEP Types

There are four types of MEP:

- **Standards**: A Standards MEP outlines functional changes on the MST Chain, such as modifications to the network protocol, consensus algorithm, changes in block size, or adjustments to the fee mechanism. These changes will impact the implementation of the MST Chain.
- **Application**: It defines standards for application layer interactions on MST Chain, distinguishing it from Standards MEPs which govern core protocol changes. Application proposals are designated as MAPs (MST Application Proposals) and are stored in the "/MAPs/" folder. For more information, please see the [MAP README](../MAPs/README.md).
- **Information**: An Information MEP will clarify some concepts of the MST Chain, it may not affect the MST Chain client implementation.
- **Process**: This kind of proposal will change the workflow of MST Chain working process, like this MEP itself.

## 4.  MEP Workflow
![overall workflow](./assets/mep-1/workflow.png)

*Figure 1: MEP workflow*

- **Idea**: If you have an idea but are not sure whether it is worth a MEP, you may discuss it with the community first before you put in too much effort. You may open a [discussion](https://github.com/orgs/mst-chain/discussions) or visit the [mep-discussion channel in our discord](https://discord.gg/mstchain) to let the community know about it.
- **Draft**: If your idea is widely accepted or you have the confidence, you can draft a document following the MEP format and raise a PR in this repo. Once the PR is reviewed and merged by the MEP editors, it becomes an official MEP. The pull request number will be used as the MEP number. And it will be recorded and maintained by the community. The MEP author should keep pushing it forward, the author can update the MEP by creating new pull requests.
- **Review(vote)**: Once the MEP is fully prepared, it proceeds to the Review phase, where it will be assessed by the community. Should the MEP introduce modifications to pivotal elements such as the consensus mechanism, economic framework, or user experience compatibility, a governance vote becomes essential. However, if the MEP pertains to a minor fix or a non-fundamental alteration, the governance vote may be bypassed.
- **Candidate**: If review is passed and the MEP is accepted, it will enter Candidate state.
- **Enabled**: This proposal is enabled in MST Chain mainnet, if it is a hard fork, the fork number has reached.

Other exceptional statuses include:

- **Living**: A MEP will be long-term maintained, like this MEP.
- **Stagnant**: A MEP has not been updated for more than 6 months, it will enter Stagnant state.
- **Withdrawn**: A MEP that is dropped and will not be implemented. Usually, it is due to some prerequisite conditions that are not true anymore.

To make it more flexible, MEP can be updated as long as it is not enabled yet.

## 5.  MEP Format
It is important to keep MEP clear and well organized, MEPs need to follow this format(MEP1 is exempted):
- Preamble: a short metadata about the MEP, it should be put at the top of the MEP. Here is an example:
<pre>
  MEP: 20
  Title: Tokens on MST Chain
  Status: Enabled
  Type: Standards
  Created: 2024-10-03
  Author(optional): it can be a name or an email.
  Description(optional): e.g. enabled by the `upgrade name` upgrade, block height `number`, `date`
  Discussions(optional): could be a link to where it is discussed.
</pre>
- Summary: a very short summary with a single sentence, someone could understand the purpose of the MEP by reading it even without technical background.
- Abstract(optional): a short paragraph to give more introduction about the MEP, could be multi-sentence. Someone could read the abstract to know the general workflow of the MEP.
- Motivation: it is a critical part of the MEP, it should explain very clearly why this proposal is needed.
- Specification: it is another critical part, the detail workflow and configuration need to be provided. Diagrams are needed to make it easy to be understood if it is hard to be described in text.
- Rationale(optional): it adds more information to support the specification, i.e. why the design in the specification is preferred.
- Forward Compatibility(optional): if the MEP will introduce compatibility problems in the future, probably because of some scheduled changes in the future that would be broken by the MEP. In such case, this part is a must to describe the detail incompatibilities and how to deal with it.
- Backward Compatibility(optional): similar to Forward Compatibility, if the MEP introduces compatibility problems to the previous or current system, then this part is a must to describe the detail incompatibilities and how to deal with it.
- Reference Implementations(optional): before the MEP enters the Enabled state, a reference implementation will be needed. However, if the MEP does not need an implementation, it can be omitted.
- Vote Status(optional): A link will be provided to showcase the outcome of the vote if the MEP needs vote.
- License: to show the copyright of the MEP.

## 6.  Reference

Ethereum Improvement Proposals:  [https://github.com/ethereum/EIPs](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md)

Bitcoin Improvement Proposals:  <https://github.com/bitcoin/bips>

##  7.  License

All the content are licensed under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
