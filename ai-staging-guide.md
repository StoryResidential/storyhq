# Story AI Staging Guide

## What This Guide Is

"Staging" means putting furniture in a home so it looks lived in. "AI staging" means we don't move real furniture. Instead, we take the photographer's real photo of a room and use an AI image tool to add furniture to the picture.

This guide explains, step by step, how Story does that. It is written so that anyone can follow it, even someone who has never done it before. Claude (our AI helper) also reads this guide before every staging job and follows it exactly.

Only Tony or Padraic can approve changes to this guide.

The old version of this guide is saved as ai-staging-guide-archived.md. It is only kept for history. Don't follow it.

## Words Used In This Guide

- **Render:** when the AI image tool makes a new picture. "Rendering" a room means asking the tool to make the staged version of the photo.
- **Reference picture:** a photo of a beautiful room that Tony picked as inspiration. We use it to show the AI tool what kind of furniture, colors and fabrics we want.
- **Contact sheet:** one big image that shows many small pictures side by side, each with a label under it, so you can see them all at once and pick one.
- **Code:** the short label every reference picture has, like L65 or B15. The letter tells you the room type (L is living room, B is bedroom) and the number tells you which picture it is.
- **Master:** the final, approved staged picture of a room. Once the person staging the home says a picture is "locked," it becomes the master.
- **Prompt:** the written instructions we give the AI image tool, telling it what to make.
- **GitHub:** the online home for Story's guides and shared files, including this guide and the reference pictures.
- **Portfolio:** photos of homes Story has already sold, used in two places: our Instagram feed and the Portfolio section of our website.
- **Live listing:** a home that is for sale right now.

## Two Ways To Choose The Look

Before we stage a home, we have to decide what the furniture should look like. There are two ways to do this, and the person we're staging for always gets to choose.

**Way 1: Roll The Dice**

We have a collection of reference pictures: photos of beautiful rooms Tony picked as inspiration. "Rolling the dice" means the computer picks one of those pictures completely at random. The home is then staged to look like that picture: the same kind of furniture, fabrics, textures and colors.

Why do this? When we only used a few named styles, the AI kept making the same furniture over and over. Picking a random inspiration picture keeps every home looking different and fresh.

**Way 2: Pick A Design Style**

Story has eight design styles, like Scandinavian or Parisian, described further down in this guide. The person picks one, and the whole home is staged in that style, using one of our approved color sets.

## Where The Reference Pictures Live

The reference pictures are kept on GitHub, in the same place as this guide, so anyone on the team (and any AI helper) can use them. They're in the folder references/staging-library. Inside that folder there is one folder for each type of room:

| Folder Name | What Kind Of Room | Code Letter |
|---|---|---|
| _LivingRoom | Living rooms | L |
| _Bedrooms | Bedrooms | B |
| _HallwayAndEntry | Hallways and entryways | H |
| _OutdoorFurniture | Backyards, patios and roof decks | Y |
| _DiningRoom | Dining rooms | D |
| _Kitchen | Kitchens | K |
| _SittingArea | Small sitting areas and reading nooks | S |
| _Office | Home offices | O |
| _Other | Dressing rooms, music rooms, bathrooms and laundry rooms | C, M, BA, LA |

Every picture's file name starts with its code, followed by a space and the original file name. For example: "B15 bedroom-walnut.jpg".

**The folders are always read fresh.** At the start of every staging job, Claude looks inside the folders as they are that day. Nothing about the pictures is written down in this guide (no counts and no fixed lists), so the dice always roll across every picture that's there, including ones added yesterday.

**How to add new pictures**

Only Tony adds new reference pictures, and he always does it by asking an AI helper (Claude or ChatGPT) to do it, for example: "Add these to the staging references." When that happens, the AI helper follows these steps:

1. Look at each new picture and decide what type of room it shows. If you're not sure, ask Tony instead of guessing.
2. Open that room's folder on GitHub and find the highest code number so far. Give each new picture the next number, in order. For example, if the bedroom folder goes up to B33, the new bedroom pictures become B34, B35 and so on. The new file name is the code, then a space, then the picture's original name, like "B34 its-original-name.jpg".
3. Show Tony every new picture, with its new code and the folder it will go into, and ask once: "Add these to the reference library?"
4. After Tony says yes, upload them into the right folders on GitHub.

