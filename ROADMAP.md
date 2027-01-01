# Fifth Generation (V5) — Released on 1 January 2027

**Release date: 1 January 2027**

The **fifth generation (V5) of the English Hunspell dictionaries** has officially been released, marking one of the most extensive structural modernisations of the project in decades.

After years of continuous improvements and several months of intensive development, V5 introduces a substantially redesigned **Hunspell flag and morphological system**, cleaner dictionary structures, improved regional coverage, and more efficient maintenance procedures.

The new architecture covers all six English dictionary variants:

- **British English** (`en_GB`)
- **Oxford English** (`en_GB-oxendict`, using `-ize` spellings)
- **American English** (`en_US`)
- **Canadian English** (`en_CA`)
- **Australian English** (`en_AU`)
- **South African English** (`en_ZA`)

## Key Changes in V5

### 1. Complete Removal of Prefix (PFX) Rules

- All prefix (**PFX**) rules have been removed from the `.AFF` files.
- Words previously generated through prefix rules are now explicitly represented in the `.DIC` files where necessary.
- This eliminates the complexity associated with prefix and suffix combinations.
- The simplified architecture makes the dictionaries easier to inspect, maintain, and debug.

### 2. Major Reorganisation of Affix Flags

- Existing affix flags have been extensively reviewed, reorganised, and enhanced.
- New flags have been introduced to improve morphological coverage, particularly for American English.
- Redundant dictionary entries have been reduced through more effective use of lemmas and suffix (**SFX**) rules.
- Irregular word formations and regional spelling differences receive more accurate morphological treatment.
- The `.AFF` files have undergone substantial revisions to improve consistency and reliability.

### 3. Cleaner and More Efficient Dictionary Structures

- Dictionary entries and their associated flags have been systematically reviewed and reorganised.
- Unnecessary duplication has been reduced wherever possible.
- Lemma-based entries and improved suffix rules provide more efficient representation of word families.
- The revised architecture simplifies future additions, corrections, and maintenance.
- The structural changes are designed to streamline dictionary processing and support long-term development.

### 4. Improved Regional English Coverage

All six dictionaries have received extensive vocabulary and morphological improvements.

These include:

- Better handling of British and American spelling conventions.
- More consistent treatment of Canadian and Australian English.
- Improved South African English coverage, including regional vocabulary.
- Enhanced support for Oxford English (`-ize`) spellings.
- Expanded coverage of contemporary vocabulary, technical terminology, and specialised word forms.
- Improved consistency between related words and their inflected forms.

### 5. Automated Dictionary Conversion

One of the most significant developments behind V5 is the new dictionary conversion system implemented in **Proofing Tool GUI**.

After several months of largely behind-the-scenes development, I completed the conversion routines required to support the new fifth-generation architecture.

The converter enables the systematic generation and adaptation of American, Canadian, and Australian English dictionaries from British English source material, incorporating the relevant regional differences.

The conversion process handles:

- Regional spelling conventions.
- Vocabulary adaptations.
- Morphological differences.
- Affix flag transformations.
- Dictionary-specific structural requirements.

The resulting dictionaries undergo additional review and refinement to preserve regional accuracy.

This new conversion system is specifically designed for **V5 dictionaries** and significantly simplifies the maintenance of multiple English variants.

### 6. Additional Spelling and Morphological Improvements

Further improvements include:

- Refinements to spelling suggestion rules, including the `REP` replacement `lie → ly`.
- Better handling of apostrophes and related word forms.
- Improved treatment of irregular verb formations.
- Additional corrections to affix rules and morphological exceptions.
- Improvements to hyphenation-related resources and consistency.

The earlier removal of the temporary `OCONV` workaround was also retained in the new architecture.

### 7. Unified Versioning Across All Six Dictionaries

**Completed ahead of schedule, before the V5 release.**

All six dictionaries now follow the same versioning format originally used by British English (`en_GB`).

This provides:

- Consistent release identification.
- Easier tracking of updates.
- Simplified maintenance across regional variants.
- Better coordination of future releases.

### 8. Integration of British English into South African English

**Completed ahead of schedule, before the V5 release.**

The British English (`en_GB`) wordlist was merged into the South African English (`en_ZA`) dictionary.

This substantially expanded the vocabulary available to South African English users while preserving regional words and spelling conventions.

The South African dictionary has also undergone extensive cleaning, restructuring, and morphological improvements.

## Why V5 Matters

The fifth generation represents much more than a routine vocabulary update.

It is a major modernisation of the underlying dictionary architecture, designed to provide:

- **Cleaner structures:** Simplified `.DIC` and `.AFF` files with better-organised morphological rules.
- **Improved maintainability:** Easier additions, corrections, and future development.
- **Greater consistency:** Better alignment between all six English variants.
- **Broader vocabulary coverage:** More contemporary, regional, scientific, and technical terminology.
- **Reduced duplication:** More effective representation of word families through lemmas and affix flags.
- **More reliable conversions:** Automated generation and adaptation of regional dictionaries through Proofing Tool GUI.
- **Long-term sustainability:** A modernised foundation for future dictionary improvements.

The extensive reorganisation also creates opportunities for improved processing efficiency, although actual performance gains depend on the Hunspell implementation and the software using the dictionaries.

## Looking Ahead — 2027 and Beyond

The release of V5 marks the beginning of a new development phase rather than the end of the project.

Future work will continue to focus on:

- Expanding vocabulary coverage across all six English variants.
- Incorporating new terminology from science, technology, medicine, and other specialised fields.
- Improving spelling suggestions and morphological accuracy.
- Refining regional differences and resolving inconsistencies.
- Maintaining compatibility with software that supports Hunspell dictionaries.
- Continuously improving the conversion and maintenance tools.

## Community Feedback

Community feedback remains essential to the continued development of these dictionaries.

Users and developers are encouraged to report:

- Missing or incorrectly recognised words.
- Incorrect morphological forms.
- Regional spelling inconsistencies.
- Unexpected spelling suggestions.
- Compatibility issues introduced by the new architecture.

**The fifth generation establishes a new foundation for the English dictionaries, combining years of linguistic maintenance with extensive structural and software engineering improvements.**

The objective remains unchanged: to provide accurate, comprehensive, reliable, and continuously updated English spelling dictionaries for everyday writing, academic work, scientific publications, professional documents, and other applications.

**Welcome to the Fifth Generation (V5) — 2027 and beyond!**
