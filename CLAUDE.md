# CLAUDE.md

Claude Code guidance for this repository.

## Project Overview

Zenn content repository with Japanese technical articles and books. Contains:

- **articles/**: Technical articles in Markdown
- **books/**: Technical books in Markdown (empty, can add content)
- **images/**: Static assets
- **assets/**: Additional resources

## Commands

### Content Management
```bash
# Preview content locally
npx zenn preview

# Create new article
npx zenn new:article

# Create new book
npx zenn new:book

# List articles
npx zenn list:articles

# List books
npx zenn list:books
```

### Quality Assurance
```bash
# Run textlint (main test command)
npm test

# Manual textlint with options
npx textlint -f checkstyle './{articles,books}/*.md'
```


## Development Environment

Runs directly on the host. Requires Node.js (CI uses 26).

```bash
npm ci
```

## CI/CD

`proofreading.yml` workflow on PRs to `main`:
- Triggers on `.md`, package, workflow, `.npmrc`, and `.textlintrc` changes
- Runs textlint on Node.js 26 (`actions/setup-node` + `npm ci`)
- Uses reviewdog for PR comments
- Actions are pinned to commit SHA by `.github/workflows/actions.lock` for supply chain security; after adding or removing a `uses:`, run `gh actions-lock` (never edit the lockfile by hand)
