# Development Workflow

This document outlines the development workflow and guidelines for contributing to this project.

## Issue-Based Development

### Working on Issues

When implementing a GitHub issue, follow these steps:

1. **Create a Feature Branch**
   - Branch naming convention: Use the issue ID in the branch name
   - Examples: `issue-1`, `1-integrate-with-kube-mgmt`, or `feature/1-description`

   ```bash
   git checkout -b issue-1
   ```

2. **Create a Plan Document**
   - Before implementing, read the issue content carefully
   - Create a plan/proposal document in the `plans/` folder
   - Filename should include the issue ID (e.g., `plans/1.md`, `plans/issue-1.md`)
   - The plan should include:
     - Understanding of the requirements
     - Proposed approach
     - Implementation steps
     - Any potential challenges or considerations

3. **Implement the Solution**
   - Follow the plan you created
   - Write clear, well-documented code
   - Test your changes thoroughly

4. **Create a Pull Request**
   - Reference the issue number in your PR description
   - Include a summary of changes and how they address the issue

## Branch Naming Convention

Use one of these formats for feature branches:
- `issue-<number>` (e.g., `issue-1`)
- `<number>-<short-description>` (e.g., `1-kube-mgmt-integration`)
- `feature/<number>-<description>` (e.g., `feature/1-kube-mgmt`)

## Plans Folder

The `plans/` folder is gitignored and used for:
- Planning and designing features before implementation
- Documenting implementation proposals
- AI and human collaboration on approach

Each plan should be named with the corresponding issue ID for easy reference.
