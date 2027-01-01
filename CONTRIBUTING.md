# Contributing

There are millions of English words and word forms, making it impossible for one person to identify and maintain them all. Contributions, corrections, and feedback are therefore always welcome and help keep the dictionaries accurate, comprehensive, and up to date.

The maintainer invests significant personal resources — including time, effort, and money — to ensure that this work remains freely available and of high quality.

**Since 1 January 2027, all six English dictionaries have used the fifth-generation (V5) architecture**, featuring a redesigned Hunspell flag and morphological system, improved regional coverage, and more consistent dictionary maintenance.

---

## Suggesting Words and Corrections

Please verify the wordlist (`.txt` file) within the latest dictionary release before submitting suggestions.

If a word is absent or incorrect, you may either:

- [Open an issue on GitHub](https://github.com/marcoagpinto/aoo-mozilla-en-dict/issues)
- E-mail Marco Pinto directly: `marcoagpinto @ sapo.pt`

User feedback is essential for continually improving dictionary accuracy.

Please report:

- Missing or incorrectly recognised words.
- Incorrectly categorised regional vocabulary, such as U.S.-specific words appearing in `en_GB` without established British usage.
- Incorrect spelling variants or inflected forms.
- Missing or incorrectly generated morphological forms.
- Problems with spelling suggestions.
- Inconsistencies between the six English dictionaries.

Corrections, missing words, and general suggestions should include supporting documentation from reputable dictionaries or other authoritative sources.

### Regional Spelling Variants

Please pay special attention to words ending in **-ise** and **-ize**, as automated conversions may occasionally lead to unintended omissions or incorrect substitutions.

The dictionaries follow these general spelling conventions:

- **British English** (`en_GB`) — `-ise`.
- **Oxford English** (`en_GB-oxendict`) — `-ize`.
- **South African English** (`en_ZA`) — `-ise`.
- **American English** (`en_US`) — `-ize`.
- **Canadian English** (`en_CA`) — mixed `-ise`/`-ize`, where established or appropriate in Canadian English.
- **Australian English** (`en_AU`) — `-ise`.

These conventions indicate the preferred spelling systems and do not necessarily exclude every alternative form.

In particular, Canadian English accepts both `-ise` and `-ize` forms where they are established or appropriate in Canadian usage. The same principle applies to relevant `-yse` and `-yze` families, with `-yze` generally preferred.

To check words that may have been incorrectly removed from specific **-ise** or **-ize** variants, consult the complete wordlists for both forms in the respective **ise+ize** folder in this GitHub repository.

This ensures that the complete set of entries for both variants can be reviewed.

---

## Automated Dictionary Conversion

The `en_US`, `en_CA`, and `en_AU` dictionaries are generated from `en_GB` using **Proofing Tool GUI**.

The conversion system applies hundreds of spelling patterns, transformation rules, locale-specific additions, removals, and exceptions.

The **fifth-generation (V5) conversion system**, introduced on 1 January 2027, also incorporates the reorganised Hunspell flag and morphological architecture.

These improvements allow regional dictionaries to be generated and maintained more consistently while preserving their linguistic differences.

Because the generated dictionaries may change substantially during conversion, contributors should compare the **expanded wordlists** using a diff tool to identify exactly which entries were added, removed, or modified between versions.

When reporting a conversion problem, please indicate:

- The source word in `en_GB`.
- The expected form in `en_US`, `en_CA`, or `en_AU`.
- The form actually generated.
- The dictionary versions or wordlists compared.
- Any relevant dictionary references supporting the expected spelling.

### Reporting Morphological Problems

The V5 architecture introduces extensive improvements to the `.AFF` and `.DIC` files, including reorganised affix flags, revised suffix rules, and the removal of prefix (PFX) rules.

Words previously generated through prefix rules are now explicitly represented in the `.DIC` files where necessary.

When reporting morphological errors, please provide:

- The affected word or lemma.
- The expected inflected or derived forms.
- The incorrect forms generated or accepted.
- The affected dictionary variant.
- The dictionary version used for testing.

**Important:** A word missing from the `.DIC` file is not necessarily missing from the dictionary. Many valid forms are generated automatically through suffix (SFX) rules.

Please check the expanded wordlist before reporting a missing word.

### American English Verb Forms

Significant improvements have been made to the `.AFF` rules, particularly to address problems involving American English verbs whose base forms end in **r**.

For example, the correct inflection is:

```text
color → colored
```

Earlier versions could sometimes generate incorrect forms such as:

```text
colorred
```

These problems have been addressed through revisions to the affix rules and further improvements introduced with V5.

Although extensive efforts have been made to correct morphological errors, please report any remaining problems or regressions.

---

## Inclusion Rules

Words should normally meet the following criteria before being added:

- Words must appear in at least two authoritative sources, such as Oxford and Collins.
- Proper nouns are exempt from the requirement to appear in two dictionary sources, but sufficient evidence of their spelling and established use should still be provided.
- Archaic terms may be included when they do not conflict with modern words or contemporary usage.
- U.S. spellings and vocabulary may be retained in the British dictionary when they have been widely adopted in British English, such as **movie**, and are validated by trusted sources.
- Regional spelling variants should be supported by evidence of established usage in the relevant variety of English.
- New words and their derived forms should be checked for morphological accuracy and consistency.

The dictionaries originated partly from U.S.-based wordlists. This historical origin explains why some U.S. words may still be present in dictionaries for other English varieties.

When reporting a word that appears to belong to the wrong regional dictionary, please provide reliable evidence supporting its removal, retention, or reassignment.

### Recommended Reference Sources

Suitable sources include:

- Oxford dictionaries.
- Collins Dictionary.
- Cambridge Dictionary.
- Merriam-Webster.
- Recognised regional dictionaries.
- Reputable linguistic corpora.
- Official institutional sources.
- Printed dictionaries and other established reference works.

Wiktionary and Wikipedia may be useful for preliminary research, but they should be used with caution and, whenever possible, supported by a more authoritative source.

For specialised terminology, reputable scientific publications, technical standards, and recognised professional reference works may also provide useful supporting evidence.

---

## Contributors

Many people have provided valuable feedback, word submissions, corrections, and practical suggestions over the years — too many to list individually.

Special thanks are due to:

- **Cyberknight** — Submitted numerous scientific terms during the project's early years and helped create a legacy British dictionary extension for older versions of Mozilla applications. Although Marco is no longer in contact with him, his contributions remain a valued part of the project's history.

- **Babelfish (Peter C.)** — Regularly contributed words and provided practical suggestions that helped refine, correct, and expand the dictionary.

- **Peter C. (not Babelfish)** — Consistently advocated for a British dictionary using **-ise** spelling. His feedback contributed to the adoption and expansion of **-ise** forms in the default British dictionary.

These wordlists aim to provide broad and reliable coverage of contemporary English across the Commonwealth and North America while preserving appropriate regional spelling and vocabulary.

### Historical Development

The original `.AFF` file was created by **David Bartlett and Andrew Brown** using MySpell rules and was distributed under the LGPL. Its purpose was to provide accurate morphological and affix handling rather than to minimise file size.

Marco has continued to revise and expand the affix rules since **2013**.

The introduction of the **fifth generation (V5) on 1 January 2027** represents a major step in this ongoing development, with extensive restructuring of the Hunspell flag system, improved morphological rules, and enhanced automated dictionary conversion.

The project continues to benefit from community contributions, linguistic research, and the careful review of words and spelling conventions.

**Thank you to everyone who helps improve these freely available English dictionaries!**
