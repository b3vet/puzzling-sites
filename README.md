# puzzling-sites

Public pages for the games: legal texts (terms of use, privacy policy, KVKK notice,
ads and privacy choices) in Turkish and English, support contact, and `app-ads.txt`.
Served by GitHub Pages at https://puzzlinggames.laneburn.com/ (the repository root is the site root).

The pages are generated; do not edit the HTML by hand. Each game's texts live in that
game's project repository and are rendered by its `tools/legal-site` tool:

    tools/legal-site --out <path to this repository>

The tool rewrites only the game's own folder plus the shared files (`index.html`,
`404.html`, `CNAME`, `.nojekyll`, `README.md`; `app-ads.txt` lines are merged) and
checks the result (placeholders, Markdown leftovers, internal links).

Path convention: every game gets one folder named after its id.

    /<game>/                      the game's page: documents in both languages, support
    /<game>/<lang>/<document>/    one page per document; lang is `tr` or `en`,
                                  document is `terms`, `privacy`, `kvkk` or `choices`

These addresses are entered in the game, App Store Connect and the ad network
console, so a published address must never change.
