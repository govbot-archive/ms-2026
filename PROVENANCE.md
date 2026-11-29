# Provenance: Mississippi 2026 Regular Session

This repo is the archive of one finished legislative session: **Mississippi 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-06 to 2026-04-15). It holds only that session's folder:

    country:us/state:ms/sessions/2026/

| | |
|---|---|
| Bills | 4,116 |
| Files | 22,276 |
| Bills with roll-call votes | 1,008 |
| OpenStates' count when copied | 4,116 (API 2026-11-28) |
| Copied from | [`govbot-history/ms-legislation-data`](https://github.com/govbot-history/ms-legislation-data) (until 2026-11-27: `govbot-data/ms-legislation`) |
| Source commit | [`5189bdfaafc2bb90a42ea48ca0e41cb8be7da4ea`](https://github.com/govbot-history/ms-legislation-data/tree/5189bdfaafc2bb90a42ea48ca0e41cb8be7da4ea) (2026-11-25T02:04:52-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/ms-legislation-scraper`](https://github.com/govbot-history/ms-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/ms-legislation-data.git src
    git -C src checkout 5189bdfaafc2bb90a42ea48ca0e41cb8be7da4ea
    diff -r src/country:us/state:ms/sessions/2026 country:us/state:ms/sessions/2026   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
