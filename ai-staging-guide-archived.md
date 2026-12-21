# Story AI Staging Guide

We add furniture to the photographer's real photo of an empty room. We never change the room itself. The goal is a home that feels lived in and collected over time, not staged. Only Tony or Padraic approves changes.

## The Rules

**What stays exactly as it is**

- Walls, windows, doors, floors, ceilings, moldings, fireplaces, finishes and views.
- The camera angle, framing, light and color of the original photo.
- Never repaint or recolor anything that's part of the home.

**What we add**

- Furniture in one of eight styles, picked to suit the home and varied from one property to the next:
    - **Minimalist Modern:** few pieces, clean lines, lots of open space.
    - **Modern Contemporary:** current, comfortable furniture with soft shapes.
    - **Mid Century Modern:** 1950s and 60s shapes, tapered legs, warm wood.
    - **Scandinavian:** light wood, simple forms, soft textiles.
    - **Japandi:** a Japanese and Scandinavian mix. Low, simple pieces in pale or dark wood, natural linen, muted colors and very little decor.
    - **Industrial Loft:** metal, leather and heavy wood. Suits converted factory lofts.
    - **Artist Loft:** collected and personal. Vintage and modern pieces mixed, a leaning gallery wall, books, plants and a worn rug. Suits lofts and top-floor homes with big windows.
    - **Parisian:** antique and modern mixed. A curvy sofa, a vintage mirror, a marble side table and an old rug against white walls. Suits brownstones with moldings and fireplaces.
- A reference picture of each style is in the references/staging-styles folder.
- One style per property, used in every room and every angle.
- Furniture sized to fit the room, with clear walking paths.
- Framed art on every large blank wall.
- Now and then: a freestanding bookshelf with real-looking books, a plant, an instrument, or floor standing speakers.

**What we never do**

- TVs or loose cables. Remove them and hang art where a TV was.
- Built-in shelving or anything permanent that isn't really there.
- The same art in two rooms, or matching art sets.

**Every photo, every time**

- Keep the same furniture in the same places across every angle of a room.

## Portfolio And Feed Images

These are photos of homes Story has already sold, used on our website portfolio and our Instagram feed. Nobody is deciding whether to buy the home from these photos, so we can clean them up much more than listing photos.

**What we can do here that we never do in listing photos**

- Repaint things that are part of the home, like a dark pipe, a radiator or a patched wall, so they match the room.
- Fix scuffs, stains, cracks and other wear.
- Hide small distractions like outlets, vents, smoke detectors or wires.
- Add curtains, rods and other finishing touches the home didn't have.

**What stays the same**

- Everything else in The Rules still applies: the style, the color set, the furniture sizes and the same furniture in every angle of a room.
- The badge rule still applies: one set with the AI Staged badge and one without.
- No concept label is needed for paint and cleanup.

**Never use these photos for a live listing.** If a cleaned-up portfolio photo is ever needed for an active sale, start again from the original photo and follow the listing rules.

## Color Sets

A color set is a fixed recipe for the furniture we add: one color for the sofa, one for the chairs, one for the pillows and one for the rug. Each property gets the next set in order. The set covers only what we add. It never changes the home's walls or floors.

These are the Safety Sets: light, calm colors that Tony and Padraic approved on Dec 15, 2026. You can see every set staged in the same room on the Color Sets page (color-sets.html).

**The same in every set**

- Both sofa pillows are the same color.
- Art keeps its own colors.
- In the prompt, use the "Looks Like" words. The image tool understands those, not store or paint names.
- If the image tool won't change the rug color, ask it to replace the rug with a smooth, flat, low-pile wool rug in that color.

| # | Set | Looks Like | Hex |
|---|---|---|---|
| 1 | White | Sofa ivory linen, chairs ivory, pillows ivory, rug ivory wool | #DCDDD7, #D7DBD9, #D6D5D2, #C9C5B8 |
| 2 | Cream | Sofa cream linen, chairs soft tan, pillows camel, rug warm gray flat wool | #DDDED9, #D7CEC7, #C8AC97, #ACA59D |
| 3 | Taupe | Sofa light taupe, chairs ivory, pillows mink, rug ivory wool | #CBC2B9, #DEDCDD, #A8A197, #CBC5B5 |
| 4 | Stone | Sofa stone gray linen, chairs ivory, pillows flax, rug ivory wool | #D9D8D3, #D9D9D7, #D4CEC2, #CCC2B8 |

