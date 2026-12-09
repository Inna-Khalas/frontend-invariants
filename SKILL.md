---
name: frontend-invariants
description: >
  Verifies a rendered UI change in a real browser: decorations stay on
  their owner, content stays in its container, truncated text can be read,
  controls are hittable and keyboard-reachable, states look different,
  layout settles, and motion, the URL, and each item's state stay correct
  on every frame. Use when implementing or fixing layout, animation, hover,
  focus, popovers, tooltips, routing, or a screen, and before reporting
  that UI work is done. When the user names a section, sweep every control
  in it: hover each tooltip trigger, including text labels, and follow each
  nav link, even if the diff did not touch them. Also use when the user
  only says "check the screen", "it jumps", or "looks wrong". By default
  write the full report. When the user asks for a short report, include
  only rows whose invariant is not pass. Don't use for API, store, or
  utility changes, for unit tests, or for building a component before a
  page is running.
---

# Frontend invariants

Tolerance is 1px unless the design budget says otherwise. Key items by `data-testid` or text, never by index. Compare portal decorations in viewport coordinates.

## Scope

The scope is the section the user named. A diff only adds states. It does not drop a control inside that section.

Before measuring, list every control in the scope:

- links, buttons, and anything that navigates, including card hits and the section's own navigation
- hover targets: anything that reveals a tooltip, `title`, underline, or other decoration on pointer enter. Text labels count. A badge tooltip does not cover a label tooltip next to it

Each control is its own state. A pass for the card does not cover a label inside it or a link on it. Hover the target even when no design file is open. Follow each link and check F12. A visible control is not a followed link.

## Sweep

Skip this when the diff renders nothing and the user named no section. Otherwise do it before saying the UI work is done.

1. Build the state list from the scope inventory. Add empty, long-text, and overflow states the diff can hit.
2. Open each state in the project's harness (`playwright.config.*`, Cypress, or Storybook) against the running dev server. If the repo already has a sweep that clicks the changed area on a fast and a slow profile and checks F9, F10, F12, F13, and F14, run that first. It is the floor. The states below are still required.
3. Reach the path, then apply the interaction inside that path.
4. Wait for `document.fonts.ready`, image load, and two frames after animations finish. Then measure F1–F10 and F13.
5. When the diff changes list order or identity, a transition, the URL, or focus, record every frame from the trigger until settle and check F11, F12, and F14 on each frame.
6. Write screenshots outside the repo. Open every screenshot, grouped by state, before reporting.

A jsdom test or an assertion on the last frame does not cover F11 or F14.

## States

A state is `{ id, data, viewport, path, interaction }`.

- **viewport.** Breakpoints the changed layout uses. If the project names none, use 390 and 1280.
- **path.** How the item is shown: inline, in a popover, after reveal, after resize. Reach it before interacting.
- **interaction.** One per control: hover for every hover target, click for every link and button, plus keyboard focus where F6 applies. Disabled is its own state when the control can be disabled.
- **data.** Fixture or route mock for that item. Include the empty, long-text, and overflow cases the diff can hit.

## Invariants

Check every one in every state.

| # | Invariant | How to measure |
|---|-----------|----------------|
| F1 | A decoration is attached to its owner: underline, focus ring, badge, tooltip arrow, active indicator | decoration rect vs owner rect: underline `top >= text.bottom - 1` and within `[left, right]`; ring encloses owner; arrow points at owner centre |
| F2 | The same item looks and behaves the same on every render path | compare computed styles and decoration rects of the item inline vs in popover / after reveal / after resize |
| F3 | Nothing leaves its container unless it is meant to scroll | child rect inside parent rect; `scrollWidth <= clientWidth` on non-scrolling boxes; no page horizontal scroll |
| F4 | Truncated text has a way to see it in full | element with `text-overflow: ellipsis` and `scrollWidth > clientWidth` has `title`, tooltip or expand |
| F5 | Interactive elements do not overlap and are hittable | `document.elementFromPoint(centre)` returns the element or its child |
| F6 | Every interactive element is keyboard reachable and shows focus | Tab through; each gets focus and a visible change in outline/box-shadow/background |
| F7 | Hover, focus, active and disabled differ visibly where the design says so | computed styles per interaction state |
| F8 | No empty or broken artefacts: stray separators, empty bullets, arrows with nothing to scroll, broken image icons | screenshot review; `img.naturalWidth > 0` |
| F9 | Layout is stable after settle | rects equal across two frames after fonts and images load |
| F10 | No console errors or warnings, no failed requests the UI did not expect | collect `console` and `requestfailed` events per state |
| F11 | No transient wrong state: during and after a change, no element shows another item's state — a flash of the old highlight, a fading active background, a stale label, a one-frame jump | sample every animation frame from the trigger until settle; per item keyed by identity, assert its state and label match in every frame, not only the last |
| F12 | The URL is right in every frame after an action, and that URL opened fresh, reloaded or reached by Back shows the same thing | `location.href` per frame from the trigger; open the final URL in a new context and compare where its target is; press Back |
| F13 | A re-render updates the page, it does not rebuild it | keep references to nodes before the action, then `isConnected` on each; a key made anew per render shows here and nowhere else |
| F14 | When an action has finished, nothing moves by itself: one continuous motion, and the target then stands still | per frame position of the target from the trigger to settle: no stop and restart, no frame against the direction, no drift after landing. Run it on the bad profile, it hides on a fast one |

## Report

Two report shapes. The sweep is the same for both. Write the full report unless the user asks for the short one.

### Full

One row per control and interaction. A pass row names that control. `clinic, 1280` is not a state. Cite the absolute screenshot path.

| State | Invariant | Frame | Evidence |
| --- | --- | --- | --- |
| popover, 390, hover | F1 | — | underline top is 6px below the text |
| list reorder | F11 | 4 | item "Ada" still has the previous row's active background |
| label "Since 2014", 1280, hover | pass | — | tooltip opens on that label; arrow points at its centre |
| nav "Doctors", 1280, click | pass | — | URL is /doctors; fresh load shows the same target |

End with the inventory: every control, the interaction applied, pass or the violation row. A control with no interaction is a missed check, not a pass. Stop when every inventory row is filled and every screenshot has been opened.

### Short

Same columns, same evidence wording, and the same screenshot citation as the full report. Keep a row only when its invariant is not `pass`. Omit pass rows and the inventory.

When every invariant is `pass`, the short report is one line: no violations. It does not list the passes.

## Measurement traps

- A list keyed by index (`key={i}`) makes React reuse a DOM node for a different item after a reorder; with `transition: all` the old state fades out on the wrong item. Only F11 sampled per frame catches it; end-state assertions and jsdom tests pass.
- An element mounted while hidden (`display:none`, zero size, off-screen portal) measures 0 at mount. Code that positions a decoration from a mount-time measurement is wrong after reveal; measure after the reveal.
- Portals render outside the owner's DOM parent; compare rects in viewport coordinates.
- Measure after `document.fonts.ready` and image load; fallback-font metrics differ.
- Headless browsers may skip hover transitions; wait for `transitionend` or disable animation only for the measurement, never for the screenshot review.
