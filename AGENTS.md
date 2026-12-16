# New Human Shell

Show the organization mark beside the New Human Shell homepage heading.
Keep `site/assets/organization-mark.png` and the `site/mark.png` favicon identical to
`site/assets/organizations/new-human-shell.png` in the `thedynamiclinker.com`
checkout. The approved mark is white `a|b` on black in Noto Sans Mono Regular.
Lead into the existing YHWH and ix sections from that heading.
Raise only the Greek ιχ in the homepage tile, keeping (ix) on the baseline.
Keep the Unix lineage and link the closing invitation to the book below.
Label each package in “Also in the shell” with its GitHub repository slug.

Put the book at `#zero-to-ix` between the YHWH and ix introduction and
“Also in the shell”. Keep the listing identical to `usr/sys/0.0-one-cell/boot.asm`
in `new-human-shell/zero-to-ix`. Run `make first-book` there and copy
`usr/obj/book/zero-to-ix-0.0.pdf` to `site/zero-to-ix.pdf` when the book changes.
This edition boots the first program. Keep the full ix disk out of the site.

Export the committed site from Root with `bin/get websites --site
thedynamiclinker/new-human-shell.org --output DIR`. Upload the export with
`wrangler versions upload --name new-human-shell-site --compatibility-date
2026-12-07 --assets DIR` and deploy the resulting version with
`wrangler versions deploy VERSION@100% --name new-human-shell-site`.
Use `--profile root-enterprise-aliases` for both commands on Jason’s machine.

Use `https://thedynamiclinker.com/` for navigation between Root Enterprise
organization sites. Keep direct links to project resources.
