# New Listing Launch

The master copy of how Story Residential launches a new listing, from the moment the photographer's photos arrive to the Just Listed email blast. Only Tony or Padraic approves changes.

This file replaces the older Notion pages "New Listing Launch · Workflow Map" and "AI Prompts". Where those pages say something different, this file wins.

## How To Use This

There are two ways to run it.

- **The whole launch.** Tell Claude: "Run New Listing Launch. Ask me which property first." Claude works through steps 1 to 9 in order and waits for the person running it at every stop.
- **One step on its own.** Tell Claude: "Run step 5, AI Stage, on its own." Each step below says what it needs before it starts, so it works on any property or folder without running the steps before it. If something the step needs is missing, Claude asks for it instead of guessing.

The Story Prompt Hub page has a Copy button for each of these phrases.

## Ground Rules For Every Step

- **Ask first, never guess.** Before starting, confirm the property address, the unit (if there is one) and the Drive folder. Never guess an address, a unit or an email address.
- **Ask before changing, deleting or sending.** Claude asks the person running this guide before deleting a file, sharing a folder or sending any email. They see the draft and who it goes to, then press Send themselves.
- **Stay in the property's folder.** Work only inside the one property folder in the Story Google Drive. Don't touch other properties or folders.
- **Originals stay untouched.** Never edit, overwrite or re-save the photographer's photos. Staged and Instagram images are always new copies.
- **Ask, don't assume.** If something doesn't match this guide, stop and ask before going on. That includes a photo still horizontal, a missing cover, a folder that isn't where it should be, or a step that isn't clear. Never fill the gap by doing the person's part, like cropping, or by adding versions or folders nobody asked for.
- **Check, then say done.** At the end of each step, count the files, check the names and open a few to make sure they look right before saying the step is finished.

## The Folders

Every property folder gets the same six folders, side by side. None goes inside another; the layout is kept as flat as possible.

| Folder | What goes in it | Who fills it |
|---|---|---|
| `_Originals` | The photographer's MLS-ready photos, renamed | Claude, step 3 |
| `_Ai-Staged` | AI-staged copies of the originals | Claude, step 5 |
| `_Verticals-Branded` | The vertical crops with the 30px Linen border and the Story logo | Claude, step 7 |
| `_Verticals-Unbranded` | The vertical crops from Lightroom, with no border or logo | The person running this guide, step 6 |
| `_IG-Feed-1080x1440` | Instagram feed images | Claude, step 7 |
| `_IG-Story-1080x1920` | Instagram Stories images | Claude, step 7 |

## The Steps At A Glance

| Step | Name | Who | Stops For The Person Running It? |
|---|---|---|---|
| 1 | Check For New Photos | Claude | No |
| 2 | Ask To Start | Claude | Yes, they say go |
| 3 | Set Up The Property Folder | Claude | No |
| 4 | Delete The Zip | Claude | Yes, asks first |
| 5 | AI Stage | Claude | No |
| 6 | Review And Crop | The person running this guide | Yes, their turn |
| 7 | Make Branded Verticals And Instagram Sets | Claude | Yes, they check |
| 8 | Email The Agent | Claude drafts | Yes, they press Send |
| 9 | New Listing Email Blast | Claude prepares | Yes, they review |

---

## Step 1: Check For New Photos

**Needs:** nothing. This step starts the launch.

1. Look in the Story Admin inbox (admin@storyresidential.com) for a new photo delivery email from one of Story's photo vendors: Visual Grip (orders@visualgrip.com) or LuxQue.
2. From that email, read the property address, the unit (if there is one) and the listing agent's name. The agent's name is usually in the email. If any of these is missing, note it for step 2.

## Step 2: Ask To Start

**Needs:** the delivery email from step 1.

1. Tell the person running this guide: "We got new property images. Do you want me to start the new listing launch?" Include the address, unit and agent's name from the email, and anything that was missing.
2. Wait for their yes. Nothing else happens until they say go.

## Step 3: Set Up The Property Folder

