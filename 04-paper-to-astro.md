# Prompt 4: Paper → Astro

Turns the kit into an Astro page using plain CSS variables.

**You need:** Paper MCP connected to an agent that can write files, run inside a fresh Astro project (`npm create astro@latest`).

```
Read the design tokens and the "example-section" artboard from the Paper file
"Paper Starter Kit by Stefan Ivic".

In this Astro project:
1. Create src/styles/tokens.css with every token as a CSS variable in :root.
   (Or copy tokens/variables.css from the GitHub repo.)
2. Load Poppins and Playfair Display from Google Fonts in the base layout.
3. Build the example section as src/components/ExampleSection.astro, with
   the title, paragraph, image and button text as props.
4. Show it on src/pages/index.astro.
5. Make it responsive: use the -mobile heading sizes below 767px.

Use only token values, no hard-coded colors or sizes. No JavaScript
unless something actually needs it.
```
