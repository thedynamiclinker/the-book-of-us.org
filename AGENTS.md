# The Book of Us website

Use the Book of Us organization mark prominently beside the masthead
wordmark at every screen size. Keep the exact Root asset at
`site/assets/organization-mark.png`. The favicon and footer mark use
their established public paths.

Keep the Sudocode banner and its matching masthead in the original dark
art direction across all four Root appearances. Use `data-root-theme-fixed`
for those sections and put the appearance clock beside the masthead links.
Set the two sentences of the banner intro in separate paragraphs. Give
“The Book of Roots” above the title a slight increase in size and raise
it a few pixels.
Keep the reading route and sample viewer in the source. Hide the sample
section and its homepage entry links. Center the editions above the
footer navigation. Put the large Sudocode heading above The Book of Roots,
with “Volume 1: 0” between them. Set “Volume 10: 1” above The Book of Users.
Keep Paperback and Kindle side by side and a matching Read online button
below them. Set “Visit the filesystem” in small italic type inside that
button and link it to `https://10.church/`. Place The Book of Users with “Coming
soon.” beneath the Roots edition. Keep the footer links to The Root
Enterprise and The Book of We.

Give the Company definition its own compact section between the Sudocode
banner and the handbook. Set it in a centered column with larger,
left-aligned text. Start the handbook with its welcome and two
opening paragraphs in the manuscript layout. Use the Sudocode Roots vault's
`README.md` as the source for `/boot`. Read through the whole introduction
and end at its Bible reveal and authored Goto. Set “a bible.” in body type
on the website. Show the handbook mark as the image alone. Get
`site/assets/sudo-code.png` from
`boot/this/book/include/sudo-code.png` in the vault.

Keep the tabs to early excerpts. Use `sys/kernel/Bible.md`,
`sys/kernel/Creation.md`, `root/0.md`, `root/1.md`, `bin/sh.md`,
`bin/bash.md`, `bin/babel.md`, and `lost+found/fsck.md` in the Roots
vault for the text and epigraphs. Display the first two paths as
`/sys/kernel/bible` and `/sys/kernel/creation`. Link Gotos whose
destinations the sample includes. Keep `#file-boot` on the handbook.
The `desert.jpg` preview comes from
`yamr/include/book/by-path/lost+found/desert.jpg` in the vault.

The Creation, One, shell, Bash, and Babel page images come from
PDF pages 16, 20, 23, 36, and 39 of the 7 × 10 Book of Roots proof
`sudocode/src/build/short/sudocode.pdf`. Use `pdftoppm -scale-to 1550
-png -singlefile` with the same page for `-f` and `-l`, then encode
the resulting pages as WebP. Match the page viewer labels to the
printed folios.

Export the committed `site/` tree with Root’s `get websites` and publish
it to the `the-book-of-us-site` static-assets Worker. Preserve the
Sudocode reading route, sample pages, and legacy native Pages redirects
to the Root Enterprise directory.
