---
name: Yessine Profile README
description: A GitHub-native field guide to experience, selected work, and skills.
---

# Design System: Yessine Profile README

## Overview

**Creative North Star: "The Engineering Field Guide"**

The profile uses GitHub's native Markdown rendering as its visual material. A text-first identity and compact anchor index lead into selected project evidence, experience, skills, credentials, and the complete repository archive. Native headings and disclosures create hierarchy without introducing a second design language.

The reading surface inherits GitHub's active light or dark theme. The only fixed-color visuals are the two remote activity images, kept together at the end of the profile.

**Key Characteristics:**
- One clear identity and contact row, with direct section navigation.
- Selected project work appears before the full repository index.
- Native Markdown and HTML provide the layout; no custom CSS or decorative badge stack.
- The long repository list is available through semantic disclosures.

## Colors

The document does not define page colors; GitHub supplies the surface, text, and link colors. The external activity images retain their own dark navy background (`#07111C`), cyan accent (`#00D9FF`), and light text (`#C9D1D9`) as an isolated pair.

**The Native Surface Rule.** Keep profile text theme-aware. Do not spread the activity images' fixed colors into the rest of the README.

## Typography

- **Display Font:** GitHub's Markdown heading style
- **Body Font:** GitHub's native interface font
- **Label/Mono Font:** GitHub's inline-code style, reserved for technologies

**Character:** Use the platform's familiar text scale rather than importing a new font or typographic theme. One H1 names the profile; H2 headings mark the main sections; H3 headings identify projects, roles, and background subsections.

### Hierarchy
- **Display:** One H1 for the profile name.
- **Headline:** H2 for major profile sections.
- **Title:** H3 for roles, projects, and background subsections.
- **Body:** Native Markdown paragraphs and lists.
- **Label:** Inline code for technology names only.

**The One H1 Rule.** Keep the profile name as the only top-level heading.

## Layout

Use a single-column reading path. The opening groups the name, role line, text links, location, and section anchors. The profile summary is followed by selected work, experience, background, practice areas, skills, the repository index, activity, and contact. Keep related details close; use whitespace and occasional horizontal rules to separate major groups.

The current-focus list and repository categories use native `<details>` disclosures. Links and text wrap naturally at narrow widths; avoid multi-column tables. The two activity images share a row at half width and remain confined to the final activity section.

## Elevation & Depth

The README has no authored shadows or layered surfaces. Hierarchy comes from Markdown heading levels, spacing, and disclosure state. The activity visuals are externally rendered image cards and are not a pattern to repeat elsewhere.

## Shapes

No custom radii, borders, or clipping are authored. Preserve GitHub's native disclosure, link, and image treatment.

## Components

### Anchor navigation
- **Character:** A compact row of descriptive text links near the profile header.
- **Behavior:** Links navigate to section headings; allow the row to wrap naturally on narrow screens.

### Disclosure groups
- **Character:** Native `<details>` and `<summary>` for optional lists.
- **Use:** Keep the current-focus details and complete repository categories available without making the first read a long inventory.

### Technology labels
- **Character:** Inline code spans.
- **Use:** Reserve monospace styling for language and tool names.

### Activity images
- **Character:** Two remote SVG data panels in one isolated group.
- **Constraint:** Keep the stats URL on its normal GraphQL contribution count; do not enable the fragile all-commits REST search option.

## Do's and Don'ts

### Do:
- **Do** keep professional claims and link destinations grounded in the existing profile.
- **Do** keep the project evidence ahead of the long repository archive.
- **Do** use semantic headings, descriptive links, and meaningful image alternatives.

### Don't:
- **Don't** restore the animated banner or image-badge contact row.
- **Don't** introduce custom CSS, multi-column tables, or generic card grids.
- **Don't** add external activity widgets or re-enable `include_all_commits=true`.
