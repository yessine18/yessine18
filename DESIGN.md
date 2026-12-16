---
name: Yessine Profile README
description: A colorful GitHub-native portfolio leading with project visuals.
---

# Design System: Yessine Profile README

## Overview

**Creative North Star: "The Signal Portfolio"**

The profile turns project evidence into the main event. A custom signal-field header establishes the visual identity, then real project artwork leads into concise descriptions and repository links. GitHub Markdown remains the structural system; images and color carry the expression.

The palette extends the established navy, cobalt, and cyan activity graphics with violet, coral, and signal yellow. The project images are pinned to a source commit in the author's own portfolio repository.

**Key Characteristics:**
- A centered identity and full-width signal illustration open the page.
- Three image-led case sections show the helpdesk, charity platform, and TerraNova environmental dashboard.
- Additional project descriptions and repository categories remain available below the featured work.
- GitHub-native headings, paragraphs, links, and disclosures keep the page readable without custom CSS.

## Colors

The SVG header uses ink navy (`#07111C`) and cobalt (`#102B57`) as its ground, with cyan (`#00D9FF`) signal traces and color bars in violet, coral, and yellow. GitHub supplies the README's text, link, and surface colors; project art supplies its own authentic colors.

**The Color-Field Rule.** Keep saturation in the signal illustration and project artwork. Leave prose on GitHub's theme-aware surface for contrast and legibility.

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

Open with one centered H1, the full-width signal illustration, role, location, languages, and direct contact links. A short anchor row leads into the profile and a single-column project sequence. Each featured project pairs its verified artwork with a heading, existing description, technology list, and existing repository destination where available. Supporting experience, credentials, practice areas, skills, repository archive, activity, highlights, and contact follow.

The current-focus list, additional projects, and repository categories use native `<details>` disclosures. Markdown images scale with the content width, and text remains in the normal document flow for narrow screens. The two activity images stay together at the end.

## Elevation & Depth

The README has no authored shadows or layered surfaces. Hierarchy comes from the hero artwork, project imagery, heading levels, spacing, and disclosure state. Avoid repeating generic card chrome; let each project's actual visual serve as its own color field.

## Shapes

The hero SVG uses crisp rectangular color bars, signal paths, and circular nodes. No custom radii, borders, or clipping are authored in Markdown. Preserve GitHub's native disclosure, link, and image treatment.

## Components

### Signal header
- **Character:** A local, static SVG with an ink-navy field, connected cyan traces, and saturated color bars.
- **Behavior:** Decorative and non-interactive; the name and role remain selectable HTML text.

### Project showcases
- **Character:** Full-width, authentic project artwork followed by its existing project title, description, technology list, and repository link when available.
- **Use:** Keep the strongest three projects visible; retain the rest in the additional-project disclosure.

### Disclosure groups
- **Character:** Native `<details>` and `<summary>` for optional lists.
- **Use:** Keep current focus, additional project details, and repository categories available without burying the visual showcase.

### Technology labels
- **Character:** Inline code spans.
- **Use:** Reserve monospace styling for language and tool names.

### Activity images
- **Character:** Two remote SVG data panels in one isolated group.
- **Constraint:** Keep the stats URL on its normal GraphQL contribution count; do not enable the fragile all-commits REST search option.

## Do's and Don'ts

### Do:
- **Do** keep professional claims and link destinations grounded in the existing profile.
- **Do** use actual, verified project artwork and meaningful alt text.
- **Do** keep project evidence ahead of the long repository archive.
- **Do** keep the headline, descriptions, and links readable in GitHub's native rendering.

### Don't:
- **Don't** turn the project gallery into an indiscriminate badge wall.
- **Don't** introduce custom CSS, multi-column tables, or invented project mockups.
- **Don't** add external activity widgets or re-enable `include_all_commits=true`.
