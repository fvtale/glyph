# Two rooms

Glyph renders in one of two skins, declared per page on the root element:

    <html data-skin="paper">    reading rooms
    <html data-skin="board">    data rooms

That split is the whole visual argument. Writing is data, and the two deserve
different rooms — so the calendar gets a board and the poems get paper, and
neither has to pretend to be the other.

| | paper | board |
| --- | --- | --- |
| pages | index, poets, submit, about | calendar |
| ground | warm off-white `#f6f2ea` | near-black `#05070b` |
| ink | `#191512` | `#f5f5f7` |
| accent | oxblood `#8f2d22` | cyan `#42f5ff` |
| body face | serif, 17px, 1.65 leading | sans, 15px, 1.55 leading |
| dark mode | yes, via `prefers-color-scheme` | dark is the only mode |

## Why the board is dark only

It inherits the datarail.org palette exactly — the same cyan, the same
near-black, the same rule colour as `/events`. The family resemblance is the
point: someone who knows that board recognises this one. A board is a board, and
giving it a light mode would be a second design to keep honest for no gain.

Paper is light-first and does have a dark variant, because people read in bed.

## Typography rules that are not negotiable

- **A poem is rendered in `<pre>`.** The line breaks a poet sent are the poem.
  Nothing about responsive layout is worth reflowing them, so pieces wrap with
  `white-space: pre-wrap` and never at a width the writer did not choose.
- **The reading measure is 34em**, about 68 characters. Prose gets `.prose`;
  data does not need it.
- **Never scale a serif down to fit.** If a paper page is crowded, cut words.
- **The mono face is for data only** — times, prices, counts, filter chips,
  labels. It is the visual signal that you are looking at a record rather than
  at writing.

## The wordmark

`Glyph` set in the serif, followed by `¶ † ‡ §` in mono at 0.75rem: reference
marks, the marks a text carries in order to point at itself. They are the single
place the data metaphor is allowed to be literal, and it appears nowhere else —
no charts, no counters, no analysis. The metaphor sets the tone and then gets out
of the way.

The slogan — **The most beautiful kind of data** — sits beside the wordmark in
the header on every page, in serif italic behind a hairline rule, and folds away
under 900px before it can crowd the nav. The landing page used to say it at full
size in the hero; the featured event has that space now, so the header carries it
there too. No page ever prints it twice.

## The featured event

The landing page opens on one event, set as a day. Each hour is a band, and the
bands walk from paper at 1pm, through oxblood at sunset, to the board's
near-black and cyan at 11pm: the one place the two rooms meet. The slash between
names is how prose quotes a line break in a poem.

- The markup holds everything a visitor reads. `Glyph.feature()` only marks the
  hour that is on now, and swaps anything carrying `data-phase` (`before`,
  `during`, `after`) as the event starts and ends.
- It is a typographic piece. A venue's poster or photographs belong to the
  people who made them, so they are credited and linked, and only go on the page
  with permission.
- It says plainly that Glyph is not affiliated, and links to the event's page.

To feature something else, replace the `<article class="feature">`, its notes,
the JSON-LD block and the `og:` tags in `index.html`, plus the share image in
`assets/img/`. To run without one, delete those and the `Glyph.feature()` call,
and make the `Glyph keeps the calendar` heading the page's `h1`.

`og:` and canonical URLs are the one exception to relative links: the services
that read them need absolute addresses, so update them if the site moves.

## Adding a page

1. Pick a skin. If a person reads sentences on it, that is paper. If they scan
   rows, that is board.
2. Copy the header and colophon from the nearest existing page of that skin. The
   nav is duplicated markup on purpose: five static pages do not need a
   templating step, and a build step is a thing that can break between you and
   a poem.
3. Relative links only. The site is mounted at `datarail.org/glyph` today and
   should survive being moved without a find-and-replace.
4. No third-party requests. No fonts from a CDN, no analytics, no embeds. The
   about page promises this in writing, so it has to stay true.
