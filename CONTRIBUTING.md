# Contributing to cwbp

Thanks for contributing to **cwbp**!

## 1. Before Contributing

- Check existing issues and pull requests before starting work.
- Discuss major changes in an issue before implementing them.
- Keep contributions focused on a specific task.

## 2. Code Standards

Follow the `.clang-format` file.

- Avoid unnecessary dependencies and abstractions.
- Keep functions focused on a single responsibility.
- Document complex or non-obvious behavior.
- Do not introduce compiler warnings.

## 3. Branch Naming

Use the following format for branch names:

`type/short-description`

Use lowercase letters and hyphens.

| Type | Purpose |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation |
| `refactor/` | Code restructuring |
| `test/` | Testing |
| `chore/` | Maintenance |
| `release/` | Release preparation |

Examples:

- `feature/config-parser`
- `fix/invalid-config`
- `docs/build-instructions`
- `test/config-validation`

Do not commit directly to `main`.

## 4. Commit Messages

Use the following format:

`type(scope): Description`

| Type | Purpose |
|---|---|
| `add` | Add functionality |
| `change` | Modify functionality |
| `fix` | Fix bugs |
| `remove` | Remove functionality |
| `docs` | Documentation |
| `test` | Testing |
| `refactor` | Code restructuring |
| `chore` | Maintenance |

Examples:

- `add(parser): Implement config parsing`
- `fix(config): Handle invalid entries`
- `docs(readme): Update build instructions`

Commit rules:

- Use lowercase types and scopes.
- Capitalize the description.
- Do not end descriptions with a period.
- Use the imperative mood.

## 5. Pull Requests

Submit all contributions through pull requests.

### Titles

Use the same format as commit messages:

`type(scope): Description`

### Descriptions

Include the following:

- **Summary:** What changed?
- **Reason:** Why was it changed?
- **Testing:** How was it tested?
- **Related issues:** Relevant issue references.

Pull requests require review before merging into `main`.

## 6. Testing

Before submitting a pull request:

- Run all build scripts.
- Run relevant tests.
- Update tests when changing functionality.

**Happy contributing. And remember: cats come first.**
