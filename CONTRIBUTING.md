# Contributing to the VCane website

Thank you for helping build the VCane website. This guide explains how to edit pages, add images, and propose your changes. You don't need to know HTML or Jekyll: every page is a plain Markdown file.

## How the site is organized

| Page | File |
|---|---|
| Home | `index.md` |
| Purpose | `purpose.md` |
| How it Works | `how-it-works.md` |
| Community | `community.md` |
| FAQs | `faqs.md` |
| Accessibility Statement | `accessibility.md` |

- Images go in `assets/images/`, in a folder named after the page, for example `assets/images/how-it-works/`.
- The navigation menu is listed in `_data/navigation.yml`. You won't usually need to change it.
- The layout, footer, and styles are in `_layouts/`, `_includes/`, and `assets/css/`. Please ask before changing these.

## Branches

- `dev` is where all work happens. The live test site, https://v-cane.github.io/, is built from `dev`, so changes there appear a minute or two after they are merged.
- `main` is the reviewed version of the site. Josh merges `dev` into `main`.
- **Always base your changes on `dev`, and open pull requests into `dev`, not `main`.**

## Writing a page

Each page file starts with a short header between `---` lines. Leave it as it is:

```
---
layout: default
title: How it Works
permalink: /how-it-works/
---
```

Below that, write in Markdown.

### Headings

Screen reader users navigate by headings, so the heading levels matter.

- The site adds the page title as a level 2 heading automatically. Don't repeat it.
- Start your own sections at level 3 (`###`), then use level 4 (`####`) for subsections.
- Don't skip levels (for example, don't go from `###` straight to `#####`).
- The home page is the exception: its sections start at level 2 (`##`).

### Links

Write link text that makes sense on its own, because screen reader users often list all the links on a page.

- Good: `Read the [VCane mechanics overview](https://example.org)`
- Avoid: `For the mechanics overview, [click here](https://example.org)`

### Images

Every image needs alternative text (alt text), a short description read by screen readers in place of the image.

```
![Exploded view of the VCane handle, showing two flywheels mounted side by side](/assets/images/how-it-works/handle-exploded.jpg)
```

- Describe what the image shows and why it matters, in a sentence or two. Don't start with "Image of".
- If a diagram or schematic holds information that a sentence can't cover, also describe it in the text of the page, so no information is only in the picture.
- Keep image files reasonably small (under about 500 KB) so pages load quickly.

### Colors and formatting

Don't use color alone to convey meaning, and don't add custom colors or fonts to a page. The site's styles already meet the contrast requirements.

## Proposing a change

### Option 1: edit on GitHub (no setup needed)

1. Go to https://github.com/v-cane/v-cane.github.io and switch to the `dev` branch with the branch selector.
2. Open the page file you want to change and choose the edit (pencil) button.
3. Make your changes, then choose "Commit changes".
4. Select "Create a new branch for this commit and start a pull request", give the branch a short name, and continue.
5. On the pull request page, make sure the base branch is `dev`, describe what you changed, and create the pull request.

To add an image this way, open the `assets/images/` folder on the `dev` branch, choose "Add file", then "Upload files", and follow the same steps.

### Option 2: work on your own computer

```
git clone https://github.com/v-cane/v-cane.github.io.git
cd v-cane.github.io
git checkout dev
git checkout -b my-change
```

Edit the files, preview them (see below), then commit, push your branch, and open a pull request into `dev`.

## Previewing your changes locally

You'll need Ruby and Bundler installed. Then, in the repository folder:

```
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000 in your browser. The preview updates automatically when you save a file.

## Before you open a pull request

- [ ] Headings start at the right level and don't skip levels.
- [ ] Every image has meaningful alt text.
- [ ] Link text makes sense on its own.
- [ ] Any information shown in a diagram is also in the text.
- [ ] The page builds and looks right in the local preview, if you can run one.

## Questions

If you're stuck or unsure about something, open an issue at https://github.com/v-cane/v-cane.github.io/issues and ask.

## License

By contributing, you agree that your written content and images are licensed under [CC BY 4.0](LICENSE-CONTENT) and any code under the [MIT License](LICENSE).
