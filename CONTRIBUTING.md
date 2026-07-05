# Contributing to mcp-server-cloudflare

Thank you for your interest in contributing! Here are some guidelines to help you get started.

## Development Setup

1. **Install dependencies**
   ```bash
   pnpm install
   ```

2. **Run tests**
   ```bash
   pnpm test
   ```

3. **Check code quality**
   ```bash
   pnpm check:deps      # Check dependencies
   pnpm check:turbo     # Run linter
   pnpm check:format    # Check formatting
   ```

4. **Fix issues automatically**
   ```bash
   pnpm fix:format      # Fix code formatting
   pnpm fix:deps        # Fix dependency issues
   ```

## Code Style

- **Formatting**: Prettier (configured in `package.json`)
- **Linting**: ESLint (configured in packages)
- **TypeScript**: Strict mode enabled

## Testing

- Write tests for new features
- Ensure all tests pass: `pnpm test`
- Maintain test coverage

## Pull Requests

1. Create a feature branch from `main`
2. Make your changes and commit with clear messages
3. Ensure all checks pass
4. Submit a pull request with a clear description

## Security

If you find a security vulnerability, please email security@cloudflare.com instead of using the issue tracker.

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0.
