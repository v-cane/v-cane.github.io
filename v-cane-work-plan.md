# VCane site work plan

*Drafted December 10, 2026. Spec of record: `v-cane-site-requirements.md`.*

## How we'll work

- Each step below becomes a GitHub issue in `v-cane/v-cane.github.io` once the repo exists. Each issue has a Summary, Scope, Dependencies, Test plan, and Reference (the spec section it implements).
- Development happens on a long-lived `dev` branch, and GitHub Pages serves the site from `dev`. Pushing to `dev` rebuilds the live site for testing, so the Pages source never has to be switched. (Steps 1–3 used per-step feature branches; we switched to `dev` on December 10, 2026.)
- Each step gets its own pull request from `dev` into `main`, which closes that step's issue. Only one step is in progress at a time. Josh approves each merge; `main` is the reviewed version of the site.
- After each merge, `dev` is fast-forwarded to `main` so the next pull request shows only the new step's changes. Never delete `dev` while Pages serves it: GitHub Pages turns off entirely if its source branch is deleted.
- After each push, wait until the Pages build reports "built" for that commit before saying the site is ready to test.
- Each pull request description includes a "Verified" section that lists the tests actually run (build output, accessibility tree, screenshots, zoom checks), not just what changed.
- When a step is merged, its spec items change from 🔲 to ✅.
- The `dev` branch is temporary, for the initial build-out only. When this plan is finished, Pages switches to `main` and `dev` is deleted. The student team doesn't contribute until then, and uses standard per-change branches and pull requests into `main` (see `CONTRIBUTING.md`).
- Until step 8, the site is served at `https://v-cane.github.io/`, so work in progress there doesn't affect vcane.org.

## Steps

### 1. Create the repo and a minimal live site

- **Summary:** turn the local folder into the site repo and get a placeholder page live on GitHub Pages.
- **Scope:**
  - Run `git init` in `C:\Users\joshu\Dropbox\VCane\v-cane-site` and create a public repo `v-cane/v-cane.github.io`
  - `_config.yml` (title, tag line, repo name, exclude the spec, the work plan and other internal files from the build), `Gemfile` for the GitHub Pages build, `.gitignore`
  - `LICENSE` (MIT, code) and `LICENSE-CONTENT` (CC BY 4.0, content)
  - A short `README.md`
  - A placeholder `index.md`
  - Turn on GitHub Pages from `main`
- **Dependencies:** none.
- **Test plan:** the Pages build succeeds, `https://v-cane.github.io/` shows the placeholder, and the spec and work plan are not published (their URLs return 404).
- **Reference:** Background › The basics.

### 2. Site template: banner, nav, layout and styles

- **Summary:** build the shared layout every page uses, with stub pages so the nav can be tested.
- **Scope:**
  - Default layout: skip link, banner (H1 "VCane" plus tag line, text only), main nav, main, and a footer placeholder
  - Main nav: a "Main" nav landmark containing a list, with `aria-current="page"` plus a non-color visual cue on the current page
  - Responsive CSS: vertical left sidebar on wide screens; a wrapping horizontal row on narrow screens and at high zoom
  - Screen reader focus moves to the first H2 when a page loads (adapted from CAOS)
  - Browser tab title format
  - High-contrast palette, sans-serif font at 16px minimum, visible focus indicator
  - Stub pages so every nav link works: Purpose, How it Works, Community, FAQs, each with only an H2 title
- **Dependencies:** step 1.
- **Test plan:**
  - NVDA: landmarks, the list in the nav, "current page" announced, the skip link works, focus lands on the H2 when a page loads, and the heading order is correct
  - Browser zoom at 200% and 400%: the nav becomes a wrapping row and there's no sideways scrolling
  - A narrow (phone-sized) window
  - Contrast check of every color pair (4.5:1 minimum)
  - Keyboard-only pass
- **Reference:** Site template; Site accessibility requirements; Visual design.

### 3. Footer

