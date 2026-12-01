
# Contribution Guidelines – Sankofa

## 1. Branching Strategy

- `main`: The main and stable branch.
- `feature/feature-name`: For new features.
- `fix/issue-name`: For bug fixes.
- `docs/document-name`: For documentation updates.

## 2. Creating a Branch

Each team member must create their own branch from `main`.

Before starting work:

1. Pull the latest changes from `main`.
2. Create a new branch.
3. Work exclusively on that branch.

## 3. Pull Requests

Once a task is completed:

1. Push the branch to GitHub.
2. Open a Pull Request targeting `main`.
3. Provide a clear description of the changes made.
4. Wait for the review before merging.

## 4. Code Review

All Pull Requests must be reviewed before being merged into `main`.

- The reviewer is the pair partner of the deliverable (the "With" column of the deliverables register).
- Review comments and requested changes must be addressed or discussed with the author before merging.
- The CI checks must pass before merging.

## 5. Continuous Integration

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every Pull Request. It checks the
repository structure, blocks committed secrets and private data, and runs linting and tests when
Python or frontend code is present. Fix a failing check before asking for review.

## 6. Definition of done

A deliverable is done when:

- its code is merged into `main` through a reviewed Pull Request (or, for a document, it is attached to its Trello card);
- the pair partner has reviewed it;
- it is documented;
- it meets the "Accepted when" test of the deliverable.

Only the programme lead sets a deliverable to "Accepted".

## 7. Decision records

Every cross-area choice (stack, API contract, data model, hosting) gets a short record in
`docs/decisions/`, copied from `0000-template.md`, with five parts: context, options considered,
decision, reason, and who decided.

## 8. Privacy and data

- Never commit secrets (`.env`, API keys). Use `.env.example` to list the variables needed.
- Never commit user data, uploads or corpus files. `data/` only holds `.gitkeep` and `README.md`.
  Corpus files are stored outside Git, with their source and licence recorded.

## 9. General Rules

- Do not commit directly to `main`.
- Use clear and descriptive branch names.
- Write meaningful commit messages.
- Link every contribution to a Trello card.
