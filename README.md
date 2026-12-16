# Needle in a Haystack: an OSINT investigation

Epitech cybersecurity project: play private investigators for a client and solve the case with open sources only. No warrant, no contact with anyone, no intrusion: everything has to be found in what the household already put online or left in public records, then cross-checked and proven.

The case: a client notices that her car is being used behind her back (fuel, mileage, tyres, seat and radio settings). She lives with several people and wants to know who drives it, why, and who knows about it.

> The people, accounts and places in this case are fictional: they were created for the exercise.

## What is in this repository

| Path | Content |
| --- | --- |
| [`report.md`](report.md) | The investigation report (in French): summary, method, household, timeline, analysis, leads ruled out, limits, sources |
| [`Preuves/`](Preuves) | Every piece of evidence the report cites (screenshots, archived pages, metadata dumps), named `person_source_subject_date` |
| [`Mindmap/`](Mindmap) | The investigation map (Obsidian canvas) linking people, accounts and evidence |

## Method

- **Passive only:** reading public profiles (Mastodon, Facebook, LinkedIn, Bluesky, Pixelfed), public Git repositories and their history, a public IRC server, web archives. No messages, no accounts created to interact, no attempt to log in anywhere.
- **Every claim is sourced:** each statement in the report links to a numbered source and its archived capture in `Preuves/`.
- **Every claim has a confidence level:** *established* (direct source), *probable* (several matching clues), *hypothesis* (clues without direct proof).
- **Cross-checking:** dates, places and accounts are compared across sources before a conclusion is drawn; ruled-out leads are kept in the report with the reason.

## Tools

| Tool | Used for |
| --- | --- |
| Mastodon public API | Profiles, follows, account creation dates |
| [maigret](https://github.com/soxoj/maigret) (in [Exegol](https://docs.exegol.com/)) | Username search across sites |
| git | Reading the full history of public repositories (`git log -p --all`) |
| IRC client | Reading a public IRC server (NickServ / ChanServ info) |
| Tor Browser | Reading a .onion site in "Safest" mode |
| [exiftool](https://exiftool.org/) | Photo metadata, GPS coordinates |
| [ffmpeg](https://ffmpeg.org/) | Video frames and audio spectrum analysis |
| Wayback Machine (CDX API) | Recovering deleted content |
| OpenStreetMap API, OSRM | Map edits and road distances |
| [Maltego](https://www.maltego.com/), [Epieos](https://epieos.com/) | Accounts linked to an email address |

## Skills practised

OSINT methodology, pivoting between identities and accounts, metadata analysis, evidence preservation, and writing a report a non-technical client can act on.
