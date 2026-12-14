# Prompt 3: Paper → Next.js

Turns the kit into a Next.js page using the tokens as CSS variables.

**You need:** Paper MCP connected to an agent that can write files (Claude Code, Cursor, etc.), run inside a fresh Next.js project (`npx create-next-app@latest`).

```
Read the design tokens and the "example-section" artboard from the Paper file
"Paper Starter Kit by Stefan Ivic".

In this Next.js project (App Router, Tailwind v4):
1. Add the tokens to app/globals.css as a Tailwind @theme block.
   (Or copy tokens/tailwind-theme.css from the GitHub repo.)
2. Load Poppins and Playfair Display with next/font/google.
3. Build the example section as a reusable component in
   components/ExampleSection.tsx, with the title, paragraph, image and
   button text as props.
4. Show it on the home page.
5. Make it responsive: use the -mobile heading sizes below 767px.

Use only token values, no hard-coded colors or sizes.
```
