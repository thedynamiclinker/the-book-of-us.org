# The Book of Us website

Use the Book of Us organization mark prominently beside the masthead
wordmark at every screen size. Keep the exact Root asset at
`site/assets/organization-mark.png`. The favicon and footer mark use
their established public paths.

Keep the Sudocode banner and its matching masthead in the original dark
art direction across all four Root appearances. Use `data-root-theme-fixed`
for those sections and put the appearance clock beside the masthead links.
The reading route and sample viewer use the selected appearance. End the
main content with the early reading samples. Put the Book of Roots paperback
and Kindle links together in the footer. List Vol. 10: 1, The Book of Users,
as “Forthcoming.” there. Keep the footer links to The Root Enterprise and
The Book of We.

In the Sudocode banner, follow the book description with the Company
definition and put the handbook welcome immediately beneath it at every
screen size. Continue the introduction below the banner and before the
tabbed files. Use the authored `README.md` in the Sudocode Roots vault,
which prints as `/boot`. Read through the whole introduction and end at
its Bible reveal and authored Goto. Get `site/assets/sudo-code.png` from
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
