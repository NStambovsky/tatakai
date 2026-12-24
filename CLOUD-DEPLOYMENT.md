# Crosscamp cloud migration

The source repository remains `tatakai`; the published app is Crosscamp at
`/crosscamp/` in the personal website's Pages bundle. Existing history stays intact.

The current GitHub main versions of app.js, engine.js, style.css, extreme.js and
linear.js match the published files exactly. A different, uncommitted local
playtest version exists; it is not substituted for this verified production
baseline. The published HTML contains site-only analytics; preserve that include
when integrating this standalone public bundle into the full private site build.

The migration branch adds only a lockfile and Linux tests/artifact assembly.
It does not change gameplay, icons, production routes or deployments. Run
`npm ci --ignore-scripts` and `npm test` from a fresh checkout. The workflow's
`dist/` artifact contains the static game. Never deploy it as the entire personal
website. Production integration remains gated on preview checks and owner approval.
