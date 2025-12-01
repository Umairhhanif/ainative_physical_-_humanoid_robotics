<!--
SYNC IMPACT REPORT
Version Change: 0.0.0 -> 1.0.0
Modified Principles: Initial Definition (5 Principles added)
Added Sections: Core Principles, Governance, Docs as Code, User Centricity, Single Source of Truth, Accessibility & Inclusivity, Iterative Improvement
Templates Requiring Updates: None (Checked: plan-template, spec-template, tasks-template)
Follow-up TODOs: None
-->
# AI-Native Robotics Constitution

## Core Principles

### I. Docs as Code
Documentation is a first-class engineering artifact. It MUST be versioned in Git, subject to peer review (PRs), and automated (linting, broken link checks, build verification). Changes to code that affect user experience MUST include corresponding documentation updates in the same atomic commit or PR.

### II. User Centricity
Documentation MUST be written for the user, not the author. Focus on the user's goal, context, and problem-solving journey. Structure content to guide the user from "I have a problem" to "I have a solution" efficiently. Avoid internal jargon; use clear, accessible language.

### III. Single Source of Truth
Avoid duplication of information. The documentation site is the authoritative source. If information exists elsewhere (e.g., code comments, external wikis), reference the single source or consolidate it here. When the same concept appears in multiple places, refactor to a shared component or link to a canonical definition to prevent drift.

### IV. Accessibility & Inclusivity
Content MUST be accessible to a wide audience. Use semantic HTML/Markdown, provide alt text for images, and ensure high contrast. Language MUST be inclusive, avoiding gendered terms or idioms that may exclude non-native speakers. Technical complexity should be layered: simple summaries first, deep dives second.

### V. Iterative Improvement
Documentation is never "finished." It is a living product that evolves with the software and user feedback. We embrace an iterative approach: ship valuable content early, gather feedback, and refine. "Perfect" is the enemy of "published."

## Governance

[GOVERNANCE_RULES]
This Constitution supersedes all other practice guides.
1. **Amendments**: Changes to this Constitution require a specific Pull Request, clear rationale, and approval from project maintainers.
2. **Versioning**: We follow Semantic Versioning for the Constitution:
   - **MAJOR**: Removal or fundamental redefinition of a Principle.
   - **MINOR**: Addition of a new Principle or significant expansion of guidance.
   - **PATCH**: Clarifications, typo fixes, or non-substantive rewording.
3. **Compliance**: All Pull Requests must be reviewed for adherence to these principles. Automated checks (e.g., Docusaurus build, broken link checker) serve as the first line of defense for the "Docs as Code" principle.

**Version**: 1.0.0 | **Ratified**: 2025-12-01 | **Last Amended**: 2025-12-01