That way every picture arrives already named and sorted, and anyone running a staging job sees it right away.

If a picture is ever found in a room folder without a code at the front of its name, tell Tony and offer to rename it the same way. Don't rename it without his yes.

**If Claude can't reach GitHub,** Claude can't see the pictures. In that case Claude says so and stops. Claude never rolls the dice from an old list of pictures.

## Is It A Live Listing Or The Portfolio?

The first question in every staging job is: "Are we staging photos for a home that's for sale right now, or for the Portfolio (a home we already sold, for our Instagram feed and the Portfolio section of our website)?"

The answer matters, because the rules are different. If the answer isn't clear, ask again. Never guess.

**For a home that's for sale right now (a live listing)**

- Stage every photo the photographer took, from every angle. Buyers want to see all of them.
- The home itself must never change. Walls, windows, doors, floors, ceilings, moldings, fireplaces, finishes, views, vents and light fixtures stay exactly as they are. Buyers are deciding whether to buy based on these photos, so they have to show the real home.
- The camera angle, framing, light and color of the photo stay the same. We only add furniture.

**For the Portfolio (our Instagram feed and the Portfolio section of our website)**

Nobody is deciding whether to buy the home from these photos. That means we're allowed to clean them up much more.

- Pick just one strong photo of each room. Five to seven staged photos per home is the goal, because people don't look at more than that.
- Pick photos where you can't see into other rooms, if you can. In "railroad" homes, where every room opens straight into the next one, that isn't always possible. If another room shows in the background, it has to match how we staged that room.
- Always remove the air vents on the ceiling. Leave the vents on the walls unless the person staging the home asks.
- Keep the walls flat white, even if the reference picture has colored walls or wall paneling. Only change the walls if the person staging the home asks.
- Only add built-in shelves or other fixed features if the person staging the home asks for them.
- We can repaint things like a dark pipe or a radiator so they blend in. We can fix scuffs, stains, cracks and other wear. We can hide small distractions like outlets, smoke detectors and wires.
- We can add curtains, curtain rods and other finishing touches the home didn't have.
- Paint and cleanup like this doesn't need to be labeled as a "concept."
- We don't stage bathrooms for the Portfolio, because Story doesn't post bathroom photos there.
- Never use a Portfolio photo to sell a home. If a cleaned-up Portfolio photo is ever needed for a home that's for sale, start over from the original photo and follow the live listing rules.

## The Rules For Every Job

These rules apply every time, no matter which way we choose the look.

- **Always show pictures.** Never ask the person staging the home to choose something visual (a room, a style, a piece of furniture) without showing them pictures of the choices.
- **Let the person staging the home choose.** Show them every photo of a room and every option. Don't pick for them, don't rank the options, and don't hide any of them.
- **No TVs.** If there's a TV in the photo, remove it and hang art where it was. Remove loose cables too.
- **Keep the furniture the same in every angle.** If a room was photographed from more than one angle, the same furniture has to be in the same spots in every photo, or it won't look real.
- **A request for one room stays in that room.** If the person staging the home asks for something in one room, like a plant in a white pot, don't start adding it to other rooms on your own.
- **Don't make things up.** If the person staging the home didn't say a size, color or type, don't invent one. For example, if they say "bed," don't write "queen bed."
- **Don't repeat things in the same home.** The same rug, chair, lamp or artwork can't appear in two different rooms of one home. Keep a running list of what's in each room while you work.
- **Now and then, add a personal touch,** like a freestanding bookshelf with real-looking books, a plant, a musical instrument or floor speakers.
- **Watch out for too much brown.** Padraic doesn't want homes that are all wood and brown. If a home already has a lot of wood furniture, point that out before adding more.
- **Nothing gets made or saved without a yes.** Show the plan before making any picture, and ask before saving or changing anything in Story's files, on GitHub or on anyone's computer.

## Step By Step

**Step 1: Ask what the photos are for.**
Ask: "Are we staging photos for a home that's for sale right now, or for the Portfolio (a home we already sold, for our Instagram feed and the Portfolio section of our website)?" Then follow the matching rules above.