- **Summary:** fill in the footer.
- **Scope:**
  - Accessibility statement link (pointing to a stub page until step 5)
  - Build date and time in Pacific time, in a readable format
  - License line linking both licenses
  - A "File an issue" link that opens a new GitHub issue with the title and body pre-filled with the current page's name and URL
- **Dependencies:** step 2.
- **Test plan:**
  - On the live Pages build, the timestamp shows the correct Pacific time. Test this live, because GitHub's build servers run in UTC.
  - The issue link opens with the correct pre-filled text on several pages.
  - NVDA reads the footer landmark and its links clearly.
- **Reference:** Site template › Footer.

### 4. Page content

- **Summary:** fill in the home page and the other pages from the spec.
- **Scope:**
  - Home: the disclaimer and the "What it is", "How it works" and "Who and where" sections as H2s, plus a line saying the showcase location is to be announced
  - Purpose, How it Works and FAQs: a short "coming soon" note; How it Works also gets its five subsection headings
  - Community: the contributor list, plus the "Join the Community" text with a link to https://github.com/v-cane
- **Dependencies:** step 2.
- **Test plan:**
  - The text matches the spec
  - Heading structure with NVDA: the home page starts at H2, and other pages have an H2 title followed by H3s
  - All links work
- **Reference:** Content.

### 5. Accessibility statement

- **Summary:** a short statement adapted from the CAOS one.
- **Scope:** `accessibility.md` covering our commitment, what we've done, known limitations, and how to report a problem.
- **Dependencies:** step 3.
- **Review gate:** Josh reviews the text locally **before it is committed or pushed**.
- **Test plan:** the footer link reaches the page, and it uses the template correctly.
- **Reference:** Content › Accessibility Statement.

### 6. 404 page and contributor guide

- **Summary:** finishing pieces for maintenance.
- **Scope:**
  - A `404.html` page in the site template, with a link to the home page
  - `CONTRIBUTING.md` for the students: how to edit a page in Markdown, add an image with alt text, open a pull request, and preview changes
  - Optional: a GitHub issue template, if one helps the footer link
- **Dependencies:** step 2.
- **Test plan:**
  - A made-up URL on the live site shows the 404 page
  - Josh reads `CONTRIBUTING.md` for clarity
- **Reference:** Site template; Site maintenance and contributors.

### 7. Launch review

- **Summary:** a full accessibility and quality pass on `v-cane.github.io` before the domain switch.
- **Scope:** NVDA walkthrough of every page; 200% and 400% zoom; phone width; contrast audit; link check; every spec item marked ✅ or deliberately deferred.
- **Dependencies:** steps 2–6.
- **Test plan:** Josh's own NVDA pass is the final sign-off.
- **Reference:** whole spec.

### 8. Connect vcane.org

- **Summary:** serve the site at vcane.org.
- **Scope:**
  - Verify vcane.org for the `v-cane` organization in GitHub's settings, to protect against domain takeover
  - Add a `CNAME` file and set the custom domain in Pages settings
  - DNS records at the domain registrar: A/AAAA records for the root domain and a CNAME record for `www`
  - Enforce HTTPS once the certificate is issued
- **Dependencies:** step 7.
- **Josh's part:** the DNS changes, because they're made at the registrar, under your account.
- **Pages source:** decided December 10, 2026: Pages keeps serving `dev` until this work plan is finished. At the end of the plan, switch Pages to `main` for good, **then** delete `dev` (in that order: deleting a branch Pages is serving turns Pages off).
- **Test plan:**
  - `https://vcane.org` and `https://www.vcane.org` both load the site over HTTPS
  - `v-cane.github.io` redirects to vcane.org
  - The footer issue links and other internal links still work
- **Reference:** Background › The basics.

## After launch

- Switch GitHub Pages to serve `main`, then delete the `dev` branch

- Fill in the Purpose page (Josh)
- How it Works content from the students, through pull requests
- FAQs
- Logo in the banner, with alt text
- Contributor roles and photos, if wanted
- Showcase location
