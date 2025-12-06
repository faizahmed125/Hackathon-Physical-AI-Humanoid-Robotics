<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0
- Modified principles:
  - PRINCIPLE_1: "Library-First" → "Accuracy"
  - PRINCIPLE_2: "CLI Interface" → "Clarity"
  - PRINCIPLE_3: "Test-First" → "Consistency"
  - PRINCIPLE_4: "Integration Testing" → "Practicality"
  - PRINCIPLE_5: "Observability, Versioning & Breaking Changes, Simplicity" → "Transparency"
- Added sections:
  - Key Standards
  - Documentation Rules
  - Constraints
  - Success Criteria
- Removed sections: None
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Set initial ratification date.
-->
# AI/Spec-Driven Technical Book on Building and Deploying a Docusaurus Website Using GitHub Pages Constitution

## Core Principles

### I. Accuracy
All technical steps must be correct, verifiable, and reproducible.

### II. Clarity
Content must be accessible to developers with beginner-to-intermediate web development skills.

### III. Consistency
Style, formatting, and terminology must remain uniform across the entire book.

### IV. Practicality
Each chapter must include actionable steps, code examples, and real project structures.

### V. Transparency
All tools (Spec-Kit Plus, Claude Code, Docusaurus, GitHub Pages) must be clearly explained.

## Key Standards
- All procedures must be validated on a functional Docusaurus project.
- Code examples must be tested and executable.
- Screenshots, if referenced, must be easy to reproduce using the project workflow.
- Writing tone: instructional, concise, developer-friendly.
- Structure should follow a logical learning path: environment setup → project creation → configuration → content creation → deployment → optimization.

## Documentation Rules
- Follow markdown-first workflow optimized for Docusaurus.
- Ensure compatibility with GitHub Pages deployment pipeline.
- Use consistent headings, file names, and descriptions across chapters.
- Provide commit messages or commands where relevant.

## Constraints
- Final book length: 20,000–40,000 words.
- Minimum 10 chapters + 1 appendix.
- All commands and code must be validated for Node.js LTS.
- All screenshots or references must be reproducible within the book’s example repository.
- Output format: Docusaurus-ready markdown files organized by chapters.

## Success Criteria
- A fully functional Docusaurus site deployable to GitHub Pages.
- Book content successfully generated and placed in `/docs` folder.
- All tutorials and code examples validated by a working demo repository.
- Comprehensive coverage: from setup to deployment, including troubleshooting.
- Book builds locally via `npm run start` and deploys via `npm run deploy` with zero errors.
- Documentation passes internal quality assurance: clarity, correctness, reproducibility.

## Governance
This Constitution supersedes all other practices. Amendments require documentation, approval, and a migration plan. All PRs and reviews must verify compliance with these principles.

**Version**: 1.1.0 | **Ratified**: TODO(RATIFICATION_DATE) | **Last Amended**: 2025-12-06