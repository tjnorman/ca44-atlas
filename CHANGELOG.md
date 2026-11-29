# Changelog

## 0.4.1 — Nov. 27, 2026

- Bridge update: new timeline entry for Supervisor Janice Hahn's Nov. 17, 2026 motion before the Los Angeles County Board of Supervisors,
  "Responding to the Vincent Thomas Bridge Closure," read from the County's copy of the motion. The motion document
  does not record a vote, so the atlas does not state one.
- Bridge update: new "In the news" list (five reports, Nov. 13 to Nov. 19, 2026) on the detour flooding and the
  County's response. It is shown apart from the facts and labeled as news reports that point toward records; each
  entry has its outlet, date, headline, and link, and the list is due for review by Dec. 31, 2026.
- New check `projects-news-apart`: every news entry is complete, and no fact cites a news link.

- Nov. 29, 2026: `wrangler.jsonc` added so Cloudflare builds the site from `main` and serves it at ca-44.com and
  www.ca-44.com.

## 0.4.0 — Nov. 27, 2026 (public launch)

- The repository is public and the atlas is served at https://ca-44.com through Cloudflare Pages;
  ca-44thcd.com redirects there.
- Before launch, the full commit history was checked for API keys, home addresses, records about private
  people, and campaign language. None were found; request logs carry `REDACTED` in place of every key.
- Publisher statement added to the site (About section and footer) and the README: a personal, nonpartisan
  project of Thomas J. Norman, not a product of the Northwest San Pedro Neighborhood Council, California
  State University, Dominguez Hills, or any campaign, party, or officeholder.
- Removed the private-draft banner and the instruction that told search engines not to index the page.
- `scripts/build-site.sh` assembles the published folder (`site/` plus `data/ca-44/`).
- The pipeline now identifies itself to data publishers as `ca44-atlas` (it had kept the WI-7 Atlas name).

## 0.3.0 — Nov. 26, 2026 (private draft)

- Bridge update: the Vincent Thomas Bridge deck replacement (closed Nov. 7, 2026; expected to reopen March 1, 2028),
  every fact read from Caltrans releases and project pages (`data/curated/projects.yaml`), with day counts and the
  Route 47 highway cameras.
- New `cameras` source: Caltrans highway cameras inside either plan, from the CWWP2 District 7 status file, with links to
  current images and live video.
- New `airports` source: FAA airports and heliports inside either plan (BTS NTAD), with a position layout check.

## 0.2.1 — Nov. 26, 2026 (private draft)

- New check `bef-state-cd120`: the state's own AB 604 block file (Statewide Database) must assign the same
  blocks to the district as the Census Bureau's 120th Congress file. On Nov. 26, 2026 the two files agreed
  on all 519,723 California blocks, including the 6,672 in CA-44.

## 0.2.0 — Nov. 26, 2026 (private draft)

- New `laus` source: BLS monthly unemployment for every city of 25,000 or more in either plan, with Los Angeles
  County, California, and the United States; whole-city scope labeled.
- New `ports` source: Corps of Engineers dock records for the Port of Los Angeles and the Port of Long Beach,
  each dock tested against both plans; monthly container counts from each port, checked against the ports'
  own year totals and, for Long Beach, between two of its tables.
- Full-resolution plan outlines saved for point tests (colleges, stations, docks).
- License: code MIT; text and compiled tables CC BY 4.0 (`LICENSE-CONTENT.md`).

## 0.1.0 — Nov. 26, 2026 (private draft)

- First build, adapted from the WI-7 Atlas pipeline.
- New `plans` source: both CA-44 plans from Census block equivalency files, 2020 block populations,
  and TIGER/Line block shapes; cities and places; overlap between plans.
- New `acs_plan` source: tract-based ACS estimates for the new lines, with a method check against
  the Census Bureau's figures for the 2021 lines.
- Removed county-based sources (unemployment, jobs, county population estimates, municipalities) and
  Wisconsin-only sources (WisDOT roads and cameras, the Blatnik Bridge, Wisconsin Social Security tables).
