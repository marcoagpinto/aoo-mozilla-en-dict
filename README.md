# aoo-mozilla-en-dict

![Project Logo](assets/logo_2025+.png)

> **FIFTH GENERATION (V5) — OFFICIALLY RELEASED ON 1 JANUARY 2027!**
>
> All six English dictionaries have been upgraded to the fifth-generation architecture, introducing extensive improvements to their Hunspell flag systems, morphological rules, vocabulary coverage, and internal organisation.

**SINCE JANUARY 2026, MARCO MAINTAINS ALTERNATIVE U.S., CANADIAN, AND AUSTRALIAN DICTIONARIES.**  
**THESE `en_US`, `en_CA`, AND `en_AU` DICTIONARIES ARE ALTERNATIVES TO THE UPSTREAM ONES.**  
**The U.S., Canadian, and Australian dictionaries MAY differ slightly in coverage for some region-specific terms.**

**IN MARCH 2025, THE DEFAULT BRITISH AND SOUTH AFRICAN DICTIONARIES BECAME `-ISE`.**

### Major Project Milestones

- **March 2025:** British and South African English adopted `-ise` as their default spelling convention.
- **1 Jan 2026:** Alternative American, Canadian, and Australian English dictionaries introduced.
- **1 Feb 2026:** Major fixes and improvements for American, Canadian, and Australian English.
- **1 Mar 2026:** Major improvements to the American English dictionary.
- **7 Mar 2026:** Critical American English dictionary update.
- **1 Jul 2026:** Major updates to the Canadian and American English dictionaries.
- **2026:** British English vocabulary integrated into the South African English dictionary.
- **2026:** Versioning formats standardised across all six dictionaries.
- **1 Jan 2027:** Official release of the fifth generation (V5), featuring a substantially modernised Hunspell architecture.

**PLEASE READ THE FOLLOWING BEFORE DOWNLOADING**

**LIBREOFFICE EXTENSION V2026.01.01+:**  
https://bugs.documentfoundation.org/show_bug.cgi?id=167649#c19

**This extension is maintained independently and is not part of LibreOffice core.**

---

## Introduction and Scope

For many years, active maintenance of dictionaries for open-source software has been neglected in certain areas. Continuing this important work involves improving existing dictionaries, correcting inherited problems, expanding vocabulary coverage, and creating new dictionary variants where necessary.

A significant challenge is that some legacy dictionaries are distributed in formats that are difficult to inspect or modify without specialised tools. In certain cases, the original developers are no longer available to provide the original plain-text sources. Consequently, development may require returning to the last available clean-text versions and rebuilding or updating the linguistic resources.

Maintaining, updating, and enhancing dictionaries is a complex yet essential task, ensuring their continued accuracy and usefulness for present and future users.

This repository provides actively maintained English spelling dictionaries in the standard Hunspell `.AFF` and `.DIC` formats, allowing developers to integrate them into compatible proofreading, spellchecking, and language-processing applications.

I, **Marco Pinto**, actively maintain all six English dictionary variants:

- **British English** (`en_GB`) — `-ise` spelling convention.
- **Oxford English** (`en_GB-oxendict`) — Oxford `-ize` spelling convention.
- **South African English** (`en_ZA`) — `-ise` spelling convention.
- **American English** (`en_US`) **(alternative)** — `-ize` spelling convention. *(The initial U.S. release followed one year of careful preparation.)*
- **Canadian English** (`en_CA`) **(alternative)** — mixed `-ise`/`-ize` spelling conventions, reflecting established Canadian usage.
- **Australian English** (`en_AU`) **(alternative)** — `-ise` spelling convention.

The American, Canadian, and Australian dictionaries are independently maintained alternatives to the upstream versions. They share a coordinated development process with the other dictionaries maintained in this repository.