**Step 2: Sort the photos by room.**
Group the photographer's photos by room: all the living room photos together, all the kitchen photos together, and so on. Show the person staging the home all the photos of one room at a time. If you can't tell what room a photo shows, ask.

**Step 3: Choose which photos to stage.**
For a home that's for sale, every photo gets staged. For the Portfolio, the person staging the home picks one photo of each room.

**Step 4: Choose the look.**
Ask the question below, with two buttons for the answer:

"How do you want to choose the furniture and colors for this home?
**Roll The Dice:** we pick an inspiration picture at random, and the home is staged to look like it.
**Pick A Design Style:** you choose one of Story's eight design styles."

*If they press Pick A Design Style:*
Show a contact sheet of the eight styles, with a picture and the name of each one. Under it, show all eight styles as eight buttons in one group, so they can tap the one they want. (Claude's normal answer buttons only fit four choices, so Claude draws these eight buttons as a small picture in the chat.) That style is then used for every room in the home, with the next color set in line (see The Color Sets below).

*If they press Roll The Dice:*
First, explain what's about to happen, in these words:

"You've chosen to roll the dice. This means the home's look (its design style) will be chosen at random from a group of pictures we've chosen as inspiration. After you roll, you'll see the look you rolled, with its furniture, textures and color palette. If you don't love it, you can roll again."

Under that, show one button: **Roll The Dice**.

When they press it, Claude looks inside the folder for that type of room (for example, the bedroom folder when staging a bedroom) and picks one picture completely at random. Claude shows that picture next to the photo of the room being staged, with a short description of its furniture, textures and color palette. Then Claude asks:

"Do you want to use this look?
**Keep It:** use this picture as the inspiration.
**Roll Again:** pick a different picture at random.
**Pick One Myself:** see all the pictures and choose one yourself."

If they press **Pick One Myself**, Claude says: "Here's a contact sheet of every inspiration picture for this room. Type the code under the one you want, like B15." Then Claude shows the contact sheet.

*For every room after the first one:*
The look picked for the first room becomes the look for the whole home. When it's time to stage the next room, Claude asks:

"Do you want this room to match the look you already picked, or try a new look just for this room?
**Match The Look:** this room gets the same style and colors as the rest of the home.
**New Look For This Room:** we pick a new inspiration picture at random, only for this room. The other rooms don't change."

If they choose New Look For This Room, the same Keep It, Roll Again and Pick One Myself choices appear after the roll.

**Step 5: Use the floor plan, if there is one.**
If the home has a floor plan, use the room's real measurements to choose furniture that's the right size. This keeps a sofa from looking too big or a bed from looking too small.

**Step 6: Write the plan and wait for a yes.**
Before making any picture, write a short plan with three lists:
- What comes out of the room (for example, the old couch and the TV).
- What goes into the room (for example, a cream sofa, a wool rug, a floor lamp).
- What stays exactly as it is (for example, the walls, the windows and the camera angle).

Next to every item, say where the idea came from: the inspiration picture, a request from the person staging the home, or Claude's own suggestion. That way they can see what was asked for and what was guessed.

**Draw the plan on the photo.** Along with the written plan, Claude draws the changes right on top of the room photo, so the person staging the home can see them before any picture is made. This is called the layout sketch.

- Everything going in is drawn as a simple outline with a label, in the spot where it will go and at about the right size.
- Everything coming out is circled or boxed in red.
- Before showing the sketch, Claude checks that nothing blocks a doorway, a staircase or a path through the room.
- If the room has more than one angle, Claude draws the same furniture in the same spots in every angle.

Show the sketch together with the original photo and the written plan, then wait for a yes. If the person staging the home changes something, update the sketch first.

**Step 7: Make the picture.**
Send the instructions to the AI image tool, using the prompt at the bottom of this guide.

Important: never send the inspiration picture itself to the AI image tool. Only send the photo of the room being staged and the approved layout sketch. Tell the tool to use the sketch only for where things go, and never to draw its outlines or labels. If the tool sees the inspiration picture, it copies that whole room, including its walls, windows and layout, and our room stops looking like the real home. Instead, Claude looks at the inspiration picture and describes its furniture, fabrics, textures and colors in words, and only those words go into the prompt.

**Step 8: Check the picture.**
Show the original photo and the staged photo together, one above the other (a "before and after"). Then say plainly:
- What came out the way we planned.
- What didn't come out right.
- Anything the AI tool added, removed or changed without being asked.

**Step 9: Fix it, one small change at a time.**
If something needs fixing, ask the AI tool for one change at a time, working on the newest version of the picture. Small changes keep the rest of the picture from shifting.

**Step 10: Lock it.**
When the person staging the home says the picture is "locked," it becomes the master for that room. Move on to the next room.

**Step 11: Check a locked picture for wear.**
Every fix makes the AI tool redraw the whole picture, and each redraw wears it down a little. Walls start to look blotchy or woven, fabrics get a crinkled look, and small lettering turns to scribbles. So after a picture is locked, Claude zooms in on the walls, the fabrics and any small details and compares them with the first version of that picture. Then Claude says plainly whether the picture is clean or needs a restore.

A restore means going back to the first clean version of that picture and asking for every change again in one single request. Never restore from the worn picture, because the AI tool copies the wear. After a restore, Claude checks the picture again and it gets locked again.

**Step 12: Show the whole home for a final review.**
Before saving a property, Claude shows a contact sheet with all of the home's images on it, so the person staging the home can see them together and give a final review. Nothing gets saved until they say yes.

**Step 13: Make two copies of every finished picture.**
Every finished picture is saved twice:
- One copy with the "AI Staged" badge (a small label that tells people the furniture is not real).
- One copy without the badge.

Save them in two folders, _Ai-Staged/_With-AI-Icon and _Ai-Staged/_Without-AI-Icon, using the same file name in both. Add the badge after the picture is made. Never ask the AI tool to draw the badge.

## The Eight Design Styles

These are used when someone presses Pick A Design Style. A picture of each style is in the references/staging-styles folder on GitHub.

**What we add**

- Furniture in one of these eight styles:
    - **Minimalist Modern:** very few pieces, clean straight lines and lots of open space.
    - **Modern Contemporary:** today's comfortable furniture, with soft rounded shapes.
        - **Furniture catalog:** before staging a Modern Contemporary home, open references/furniture-catalogs/modern-contemporary.md and choose specific pieces from it. Put each piece's Looks Like line in the prompt instead of only the style name. Skip anything marked Don't Like. Write the piece numbers in the Staging Log, and choose different pieces for the next home.
    - **Mid Century Modern:** furniture shaped like it's from the 1950s and 60s, with thin angled legs and warm wood.
        - **Furniture catalog:** before staging a Mid Century Modern home, open references/furniture-catalogs/more-styles.md and look under Mid Century Modern. The list is still short, so use the pieces that fit and describe the rest of the furniture from the style description above. Put each piece's Looks Like line in the prompt. Skip anything marked Don't Like. Write the page name and piece numbers in the Staging Log, and don't use the same piece in two homes in a row.
    - **Scandinavian:** light wood, simple shapes and soft fabrics.
        - **Furniture catalog:** before staging a Scandinavian home, open references/furniture-catalogs/scandinavian.md and choose specific pieces from it. Put each piece's Looks Like line in the prompt instead of only the style name. Skip anything marked Don't Like. Write the piece numbers in the Staging Log, and choose different pieces for the next home.
    - **Japandi:** a mix of Japanese and Scandinavian style. Low, simple furniture in pale or dark wood, natural linen, quiet colors and very few decorations.
        - **Furniture catalog:** before staging a Japandi home, open references/furniture-catalogs/japandi.md and choose specific pieces from it. Put each piece's Looks Like line in the prompt instead of only the style name. Skip anything marked Don't Like. Write the piece numbers in the Staging Log, and choose different pieces for the next home.
    - **Industrial Loft:** metal, leather and heavy wood. Fits homes in old factory buildings.
        - **Furniture catalog:** before staging an Industrial Loft home, open references/furniture-catalogs/more-styles.md and look under Industrial Loft. The list is still short, so use the pieces that fit and describe the rest of the furniture from the style description above. Put each piece's Looks Like line in the prompt. Skip anything marked Don't Like. Write the page name and piece numbers in the Staging Log, and don't use the same piece in two homes in a row.
    - **Artist Loft:** personal and collected over time. Old and new furniture mixed together, a group of framed pictures leaning on the wall, books, plants and a worn rug. Fits lofts and top-floor homes with big windows.
    - **Parisian:** old and new mixed together. A curvy sofa, an old mirror, a marble side table and an antique rug against white walls. Fits brownstones with fancy trim and fireplaces.
        - **Furniture catalog:** before staging a Parisian home, open references/furniture-catalogs/more-styles.md and look under Parisian. The list is still short, so use the pieces that fit and describe the rest of the furniture from the style description above. Put each piece's Looks Like line in the prompt. Skip anything marked Don't Like. Write the page name and piece numbers in the Staging Log, and don't use the same piece in two homes in a row.

**How the styles work**

- Pick one style per home, and use it in every room and every photo of that home.
- Pick a style that suits the home, and try not to use the same style as the last home.
- The furniture colors come from the next color set in line (below). Write the style and the color set in the Staging Log.

## The Color Sets

These are only used with the eight design styles. A color set is a fixed recipe for the colors of the furniture we add: one color for the sofa, one for the chairs, one for the pillows and one for the rug. Each home staged with a design style gets the next set in line, and after set 4 you start again at set 1. A color set only changes the furniture we add. It never changes the home's walls or floors.

These four are called the Safety Sets. They're light, calm colors that Tony and Padraic approved on December 15, 2026. You can see each one in the same sample room on the Color Sets page (color-sets.html).

**These rules apply to every set**

- Both sofa pillows are the same color.
- Artwork keeps its own colors.
- When writing the prompt, use the words in the "Looks Like" column. The AI tool understands those words better than store names or paint names.
- If the AI tool won't change the color of the rug, ask it to replace the rug with a smooth, flat wool rug in the color you want.

| # | Set | Looks Like | Hex |
|---|---|---|---|
| 1 | White | Sofa ivory linen, chairs ivory, pillows ivory, rug ivory wool | #DCDDD7, #D7DBD9, #D6D5D2, #C9C5B8 |
| 2 | Cream | Sofa cream linen, chairs soft tan, pillows camel, rug warm gray flat wool | #DDDED9, #D7CEC7, #C8AC97, #ACA59D |
| 3 | Taupe | Sofa light taupe, chairs ivory, pillows mink, rug ivory wool | #CBC2B9, #DEDCDD, #A8A197, #CBC5B5 |
| 4 | Stone | Sofa stone gray linen, chairs ivory, pillows flax, rug ivory wool | #D9D8D3, #D9D9D7, #D4CEC2, #CCC2B8 |

The hex codes are the computer codes for each color, taken from the sample rooms. They show roughly how each color looks in a photo.

### The Statement Sets

These are bolder color sets. The sofa is a strong color and the chairs are a second color, so the whole room reads as one look. The person staging the home can pick one of these instead of the next Safety Set in line. Always show pictures of all ten when offering them.

| # | Set | Looks Like | Hex |
|---|---|---|---|
| 5 | Blue | Sofa ink blue velvet, chairs ochre, pillows cream, rug pale blue-gray | #28394C, #AC8454, #CBCBC7, #A2A8AD |
| 6 | Green | Sofa evergreen velvet, chairs rust, pillows cream, rug pale sage | #384A3F, #9C644C, #CACAC5, #A8A99B |
| 7 | Burgundy | Sofa muted burgundy velvet, chairs sage, pillows cream, rug soft gray | #7E4E4F, #9C9D91, #CECEC6, #BCB9B6 |
| 8 | Brown | Sofa chocolate velvet, chairs slate blue, pillows ochre, rug ivory | #584234, #737F8E, #BF9357, #C9C0B8 |
| 9 | Olive | Sofa olive velvet, chairs chambray, pillows cream, rug ivory | #796B43, #979FA8, #D0D1CB, #C9C0B8 |
| 10 | Slate | Sofa slate velvet, chairs rust, pillows cream, rug ivory | #63686C, #A16046, #CFCFCA, #C9C0B7 |
| 11 | Ochre | Sofa ochre velvet, chairs ink blue, pillows cream, rug light gray | #946A35, #3B4F67, #D0D0CA, #AFAFB0 |
| 12 | Rust | Sofa rust velvet, chairs sage, pillows cream, rug ivory | #8F5A3C, #9FA096, #D0CFC9, #C9C0B7 |
| 13 | Sage | Sofa sage velvet, chairs plum, pillows cream, rug ivory | #858876, #968189, #D0D0CB, #C9C0B7 |
| 14 | Plum | Sofa plum velvet, chairs ochre, pillows cream, rug ivory | #81666C, #A67F48, #D0D0CA, #C9C1B8 |

## What We Learned From Testing

We tested this whole process on 1034 Garden St, Unit 1. Here's what we learned, so the same mistakes don't happen again.

- **An inspiration picture can change the room, not just the furniture.** In the test, the AI tool copied the inspiration picture's gray walls, wall paneling and built-in shelves, and even moved the camera. The prompt has to say clearly that the room stays exactly the same and only the furniture comes from the inspiration picture.
- **Never show the AI tool the inspiration picture.** When it could see it, it copied the inspiration room's walls, windows and layout onto our room. Describing the furniture in words keeps the real room intact.
- **Never use an AI-made picture as the inspiration.** Its mistakes get copied too. In the test, an unwanted fern and a chair facing the wrong way kept coming back.
- **The AI tool sometimes changes things on its own.** In the test, it removed the shelves under the kitchen island without being asked. Always compare the staged picture with the original.
- **Too many small fixes wear the picture down.** One fix at a time works well, but wear can show after as few as three or four fixes. Starting over from the worn picture doesn't fix it. Starting over from the first clean version, with every change in one request, does. So make the big decisions early.
- **Watch the edges of the photo.** Furniture can get cut off at the edge of the picture. Ask for every piece to fit fully inside the photo.
- **Outdoor spaces need outdoor inspiration pictures.** Indoor pictures don't work for a backyard or roof deck, which is why the _OutdoorFurniture folder exists.

## Badge And Publishing

- **The AI Staged badge:** use the file Story-AI-Staged-Badge.svg (on Google Drive, in Website, then 03_Icons) exactly as it is. Its size and position on the photo are set in the AI Badge spec in the "IG - Feed+Stories" Figma file. Never redraw it, and never replace it with typed words.
- **Be honest:** a staged photo only shows added furniture. An idea for a redesign or renovation is a separate picture and must be clearly labeled as a concept. Never say AI furniture is a real piece from a real designer.
- **Show the original too:** when we publish a staged photo, we show the same photo without staging next to it, so people can see what's real.

## Staging Log

A record of every home we've staged. Add a new row at the bottom after every job. The first eleven rows are from before we started using inspiration pictures.

| Property | Type | Rooms Staged | Inspiration Pictures Used | Date |
|---|---|---|---|---|
| 102 Shearwater |  | Old style: Modern Contemporary, old set 1 | | Dec 13, 2026 |
| 1110 Park |  | Old style: Mid Century Modern, old set 3 | | Dec 13, 2026 |
| 630 Adams |  | Old style: Scandinavian, old set 4 | | Dec 13, 2026 |
| 1030 Hudson |  | Old style: Japandi, old set 5 | | Dec 13, 2026 |
| 1500 Garden, 8L |  | Old style: Artist Loft, White set | | Dec 18, 2026 |
| 1100 Clinton, 501 |  | Old style: Modern Contemporary, Cream set | | Dec 18, 2026 |
| 1008 Park |  | Old style: Parisian, Taupe set | | Dec 18, 2026 |
| 826 Hudson, 2 |  | Old style: Scandinavian, Stone set | | Dec 18, 2026 |
| 720 Clinton, 308 |  | Old style: Industrial Loft, White set | | Dec 19, 2026 |
| 319 5th, 1 | Portfolio | Old style: Modern Contemporary, burgundy and sage | | Dec 19, 2026 |
| 210 Bloomfield, 2 |  | Old style: Mid Century Modern, rust and sage | | Dec 20, 2026 |
| 1034 Garden St, Unit 1 | Portfolio | Living, Dining, Kitchen, Bedroom 1, Bedroom 2, Office, Backyard | Living L105, Office O6, Bedroom 2 B15, Backyard Y14 | Dec 21, 2026 |
| 74 Madison St, Unit 1 | Portfolio | Living, Dining, Kitchen, Sitting Room, Bedrooms, Nursery, Backyard | Living L58 (table), Sitting Room L32, Bedroom B16 (rug) | Dec 22, 2026 |
| 299 Pavonia Ave, #310 | Portfolio | Main Loft, Dining, Kitchen, Upstairs Bedroom, 2 Bedrooms | Artist Loft style, from Tony's own reference pictures | Dec 23, 2026 |
| 385 Minoma Ln, Franklin Lakes | Portfolio | Patio, Kitchen, Pine Room, Piano Room, 2 Bedrooms | Modern Contemporary style, White set | Dec 23, 2026 |
| 262 1st St, Jersey City | Portfolio | Living, Dining, Kitchen, Bedroom 1, Bedroom 2, Kids Room, Office, Deck, Backyard | Bedroom 1 B1 (nightstands), Bedroom 2 B7 (nightstands), Kids Room B26 (nightstands), Office O7 | Dec 23, 2026 |
| 444 Pacific Ave, Jersey City (Rental) | Live Listing | 7 photos | Modern Contemporary style, Cream set | Dec 29, 2026 |
| 444 Pacific Ave, Jersey City (Main) | Live Listing | Living, Dining, Kitchen, Back Room, 2 Bedrooms | Living room in Rust set, other rooms planned by hand | Dec 29, 2026 |
| 110 Washington St, Hoboken | Live Listing | Living, Dining, Kitchen, 2 Bedrooms, 2 Bathrooms, Exterior | Scandinavian style. Catalog pieces: Living 31, 49 (in walnut), rug L24. Dining 8 and 15 (both in white). Front Bedroom 77, 55, 70, 38. Primary Bedroom 81, 61, 73 | Dec 31, 2026 |

## Prompts For The AI Image Tool

A prompt is the set of written instructions we give the AI image tool. Copy the right one below, fill in the parts in [square brackets], and paste it into the tool.

**For Roll The Dice.** Give the tool only the photo of the room and the approved layout sketch. Never attach the inspiration picture (see Step 7). Describe each piece of furniture in plain words instead: what it is, its shape, its material or fabric, and its color. For example: "a low cream boucle sofa with rounded arms," not "the sofa from the picture."

```
Stage this real photo of a room. Add furniture and decor only.

The room itself must stay exactly as it is in this photo: same walls and wall color, windows, doors, floors, ceilings, moldings, fixtures and views, and the same camera position, angle, framing and lens. Do not add, move or change any walls, windows, doors, shelves, paneling or other parts of the room.

Remove from the photo: [everything that comes out].

Add these pieces: [each piece described in words: what it is, shape, material or fabric, and color].

Keep every piece fully inside the frame, sized to fit the room, with clear walking paths. No TVs or loose cables.

[Portfolio only: Remove the ceiling vent and fill it with plain smooth ceiling.]

Keep the natural light and white balance of the photo. Crisp, sharp photorealistic real estate photograph.
```

**For Pick A Design Style.** Give the tool only the photo of the room and the approved layout sketch.

```
Virtually stage this real listing photo. Add furniture and decor only.
Keep everything else exactly as it is: walls, windows, doors, floors, ceilings, moldings, fireplaces, finishes, views, camera angle, framing, light and color.

Style: [Minimalist Modern / Modern Contemporary / Mid Century Modern / Scandinavian / Japandi / Industrial Loft / Artist Loft / Parisian]. A warm, lived-in home. Fit the furniture to the room's size and keep clear walking paths.

Colors for added pieces only: [Looks Like words from the color set].
Both sofa pillows the same color.

Do not add: TVs, loose cables, or anything built in.

It should look like the furniture was really there when the photo was taken. Match the original's light, white balance and grain. No warm filter.
```
