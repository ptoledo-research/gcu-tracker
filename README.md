# GCU Tracker

This repository is intended to track the General Contract of Use for Wagons (GCU) in a structured markup language format. This approach provides:

- **Platform independence**: The contract can be maintained and accessed across different systems
- **Multi-format rendering**: Easy conversion to PDF, HTML, and other formats
- **AI/ML integration**: Seamless interaction with machine learning, natural language processing, and large language models

## Version Control Strategy

The repository tracks the contract's evolution through annual revision cycles, maintaining a clear audit trail and ensuring traceability of all changes.

### Branching Model

- **Main branch**: Contains the current officially approved version of the contract
- **Annual branches**: Each year, a new branch is created to accumulate proposed changes discussed and negotiated during that revision cycle
- **Year-end merge**: Once changes are finalized and approved at the end of the year, the annual branch is merged into `main`
- **Commit naming**: The commit name for an annual merge follows the format `YYYY Revision`, where `YYYY` is the year of the revision cycle

### Amendment Tracking

Each amendment follows this process:

- **Single commit per amendment**: Each amendment number established by the GCU Bureau corresponds to one commit in the relevant annual branch
- **Cross-language application**: Amendments apply to all language versions simultaneously, even if changes affect only one or multiple specific languages
- **Commit naming**: The commit title uses the amendment code as established by the GCU Bureau

### Editorial Changes Tracking

- **Single commit per editorial change**: Each editorial change, such as corrections of typos or formatting adjustments, corresponds to one commit in the relevant annual branch according to the editorial changes published at <https://gcubureau.org/published/>
- **Cross-language application**: Editorial changes apply to all language versions simultaneously, even if changes affect only one or multiple specific languages
- **Commit naming**: The commit title uses the format `Editorial-XXX`, where `XXX` is a sequential number assigned to each editorial change within the revision cycle (e.g., `Editorial-001`, `Editorial-002`, etc.). If after the application of all registered editorial changes there are still remaining editorial changes to be applied, a final commit with the title `Editorial-999` is used to apply all remaining editorial changes that were not registered in the GCU Bureau's published list. This ensures that all editorial changes are tracked and applied systematically, even if they were not initially registered.

## Repository Structure

The contract is maintained in three official languages, each in a separate folder:

- English (EN)
- French (FR)
- German (DE)

This separation ensures clarity, organization, and ease of maintenance while preserving the synchronized amendment numbering across all language versions.

## Scope

This repository tracks changes effectively applied to the contract following the review and negotiation process conducted by the GCU Bureau.