To learn more about Marco Pinto, his background, projects, and contributions to open-source language tools, read the full biographical article at [marcoagpinto.com](https://marcoagpinto.com).

### Other Dictionary Maintainers

Kevin Atkinson maintains independent versions of `en_GB`, `en_US`, `en_CA`, and `en_AU`, which have been valuable points of comparison during the development and evaluation of these dictionaries.

For more details, see:

- [Kevin Atkinson's GitHub](https://github.com/en-wl/wordlist)
- [Kevin Atkinson's Website](http://wordlist.aspell.net)

Dwayne Bailey previously maintained the `en_ZA` dictionary but has since ceased maintenance. His website, associated with the South African government, is no longer operational, and previous contact methods are inactive.

---

## Fifth Generation (V5) — Released on 1 January 2027

The **fifth generation (V5)** introduces a major modernisation of all six English dictionaries, including a redesigned Hunspell flag and morphological system, the removal of prefix (PFX) rules, improved regional vocabulary coverage, and more efficient dictionary maintenance.

These improvements establish a cleaner, more consistent foundation for future development.

For complete details, see the [Fifth Generation (V5) release information and future development roadmap](ROADMAP.md).

---

## Ethics and Principles

Language is a shared human good. It should remain free, open, and accessible to everyone, regardless of race, religion, gender, age, country, income, profession, or academic background.

My main goal is to make these English dictionaries freely available, accurate, and inclusive for all users. Everyone should have equal access to words and spelling tools, whether they are the owner of a multinational company or the person sweeping the street.

These dictionaries are maintained with the belief that language belongs to humankind as a whole. It is a tool for learning, communication, dignity, and opportunity.

For that reason, this project remains free, regularly updated, and available across English variants, allowing people to write with greater confidence in everyday communication, academic work, professional documents, books, journalism, scientific publications, and other contexts.

Transparency is also an important principle of the project.

The dictionary source files are publicly available on GitHub, allowing anyone to inspect the `.DIC` and `.AFF` files, examine the words and Hunspell rules they contain, and review how the dictionaries evolve over time.

Because these files are stored as plain text rather than executable programs, their contents can be examined directly without hidden executable code, trackers, or other embedded software.

I live a simple and modest life, choosing not to monetise this work so that everyone can benefit from it freely.

However, if you fork these dictionaries or use them in your own projects, please credit this project somewhere visible.

This work is the result of many years of maintenance, correction, expansion, software development, and careful linguistic review. It should not be presented as someone else's work after merely adding or removing a small number of words.

---

## Transparency, Track Record and Accountability

The credibility of an open-source project should be based on verifiable work rather than personal claims.

My contributions are developed publicly under my real name, with source files, release history, commits, issue discussions, and project documentation available for inspection.

This makes it possible for users and other developers to examine not only the current dictionaries but also how they have evolved over time.

My open-source work extends beyond this repository and includes contributions to projects and communities such as **LanguageTool, Apache OpenOffice, LibreOffice, and Mozilla-related dictionary projects and tools**.

Contributions submitted to established open-source projects may also be examined, discussed, tested, and reviewed by other contributors before or after integration.

The **Proofing Tool GUI** and related linguistic resources are also developed openly, allowing their implementation and development history to be inspected independently.

The V5 development process, including its extensive restructuring of Hunspell dictionaries and the implementation of automated regional conversion routines, represents another significant part of this publicly documented work.

I maintain a long-standing public presence on development platforms such as GitHub and provide links to my professional, academic, research, and project background.

This allows anyone interested in the project to independently verify my work, its history, and its relationship with the wider open-source community.

### Responsible Use of Artificial Intelligence

I use artificial intelligence (AI) sparingly in this project, only when I consider it genuinely necessary, generally as a last resort. AI-generated suggestions are never accepted blindly or treated as authoritative sources. They undergo careful human supervision, critical examination, and manual verification before being incorporated into the dictionaries.

Where applicable, proposed spellings, morphological forms, regional variants, and Hunspell affix rules are cross-checked against reliable linguistic references and tested for correctness. I prioritise accuracy and reliability over speed, regardless of how long the verification process takes.

I believe that ignoring artificial intelligence altogether would be unrealistic in today's technological landscape. However, AI remains an assisting tool rather than a substitute for human knowledge, judgement, and expertise. **All final decisions and responsibility for the published dictionaries remain entirely my own.**

Rather than asking users to rely on personal assurances, this project follows a principle of **verifiable transparency**: the work, its history, its documentation, and its results should speak for themselves.

### Lexicographical Reference Sources

Spelling, morphology, and usage are checked against several established lexicographical references, including:

- [Oxford Dictionaries](https://www.oxfordlearnersdictionaries.com/)
- [Collins Dictionary](https://www.collinsdictionary.com/)
- [Cambridge Dictionary](https://dictionary.cambridge.org/)
- [Merriam-Webster Dictionary](https://www.merriam-webster.com/)
- [American Heritage Dictionary of the English Language](https://www.ahdictionary.com/)
- [Wiktionary](https://en.wiktionary.org/) (used with caution)
- [Wikipedia](https://en.wikipedia.org/) (used with caution)
- Printed dictionaries and other reference works.

These sources help verify spelling variants, morphological forms, regional differences, and contemporary usage. Individual entries are evaluated before inclusion in the appropriate regional dictionaries.

---

## Release Cycle

Regular dictionary updates are released three times per year — on the **first day of January, May, and September** — unless there is something urgent to address, in which case a release may be published earlier.

Monthly releases are no longer feasible due to the considerable workload associated with maintaining six dictionary variants.

Each release enters a feature freeze approximately one week before publication, allowing time to prepare release notes, update websites, and finalise packaging.

This process helps maintain accuracy, consistency, and stability across all dictionaries.

**Note:**

Since late 2025, the AOO Extensions website has been read-only, so only a LibreOffice (LO) extension is now maintained. This extension can also be installed and used in Apache OpenOffice (AOO).

The LO and former AOO extensions are identical in content; they previously differed only in naming and update URLs.

For more details, see [this LibreOffice bug report](https://bugs.documentfoundation.org/show_bug.cgi?id=148250).

A changelog for dictionary updates is available in `2025+_Release_notes.txt`.

---

## Repository Folder Structure

Each dictionary folder on GitHub includes:

- `.AFF` file — Hunspell affix and morphological rules.
- `.DIC` file — dictionary entries and associated flags.
- `README` file — documentation in `.txt` format.
- `WORDLIST` file — wordlist in `.txt` format.
- Compressed (zipped) dictionary files.

The V5 `.AFF` and `.DIC` files use the reorganised fifth-generation architecture introduced on 1 January 2027.

The repository also includes project documentation, release notes, and supporting resources.

---

## Installation and Documentation

Installation instructions and additional project documentation are available on the [Proofing Tool GUI website](https://proofingtoolgui.org).

- [Installation instructions](https://proofingtoolgui.org/en_installing.html) — installation in Mozilla applications, LibreOffice, and Apache OpenOffice.
- [Dictionary notes](https://proofingtoolgui.org/en_GB_README.html) — additional information about the English dictionaries.
- [Complete British English dictionary changelog](https://proofingtoolgui.org/en_GB_CHANGES.txt) — words, corrections, and other changes introduced over the years in the `en_GB` dictionary.
- [Project history and involvement](https://proofingtoolgui.org/getting_involved.html) — historical information about the project and its development.
- [Fifth Generation (V5) release details and roadmap](ROADMAP.md) — major structural improvements and future development plans.

The main website also provides direct installation information for Mozilla applications and LibreOffice.

---

## Firefox and Thunderbird Add-ons — Volunteer Maintainers Needed

I actively maintain all six English Hunspell dictionary variants provided in this repository. However, due to the considerable workload involved, I cannot also maintain separate add-ons for every dictionary variant for Mozilla Firefox and Thunderbird.

**We are looking for volunteers from the open-source community to create, publish, and maintain add-ons based on the dictionaries available in this repository.**

Ideally, add-on maintainers should keep their packages up to date with the regular dictionary releases on **1 January, 1 May, and 1 September**, as well as any urgent updates.

### Add-on Availability and Maintainers

- **British English (`en_GB`) — `-ise`**
  - Firefox: [British English Dictionary](https://addons.mozilla.org/addon/british-english-dictionary-2) (Marco A.G.Pinto)
  - Thunderbird: [British English Dictionary](https://addons.thunderbird.net/addon/british-english-dictionary-2) (Marco A.G.Pinto)

- **British English (`en_GB-oxendict`) — Oxford `-ize`**
  - **N/A — Volunteer maintainer needed.**

- **South African English (`en_ZA`) — `-ise`**
  - **N/A — Volunteer maintainer needed.**

- **American English (`en_US`) — `-ize`**
  - Firefox: [US English Dictionary](https://addons.mozilla.org/en-GB/firefox/addon/us-english-dictionary) (Jörg K.)
  - Thunderbird: [US English Dictionary](https://addons.thunderbird.net/en-GB/thunderbird/addon/us-english-dictionary) (Jörg K.)

- **Canadian English (`en_CA`) — `-ise` and `-ize`**
  - **N/A — Volunteer maintainer needed.**

- **Australian English (`en_AU`) — `-ise`**
  - **N/A — Volunteer maintainer needed.**

*N/A indicates that no add-on based on the corresponding dictionary from this project is currently listed here. It does not mean that no dictionaries for that variety of English are available for Firefox or Thunderbird.*

### How to Get Involved

If you are interested in maintaining an add-on for Firefox, Thunderbird, or both, please open an issue in this GitHub repository.

The Hunspell `.AFF` and `.DIC` source files are freely available. Volunteers are encouraged to use the latest dictionary releases, respect the applicable licence, and visibly credit this project in their add-on descriptions.

With the help of the open-source community, all six dictionary variants could become readily available to Firefox and Thunderbird users worldwide.

**Every contribution is welcome and greatly appreciated!**

---

## Licence

All dictionaries maintained by Marco Pinto are licensed under the [GNU Lesser General Public License, version 3 or any later version](https://www.gnu.org/licenses/lgpl-3.0.en.html).

The full licence texts applicable to the dictionaries are included at the end of the file `README_en_marcoagpinto.txt`.

---

## Canadian English and the -ise/-ize Question

**Policy introduced on 1 July 2026 and refined for V5.**

Canadian English is one of the most challenging varieties of English to support because it combines linguistic characteristics from both British and American English.

To better reflect contemporary Canadian usage and address user feedback, the Canadian dictionary follows a mixed approach, incorporating selected British and American spelling conventions where appropriate.

The dictionary accepts both **`-ise` and `-ize` verb forms where they are established or appropriate in Canadian English**.

It also includes commonly used American medical and scientific terminology, reflecting the mixed British/American character of contemporary Canadian English.

For relevant verb families, both `-yse` and `-yze` forms are supported where appropriate, with `-yze` generally preferred in Canadian English. Examples include `analyse`/`analyze` and their valid inflected and derived forms.

However, this policy does not mean that every British or American spelling is automatically accepted. Individual words and their derived forms are evaluated according to established Canadian usage and regional conventions.

The objective is to:

- Respect established Canadian spelling conventions.
- Support legitimate British and American spelling alternatives used in Canada.
- Reduce unnecessary spelling warnings.
- Preserve morphological accuracy and consistency.
- Provide comprehensive coverage without indiscriminately accepting every regional variant.

The V5 architecture further improves the handling of these regional differences through enhanced morphological rules, reorganised affix flags, and the revised dictionary conversion system.

The ultimate goal is to provide a reliable and practical Canadian English dictionary that accommodates the linguistic diversity of Canadian users.

### Canadian English Reference Resources

The following free online resources provide additional references for Canadian English (`en_CA`):

- **[Dictionary of Canadianisms on Historical Principles (DCHP-3)](https://dchp.arts.ubc.ca/)** — An academic dictionary documenting distinctive Canadian vocabulary, meanings, and historical usage.

- **[TERMIUM Plus (Government of Canada)](https://www.btb.termiumplus.gc.ca/tpv2alpha/alpha-eng.html)** — An official Canadian terminology database covering scientific, technical, administrative, and specialised vocabulary.

These resources complement general English dictionaries such as Oxford, Collins, Cambridge, and Merriam-Webster. They help assess Canadian-specific vocabulary and terminology, while individual spellings and morphological forms remain subject to independent verification before inclusion in the dictionary.

---

## Future Development — 2027 and Beyond

With the successful introduction of **V5 on 1 January 2027**, development continues to focus on expanding and refining all six English dictionary variants.

Future improvements will include:

- Continuous expansion of contemporary vocabulary.
- Additional scientific, medical, technological, and specialised terminology.
- Further improvements to spelling suggestions and morphological rules.
- Better regional coverage and consistency.
- Corrections to inherited dictionary errors.
- Improvements to the automated conversion system.
- Continued maintenance of the fifth-generation architecture.

The project remains committed to providing **freely available, accurate, comprehensive, and regularly updated English spelling dictionaries** for open-source software and the wider community.

For further details, see the [Fifth Generation (V5) release information and future development roadmap](ROADMAP.md).

**Welcome to the Fifth Generation of English Dictionaries — 2027 and beyond!**
