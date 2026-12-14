# CLAUDE.md

Alpine Digital's site: one trust-building page for the company behind Mortar.
SvelteKit 3, Tailwind v4, prerendered, on Cloudflare Workers. `README.md`
covers running and deploying.

Who the site is for, what it may claim and its brand commitments are in the
Linear document "alpinedigital.com.au site brief"
(https://linear.app/alpinedigital/document/alpinedigitalcomau-site-brief-551aa18a1cb4).
Read it before changing copy or design, and give it to any design skill that
asks for a product brief.

Run commands through `nix develop -c` (or direnv): `pnpm dev`, `pnpm check`,
`pnpm exec oxfmt .`, `pnpm build`.

## Code map

```
src/
  app.css            the tokens (Mortar's page in the dark) and classes: .wrap, .display, .m-num, .lede, .link, .m-btn, .tap, .rise
  lib/company.ts     every fact the site states: COMPANY, MORTAR, FOUNDER, TPN, abnLookup()
  lib/components/    Logo, Nav, Footer, Arrow, Email (breaks after the @)
  routes/+page.svelte   the page: why the company exists, what it makes, who is behind it, its data commitments and its details
www/                 a second worker: www → the bare domain
```

## Rules

- **Say only what is true.** Every fact comes from `src/lib/company.ts`, and a
  claim about Mortar must already be on mortar.cc
  (`~/projects/tpn/apps/mortar-site`). No customers, testimonials, awards,
  figures or dates that are not real. An empty field is not shown.
- **Mortar is the only product.** Never suggest services or other work.
- **Colour.** Night ground, ice white (#EAEFF6, the logo's) and greys leaning
  to it. Ice is the one accent and means "act here". No other hue.
- **Mortar's logo is only pure white on pure black**, never on the night
  ground. The page doesn't show it today.
- **One typeface.** Instrument Sans for everything; Geist Mono only for labels
  and data, never a sentence. No label above a headline.
- **The page reads in full without JavaScript**, and motion respects
  `prefers-reduced-motion`.
- **Don't guess a person's pronouns in copy.** Use the name.
- **Plans start in Linear.** Plans, research, ideas, todos, product briefs and
  specs go in Linear (workspace alpinedigital), not in this repo. Docs here
  are only about the code: `README.md` and `CLAUDE.md`.
