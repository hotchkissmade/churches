<p align="center">
  <img src=".github/banner.png" alt="Cataloguing the American church" width="800">
</p>

# Constellation Churches Database

Constellation Churches Database is the largest open-source database of US churches, with the intention of helping people get out of unhealthy churches and into great ones.

The project was designed to solve two goals. First, attempt to build a de-duplicated set of as many American congregations as possible, and assign them a place in the database, using our own custom-designed identification scheme. Second, parse as many congregations into our standardized church schema ([learn about it here](https://www.constellation.church/learn-more/schema)) as we can. Finally, the data is released free for researchers and developers to build tools to help better understand the American church and build tools to help people connect with the best congregation for them.

The enrichment (data extraction) job runs on small models on owned hardware and it takes several months to process the entire set of enrichable church records. So a new release goes out every night here as JSON, CSV and Parquet.

> [!IMPORTANT]
> Free for non-commercial use, with credit (CC BY-NC 4.0).

## Where it stands

As of release 2026-12-19:

| | |
| --- | ---: |
| Published Churches | 230,751 |
| Enriched Churches | 40,878 |
| Enriched Churches Goal | 91,985 |

Records are sourced from government records, denominational listings, and mapping datasets, assembled with a custom pipeline, and published only when two different kinds of source vouch that the church exists.

## What you can do with it

- **Build a church finder or a map.** Filter churches by place, service time or ministry.
- **Research American congregations.** Every profile field carries a reliability badge and its
  evidence, and every release is tagged with its date so a paper can cite the exact data it used.

## Try it

There is no API. Each release is a set of files, so you can pin a date and work offline. With
[DuckDB](https://duckdb.org) you can query the latest release where it sits, without downloading
it first.

Count the churches in each state:

```sql
SELECT state, count(*) AS churches
FROM 'https://github.com/hotchkissmade/churches/releases/download/latest/churches.parquet'
GROUP BY state ORDER BY churches DESC;
```

Find Texas churches whose website describes a nursery, with the badge for that field:

```sql
SELECT c.id, c.display_name, c.city, p.nursery, p.nursery_badge
FROM 'https://github.com/hotchkissmade/churches/releases/download/latest/churches.parquet' AS c
JOIN 'https://github.com/hotchkissmade/churches/releases/download/latest/church_profiles.parquet' AS p USING (id)
WHERE c.state = 'TX' AND p.nursery IS NOT NULL;
```

Read the evidence behind one church's service times:

```sql
SELECT quote, path, date_read
FROM 'https://github.com/hotchkissmade/churches/releases/download/latest/citations.parquet'
WHERE church_id = 'bvcymqd35' AND field = 'serviceSchedule';
```

A field with no value means we did not find it on the church's website. It never means no.

## How it is built

1. **Start from public sources.** Government records, open-source map records, and denominational listings.
2. **Match them into one record.** Records that describe the same congregation become one church with one permanent ID.
3. **Publish only what is corroborated.** A church is published when two different kinds of
   source vouch that it exists. The rest are held back until a second source confirms them.
4. **Read the church's own website.** A language model running on our own hardware answers the schema's questions from a saved copy of the site. We publish what the church states in its own words, with the quote.

A church listed by a denomination also carries the doctrine that denomination sets for every
congregation, cited to the denomination's own document. Only doctrine is inherited. What one
church does week to week comes from its own website or is left blank.

## How far to trust it

Every profile field carries a badge. An independent, stronger model judged every published claim for a sample of 1,000 churches against the page it was read from, and a field's badge is the share of its claims that failed.

| Badge | Claims the judge failed |
| --- | --- |
| `published` | 15% or less |
| `beta` | 15% to 30%, or too few claims judged to say |
| `alpha` | More than 30% |

What is still rough:

- **Duplicates.** Some congregations appear twice. Deduplication is in progress.
- **Records that are not congregations.** Some camps, schools and offices that carry a church's
  name are still in the set.
- **Age.** Churches change their service times more often than we re-read their sites. Each piece
  of evidence has the date we read it, so check it before you rely on it.

Phone numbers, email addresses and the names of anyone but the lead pastor are never included.

## Church IDs

Every church has a Constellation Church ID. We'll show the information publicly available for one here `https://constellation.church/{id}`.

IDs are immutable, favour no location or denomination, and are designed to survive congregations splitting and merging. Keep them, and support the retired IDs file: `retired-identifiers.json` holds every ID that was merged into another church or split into several, with the churches it leads to now. If you hold an old ID, look it up there. [More about Church IDs](https://www.constellation.church/learn-more/ids).

## Using this data

Poke around. Everything here is meant to be opened, read, and built on.

- **Browse by place.** `data/` holds one JSON file per church, filed as
  `data/{state}/{zip3}/{id}.json` (`data/ca/921/` is the city of San Diego). A church with no
  usable ZIP is in `data/{state}/no-zip/`, and one with no state in `data/unknown/`.
- **Don't trust the path.** A church whose address is corrected moves to another folder, so
  **cite and join on the identifier, never the path**.
- **Read one church.** Each file has the church's ID, names, address, coordinates, website,
  denominational listing URL, its visible external identifiers (EIN, directory ids that have a
  page, website and social pages) and its public advisories. `name` is spelled exactly as the
  church's source record spells it (`POLO COMMUNITY CHURCH INC`); `displayName` is ours, the
  name we publish it under (`Polo Community Church`), and changes when our naming rules do.
- **Addresses are as our site shows them.** Addresses are run through a normalizer for database consistency. An incorrect address is likely an issue with the upstream dataset.
- **Read its profile.** A church with extracted data has it under `profile`, by category
  (`visit`, `beliefs`, `leadership`, …). Each field holds its `value`, its `badge`
  (how reliable the field is: `published`, `beta` or `alpha`) and its `evidence`: the
  church's own words, the page they are on, and the date we read it. `profile.about.name` is the name the church's own website gives it, which the site shows in place of `displayName`. A church with none has `"profile": null`, and a field we could not find is left out: absence isn't a no.
- **Grab it all at once.** `churches.parquet` / `churches.csv` are the same churches in one
  file each, built from the JSON, with `retired-identifiers.parquet` / `.csv` beside them.
  They are attached to the GitHub release of the same date and to `latest`, not committed.
  Identifiers and ZIP codes are text; do not let a spreadsheet convert them.
- **Dig into the profiles.** `church_profiles.parquet` / `.csv` hold the same profiles flat,
  one row per church: per field its value (text; JSON for a list or a structure) and
  `<field>_badge`. `enriched_name` is `profile.about.name`, renamed so it never reads as the source record's `name`. The [fields dictionary](https://www.constellation.church/learn-more/schema) explains every field.
- **Check our work.** `citations.parquet` / `.csv` hold one row per piece of evidence behind
  a profile field: church, field, quote, path, date read and basis. A `basis` of `stated` is
  the church's own website; `denomination_default` is its denomination's document. The quotes are the churches' own words, copyright theirs, included to substantiate each fact.
- **Tell us what's wrong.** Data corrections, thoughts, and offers to help grow the database all
  go in [Discussions](https://github.com/hotchkissmade/churches/discussions).

## Licence

CC BY-NC 4.0.

_Please note this is an **attribution required** licence:_ credit Constellation Churches Database
and link to https://constellation.church.

The IRS Business Master File is public domain. Where a church has a map match, its coordinates
come from [Overture Maps Foundation](https://overturemaps.org) data (CDLA Permissive 2.0).

## Cite a release

Each release is the commit tagged with its date, so a paper can point at exactly the data it used.

```text
Hotchkiss, K. (2026). Constellation Churches Database, release 2026-12-19.
https://github.com/hotchkissmade/churches/releases/tag/2026-12-19
```

## Who made this

This database was assembled over hundreds of hours of human work at a five-figure cost. Agentic development made a monumental amount of that work possible, but it was built with blood, sweat, and tears.

Thank you to my dear friend Brian Smith for sitting down with me at a Starbucks, looking at my
printed spreadsheets of churches and their websites, and believing in me from the very inception
of this project.

Read [the story behind the project](https://www.constellation.church/about), or browse the churches at
[constellation.church](https://www.constellation.church).
