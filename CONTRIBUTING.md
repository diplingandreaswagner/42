# Contributing to Everything App

Thank you for your interest in contributing! This document outlines the process for contributing to the project.

## Code of Conduct

Be respectful, inclusive, and constructive in all interactions.

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR_USERNAME/42.git
   cd 42
   ```
3. **Set up** the development environment (see [README.md](./README.md#quick-start))
4. **Create a branch** for your change:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Development Workflow

### Node.js changes

```bash
npm install
npm start
```

### Rust changes

```bash
cargo fmt          # Format code
cargo clippy       # Lint
cargo test         # Run tests
cargo run          # Run locally
```

## Submitting a Pull Request

1. Ensure all tests pass (`cargo test`, and any Node.js tests)
2. Ensure code is formatted (`cargo fmt`, Prettier/ESLint for JS)
3. Write a clear PR description referencing the relevant roadmap milestone or issue
4. Push your branch and open a PR against `main`

### PR Checklist

- [ ] Tests pass
- [ ] Code is formatted and linted
- [ ] Documentation is updated if needed
- [ ] PR description explains what and why
- [ ] References the related issue (e.g., `Closes #123`)

## Reporting Issues

- Use [GitHub Issues](https://github.com/diplingandreaswagner/42/issues) to report bugs or request features
- Check existing issues before creating a new one
- Provide clear reproduction steps for bugs

## Roadmap

See [ROADMAP.md](./ROADMAP.md) for the project roadmap and current priorities. Look for issues labeled `good-first-issue` to get started.