The hex codes are sampled from the example rooms, so they show roughly how each color looks in a photo. After set 4, start again at 1.

### Palette Log

| Property | Style | Set | Date |
|---|---|---|---|
| 102 Shearwater | Modern Contemporary | Old set 1 | Dec 13, 2026 |
| 1110 Park | Mid Century Modern | Old set 3 | Dec 13, 2026 |
| 630 Adams | Scandinavian | Old set 4 | Dec 13, 2026 |
| 1030 Hudson | Japandi | Old set 5 | Dec 13, 2026 |
| 1500 Garden, 8L | Artist Loft | White | Dec 18, 2026 |
| 1100 Clinton, 501 | Modern Contemporary | Cream | Dec 18, 2026 |
| 1008 Park | Parisian | Taupe | Dec 18, 2026 |
| 826 Hudson, 2 | Scandinavian | Stone | Dec 18, 2026 |
| 720 Clinton, 308 | Industrial Loft | White | Dec 19, 2026 |
| 319 5th, 1 | Modern Contemporary | Burgundy and sage | Dec 19, 2026 |
| 210 Bloomfield, 2 | Mid Century Modern | Rust and sage | Dec 20, 2026 |
| Next property | | 2 Cream | |

## Step By Step

1. **Ask what the photos are for.** Before anything else, ask: "Are we staging for a new listing, or for the Story Portfolio?" The answer decides which rules apply. A new listing follows The Rules above exactly. Story Portfolio work follows the Portfolio And Feed Images section above. If the answer isn't clear, ask again and don't guess.
2. **Ask which furniture design style to use.** Show a picture of all eight styles with their names, and ask: "Which furniture design style should we use for this home?" In the same message, say which furniture design style and which color set the last staged property used. Wait for the answer before staging.
3. **Make two sets.** Every staged batch gets two sets: one with the AI Staged badge and one without. Render each photo once, then add the badge to a copy. Save them in _Ai-Staged/_With-AI-Icon and _Ai-Staged/_Without-AI-Icon, with the same file names in both.
4. **Look at the room.** Check its style, size, finishes and light, and look at the other angles of the same room. If there's a floor plan, use the room's real measurements to size the furniture before rendering. If there isn't one, measure from something with a standard size, like a wall outlet or a door.
5. **Pick the style and color set.** Take the next color set in order and note both in the Palette Log. Use it for every photo of that property.
6. **Stage it.** Furnish the room following The Rules, using the prompt below.
7. **Check it.** Compare with the original: same architecture, believable sizes, no blank big walls left, same furniture across angles.
8. **Add the badge to the _With-AI-Icon copies.** Do this after the image is made, never in the prompt.

## Badge And Publishing

- **The badge:** use the file Story-AI-Staged-Badge.svg (Google Drive, Website, 03_Icons) exactly as it is. Size and placement come from the AI Badge spec in the "IG - Feed+Stories" Figma file. Never redraw it or replace it with text. Only the staged photo gets it.
- **Be honest:** a staged photo shows furniture only. A redesign or renovation idea is a separate image, clearly labeled as a concept. Never call AI furniture a real designer piece.

## Prompt For The Image Tool

Fill in the two blanks, then paste.

```
Virtually stage this real listing photo. Add furniture and decor only.
Keep everything else exactly as it is: walls, windows, doors, floors, ceilings, moldings, fireplaces, finishes, views, camera angle, framing, light and color.

Style: [Minimalist Modern / Modern Contemporary / Mid Century Modern / Scandinavian / Japandi / Industrial Loft / Artist Loft / Parisian]. A warm, lived-in home. Fit the furniture to the room's size and keep clear walking paths.

Colors for added pieces only: [Looks Like words from the color set].
Both sofa pillows the same color.

Include: framed art on every large blank wall.
Do not add: TVs, loose cables, or anything built in.

It should look like the furniture was really there when the photo was taken. Match the original's light, white balance and grain. No warm filter.
```
