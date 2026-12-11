# Requirements for the VCane web site

*Last updated: December 10, 2026. Items marked ✅ are complete; items marked 🔲 are still pending. Content placeholders in [brackets] are to be developed after launch.*

## Background

This section describes the overall requirements for the site.

### The basics

- ✅ GitHub organization: `v-cane`
- ✅ Site repository: `v-cane/v-cane.github.io` (the organization site), local clone at `C:\Users\joshu\Dropbox\VCane\v-cane-site`
- ✅ Built with Jekyll on GitHub Pages
- ✅ Custom domain: vcane.org (we own it), configured with a `CNAME` file and DNS records, HTTPS enforced
- ✅ This requirements file lives in the repo root and is excluded from the Jekyll build (internal document, not a published page)
- ✅ The site's starting point is the CAOS site (`center4aos/caostest`): reuse its accessibility patterns, footer feedback link, and build setup, adapted to the VCane layout below
- ✅ No analytics, tracking, or cookies

### Site template (applies to all pages)

- ✅ Banner: VCane logo (when available) and "VCane" as the H1, with the tag line "Virtual Contactless Haptic Wayfinding for Blind Travelers". Until a logo file exists, the banner is text only. (Text-only banner done; logo deferred until a file exists.)
- ✅ Skip to main content link
- ✅ Navigation menu, listing the pages in site-map order
  - Markup: a `<nav aria-label="Main">` landmark containing a plain list of links; no heading inside the nav
  - Source order: banner, nav, main, footer (screen reader reading order is the same at every screen width)
  - Wide screens: vertical menu in a left sidebar. The sidebar may stay fixed while the page scrolls only on wide screens.
  - Narrow screens and high browser zoom (200–400%): the sidebar goes away and the links become a horizontal row above the main content, wrapping onto more lines as needed. CSS only, no JavaScript, and no hidden or collapsed menu.
  - Links in the horizontal row keep enough padding and spacing to be easy targets for touch and for low-vision users
  - Content reflows without horizontal scrolling at 400% zoom
  - Testing: NVDA, plus browser zoom at 200% and 400%
- ✅ Each page except the home page has its title as an H2, with H3 and deeper used for structure within the page
- ✅ The home page has no page-title heading; its sections are H2s
- ✅ When a page loads, screen reader focus is placed on the first H2 of the main content (as on the CAOS site)
- ✅ Browser tab title: "[Page name] — VCane" (home page: "VCane — Virtual Contactless Haptic Wayfinding for Blind Travelers")
- ✅ Footer contains:
  - Link to the accessibility statement
  - Date and time of the latest site build, in Pacific time, in a readable format such as "December 10, 2026, 1:48 PM PT"
  - License: content under CC BY 4.0, site code under the MIT License (`LICENSE-CONTENT` and `LICENSE` files in the repo)
  - "File an issue" link that opens a new GitHub issue in the site repo, with the issue title and body pre-filled with the current page's name and URL (as on the CAOS site). It opens in a new tab, with the hover text (and screen reader description) "Opens in a new tab". This is the only link on the site that opens in a new tab. There is no contact form; the accessibility statement also gives accessibility@vcane.org for people who don't use GitHub.
- ✅ A 404 page using the site template, with a link to the home page

### Visual design

- ✅ Simple, clean, high-contrast palette. No brand colors have been chosen yet; colors must meet the contrast requirement below and can be changed later.

### Site accessibility requirements

