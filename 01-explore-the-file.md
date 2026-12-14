# Prompt 1: Explore the file (read-only)

Start here. This checks that your AI agent is connected to Paper and can read the kit, without changing anything.

**You need:** Paper Desktop with the file open, and Paper MCP connected to your agent (Claude, Cursor, etc.).

```
Open the Paper file "Paper Starter Kit by Stefan Ivic".
Without changing anything, list:
1. Every page and the artboards on it
2. All design tokens, grouped by type (color, font, size, spacing, radius, breakpoint)
3. Which tokens the "example-section" artboard on the Wireframes page uses

Then tell me if anything in the example section uses a hard-coded value
instead of a token.
```

**What to expect:** a summary of 5 pages (Sitemap, Wireframes, Art Direction, Style Guide, Final Designs), about 80 tokens, and a note that the example section uses hard-coded black (`#000000`) for text and the button instead of `--color-neutral-darkest`.
