# Contributing to GitSmart

Thank you for taking the time to contribute. Bug reports, feature ideas, documentation improvements, and code changes are all welcome.

## Before you start

- Check the existing [issues](https://github.com/arnoldsemase/gitsmart/issues) and pull requests to see whether the topic has already been reported or discussed.
- For a substantial change, open an issue first so the proposed approach can be discussed before you spend time implementing it.
- Keep changes focused, and avoid including unrelated formatting or generated-file changes.

## Report a bug

[Open an issue](https://github.com/arnoldsemase/gitsmart/issues/new) and include:

- A clear description of what went wrong.
- Steps to reproduce the problem, including the page or action involved.
- What you expected to happen and what actually happened.
- Your browser and operating system, if relevant.
- Relevant error messages or a screenshot, with any private information removed.

Please check that the issue has not already been reported. Do not include passwords, access tokens, or other secrets in an issue.

## Suggest a feature

Open an issue describing the problem or use case the feature would address. Explain how you would expect it to work and, if useful, include a sketch or example. This gives maintainers a chance to discuss the idea before implementation begins.

## Make and verify a change

1. Fork the repository and create a branch for your change.
2. Make the smallest focused change that addresses the issue.
3. If you changed the site, preview it locally. From the repository root, run:

   ```bash
   python3 -m http.server 8000
   ```

   Then open <http://localhost:8000> in a browser. Check the affected behavior and, for interface changes, verify the page at both desktop and mobile widths.
4. Review your diff to make sure it contains only intended changes.

The repository currently has no automated test or lint commands. Include the manual checks you performed when opening your pull request.

## Submit a pull request

Open a pull request against the `main` branch. In its description:

- Summarize what changed and why.
- Link the related issue (for example, `Closes #123`).
- Describe how you tested or previewed the change.
- Include screenshots for visual changes when they help reviewers.

Before submitting, make sure the change is focused, the site still loads, and no credentials or other sensitive information are included. Be prepared to respond to review feedback and update your branch if needed.
