# MST Application Proposals (MAPs)

- [MST Application Proposals (MAPs)](#mst-application-proposals-maps)
  - [What is a MAP?](#what-is-a-map)
  - [MAP Workflow](#map-workflow)
  - [MAP Format](#map-format)
  - [Numbering and File Naming](#numbering-and-file-naming)

## What is a MAP?

MST Application Proposals (MAPs) are community-driven design documents that specify application-level standards, conventions, and best practices for the MST Chain ecosystem. MAPs aim to improve interoperability and user experience across dApps, wallets, services, and tooling.

- Scope includes: token and NFT standards, wallet interaction flows, RPC/ABI conventions, indexer/query schemas, cross-dApp messaging, off-chain service interfaces, and other app-layer norms.
- MAPs are distinct from MEPs (MST Evolution Proposals), which target protocol/consensus or node-level changes.

## MAP Workflow

MAP workflow follows the process described in [MEP-1](https://github.com/mst-chain/MEPs/blob/master/MEPs/MEP-1.md#4--mep-workflow).
![overall workflow](../MEPs/assets/mep-1/workflow.png)

The **Review** stage is central to MAPs and requires feedback from the community, especially from relevant ecosystem partners. Feedback can be provided in this repository or on the [MST Chain Community Discussions](https://github.com/orgs/mst-chain/discussions). PR status is maintained by the MAP editors, primarily the maintainers of this GitHub repository.

## MAP Format
The MAP format follows the [MEP format](https://github.com/mst-chain/MEPs/blob/master/MEPs/MEP-1.md#5--mep-format). Providing reference implementations is strongly recommended to clarify interface definitions.

### Numbering and File Naming

- Provisional PRs may use `MAP-xxxx.md`; a concrete number is assigned upon Acceptance.
- Place the file at `MAPs/MAP-<number>.md` with a clear, descriptive title.
