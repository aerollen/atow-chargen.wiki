# Helpful resources

References for checking rules, researching affiliations and eras, and contributing corrections. A resource listed here is not a claim that all of its content is implemented.

## Official books and project source IDs

The project's [book registry](https://github.com/aerollen/atow-chargen/blob/master/src/rules/books.json) currently recognizes these publications:

| Publication | Citation Book ID |
| --- | --- |
| A Time of War | `book:a-time-of-war` |
| A Time of War Companion | `book:a-time-of-war-companion` |
| Era Digest: Age of War | `book:era-digest-age-of-war` |
| Era Digest: Golden Century | `book:era-digest-golden-century` |
| Era Report: 2750 | `book:era-report-2750` |
| Era Report: 3052 | `book:era-report-3052` |
| Era Report: 3062 | `book:era-report-3062` |
| Era Report: 3145 | `book:era-report-3145` |
| House Arano | `book:house-arano` |
| Field Manual: 3085 | `book:field-manual-3085` |

Use the [Catalyst Game Labs store](https://store.catalystgamelabs.com/) for published products and the [official BattleTech downloads page](https://battletech.com/downloads/) for free materials and errata. Quick-start rules are introductory material, not a replacement for the full character-creation rules.

## Errata and printings

- **Core rules:** [A Time of War errata v4.0, dated 17 November 2024](https://battletech.com/wp-content/uploads/sites/6/2025/06/92_A-Time-of-War-2024-11-17-v4.0.pdf), verified through the official downloads page on 11 December 2026. This replaces the old v3.0 link.
- **Companion:** the earlier list referenced v1.1 dated 6 June 2021 (filename: A-Time-of-War-Companion-2021-06-06-v1.1.pdf). Neither the legacy host nor candidate publisher paths could be verified during this review, so the unavailable direct link has been retired. Check the publisher downloads or ask the publisher for a current copy; no newer version is asserted here.
- Check the [publisher's downloads page](https://battletech.com/downloads/) for newer revisions rather than treating dated PDF links as permanently current.

The core v4.0 document identifies printings from 2010, 2015, 2022, and 2023. It says the printing can be checked on book page 5, and its page references normally refer to the first printing. Record the printing and errata version when reporting a discrepancy; a PDF viewer's page index may differ from the printed page number.

Linking current errata does not certify that every correction has already been applied to the generator.

## Citation conventions in this project

The [Citation type](https://github.com/aerollen/atow-chargen/blob/master/src/app/rules-engine/rules-data.ts) uses a registered Book ID, a Page number, and optional Notes:

```json
{
  "Book":"book:a-time-of-war",
  "Page":52,
  "Notes":["Record relevant printing or errata context here."]
}
```

Use the printed source page, not an unqualified PDF viewer index. The book registry stores IDs and labels, not editions or printings, so include that context in notes or the accompanying correction report.

The current citation display renders the book label and page; it does not display Notes. Missing citations appear as “No Citation given!”.

The registry also contains `book:best-guess`, labelled **Best Guess**. It is a project placeholder for an inferred ruling, **not an official publication**. Explain inferred interpretations and distinguish them from published rules; a citation field alone does not establish authority.

## Setting and community resources

These are research aids or discussions, not replacements for published rules and applicable official errata. Forum proposals and house rules are not automatically project policy.

- [Sarna / BattleTechWiki](https://www.sarna.net/wiki/Main_Page): setting, sourcebook, and historical research.
- [Sarna Inner Sphere map galleries](https://www.sarna.net/wiki/Inner_Sphere#Inner_Sphere_Map_Galleries): era-labelled maps, replacing the unverified legacy interactive-map link. Check the map date against the campaign era.
- [Trait Trifecta discussion](https://www.battletech.com/forums/index.php/topic,80670.0.html).
- [Additional AToW module modifications](https://www.battletech.com/forums/index.php/topic,79306.0.html).
- [Missing and minor sub-affiliations](https://www.battletech.com/forums/index.php/topic,61078.0.html).
- [Aging clarification](https://www.battletech.com/forums/index.php/topic,58381.0.html).
- [Index of Daryk's AToW Tweaks](https://www.battletech.com/forums/index.php/topic,66244.0.html).
- [Character-generator project discussion](https://www.battletech.com/forums/index.php/topic,92119.0.html).

Forum links are preserved from the maintained resource list and project README; not every discussion was independently revalidated during this update.

## Reporting a rules discrepancy

Open a [project issue](https://github.com/aerollen/atow-chargen/issues) with:

1. Character birth/start year, affiliation, modules, and relevant stat parameters.
2. Observed behavior and the expected result.
3. Book title, printing, printed page, and applicable errata version/section.
4. Whether the proposed correction is official errata, an interpretation, or a house rule.

For implementation context, see [Statistic](https://github.com/aerollen/atow-chargen/wiki/Statistic), [Experience](https://github.com/aerollen/atow-chargen/wiki/Experience), [Requirement](https://github.com/aerollen/atow-chargen/wiki/Requirement), and [Components](https://github.com/aerollen/atow-chargen/wiki/Components). Known deferred features are tracked in [BACKLOG.md](https://github.com/aerollen/atow-chargen/blob/master/BACKLOG.md).
