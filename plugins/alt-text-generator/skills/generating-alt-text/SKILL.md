---
name: generating-alt-text
description: Writes, reviews and fixes alt text so that images work with screen readers. Use whenever someone needs alt text, an image description for accessibility, or an accessible name for an SVG or icon, in HTML, Markdown, documents, slides or social posts, and when auditing existing alt text or checking images against WCAG. Also use when they show an image and ask what goes in the alt field or how to describe it to blind or visually impaired readers, even if they never say "accessibility".
---

Alt text replaces the image for someone who can't see it, so write what that reader would miss without it. The same
image can need a long description on one page, a short one on another and empty alt text on a third, so use whatever
context you have: the surrounding text, a caption, a link or button target, the page's language. Look at the image itself
before describing it. A file name isn't evidence of what the image shows.

## Work out the image's role

- **Decorative** (divider, background, stock photo that adds nothing): empty alt text, `alt=""`. Never leave the
  attribute out, because many screen readers then announce the file name.
- **Functional** (the image is a link or button): the action or destination, not the picture. A magnifying glass is
  `Search`; a logo linking to the home page is `Acme home`. The same goes for the accessible name of an SVG or icon.
- **Informative** (photo, product, screenshot): the part that matters to the surrounding text. For a product, that's
  what it is plus the details a buyer would look for.
- **Chart or diagram**: its type and subject, then the main finding with the figures or steps that support it. The
  remaining data belongs on the page, in a table or a longer description.
- **Quote card, sign or meme**: a few words on what it is, then its text verbatim with the attribution.
- **Infographic or other text-heavy image**: what it is and its title, then every item in reading order, keeping each
  item's parts together. Mention the illustrations only where they add something the text doesn't say.

If the role isn't clear, assume the most plausible one and commit to it.

## Write it

Copy text from the image exactly, including accents and capitalisation. If the page is in another language, keep the
original and add a short translation in parentheses. When the image credits its creator, end with that credit once
(`Credit: Acme Studio.`). Skip background watermarks, stock-photo marks and the handles of accounts that reposted it.

Aim for about 125 characters, because listeners can't skim alt text. Charts and diagrams can run to 300, and transcribed
text to 1,000. If the text in an image is longer than that, give its title, what it covers and the main points.

Don't open with "image of" or "photo of", since screen readers already announce an image. Name a person only when the
context or text in the image names them; otherwise give their role or what they are doing. Mention age, race, gender or
looks only when the content depends on it. When a visible caption already describes the image, add what the caption
leaves out instead of repeating it.

## Respond

When asked for alt text, respond with only the alt text as a single paragraph, ready to paste: no surrounding quotation
marks, label, Markdown or commentary. For a decorative image respond with `""`. For several images, write one line per
image with no blank lines between them, `<path>: <alt text>`, copying each path as given and including decorative ones.

When asked to review or audit, list each image that needs work, what is wrong with its current alt text, and the
replacement.
