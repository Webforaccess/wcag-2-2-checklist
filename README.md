# WCAG 2.2 AA Checklist

A plain-English checklist of all 55 WCAG 2.2 success criteria at Level A (31) and AA (24). Copy it into an issue, a project board or your QA process and tick items off as you test.

Each item links to the official W3C explanation. Items marked **New** were added in WCAG 2.2. The descriptions are short summaries; the [W3C Recommendation](https://www.w3.org/TR/WCAG22/) is the authority.

## 1. Perceivable

- [ ] **[1.1.1 Non-text Content](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html)** (A): Informative images, icons and controls have a text alternative; decorative images are hidden from assistive technology.
- [ ] **[1.2.1 Audio-only and Video-only (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html)** (A): Audio has a transcript; silent video has a transcript or audio track.
- [ ] **[1.2.2 Captions (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html)** (A): Recorded videos with sound have accurate captions.
- [ ] **[1.2.3 Audio Description or Media Alternative (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-or-media-alternative-prerecorded.html)** (A): Visual information in videos is also available as audio description or text.
- [ ] **[1.2.4 Captions (Live)](https://www.w3.org/WAI/WCAG22/Understanding/captions-live.html)** (AA): Live video with sound has captions.
- [ ] **[1.2.5 Audio Description (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-prerecorded.html)** (AA): Recorded videos have audio description where visuals carry information.
- [ ] **[1.3.1 Info and Relationships](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html)** (A): Headings, lists, tables, labels and groups are marked up in code, not only styled.
- [ ] **[1.3.2 Meaningful Sequence](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html)** (A): The reading order in the code makes sense.
- [ ] **[1.3.3 Sensory Characteristics](https://www.w3.org/WAI/WCAG22/Understanding/sensory-characteristics.html)** (A): Instructions do not rely only on shape, colour, size, position or sound.
- [ ] **[1.3.4 Orientation](https://www.w3.org/WAI/WCAG22/Understanding/orientation.html)** (AA): Content works in both portrait and landscape.
- [ ] **[1.3.5 Identify Input Purpose](https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html)** (AA): Fields about the user have the right autocomplete value.
- [ ] **[1.4.1 Use of Color](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html)** (A): Colour is never the only way information is shown.
- [ ] **[1.4.2 Audio Control](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html)** (A): Sound that plays automatically for more than 3 seconds can be paused or muted.
- [ ] **[1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)** (AA): Text contrast is at least 4.5:1, or 3:1 for large text.
- [ ] **[1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html)** (AA): Text can be enlarged to 200% without losing content or function.
- [ ] **[1.4.5 Images of Text](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html)** (AA): Real text is used instead of pictures of text.
- [ ] **[1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)** (AA): Content fits a 320 CSS pixel wide screen without scrolling in two directions.
- [ ] **[1.4.11 Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)** (AA): Controls and meaningful graphics have at least 3:1 contrast.
- [ ] **[1.4.12 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html)** (AA): Nothing breaks when users increase line, letter, word or paragraph spacing.
- [ ] **[1.4.13 Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)** (AA): Tooltips and pop-ups can be dismissed, hovered and stay visible.

## 2. Operable

- [ ] **[2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)** (A): Everything works with a keyboard alone.
- [ ] **[2.1.2 No Keyboard Trap](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html)** (A): Keyboard focus can always leave a component.
- [ ] **[2.1.4 Character Key Shortcuts](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html)** (A): Single-key shortcuts can be turned off, remapped or work only on focus.
- [ ] **[2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html)** (A): Users can turn off, adjust or extend time limits.
- [ ] **[2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)** (A): Moving, blinking or auto-updating content can be paused, stopped or hidden.
- [ ] **[2.3.1 Three Flashes or Below Threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)** (A): Nothing flashes more than three times a second unless it is below the safe threshold.
- [ ] **[2.4.1 Bypass Blocks](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html)** (A): Users can skip repeated content, for example with a skip link.
- [ ] **[2.4.2 Page Titled](https://www.w3.org/WAI/WCAG22/Understanding/page-titled.html)** (A): Every page has a descriptive title.
- [ ] **[2.4.3 Focus Order](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html)** (A): Focus moves in an order that makes sense.
- [ ] **[2.4.4 Link Purpose (In Context)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html)** (A): Link purpose is clear from its text or its context.
- [ ] **[2.4.5 Multiple Ways](https://www.w3.org/WAI/WCAG22/Understanding/multiple-ways.html)** (AA): Pages can be found in more than one way, such as menu, search or sitemap.
- [ ] **[2.4.6 Headings and Labels](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html)** (AA): Headings and labels describe their topic or purpose.
- [ ] **[2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)** (AA): The keyboard focus indicator is visible.
- [ ] **[2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)** (AA) **New**: Focused elements are not fully hidden by sticky headers, banners or chat widgets.
- [ ] **[2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html)** (A): Multi-finger or path-based gestures have a simple one-pointer alternative.
- [ ] **[2.5.2 Pointer Cancellation](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html)** (A): Actions fire on release, or can be aborted or undone.
- [ ] **[2.5.3 Label in Name](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html)** (A): The accessible name includes the visible label text.
- [ ] **[2.5.4 Motion Actuation](https://www.w3.org/WAI/WCAG22/Understanding/motion-actuation.html)** (A): Shake or tilt features have a normal control and can be turned off.
- [ ] **[2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)** (AA) **New**: Dragging actions can also be done with single clicks or taps.
- [ ] **[2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)** (AA) **New**: Targets are at least 24 by 24 CSS pixels, or have enough spacing, with listed exceptions.

## 3. Understandable

- [ ] **[3.1.1 Language of Page](https://www.w3.org/WAI/WCAG22/Understanding/language-of-page.html)** (A): The page language is set in the HTML.
- [ ] **[3.1.2 Language of Parts](https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html)** (AA): Passages in another language are marked up with that language.
- [ ] **[3.2.1 On Focus](https://www.w3.org/WAI/WCAG22/Understanding/on-focus.html)** (A): Moving focus to an element does not trigger an unexpected change.
- [ ] **[3.2.2 On Input](https://www.w3.org/WAI/WCAG22/Understanding/on-input.html)** (A): Changing a field does not trigger an unexpected change without warning.
- [ ] **[3.2.3 Consistent Navigation](https://www.w3.org/WAI/WCAG22/Understanding/consistent-navigation.html)** (AA): Repeated navigation stays in the same order across pages.
- [ ] **[3.2.4 Consistent Identification](https://www.w3.org/WAI/WCAG22/Understanding/consistent-identification.html)** (AA): Components with the same function are labelled the same way.
- [ ] **[3.2.6 Consistent Help](https://www.w3.org/WAI/WCAG22/Understanding/consistent-help.html)** (A) **New**: Help options appear in the same relative order across pages.
- [ ] **[3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html)** (A): Errors are identified and described in text.
- [ ] **[3.3.2 Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html)** (A): Fields have labels or instructions.
- [ ] **[3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html)** (AA): Error messages suggest how to fix the problem when known.
- [ ] **[3.3.4 Error Prevention (Legal, Financial, Data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html)** (AA): Important submissions can be reversed, checked or confirmed.
- [ ] **[3.3.7 Redundant Entry](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)** (A) **New**: Users are not asked for the same information twice in one process.
- [ ] **[3.3.8 Accessible Authentication (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)** (AA) **New**: Login does not need a memory or puzzle test unless help or an alternative exists.

## 4. Robust

- [ ] **[4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)** (A): Custom controls expose their name, role and state to assistive technology.
- [ ] **[4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)** (AA): Status updates are announced without moving focus.

## How to test

Automated scanners find only some of these issues. Also test by hand:

1. Use the site with the keyboard only: Tab, Shift+Tab, Enter, Space, arrow keys and Escape.
2. Use a screen reader, such as NVDA on Windows, VoiceOver on macOS and iOS, or TalkBack on Android.
3. Zoom to 400% and check a 320 CSS pixel wide screen.
4. Complete real tasks such as signing up, checking out or submitting a form.

## Good to know

- WCAG 2.2 removed 4.1.1 Parsing.
- Three further new criteria are Level AAA and not listed here: 2.4.12, 2.4.13 and 3.3.9.
- This checklist is general information, not legal advice.

## More detail

- [WCAG 2.2 checklist: what changed and how to comply](https://webforaccess.com/wcag-2-2-checklist/)
- [Why accessibility overlays do not make a site compliant](https://webforaccess.com/accessibility-overlays-ada-compliance/)

Maintained by [WebForAccess](https://webforaccess.com/), a digital accessibility agency. Corrections are welcome through issues and pull requests.
