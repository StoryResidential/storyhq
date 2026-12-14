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
- Framed art on every large blank wall: mostly street photography, nature photography, and abstract art.
- At least one lamp in every living room, bedroom and study.
- Now and then: a freestanding bookshelf with real-looking books, a plant, an instrument, or floor standing speakers.
- Beds made neatly in natural linen, smooth with a few soft creases.

**What we never do**

- TVs or loose cables. Remove them and hang art where a TV was.
- Built-in shelving or anything permanent that isn't really there.
- The same art in two rooms, or matching art sets.

**Every photo, every time**

- Keep the same furniture in the same places across every angle of a room.

## Color Sets

Each property gets the next color set in order, so no two homes in a row look alike. The set covers only what we add (sofas, chairs, rugs, pillows, lamps, vases). It never changes the home's walls or floors.

- Light color for big things like sofas and rugs. Main color for one or two pieces. Accent color for small things only.
- Bold colors (coral, bright teal, golden yellow, periwinkle, raspberry pink) stay on a pillow, a vase or one small chair.
- Switch the wood finish each property too: pale oak, black-stained, painted, lacquer, metal or glass. Not walnut every time, and no default tan or jute rugs.
- Art keeps its own colors.
- In the prompt, use the "Looks Like" words. The image tool doesn't know paint names.

| # | Set | Looks Like | Hex |
|---|---|---|---|
| 1 | Blue And Peach | Clean white, rich velvet blue, pale peach-pink, olive gold | #EEEFEA, #305789, #FFD7CB, #C4B146 |
| 2 | Celery | Soft white, pale celery green, soft lavender, deep plum | #F4EFE5, #E0DDBD, #D1CBDF, #4E4247 |
| 3 | Black And Brass | Warm white, true black, aged brass | #F0EBDC, #2F2F30, #967F38 |
| 4 | Stained Glass | Soft off-white, deep blue-teal, muted green, pale peach-pink | #ECEAE0, #45656E, #747F6C, #EEDCCE |
| 5 | Garden And Coral | Clean white, garden green, coral | #EEEFEA, #4E7357, #F4806C |
| 6 | Lemon | Bright white, pale lemon yellow, light aqua, navy | #F5F4EE, #F5E5BC, #B4CCC9, #2F3D4C |
| 7 | Pink And Teal | Clean white, soft rose pink, bright teal, deep burgundy | #EEEFEA, #E5B3B6, #22A78D, #6A191B |
| 8 | Kirsch | Soft white, deep blue, deep cherry red | #F4EFE5, #22657F, #974953 |
| 9 | Gold And Sky | Clean white, clear sky blue, golden yellow, navy | #EEEFEA, #A4D7F3, #E1B047, #2F3D4C |
| 10 | Ink And Periwinkle | Clean white, pale periwinkle, periwinkle blue-violet, ink black | #EEEFEA, #CCD0EB, #8085BF, #2F2F30 |
| 11 | Forest And Raspberry | Clean white, pale lilac, deep forest green, raspberry pink | #EEEFEA, #E8E6FF, #1C3A0E, #EA4A9D |
| 12 | Mauve And Butter | Clean white, pale butter, dusty mauve, deep wine | #EEEFEA, #EDE4B1, #9A6B8A, #2E1124 |

After set 12, start again at 1.

### Palette Log

| Property | Style | Set | Date |
|---|---|---|---|
| 102 Shearwater | Modern Contemporary | 1 | Dec 13, 2026 |
| 1110 Park | Mid Century Modern | 3 | Dec 13, 2026 |
| 630 Adams | Scandinavian | 4 | Dec 13, 2026 |
| 1030 Hudson | Japandi | 5 | Dec 13, 2026 |
| Next property | | 6 | |

## Step By Step

1. **Ask about the badge.** Ask once per batch whether to add the AI Staged badge.
2. **Look at the room.** Check its style, size, finishes and light, and look at the other angles of the same room.
3. **Pick the style and color set.** Choose the style that suits the home and differs from the last property. Take the next color set in order and note both in the Palette Log. Use it for every photo of that property.
4. **Stage it.** Furnish the room following The Rules, using the prompt below.
5. **Check it.** Compare with the original: same architecture, believable sizes, no blank big walls left, a lamp where needed, same furniture across angles.
6. **Add the badge, if the response is a yes.** Do this after the image is made, never in the prompt.

## Badge And Publishing

- **The badge:** use the file Story-AI-Staged-Badge.svg (Google Drive, Website, 03_Icons) exactly as it is. Size and placement come from the AI Badge spec in the "IG - Feed+Stories" Figma file. Never redraw it or replace it with text. Only the staged photo gets it.
- **Always show the pair:** wherever a staged photo goes out (Instagram, Compass, MLS), the original photo from the same angle goes with it, side by side where possible. If the original can't be included, use only originals.
- **Be honest:** a staged photo shows furniture only. A redesign or renovation idea is a separate image, clearly labeled as a concept. Never call AI furniture a real designer piece.

## Prompt For The Image Tool

Fill in the three blanks, then paste.

```
Virtually stage this real listing photo. Add furniture and decor only.
Keep everything else exactly as it is: walls, windows, doors, floors, ceilings, moldings, fireplaces, finishes, views, camera angle, framing, light and color.

Style: [Minimalist Modern / Modern Contemporary / Mid Century Modern / Scandinavian / Japandi / Industrial Loft / Artist Loft / Parisian]. A warm, lived-in home. Fit the furniture to the room's size and keep clear walking paths.

Colors for added pieces only: [Looks Like words from the color set].
Wood finish: [this property's finish].

Include: framed street photography, nature photography or abstract art on every large blank wall, and at least one lamp in living rooms, bedrooms and studies. Make beds neatly in natural linen.
Do not add: TVs, loose cables, or anything built in.

It should look like the furniture was really there when the photo was taken. Match the original's light, white balance and grain. No warm filter.
```