- ✅ Screen reader usability everywhere. Usability matters more than technical compliance. (Confirmed by Josh's NVDA pass, December 10, 2026, including the footer issue link announcing "opens in a new tab" on focus.)
- ✅ 4.5:1 minimum contrast for all text and for meaningful non-text elements
- ✅ Sans-serif font, minimum 12pt (16px) body text
- ✅ All graphics include alt text (no images yet; `CONTRIBUTING.md` requires alt text for new ones)
- ✅ The navigation menu shows the current page both visually (color plus a non-color cue such as bold or an underline) and to screen readers (`aria-current="page"`)
- ✅ Full keyboard access with a visible focus indicator
- ✅ Landmarks: banner, navigation, main, and footer (contentinfo)
- ✅ Accessibility statement link leads to `accessibility.md`
- Media accessibility (captions, audio description) is not a requirement at this stage.

### Not needed

- Blog
- Calendar
- Contact page
- Safety notice

### Site maintenance and contributors

- ✅ Page content is written in Markdown so that non-developers can edit it
- ✅ The M.Eng students may contribute content (especially How it Works) through pull requests from their own branches into `main`. A short `CONTRIBUTING.md` in the repo explains how to edit a page, add an image with alt text, and preview changes.

## Content

### Site map

- ✅ Home: why, how, who, when, where
- ✅ Purpose: expanded use cases
- ✅ How it Works: mechanics, sensors, UX
- ✅ Community: the Berkeley team, invitation to contribute
- ✅ FAQs
- ✅ Accessibility Statement (linked from the footer, not listed in the navigation menu)

Pages without finished content go live at launch with a short note saying that content is coming soon, so the site's structure is visible from the start.

### Home page

The home page's section headings match the navigation items, and each heading is a link to that page. The disclaimer is the last section and appears on the home page only.

#### Purpose (links to the Purpose page)

VCane is a hand-held, portable device that blind and visually impaired travelers can use to explore the physical world around them without coming into direct contact with those objects. Instead of the speech, sound, or vibration feedback commonly used in other wayfinding devices, VCane uses directional haptic feedback to simulate the experience of a white cane as you feel around the environment with the virtual cane. The length of the VCane is adjustable, and it can be used at short range (less than 1 meter) or long range (up to 10 meters). It can allow a person to follow a queue without touching the person ahead in line, or to explore across the facade of a building to locate steps, doorways, or obstacles.

#### How it Works (links to the How it Works page)

VCane includes a pair of flywheels inside the handle spinning in opposite directions. By adjusting the orientation of the flywheels, VCane can produce a force (or torque) in any needed direction. This simulates the feeling of a cane tip touching a surface, but there is no physical cane.

Instead of a physical touch, VCane uses an array of lidar sensors to measure how far away an object is, as well as how its surface is oriented relative to the virtual cane. A computer in the handle instantly turns this information into force feedback that simulates the virtual cane.

#### Community (links to the Community page)

VCane was conceived by Josh Miele and proposed to the Fung Institute at the University of California, Berkeley as an engineering capstone project for the 2026–27 cohort of Master of Engineering students. A team of four M.Eng students is spending two semesters developing and testing prototypes and working with users to understand the requirements and potential use cases for VCane. The capstone project showcase is on May 5, 2027, and is open to the public. [Location to be announced.]

#### Disclaimer

VCane is currently under development. It is a product concept with prototypes at various stages. The purpose of this project is to evaluate its potential for real-world use. VCane is not a product.

### Purpose

[Mostly for Josh to develop. Include appropriate disclaimers, explain the power of the white cane, and describe the primary VCane use cases. Open consideration of additional use cases.]

### How it Works

[This section is largely to be completed by the students. It should include explanatory text, schematics, illustrations, photos, etc. It should provide a thorough explanation without diving too deep into the weeds. People who want extreme detail should be directed to the project's GitHub organization.]

#### User Interface

#### Mechanics

#### Sensors

#### Mechatronic Integration

#### Other Considerations

### Community

The page opens with the same introductory text as the home page's Community section, as a starting point to be edited later.

#### Contributors

No roles or affiliations are listed yet.

- Aditya Chary
- Rachel J Reyes
- Kathleen Joan Scott
- Matthew Kevin Wibowo
- Joshua A. Miele

#### Join the Community

VCane is a disability-led open-source project. We welcome contributors and collaborators with and without disabilities, as well as potential users of the technology. Follow our project on GitHub to lend a hand or keep in touch.

"Follow our project on GitHub" links to the organization page, https://github.com/v-cane, until project repos exist.

### FAQs

[Content to be developed.]

### Accessibility Statement

- ✅ Adapted from the CAOS accessibility statement and kept very simple: our commitment, what we've done, known limitations, and how to report a problem (the "File an issue" link, or email to accessibility@vcane.org)
- ✅ Josh reviews the accessibility statement text before it is pushed to GitHub
