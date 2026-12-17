# Look update

## Goal
Add a few small visual details in the spirit of Brittany Chiang's v2, without changing the dark schematic look or any site copy.

## Who
Hiring managers and freelance clients scanning the homepage.

## Taste references
- https://brittanychiang.com/
- https://v2.brittanychiang.com/

Borrow v2's project screenshots and short accent line. Do not borrow its photo backgrounds, parallax, timeline cards, or circular skill icons.

## Scope
- Show a real screenshot of each featured project in `FeaturedProjects.jsx`. `heroImage` is null for every project today, and the visual column is empty. Capture the screenshot from that project's own demo or repo. A smaller tablet or phone capture is optional, and only if it is a real capture of the same project.
- If a real screenshot cannot be captured, leave that project without an image. Do not use a placeholder, stock image, or invented mockup.
- Add one short `accent` hairline under the title in `SectionHeading.jsx`.
- Add a light hover on each project: a border or background shift using existing tokens. No shadow, glow, or radius.
- Add one TF mark at the bottom right of the footer, in the header monogram's corner-bracket style. It sits in the page, not fixed to the viewport. It lifts slightly on hover. It is decorative, not a link, and `aria-hidden`.
- Update `DESIGN.md` so real project screenshots are allowed. Keep the ban on stock photos and illustrations.

## Out of scope
- Any copy change, including Now, the project list, and DasFlow.
- A phone booth or TARDIS.
- A cursor spotlight. `DESIGN.md` bans gradients.
- Right-edge section dots. `SystemRail` already marks the left edge.
- Pushing to `main`.

## Acceptance criteria
1. At 1440px, each featured project with a captured screenshot shows that screenshot with its text. Projects without a real capture show no empty frame.
2. At 390px, screenshots stack with the text, and the page does not scroll sideways.
3. Every `SectionHeading` shows one short accent line under the title.
4. Hovering a project changes its border or background, with no shadow, glow, or rounded corners.
5. The footer shows one TF mark with corner brackets at the bottom right. It scrolls away with the page. Hover lifts it slightly, and `prefers-reduced-motion` keeps it still.
6. Fonts, colors, square edges, and existing buttons still match `DESIGN.md`.
7. Visible copy is unchanged from the current site.
8. `npm run lint` passes.
