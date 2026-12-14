# Paper Starter Kit by Stefan Ivic

A free starter file for [Paper](https://paper.design): a token-based style guide, a page structure for a full website project, and simple prompts that take the design to **Webflow**, **Next.js** or **Astro** through MCP.

Made by Stefan Ivić, founder of [Broworks](https://www.broworks.net), a senior Webflow agency.

![Style guide: typography](previews/style-guide-typography.png)

---

## Get the Paper file

**[Open the Paper file →] https://app.paper.design/file/01M9FYQXWZWGFAPEWHKT0W350T/PaG ** and duplicate it into your own Paper workspace.

The file has five pages, set up in the order you'd work through a real project:

| Page | What's in it |
|---|---|
| Sitemap | Empty, ready for your page structure |
| Wireframes | One example section built only from tokens |
| Art Direction | Empty, for moodboards and references |
| Style Guide | Typography and color, all linked to tokens |
| Final Designs | Empty, for your finished pages |

Prefer not to use Paper? Everything below works on its own too.

## What's in this repo

```
tokens/
  variables.css       CSS custom properties (:root), with the Google Fonts import
  tailwind-theme.css  The same tokens as a Tailwind v4 @theme block
  tokens.json         Raw export with types and descriptions
prompts/
  01-explore-the-file.md    Read-only check that your agent can see the file
  02-paper-to-webflow.md    Tokens + section into Webflow via MCP (Client-First)
  03-paper-to-nextjs.md     Tokens + section into a Next.js component
  04-paper-to-astro.md      Tokens + section into an Astro component
  05-rebrand-with-tokens.md Rebrand the whole kit by changing token values only
examples/
  example-section.html  The example section in plain HTML/CSS, using the tokens
previews/
  PNG exports of the style guide and the example section
```

## The design system

**Fonts** (both free on Google Fonts)
- Poppins for headings and body, 300 to 900
- Playfair Display Black Italic for highlighted words

**Color:** a blue-grey neutral scale (`neutral-lightest` to `neutral-darkest`), a yellow accent (`brand-yellow`), and a purple secondary pair. Color Scheme 1 maps them to text, background, foreground, border and accent.

**Type scale:** H1 to H6 with separate desktop and mobile sizes (H1 is 56px on desktop, 40px on mobile), plus five body sizes from 12px to 20px.

**Spacing, containers and breakpoints** follow [Finsweet's Client-First](https://finsweet.com/client-first/docs/variables), so the names match Webflow one to one: `padding-global`, `container-large`, `padding-section-medium`, and Webflow's 479 / 767 / 991px breakpoints.

![Style guide: color](previews/style-guide-color.png)

## Quick start

**Plain HTML/CSS:** link `tokens/variables.css` and use the variables:

```css
h1 { font-size: var(--text-h1); line-height: var(--leading-heading); }
.button { background: var(--color-neutral-darkest); border-radius: var(--radius-xlarge); }
```

**Tailwind v4:** add the theme after the Tailwind import:

```css
@import "tailwindcss";
@import "./tailwind-theme.css";
```

**With an AI agent:** connect Paper MCP to your agent (Claude, Cursor, etc.), open the file in Paper Desktop, and run the prompts in `prompts/` in order.

## Tips

- Check Paper's and Webflow's MCP docs for current features: [Paper tokens](https://paper.design/docs/tokens), [writing prompts for Webflow MCP](https://webflow.com/blog/writing-prompts-webflow-mcp)
- Draw every interactive state (hover, focus, active) and both desktop and mobile artboards before you ask an agent to build
- Keep MCP batches to about 15 actions so you can check the work as it goes
- Convert images to WebP before uploading them to Webflow

## More free resources

The kit and a video walkthrough are also on [broworks.net](https://www.broworks.net/resources/paper-design-starter-kit-for-webflow-next-js-astro), along with more [free Webflow resources](https://www.broworks.net/free-webflow-resources).

Need a Webflow site designed and built? [Talk to Broworks](https://www.broworks.net).

## License

MIT. Use it for personal and client projects, and fork and change it. A link back is appreciated, not required.
