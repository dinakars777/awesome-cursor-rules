# Contributing to awesome-cursor-rules

Thank you for considering contributing! This guide will help you share your AI IDE configurations with the community.

## How to Contribute

### 1. Share Your Rules

Have a `.cursorrules` file that works well? Share it!

**Steps:**
1. Fork this repository
2. Add your rules to the appropriate category
3. Submit a pull request
4. We'll review and merge

### 2. What We're Looking For

**Good contributions:**
- ✅ Rules tested in real projects
- ✅ Clear explanations of why rules exist
- ✅ Specific, actionable guidelines
- ✅ Examples of good vs bad code
- ✅ Context about your stack/use case

**Not ideal:**
- ❌ Generic rules copied from elsewhere
- ❌ Untested configurations
- ❌ Rules without context or explanation
- ❌ Duplicate content

### 3. Contribution Types

#### Language Rules
Add to `rules/languages/[language].md`

Example structure:
```markdown
# Python Rules

## General Principles
- Use type hints for all function signatures
- Follow PEP 8 style guide
- Prefer f-strings over .format()

## Code Examples
\`\`\`python
# Good
def greet(name: str) -> str:
    return f"Hello, {name}!"

# Bad
def greet(name):
    return "Hello, " + name + "!"
\`\`\`

## What to Avoid
- Don't use mutable default arguments
- Don't use bare except clauses
```

#### Framework Rules
Add to `rules/frameworks/[framework].md`

Include:
- Framework-specific patterns
- Common pitfalls to avoid
- Best practices for that ecosystem
- Version-specific considerations

#### Full Example Configurations
Add to `examples/[project-type]/.cursorrules`

Include:
- Complete `.cursorrules` file
- README explaining the project context
- Why you chose these specific rules

### 4. Formatting Guidelines

#### Markdown Files
- Use clear headings (##, ###)
- Include code examples with syntax highlighting
- Add comments explaining non-obvious rules
- Keep line length reasonable (~80-100 chars)

#### Code Examples
```markdown
\`\`\`typescript
// Good: Clear type definitions
interface User {
  id: string;
  name: string;
  email: string;
}

// Bad: Using any
const user: any = { ... };
\`\`\`
```

### 5. Pull Request Process

1. **Create a descriptive PR title**
   - Good: "Add React + TypeScript rules for Next.js 14"
   - Bad: "Update README"

2. **Describe your contribution**
   ```markdown
   ## What
   Added .cursorrules for Next.js 14 projects using App Router

   ## Why
   These rules help AI assistants understand Next.js 14 conventions,
   especially around server components and server actions

   ## Tested
   Used in production for 3 months on [project name]
   ```

3. **Link to examples** (if applicable)
   - GitHub repos using these rules
   - Blog posts explaining your approach
   - Screenshots of AI-generated code

4. **Wait for review**
   - We'll review within 48 hours
   - May ask for clarifications or changes
   - Once approved, we'll merge!

### 6. Categories

If you're adding a new category, make sure it:
- Doesn't overlap with existing categories
- Has enough content to justify a separate section
- Will be useful to multiple people
- Follows the existing structure

### 7. Quality Standards

**All contributions should:**
- Be original or properly attributed
- Include practical, actionable advice
- Be well-formatted and readable
- Add value to the community
- Be free of promotional content (unless directly relevant)

**Code examples should:**
- Be syntactically correct
- Follow the rules they're demonstrating
- Include comments explaining key points
- Show both good and bad patterns

### 8. Community Guidelines

- Be respectful and constructive
- Help others improve their contributions
- Share knowledge generously
- Give credit where due
- Focus on what works, not what's "best"

### 9. Getting Help

**Questions?**
- Open an issue with the `question` label
- Tag maintainers if urgent
- Check existing issues first

**Ideas?**
- Open an issue with the `enhancement` label
- Describe your idea and why it's valuable
- We'll discuss and provide feedback

### 10. Recognition

Contributors will be:
- Listed in the README acknowledgments
- Credited in their contributed files
- Mentioned in release notes
- Part of a growing community!

## Code of Conduct

### Our Pledge

We pledge to make participation in this project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity and expression, level of experience, nationality, personal appearance, race, religion, or sexual identity and orientation.

### Our Standards

**Positive behavior:**
- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what's best for the community
- Showing empathy towards others

**Unacceptable behavior:**
- Trolling, insulting/derogatory comments, personal attacks
- Public or private harassment
- Publishing others' private information
- Other conduct which could reasonably be considered inappropriate

### Enforcement

Instances of abusive, harassing, or otherwise unacceptable behavior may be reported by opening an issue or contacting the maintainers. All complaints will be reviewed and investigated promptly and fairly.

## License

By contributing, you agree that your contributions will be licensed under CC0 1.0 Universal (Public Domain).

---

Thank you for helping make AI-powered development better for everyone! 🚀
