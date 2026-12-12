---
name: story-instagram-property-briefs
description: Verify sold-property listings and write one Story Instagram Feed brief per property folder.
---

# Story Instagram Property Briefs

**Input:** The parent folder containing the property folders. At the start of each run, if no location was supplied, ask: “Where’s the folder that contains the property folders? Please share its path or link.” Use only the location supplied for this run. Verify read and write access before processing; if access is missing, explain what is needed rather than guessing another location.

**Output:** One `instagram-brief.txt` at the root of each property folder, not in an image subfolder.

1. **Read the live rules.** Open the [Brand Guide](https://raw.githubusercontent.com/StoryResidential/storyhq/main/brand-guide.md) first, then the [Writing Guide](https://raw.githubusercontent.com/StoryResidential/storyhq/main/writing-guide.md). Apply the current V5 filter and the Instagram Feed / Portfolio section. If either guide cannot be opened, name it and stop.
2. **Identify the property.** Check folder and photo filenames for the address, town, and unit. If there are multiple plausible records, compare original photos with the listing gallery. A photo match helps establish identity; it does not verify a sale. Leave all photos, marked covers, and folder names unchanged.
3. **Verify the listing and the deal.** Start with Story’s Compass listing or sales profile. Read the description and transaction history. Match asking price, closing price, and date to the same transaction and exact unit; keep the unit and MLS ID in the internal notes. Do not mix prior sales, relists, or nearby units. Exact-unit sold records from other sources may support property details as permitted by the Writing Guide. Use only Story’s Compass listing or profile for caption closing price, sale performance, and Story’s role. Another broker’s Compass record is not sufficient for those lines.
4. **Write the brief.** Start with the address and town, without the unit number on the public caption line. Use V5 to describe the home in your own words, using verified details rather than staging or decor. Keep the asking price in the internal notes. Mention performance versus asking only when both prices are verified from the same deal and the result is worth noting. Put the verified closing price on its own final caption line. If it cannot be verified, omit that line and flag it in the notes. Follow the live Writing Guide for any other caption requirements.
5. **Save and check.** Put the copy first, followed by a separate Source / Internal Notes section with exact listing links, pricing evidence, and any unresolved facts. Save as `<property folder>/instagram-brief.txt`. Do not overwrite an existing brief without approval. Read back every new file and report how many were created, skipped, or flagged. Do not publish the briefs or upload photos or property data to GitHub.
