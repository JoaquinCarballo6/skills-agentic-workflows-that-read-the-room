# How Step Ordering Works in Agentic Workflows

## The Short Answer

In GitHub Agentic Workflows (like the `manage-mona-site.prompt.md` file), **step 2 comes after step 1 because the markdown instructions are naturally sequential and are interpreted by an AI agent as a procedural flow.**

There is no explicit separate rule declaring "step 1 before step 2" — instead, the **numbering itself and the logical flow of the markdown establish the execution order**.

---

## The System: GitHub Agentic Workflows

GitHub Agentic Workflows are AI-powered automation defined in markdown files that run as GitHub Actions workflows. Here's how they work:

### Two Parts:
1. **YAML Frontmatter** — Configuration (triggers, permissions, tools, safe outputs)
2. **Markdown Body** — Natural language instructions for the AI agent

### How It Works:
1. You write markdown instructions in `.github/workflows/your-workflow.md`
2. The `gh aw compile` command converts this markdown into a `.lock.yml` GitHub Actions workflow
3. The compiled workflow runs a coding agent (GitHub Copilot, Claude, etc.) inside GitHub Actions
4. The agent reads your markdown instructions and executes them

---

## Why Steps Are Sequential

In your `manage-mona-site.prompt.md` file, the **Behavior** section uses numbered lists:

```markdown
### If I ask for `start`

1. Check whether the site is already running on the requested port.
2. If it is already this Astro site, tell me it is running and report the URL.
3. Otherwise, start the Astro dev server from `site/`.
4. Verify the homepage responds over HTTP.
```

### How the Agent Interprets This:

The AI agent reads these markdown instructions and understands them as:
- A **procedural sequence** where each step depends on context from previous steps
- **Conditional logic** (note the "If" in step 2 — it depends on the result of step 1)
- **Natural dependencies** (you can't verify the site responds if you haven't started it in step 3)

The agent follows this like a human would: **in order, with each step informing the next.**

---

## Key Point: It's Natural Language, Not a Formal Specification

The markdown uses **natural conventions** that both humans and AI agents understand:

- **Numbered lists** (`1.`, `2.`, `3.`) imply sequential execution
- **Conditional statements** ("If...", "Otherwise...") create branching logic
- **Logical dependencies** are implicit in the instructions themselves

The agent doesn't need an explicit rule saying "do step 1 before step 2" because:
1. The numbers indicate order
2. The logic shows dependencies
3. The language is written as procedural instructions

This is fundamentally different from traditional GitHub Actions workflows, which use YAML with explicit `needs:` declarations to define dependencies.

---

## The Compilation Process

When you run `gh aw compile`:

1. The markdown instructions are read
2. A prompt is constructed from the YAML frontmatter and markdown body
3. This prompt is embedded in the generated `.lock.yml` workflow file
4. At runtime, the AI agent receives these instructions and follows them sequentially

The **markdown format is preserved** so you can edit instructions on GitHub.com without recompilation.

---

## Why This Design?

This natural-language approach allows you to:
- **Write like you're instructing a colleague** — clear, human-readable procedural steps
- **Avoid complex YAML syntax** — no need for `needs:`, `if:`, `matrix:`, etc.
- **Let the agent handle edge cases** — the AI understands context and can adapt
- **Keep instructions maintainable** — anyone can read and understand the workflow

---

## References

- **GitHub Agentic Workflows Documentation:** https://github.github.com/gh-aw/
- **Markdown Instructions Reference:** https://github.github.com/gh-aw/reference/markdown/
- **Creating Workflows Guide:** https://github.github.com/gh-aw/setup/creating-workflows/

The markdown body is "loaded at runtime, so you can edit instructions directly on GitHub.com without recompilation."