**Needs:** the property address and unit, and the delivery (the zip file or download link from the vendor's email). If either is missing, ask.

1. **Download.** Download the low resolution (MLS-ready) photos into the right year folder in the Story Google Drive, inside a folder for this property. Unzip them.
2. **Rename.** Give every photo a Name Only file name (see Name Only File Names below). If the photos already follow that pattern, skip this part.
3. **Make the folders.** Make the six folders listed in The Folders above, side by side in the property folder: `_Originals`, `_Ai-Staged`, `_Verticals-Branded`, `_Verticals-Unbranded`, `_IG-Feed-1080x1440` and `_IG-Story-1080x1920`. If a folder already exists, use it instead of making a second one.
4. **Check, then move.** Check every name against the pattern and count the photos against the delivery. Then move the photos into `_Originals`.

### Name Only File Names

The pattern is: building number, street name with suffix, city, unit, then a three digit photo number.

`BuildingNumber-StreetNameAndSuffix-City-Unit-001.jpg`

Example: `485-PalisadeAve-JerseyCity-UnitA-001.jpg`

- Words are joined with no spaces, each starting with a capital letter (`PalisadeAve`, `JerseyCity`).
- Write the unit as `Unit` plus its name (`UnitA`, `UnitG11`). Leave the unit out only when it's confirmed that the property has no unit.
- Keep the file's own extension (`.jpg`, `.jpeg`). Don't convert files.
- Keep the photographer's order. Their first photo becomes `001`, the next `002`, and so on.
- Before renaming, check that no file already has the new name. Never overwrite a file.
- If more photos arrive later for the same property, give them the next numbers in line. Never renumber the photos already named.

## Step 4: Delete The Zip

**Needs:** the property folder, with the photos already in `_Originals`.

1. Check that every photo from the zip file is in `_Originals`, with the right count and names.
2. Ask before deleting the zip file. Delete it only after a yes.

## Step 5: AI Stage

**Needs:** a folder of photos to stage. In a full launch that's `_Originals`. Run on its own, ask which folder.

1. **Read the rules first.** Open the current [AI Staging Guide](ai-staging-guide.md) and follow it.
2. **Make two sets.** Make one set with the AI Staged badge and one without. There's no need to ask which is wanted (see the AI Badges section of [design-guide.md](design-guide.md)).
3. **Stage every photo.** Stage every photo in the folder, every angle of every room, not just one angle per room. Keep the furniture the same across angles of the same room.
   - Rooms that are already furnished get restaged too. Keep the original photo as it is.
   - Rooms that were already AI-staged get restaged too.
4. **Save copies.** Save the badged photos in `_Ai-Staged/_With-AI-Icon` and the others in `_Ai-Staged/_Without-AI-Icon`, with the same file name and photo number as the original. The originals stay untouched.

## Step 6: Review And Crop

**Needs:** the property folder. This is the step for the person running this guide; Claude hands it over and waits.

1. Send the person running this guide a link to the property folder and say Claude's side is done.
2. Remind them to check:
   - Is the AI staging acceptable?
   - Are the files named correctly?
   - Is the zip file deleted?
3. Remind them of their part:
   - Crop the photos into verticals in Lightroom.
   - Export them into `_Verticals-Unbranded`.
   - Pick a cover photo and rename it with `Cover-` in front, for example `Cover-485-PalisadeAve-JerseyCity-UnitA-001.jpg`.
4. Wait until they say their part is done.
5. Don't start step 7 until a Cover- file is in `_Verticals-Unbranded`. If there isn't one, remind the person to pick and rename the cover.

## Step 7: Make Branded Verticals And Instagram Sets

**Needs:** the finished verticals in `_Verticals-Unbranded`, with the cover photo already renamed. Run on its own, ask which folder.

Use only the crops in `_Verticals-Unbranded`, exactly as they were left. Never crop or re-crop a photo yourself. Make one set per folder, with no badged and unbadged split.

The "IG — Feed+Stories" Figma file is the master for how these images look. The sizes below come from its Spec Sheet and from the Instagram section of [design-guide.md](design-guide.md).

### Branded Verticals

- Make a branded copy of every photo in `_Verticals-Unbranded`, the cover included, at full size.
- Each one gets the 30px Linen (#FCF7F1) border and the white Story logo on the photo. The look to match is in the "IG — Feed+Stories" Figma file.
- Save them in `_Verticals-Branded`. The unbranded photos stay untouched.

### Feed (1080 × 1440)

- Make one feed image from every photo in `_Verticals-Unbranded`.
- The cover photo stays untouched: no border and no logo.
- Every other photo gets the 30px Linen (#FCF7F1) border and the white Story logo on the photo (the Logo On Photo layout): photo 1020 × 1380, logo 135 × 30 centered at x 473, y 1320, with its soft shadow. Photo corners are rounded 4px.
- Save them in `_IG-Feed-1080x1440`.

### Stories (1080 × 1920)

- Make the Stories images from the same full-size photos in `_Verticals-Unbranded`, trimming the sides to fit. Never make them by enlarging the feed images.
- Every photo, the cover included, gets the 30px Linen border and the white Story logo on the photo: photo 1020 × 1860, logo at x 473, y 1800.
- Save them in `_IG-Story-1080x1920`.

### Before Saying Done

Check every image is the right size, the border and logo are in place, nothing is stretched, and the counts match `_Verticals-Unbranded`. Then show all three sets to the person running this guide to check.

## Step 8: Email The Agent

**Needs:** the property address, the agent's name, and the finished `_Ai-Staged`, `_IG-Story-1080x1920` and `_IG-Feed-1080x1440` folders.

1. Ask whether to send the photos to the agent.
2. Find the agent's email address in the contacts or past mail of the person running this guide. Never guess one. If it can't be found, ask.
3. Draft the email below, word for word. Fill in only the agent's name, the address and the three folder links. Don't link `_Originals` or either verticals folder.
4. Show them the draft, the agent's address and any folder sharing it needs. They press Send.

```text
Hi [Agent],
The photos for [Address] have been edited and ready to use.
Each link opens one folder:

AI-Staged-Images: [link to _Ai-Staged]
Rooms with furniture added by AI. There are two folders inside. Please use the photos in "_With-AI-Icon" for the MLS. "_Without-AI-Icon" has the same photos without the icon, in case you need a clean version.

Instagram-Story-Images: [link to _IG-Story-1080x1920]
Tall 1080 × 1920 images with the Story logo, ready for your Instagram Stories.

Instagram-Feed-Images: [link to _IG-Feed-1080x1440]
1080 × 1440 images with the Story logo for Instagram posts.

Once you add your listing to the Compass site, our system will detect it within 24hrs and send you a "New Listing" email blast that you will be able to send to your email distribution list

If you'd like any changes, just reply here.

[Your first name]
```

After the email goes out, Claude checks the Compass site once a day until the listing appears (step 9).

## Step 9: New Listing Email Blast

**Needs:** the property address and unit. The listing must already be Active on Compass.

1. **Wait for Compass.** Check daily until the exact listing and unit show as Active on Compass. Don't start until they do.
2. **Prepare.** Gather the listing facts from the Compass listing, pick the photos and write the copy, then show the person running this guide for their check.
   - Photo picks follow Listing Photo Selects in [brand-guide.md](brand-guide.md), section 7: only the really strong shots, lead with the money shot, skip bathrooms unless they're truly exceptional, skip super-wide drone shots, include the building exterior unless it's a really bad shot.
   - Copy follows the [Writing Guide](writing-guide.md).
3. **Build.** Build the email in the Compass Marketing Center template "New Listing Email - Working Copy", using the Chrome profile of the person running this guide, signed in to Compass. If Compass blocks Claude, they paste the prepared facts, photos and copy in themselves.
4. **Review.** The person running this guide reviews it. Nothing is sent from Compass without their review. The agent sends the blast to their own email list.

---

## Open Questions

- **Floor plans:** the old Notion page put floor plans in a separate `_FLOORPLANS` folder with their names unchanged. Do floor plans still get their own folder, or a place among the six?

## Known Tensions (Flag, Don't Fix)

- [design-guide.md](design-guide.md) still lists the feed layout (Logo Below or Logo On Photo) as undecided. This recipe uses Logo On Photo, which Tony picked on December 12, 2026.
