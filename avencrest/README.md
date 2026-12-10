# Avencrest Experience

An interactive demonstration of Avencrest, an enterprise intelligence platform.
Live at <https://sierrahall.github.io/avencrest/>.

Five clickable screens: Executive Command Center, Tasks and Accountability,
Intelligence and Evidence, Decisions and Outcomes, and the Personalization and
Workspace Studio.

`index.html` is a build artifact, not source. It is one self-contained file —
script, styles and all six font faces inlined — so it runs with no account, no
server, no database and no internet connection. Editing it by hand will be
overwritten; the source lives in the private `avencrest` repository and is
regenerated with `npm run build:demo`.

It carries no credentials, no connection strings and no organizational data. The
Converse case is original analysis of public NIKE, Inc. filings, cited in place;
the personal workspace data and the operational percentages are sample values,
labelled where they appear.
