# Contributing to Prompts That Make Nice Stuff

First off, thank you for considering contributing to this repository! Every prompt, improvement, and suggestion helps make AI-assisted development better for everyone.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Submitting a New Prompt](#submitting-a-new-prompt)
- [Improving Existing Prompts](#improving-existing-prompts)
- [Prompt Quality Guidelines](#prompt-quality-guidelines)
- [Style Guide](#style-guide)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code. Please be respectful and constructive in all interactions.

## How Can I Contribute?

### 🆕 Submitting New Prompts

Have a great prompt that produces working code? We'd love to include it!

1. **Check existing prompts** - Make sure a similar prompt doesn't already exist
2. **Test your prompt** - Verify it works with at least one AI assistant
3. **Use our template** - Copy [`templates/PROMPT_TEMPLATE.md`](./templates/PROMPT_TEMPLATE.md)
4. **Choose the right category** - Place it in the appropriate folder under `prompts/`
5. **Add metadata** - Include framework, difficulty, and time estimates
6. **Submit a PR** - Follow our pull request process

### 🔧 Improving Existing Prompts

Found a way to make a prompt better? Improvements are always welcome!

#### Types of improvements we're looking for:
- **Clarity**: Making instructions clearer or less ambiguous
- **Completeness**: Adding missing steps or edge cases
- **Compatibility**: Testing with additional AI assistants
- **Performance**: Optimizing the generated code
- **Accessibility**: Adding accessibility considerations
- **Error Handling**: Including better error handling or validation

### 🐛 Reporting Issues

Found a prompt that doesn't work as expected?

1. **Check if it's already reported** - Search existing issues
2. **Create a new issue** - Use our issue template
3. **Include details**:
   - Which prompt has the issue
   - What AI assistant you used
   - What went wrong
   - Error messages (if any)
   - Your environment details

### 💡 Requesting New Prompts

Need a specific prompt that doesn't exist yet?

1. **Open an issue** with the "Prompt Request" label
2. **Describe what you need**:
   - What should the code do?
   - Which framework/language?
   - Any specific requirements?
3. **Check back** - Someone might create it!

## Prompt Quality Guidelines

### ✅ Required Elements

Every prompt MUST include:

1. **Clear Title** - Descriptive name of what it creates
2. **Overview Section** - What it does and key features
3. **Prerequisites** - All required dependencies and setup
4. **Step-by-Step Guide** - Clear, numbered instructions
5. **Testing Checklist** - How to verify it works

### 🎯 Quality Criteria

Your prompt should be:

- **Self-Contained**: Include all necessary information
- **Reproducible**: Work consistently across different sessions
- **Tested**: Actually produce working code
- **Clear**: No ambiguous instructions
- **Complete**: Handle common edge cases

### 📝 Writing Tips

1. **Be Specific**: Instead of "add styles", say "add these Tailwind classes: `bg-blue-500 hover:bg-blue-700`"
2. **Include Code Blocks**: Show exact code to be implemented
3. **Explain the Why**: Brief explanations help understanding
4. **Add Examples**: Show how to use or customize
5. **List Common Issues**: Include troubleshooting section

## Style Guide

### File Naming

- Use kebab-case: `mobile-navbar-animations.md`
- Be descriptive: `jwt-auth-refresh-tokens.md` not `auth.md`
- Include framework when relevant: `infinite-scroll-react.md`

### Markdown Formatting

```markdown
# Main Title (Component/Feature Name)

## Section Headers (Use Level 2)

### Subsection Headers (Use Level 3)

- Use bullet points for lists
- Keep line length reasonable (around 80-120 chars)
- Use code blocks with language specification
```

### Code Blocks

Always specify the language:

````markdown
```typescript
// TypeScript code here
```

```bash
npm install package-name
```
````

### Metadata Format

Include this at the top of your prompt file:

```yaml
---
title: "Mobile Navbar with Animations"
category: "ui-components"
subcategory: "navigation"
frameworks: ["Next.js", "React", "Tailwind CSS", "shadcn/ui"]
difficulty: "intermediate"
timeEstimate: "30 minutes"
testedWith: ["Claude 3.5", "GPT-4", "Cursor"]
author: "YourGitHubUsername"
dateCreated: "2024-01-15"
lastUpdated: "2024-01-15"
tags: ["mobile", "responsive", "animation", "hamburger-menu"]
---
```

## Commit Messages

We follow conventional commits:

- `feat:` New prompt or feature
- `fix:` Fix an issue in existing prompt
- `docs:` Documentation changes
- `style:` Formatting, missing semi-colons, etc
- `refactor:` Restructuring without changing functionality
- `test:` Adding tests or examples
- `chore:` Maintenance tasks

Examples:
```
feat: add JWT authentication prompt for Node.js
fix: correct package installation command in navbar guide
docs: improve troubleshooting section for infinite scroll
```

## Pull Request Process

1. **Fork the Repository**
   ```bash
   git fork https://github.com/yourusername/prompts-that-make-nice-stuff
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-prompt-name
   ```

3. **Make Your Changes**
   - Add your prompt using the template
   - Test it thoroughly
   - Update any relevant documentation

4. **Validate Your Prompt** (if validator is available)
   ```bash
   npm run validate prompts/your-category/your-prompt.md
   ```

5. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "feat: add your-prompt-name"
   ```

6. **Push to Your Fork**
   ```bash
   git push origin feature/your-prompt-name
   ```

7. **Create a Pull Request**
   - Use a clear title
   - Fill out the PR template
   - Link any related issues
   - Include test results

### PR Review Process

Your PR will be reviewed for:
- Compliance with our template
- Quality and completeness
- Testing verification
- Appropriate categorization

We aim to review PRs within 3-5 days. Please be patient and responsive to feedback!

## Recognition

Contributors will be:
- Added to our Contributors list
- Credited in the prompt metadata
- Featured in our monthly highlights (for exceptional contributions)

## Questions?

Feel free to:
- Open an issue for clarification
- Start a discussion in our [Discussions](https://github.com/yourusername/prompts-that-make-nice-stuff/discussions) section
- Reach out on our Discord server

---

Thank you for helping make AI-assisted development better for everyone! 🚀