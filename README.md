# awesome-cursor-rules [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 🎯 A curated collection of `.cursorrules`, `.windsurfrules`, and AI IDE configurations to supercharge your AI-powered development workflow

AI-powered IDEs like Cursor, Windsurf, and Kiro are transforming how we code. But they're only as good as the rules you give them. This repository collects the best configurations from developers worldwide.

## Contents

- [What are Cursor Rules?](#what-are-cursor-rules)
- [How to Use](#how-to-use)
- [Rules by Language](#rules-by-language)
- [Rules by Framework](#rules-by-framework)
- [Rules by Use Case](#rules-by-use-case)
- [Full Example Configurations](#full-example-configurations)
- [AI IDE Tools](#ai-ide-tools)
- [Best Practices](#best-practices)
- [Contributing](#contributing)

## What are Cursor Rules?

Cursor rules (`.cursorrules`) are configuration files that customize how AI assistants behave in your projects. They help the AI:

- Understand your coding style and preferences
- Follow project-specific conventions
- Use the right frameworks and libraries
- Generate code that matches your architecture
- Avoid common mistakes in your stack

Similar concepts exist for other AI IDEs:
- **Windsurf**: `.windsurfrules`
- **Kiro**: Steering files in `.kiro/steering/`
- **Zed**: AI configuration in settings

## How to Use

### Cursor
1. Create a `.cursorrules` file in your project root
2. Add your rules (see examples below)
3. Cursor automatically loads them when you open the project

### Windsurf
1. Create a `.windsurfrules` file in your project root
2. Configure your preferences
3. Windsurf applies them to all AI interactions

### Kiro
1. Create `.kiro/steering/` directory
2. Add markdown files with front matter
3. Rules auto-include or trigger on file patterns

## Rules by Language

### Python
- [Python General](rules/languages/python.md) - PEP 8, type hints, modern Python practices
- [Python Data Science](rules/languages/python-data-science.md) - NumPy, Pandas, scikit-learn conventions
- [Python FastAPI](rules/languages/python-fastapi.md) - FastAPI best practices and patterns

### JavaScript/TypeScript
- [TypeScript General](rules/languages/typescript.md) - Strict typing, modern ES features
- [JavaScript Modern](rules/languages/javascript.md) - ES2024+, async/await, modules

### Rust
- [Rust General](rules/languages/rust.md) - Idiomatic Rust, error handling, ownership patterns

### Go
- [Go General](rules/languages/go.md) - Go idioms, error handling, concurrency patterns

### Other Languages
- [Java](rules/languages/java.md)
- [C++](rules/languages/cpp.md)
- [Ruby](rules/languages/ruby.md)
- [Swift](rules/languages/swift.md)

## Rules by Framework

### Frontend
- [React](rules/frameworks/react.md) - Hooks, components, state management
- [Next.js](rules/frameworks/nextjs.md) - App router, server components, API routes
- [Vue.js](rules/frameworks/vue.md) - Composition API, Pinia, Vue 3 patterns
- [Svelte](rules/frameworks/svelte.md) - Reactive declarations, stores, SvelteKit

### Backend
- [Django](rules/frameworks/django.md) - Models, views, DRF patterns
- [Rails](rules/frameworks/rails.md) - ActiveRecord, conventions, gems
- [Express](rules/frameworks/express.md) - Middleware, routing, error handling
- [FastAPI](rules/frameworks/fastapi.md) - Async, Pydantic, dependency injection

### Mobile
- [React Native](rules/frameworks/react-native.md)
- [Flutter](rules/frameworks/flutter.md)
- [SwiftUI](rules/frameworks/swiftui.md)

## Rules by Use Case

- [Testing](rules/use-cases/testing.md) - Test-driven development, coverage, mocking
- [Documentation](rules/use-cases/documentation.md) - JSDoc, docstrings, README generation
- [Refactoring](rules/use-cases/refactoring.md) - Code cleanup, pattern improvements
- [API Development](rules/use-cases/api-development.md) - REST, GraphQL, OpenAPI
- [CLI Tools](rules/use-cases/cli-tools.md) - Argument parsing, output formatting
- [Performance](rules/use-cases/performance.md) - Optimization, profiling, benchmarks
- [Security](rules/use-cases/security.md) - Input validation, auth, secrets management
- [Healthcare & Zero-PHI Localization](rules/use-cases/healthcare-privacy-localization.md) - Zero-PHI telemetry, validated clinical formulas, and multilingual health UI safety (from [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com))

## Full Example Configurations

Real-world `.cursorrules` files from production projects:

- [Web Application (React + TypeScript + Node)](examples/web-app/.cursorrules)
- [CLI Tool (Rust)](examples/cli-tool/.cursorrules)
- [REST API (Python + FastAPI)](examples/api-backend/.cursorrules)
- [Mobile App (React Native)](examples/mobile-app/.cursorrules)
- [Data Science Project (Python)](examples/data-science/.cursorrules)
- [Monorepo (Turborepo + Next.js)](examples/monorepo/.cursorrules)

## AI IDE Tools

### Editors
- [Cursor](https://cursor.sh) - AI-first code editor built on VS Code
- [Windsurf](https://codeium.com/windsurf) - AI-powered IDE by Codeium
- [Kiro](https://kiro.ai) - AI assistant and IDE for developers
- [Zed](https://zed.dev) - High-performance editor with AI features

### Extensions & Plugins
- [Continue](https://continue.dev) - Open-source AI code assistant
- [Codeium](https://codeium.com) - Free AI code completion
- [GitHub Copilot](https://github.com/features/copilot) - AI pair programmer

### Rule Generators
- [cursor-rules-generator](https://github.com/example/cursor-rules-generator) - Generate rules from existing code
- [rules-from-docs](https://github.com/example/rules-from-docs) - Extract rules from documentation

## Best Practices

### Writing Effective Rules

1. **Be Specific**: Instead of "write good code", say "use TypeScript strict mode, prefer functional components, use Zod for validation"

2. **Include Examples**: Show the AI what you want
   ```typescript
   // Good: Functional component with TypeScript
   export const Button: React.FC<ButtonProps> = ({ label, onClick }) => {
     return <button onClick={onClick}>{label}</button>;
   };
   ```

3. **Specify What to Avoid**: Tell the AI what NOT to do
   ```
   - Don't use `any` type in TypeScript
   - Don't use class components (use functional + hooks)
   - Don't install new dependencies without asking
   ```

4. **Project Context**: Include architecture decisions
   ```
   - We use tRPC for type-safe APIs
   - State management: Zustand (not Redux)
   - Styling: Tailwind CSS with custom design system
   ```

5. **Keep It Updated**: Review and update rules as your project evolves

### Rule Organization

For large projects, split rules into multiple files:
```
.cursorrules           # Main rules
.cursorrules.testing   # Testing-specific rules
.cursorrules.api       # API development rules
```

### Testing Your Rules

1. Ask the AI to generate code
2. Check if it follows your rules
3. Refine rules based on results
4. Iterate until consistent

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### How to Contribute

1. **Share your rules**: Submit a PR with your `.cursorrules` file
2. **Improve existing rules**: Suggest enhancements to current rules
3. **Add new categories**: Propose new frameworks or use cases
4. **Fix issues**: Help improve documentation and examples

### Contribution Guidelines

- Rules should be tested in real projects
- Include comments explaining why rules exist
- Provide context about your stack/use case
- Follow the existing format and structure

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, contributors have waived all copyright and related rights to this work.

## Acknowledgments

Thanks to all contributors who share their configurations to help the community!

---

**Star this repo** if you find it useful! ⭐

**Follow for updates** as we add more rules and examples.
---



