# Prompt 2: Paper → Webflow (via MCP)

Builds the tokens and the example section in Webflow, using Finsweet's Client-First naming. The token names in this kit already follow Client-First, so they map straight to Webflow variables.

**You need:** Paper MCP and the Webflow MCP both connected, and the Webflow Designer open on a blank site (ideally the Client-First cloneable).

```
Read the design tokens from the Paper file "Paper Starter Kit by Stefan Ivic".

In my Webflow site:
1. Create a variable collection called "Paper Kit" with every color, size,
   spacing and radius token. Keep the token names, without the leading "--".
2. Set the site fonts to Poppins and Playfair Display (Google Fonts).
3. Rebuild the "example-section" artboard from the Wireframes page as a
   section on the Home page, using Client-First structure:
   section_example > padding-global > container-large > padding-section-medium
4. Bind every color, size and spacing to the variables from step 1.
   No hard-coded values.

Work in small batches (about 15 actions at a time) and stop after each
step so I can check it.
```

**Tip:** convert any images to WebP before you upload them to Webflow.
