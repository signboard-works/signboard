# Site surveys

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

A record of a visit to the customer's site, to measure and photograph where the work will go. "Capture once. Measure, annotate and reuse the original for design."

## The survey

A survey has:

- a site or area name (required);
- an address and site contact;
- who surveyed it (free text);
- the date;
- general notes;
- its photos.

A quote can have several surveys, such as repeat visits or different parts of a building. A survey belongs to one quote, or to none. A quote or sales order shows a "Site survey" button with a count, and a gallery of the survey photos.

## Photos

- On a phone or tablet: "Take photo" (the rear camera) or choose existing photos. On a desktop: choose files.
- Each photo has a name (such as an elevation of the building) and site notes ("access, fixings, surface condition…").
- **The original is never overwritten.** The marked-up version is kept separately, and either can be downloaded or deleted.

## Markup

| Tool | What it does |
|---|---|
| Dimension | A line between two points, with a measurement |
| Arrow | Points at something |
| Note | A text pin, up to 250 characters |
| Box | Outlines an area |
| Select | Moves points and edits values |

Each mark has a colour. Other controls:

- zoom up to 300%, by buttons or pinching;
- full screen;
- a magnifier for placing points precisely;
- undo and delete.

**Measurements are typed in, never estimated from the photo:** "Enter your actual site measurement. The system does not estimate distance from the photograph." They are entered in mm, cm or m, stored in millimetres, and shown in the unit entered. Nothing connects a measurement to a quote line's size.

## Output

- A printable report, one page per photo, with:
    - the survey's details;
    - the marked-up photo and its notes;
    - the marks listed as text.

    The report ends "Dimensions are manually recorded site measurements. Verify before manufacture."
- Downloads of the original and the marked-up image.
- Changes save automatically, and sync to the job's [folder](job-folders.md).

## Rules worth keeping

- Keep the original photo; the markup is a separate, editable layer.
- Measurements come from the site, never from the photo.
- The report warns that measurements must be checked before manufacture.

## Raised by this page

- Open question [30](../../engineering/requirements/open-questions.md) (devices on site, and measurements in quotes).
- Decision [#66](https://github.com/signboard-works/signboard/issues/66): when to plan site surveys.
