# Air India Fleet Refurbishment Tracker

A running tracker of Air India's cabin refurbishment progress across its fleet. Originally maintained as a public Google Sheet, mirrored here as structured data.

**Live sheet:** [Air India Refurbishment Tracker](https://docs.google.com/spreadsheets/d/1C6kzas2fi1WPFAg5JE7R3MBDDX2FfOo2lVp8XfOnh7I/edit)

**Reach:** Referenced 10,000+ times on Twitter.

## What this tracks

Air India committed over $400M to refurbish its legacy widebody (787-8, 777) and narrowbody (A320neo family) fleet cabins, including new seats, updated IFE, and a new Premium Economy cabin on widebodies. This tracker follows that program aircraft by aircraft, so you can see which tail numbers have completed refurbishment, which are currently at the retrofit facility, and which haven't started yet.

## Structure

| Path | Contents |
|---|---|
| `overview.csv` | Fleet wide summary. For each aircraft type/variant: total count, how many refurbished, how many undergoing refurbishment, and how many yet to start |
| `wide-body/air-india-wide-body-list.csv` | Full registry of Air India widebody aircraft |
| `wide-body/777-family-refurbishment.csv` | Per aircraft tracking for the 777 family: registration, status, refurbishment location, date ferried in/out, and turnaround duration |
| `wide-body/777-family-refresh.csv` | Tracks the lighter "refresh" program on 777s, separate from full refurbishment |
| `wide-body/787-family-refurbishment.csv` | Same structure as above, for the 787 family |
| `narrow-body/air-india-narrow-body-list.csv` | Full registry of Air India narrowbody aircraft |
| `narrow-body/a320-family-refurbishment.csv` | Per aircraft tracking for the A320neo family, same columns as the widebody sheets |
| `vistara-and-aix-aircraft/` | Fleet status for aircraft from the merged Vistara and Air India Express (AIX Connect) operations |
| `future-aircraft/` | Upcoming aircraft to be delivered soon |
| `update-log/update-log.csv` | A log of edits made to the tracker itself, with the date, page, and what changed |

**Per aircraft columns** (wide-body and narrow-body refurbishment files): `No.`, `Aircraft`, `Registration`, `Status`, `Location`, `Date Ferried`, `Date Finished`, `Duration (days)`

## Methodology

Data is gathered from over 20 reliable sources and updated roughly every week. Check `update-log/update-log.csv` if you want to see exactly when updates were made and what changed.

## Why this exists

Built out of a personal interest in aviation and fleet operations. No single public source was tracking Air India's refurbishment progress at the aircraft level, so I started keeping one.

## Usage

Data is provided as is for anyone to use or build on. A credit or link back is appreciated but not required.

## Questions

Email me at ayinala@gmail.com if you have questions, corrections, or spot something outdated.
