# BiblicalGenealogy

**An interactive family tree of the Bible, from Adam to the apostles — version 8.37.**

3,235 people and 1,160 families, with notes, Bible references and dates for every life, reign and major event, plus marriages (with order and whether wives were concurrent), causes of death, a 'Known for' line on every person, and the writer of every book of the Bible as tradition or the text records it. Leading rulers, generals and thinkers of the ancient world who lived alongside the biblical story are included for context. Built from the same GEDCOM file that is uploaded to Ancestry (complete_biblical_genealogy_v8.37.ged).

▶️ **Use it here: [https://countinbiskitsyo.github.io/BiblicalGenealogy/](https://countinbiskitsyo.github.io/BiblicalGenealogy/)**

---

## What's in the explorer

The page has four views, switched with the tabs at the top:

1. **Family view** — one person in the middle with their ancestors above and descendants below. Choose up to 80 generations, or All, in each direction, and how many generations of **Side branches** to show: the other children of every ancestor and their families (Cain and Abel beside Seth, Ham and Japheth beside Shem, and so on). With **Line up by year** on (the default) the view is a true family chart: everyone appears once, each child is joined to both parents, the selected person's ancestry runs straight down the middle, and each person sits at the height of their birth year on a year scale, so people born at the same time line up across the chart even when their genealogies have different numbers of generations (Joseph and Mary, for example). Families are laid out like a printed family tree: each family is a block directly beneath its parents, and brothers' and sisters' families sit side by side, tucking under one another only where their years don't overlap. Every person's husbands and wives are shown beside them, joined by a marriage line (blue on the husband's side, pink on the wife's, with a dot in the middle), as on Ancestry; a man with several wives has a marriage bar with each wife hanging from it. A husband or wife with no children of their own in their parents' family is placed next to their spouse, with a dotted line back to their parents. Each father has one family bar with his children hanging from it; a mother's line is a faint dotted curve (if she sits far away in her own father's family, it appears when you hover over her or her child). Bars never stack on top of each other and lines are kept clear of other people's cards. Hover over (or click) anyone to light up exactly the lines to their parents and children. Turn it off for the older layout spaced by generation, where a person reached two ways is shown again as a small dashed "shown elsewhere" card. Everyone appears once: where two lines meet, the second appearance is a small dashed card marked "shown elsewhere". Click anyone to move to them.
2. **Whole tree** — every person at once. The default layout runs the line of Jesus straight across from Adam to Jesus with everyone else arranged around it by era; a free-web layout is also available.
3. **Timeline** — every dated life drawn as a bar on a real time scale from about 4114 BC to AD 100. In **Family tree on time** mode every family is grouped together like an Ancestry tree: spouses and children sit right beside their parents, and the line of Jesus runs straight across the middle from Adam to Jesus with the other families branching above and below it. The line glows softly, with Mary's line (Luke 3) and Joseph's line (Matthew 1) each pulsing differently. Families not connected to Adam are kept in their own area below the main tree, and each child's bar hangs from its parent's bar at the year of birth, so generations step forward through history and you can see who overlapped whom. Click an empty spot to list everyone alive in that year; hover a bar to highlight its parents and children. Each era of biblical history has its own colour. Reigns, wars and events are marked, and a bar that fades out has no known death date.
4. **Review list** — lists for checking the tree: people with no parents, unusual dates, alternate names and more.

The **✦ Line of Jesus** button highlights the line from Adam to Jesus (Matthew 1 and Luke 3) in yellow in every view.

**Search** finds anyone by name, alternate name or ID. Selecting a person opens a side panel with their dates, events, other names, where they are found in Scripture, their biography and their sources.

## Sources and dates

- **Scripture first.** Where the Bible and tradition disagree, the tree follows the Bible and says so in a note.
- **Other sources** are named on each person: Josephus, Roman historians, classical Greek and Roman writers, ancient Near Eastern and Egyptian records, Chinese and Indian records, Herodotus, Maccabees, Eusebius, archaeology and tradition.
- **Dates** are reckoned from the Hebrew (Masoretic) text, anchored to Solomon's 4th year (966 BC), the Exodus (1446 BC) and 430 years in Egypt. Adam is about 4114 BC and the Flood about 2458 BC. Kings of Judah and Israel follow Thiele's chronology.
- **Every date is approximate.** Births not stated in any source are estimated from family generations, and each one is marked as estimated. Some biblical genealogies skip generations; where that matters, the notes explain it.

## Updating

Each update replaces `index.html` with the new version: **Add file → Upload files**, drop in the new `index.html`, then **Commit changes**. About a minute later the site shows the new version. The version number at the top right of the page always matches the version on this README, so you can tell at a glance whether the site is up to date.

## Repository layout

- `index.html` — the explorer (this is the website; all data is built in, and it also works offline if downloaded)
- `README.md` — this page

---

*A personal genealogy project. Biblical references follow standard English chapter and verse numbering.*
