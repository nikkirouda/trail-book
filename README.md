# Trail Book

A private, offline companion for a long walk: the day's plan, stops, a daily log, a pace check, a
gear checklist, safety notes and an emergency page.

**This repository is code only.** It contains no plan, no dates, no names and no log. Those live in a
separate private repository. The app fetches them once with a key the owner pastes in, keeps them on
the device, and then works with no signal.

- No dependencies and no build step. It talks to two network addresses: the GitHub API, for the
  owner's private repository (the only place the key is ever sent), and the USGS National Map tile
  server (basemap.nationalmap.gov), without credentials or referrer, when sections of map are downloaded
  or "Find me" fetches tiles near the current position. USGS therefore sees the device's address and the
  rough area of the route or position.
- A setup link (#/setup/owner/repo) asks before it changes which repository the plan comes from, and
  warns if the repository is not nikkirouda's.
- Everything fetched is treated as data: reduced to expected types, escaped before display, under a
  strict Content-Security-Policy.
- Position, sun times and pace are aids, not instruments. Carry a paper map.
