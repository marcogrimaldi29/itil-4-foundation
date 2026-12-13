# Accessibility

I want everyone preparing for the ITIL 4 Foundation exam to be able to read and get around these notes, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a visible focus outline. A **Skip to main content** link comes first on every page and appears when it takes focus. **Previous** and **Next** buttons lead to the neighbouring pages, and a **Back to top** button closes every page. Nothing hidden can take focus. Wide tables that scroll sideways on small screens can take keyboard focus, so you can scroll them with the arrow keys, and each one is named after the heading above it.
- **Search:** the search box has a text label, results appear as you type, each result is an ordinary link, and the arrow keys move through them.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, search, main content and footer, with one footer per page. The Previous and Next buttons are a labelled navigation region, read as "Previous: …" and "Next: …". Headings follow in order without skipping levels. Table header cells all have text, and the checkboxes in the final exam checklist are named after their questions.
- **Images and diagrams:** every image has alt text. Each diagram sits in a figure with a caption that sums up what it shows, and a screen reader announces that caption as the diagram's name.
- **Colour and contrast:** the site uses a single dark theme. All text, including the text inside diagrams, search results and buttons, meets the WCAG AA contrast ratio of 4.5:1. Links in running text are underlined, so colour is never the only way to spot them.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways. The sidebar folds into a menu button.
- **Print:** printing drops the sidebar and the header and uses the full page width for the notes.

## 🔍 Latest Check

**December 10, 2026.** I checked all nine pages (the home page and pages 01 to 08) with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320 pixels, loading each page fresh and waiting until every diagram had rendered. The site has only a dark theme, so there was no second theme to check. I also ran it with search results showing, with a result selected with the arrow keys and with the navigation menu open on a narrow screen.

Axe can't measure text inside diagrams, on gradients or in generated content, so I measured that text myself: every label in all 35 diagrams against the shape behind it, the **Start Studying** button, the numbers in numbered lists and the sidebar links. By hand, I also checked tab order and focus, tabbing backwards from the top of a page, that nothing invisible can take focus, reflow at 320 pixels, keyboard access to tables that scroll sideways, and the markup of tables and diagrams, alt text and heading levels.

The first pass, on the live site, found these WCAG failures:

- **Contrast (1.4.3):** the footer disclaimer (2.18:1), the theme credit on narrow screens (4.13:1), search result titles and highlights (1.92 to 3.72:1), the **Start Studying** button (2.67 to 3.33:1), and text in diagrams: the two timeline charts (1.35 to 2.63:1), one section colour in the four mind maps (2.57:1) and the largest slice of the home page pie chart (4.04:1)
- **Info and relationships (1.3.1):** two tables on the Seven Practices page had an empty header cell
- **Keyboard (2.1.1):** on narrow screens, tables that scroll sideways and contain no links couldn't take keyboard focus, on the Guiding Principles and Four Dimensions pages
- **Name, role and value (4.1.2):** none of the 35 diagrams had an accessible name, and the 16 checkboxes in the final exam checklist had no name

It also found one best-practice issue: the theme's sidebar footer was a second footer landmark on every page.

All of them were fixed. A re-check of the same pages, widths and states found no violations, and every measured text now reaches at least 4.5:1.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in the text around it, but it can't follow the diagram's structure box by box.
- **The pie chart's legend matches by colour.** The marks for each learning outcome are also listed in the table on the home page.
- **Wide tables scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **Dark theme only.** There's no light theme, so the site doesn't follow a light setting on your device.
- **English only.** The notes follow the English edition of the ITIL 4 Foundation material.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/itil-4-foundation/issues/new?template=ISSUE_TEMPLATE.md), mark **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: ITIL 4 Foundation Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/itil-4-foundation/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 10, 2026.*
