# Instructions for Claude and developers

This file is read automatically by Claude Code. Keep it current: when you finish a task, update "State of this repo" (date, what changed, what is left) in the same commit.

## State of this repo (updated 2026-12-25)

- 2026-12-25: `/ko` is registered whenever the plan has the queue, not only with `publicJoin` (the guest's SMS link `/ko#<token>`; `src/App.tsx`, test in `src/App.test.tsx`). Released together with site-kit 0.17.0: with an older kit the page still says there is no queue.
- IT-hjälparna Nordic AB's site (Booqy's own test organisation), created from site-template on 2026-11-18. Dev preview: https://it-hjalparna-nordic-ab.dev.booqy.se (`booqy.json` dev.previewUrl). Production from `main` (prod account, https://it-hjalparna-nordic-ab.booqy.se).
- Uses site-kit 0.8.2 (`package.json`): catering v2 with totals only (guests see exkl. moms, moms and totalt, never per-dish prices), buttons without glow or hover lift.
- 2026-11-30: `main` (one "Initialize main" commit) is merged into `dev` with `--allow-unrelated-histories` (dev's content kept), so the two now share history and `dev` goes to `main` by an ordinary PR.
- 2026-11-30: `src/`, `vite.config.ts` and `docs/` brought up to date with site-template `dev` (`b2b65a7`): measured top bar (`src/shared/headerFit.ts`), kit `LanguagePicker` and branded location `Select`, dev-only example data (`src/devPlaceholders/`), one arrow pointer (`src/quality.css`), flat buttons with their guard test (`src/shared/buttonCss.test.ts`), build commit meta tag. The checkbox override and the `src/shared/lang.tsx` bridge are gone (site-kit 0.5.0 and later have both).
- Nothing in progress; the repo is free to take over.

## Rules for every BooqyCustomers repo

Booqy is a multi-tenant restaurant SaaS (booking, ordering, catering, marketing). Each `site-<slug>` repo is one restaurant's own website: only the look (layout, pages, styles). Booking, menu, ordering, payment, catering and GDPR pages come from the npm package `@bookingsystemadvancedorg/site-kit` (repo `BookingSystemAdvancedOrg/site-kit`). Read `README.md` and `docs/DATA-RULES.md` before changing anything.

**Branches and merging (avoid conflicts):**
- Only `dev` and `main` exist. Work on `dev`, or on a short-lived branch merged into `dev` the same day and then deleted. Never push directly to `main`; going live is a PR `dev` -> `main` that the Booqy owner approves.
- Before you start, and again before every push: `git fetch origin && git rebase origin/dev`. Keep commits small and focused; push each finished piece at once.
- Push to `dev` deploys to the dev preview (`https://<slug>.dev.booqy.se`); push to `main` deploys to production. Watch the `Deploy` run after every push and fix what you broke.
- `.github/` (workflows, Dependabot) belongs to the Booqy owner: propose changes, do not edit.

**Data:**
- `dev` only ever uses fake data: the restaurant's dev twin in the dev Booqy Admin (`https://restaurang.dev.booqy.se`) plus the dev-only example data in `src/devPlaceholders/` (only where the repo has it). Stripe is test mode (`4242 4242 4242 4242`).
- `main` only ever uses the restaurant's real production data. Production never shows example data.
- The restaurant enters its own location, menu, opening hours and contact details in its Booqy Admin. Never create or edit that data, not even in dev; if something is missing, rely on the placeholders and note it.
- Delete any test bookings or orders you create in dev right after the test.

**Copy and style:**
- All site copy is Swedish.
- Never use the em dash (U+2014) or en dash (U+2013), not even as HTML entities. Use a comma, colon, parentheses or a hyphen.
- Check every UI change yourself at phone (390), tablet (820) and desktop (1440) widths, in every theme the site has.
- Never put secrets in the repo (deploys use OIDC; `booqy.json` holds nothing secret).

**Consent checkboxes (owner decision 2026-11-19, applies to every site):**
- The booking terms box ("Jag godkänner bokningsvillkoren") starts unticked; the guest must tick it.
- The marketing consent box also starts unticked, always. A pre-ticked box is not valid consent under GDPR (CJEU Planet49). Never pre-tick it; raise sign-ups only with better wording.
- Both boxes must be visible without hover (site-kit 0.5.0 draws them so; check after every site-kit bump).

**site-kit and fixes that every site needs:**
- Anything every site needs belongs in site-kit, not here. A site-kit change also has to be copied to `customer-front-end/packages/site-kit` (CI sync check).
- Sites build from the published site-kit version in `package.json`. Publishing is a tag `vX.Y.Z` on site-kit `main`, done by the Booqy owner; then each site bumps the dependency (Dependabot opens the PR to `dev`).
- New sites need site-kit 0.3.0 or later: guest form posts go through AWS WAF via `/api/*` on the site's own domain.
- Guest links use the restaurant's own domain once it is live (`<slug>.booqy.se` then 301-redirects to it).

**Temporary overrides to remove later:**
- None. When a site needs a stopgap until a site-kit release has a fix, list it here with the file, the kit commit and the release that removes it, and delete it in the bump PR.

## Languages (sv, en, es, ar, fa)

The site can be switched between Swedish (default), English, Spanish, Arabic and Persian; site-kit translates everything (Amazon Translate). How it works for sites, with the rules for names, one-sentence strings, right-to-left CSS and the header, is described in `site-template` (`CLAUDE.md`, section "Languages"); in this site the pieces are the kit's `LanguagePicker` in `src/shared/CustomerLayout.tsx` (picker slot `.site-header-lang`, `translate="no"` on brand, location, address, legal name, org number) and the section "Språk" at the end of `src/site.css`.
