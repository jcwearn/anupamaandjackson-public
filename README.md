# Anupama & Jackson

The wedding site at **[anupamaandjackson.com](https://anupamaandjackson.com)** — schedule,
travel, dress code, RSVP and an eVisa helper for guests travelling to Hyderabad.

> **This is a read-only published snapshot.** Development happens in a private
> repo; a CI job mirrors the filtered tree here on every merge. Issues and pull
> requests opened here won't sync back upstream, and commits here will be
> overwritten by the next sync. Feel free to read, fork, and steal ideas.

React 19 + TypeScript on Vite, deployed to Cloudflare Pages, with a private backend, wedding-hq.

## The interesting part: per-guest pages without a login

Guests each see a different schedule — some are invited to the Kerala trip, some to a
subset of events, some have a roommate and a price. Doing that the ordinary way means
accounts and sessions. This site has neither.

Instead, the pages are static and carry no guest data. Enter your name and the browser
sends it to a small Cloudflare Pages Function, which asks wedding-hq — a private planning
backend that holds the guest list — for that one guest's page. Only that page comes back:
the schedule, what to wear, the Kerala itinerary and your own trip details. The Function
attaches the event details on the server, so neither the guest list nor any invite-only
event is in the static files.

The honest caveat: this is not a security boundary. The guest list is small and names are
guessable, so anyone willing to guess names can look up a page. It is a courtesy that
keeps one guest from idly reading another's arrangements, not a lock.

wedding-hq is private and is not part of this snapshot, and neither is the guest data.

## Also here

- **Prerendering.** An SSR entry plus a prerender script emit static HTML per route, each
  with its own Open Graph image generated at 1200×630 by headless Chrome from a manifest.
- **An eVisa helper.** The India e-visa form wants photographs to precise specifications;
  this walks guests through it, including client-side image conversion and compression.

## What is filtered out

Guest data. The roster, the RSVP exports and the responses file that records room
pairings all stay in the private repo — see `.publicignore`, which is published so you
can see exactly what is held back. The tests here run against synthetic fixtures.

## License

MIT. See [LICENSE](LICENSE).
