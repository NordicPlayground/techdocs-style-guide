# Changelog

All notable changes to the Nordic Semiconductor Technical Documentation Style Guide are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Main Branch]

### Added
- Added *to sign in* and *sign-in* to the glossary as terms allowed only in documentation for Visual Studio Code and its extensions. Other documentation keeps *log in* and *login*.

### Updated
- Updated the exceptions to the first use rule in `acronyms.md`: Nordic documentation is written for embedded developers, so acronyms that are standard for them do not need to be spelled out. The universally recognized acronyms (USB, FAQ, URL, LED, RAM, CPU, API) are now examples, and GPIO, UART, SPI, TWI, PWM, ADC, DMA, and RTC are added as examples of acronyms that are standard in embedded development. Updated the technical terms examples to match.
- Replaced the unclear "Prefixes for binary powers" table in `units-of-measurement.md`, which marked KB, KiB, MB, and GB as "Prohibited", with the "Units for bytes and bits" section. kB (1000 bytes), KB (1024 bytes), and KiB (1024 bytes) are all allowed when they match the value. KiB, MiB, and GiB are recommended for memory sizes. Added glossary entries for kB, KB, and KiB, and updated the memory examples in `capitalization.md` and `typographic-conventions.md` to KiB.
- Clarified that 'bit' and 'byte' are spelled out only without a prefix.
- Updated the reference for binary prefixes from IEC 60027-2 to IEC 80000-13.
- Aligned the rule for the word after a colon in a heading in `colons.md` with `capitalization.md`: capitalize it only if it is a proper noun or starts a complete sentence. Updated the example to match.
- Clarified in `headings.md` that the page or document title is not one of the four heading levels. In Markdown, the four levels are `##` to `#####`.
- Updated the glossary entry: 'lifecycle' is preferred and 'life cycle' is still allowed, but do not use both in the same document or documentation set. Use the upstream spelling, or the writer's choice if there is none. 'life-cycle' is prohibited. Added the rule that technical terminology of the field takes precedence over the dictionary spelling to the sources hierarchy in `README.md` and to the glossary.
- Allowed a comma before 'then' in a sequence of actions in `commas.md`, for example *Select **Options**, then select **Enable fast saves**.* The rule against joining independent clauses with a comma now asks for two sentences instead of a semicolon, as `semicolons.md` advises. Updated the matching example in `semicolons.md`.

## [Release 1.0.2] - 2026-10-20

### Added
- Added the `read_doc` tool to the MCP server, which returns the full content of a search result to clients that can't read MCP resources, such as subagents.

### Updated
- Unified the rule for a number and a unit used as a modifier in `dashes-and-hyphens.md` and `units-of-measurement.md`: use a hyphen for both unit symbols and spelled-out units, for example *a 10-kΩ resistor*. This aligns the rule with the existing examples in `numbers.md`. Added a note that the rule deliberately differs from the BIPM SI Brochure.

### Fixed
- Fixed the Datasheet entry in the glossary.

### Removed
- Removed the beginner-friendly MCP server `tools/tiny_docs_mcp_easy.py`, which wrote to standard output and broke the stdio protocol.

## [Release 1.0.1] - 2026-07-30

### Added
- Added DITA-specific guidelines and integrated them into related style topics.
- Added Auracast to the glossary.
- Added brief release and deployment guidelines for the github pages site.

### Updated
- Updated style guidance across grammar, content structure, procedures, punctuation, planning, and writing tips based on editorial feedback.
- Standardized Bluetooth terminology throughout the guide.
- Updated repository references and site configuration for the `techdocs-style-guide` repository.
- Updated ignored development artifacts.

### Fixed
- Fixed an encoding issue in the beginner-friendly MCP server.

## [Release 1.0.0] - 2026-03-12

### Added

#### Capitalization (`capitalization.md`)
- Added proper noun identification guidelines with article test
- Added structural document references (Chapter, Section, Table, Example capitalization rules)
- Added multi-volume documentation capitalization (Part I, Part II)
- Added page number formatting guidelines
- Added illustration labels and callouts capitalization
- Added input device controls capitalization (keyboard keys, buttons, switches)
- Added technical notation guidelines (hexadecimal, architecture, dimensions)
- Added variables and placeholders formatting rules
- Added physical component labels guidelines
- Added emphasis methods section

#### Contractions (`writing-tips/index.md`)
- Added guidance on spelling out contractions for critical instructions
- Added apostrophe ambiguity guidelines (possessive vs contraction)
- Added "it's" vs "its" confusion prevention
- Added regional and nonstandard contractions to avoid
- Added subject-verb agreement rules for contractions

#### Grammar: -ing words (`grammar/ing-words.md`)
- Expanded from 13 to 109 lines with comprehensive guidance
- Added "Understanding dual-meaning problems" section
- Added solutions for -ing word ambiguity (5 strategies)
- Added practical guidelines for headings, procedures, descriptions, and warnings

#### Numbers (`numbers.md`)
- Added industry specifications exception for numerals
- Added technical specifications with numeric values section
- Expanded fractions and decimals guidance with 4 subsections:
  - Positioning fractional components
  - Choosing between fractional and decimal formats
  - Symbol versus written form
  - Plural forms with fractional quantities

#### Pronouns (`grammar/nouns-pronouns.md`)
- Added pronoun reference distance section
- Added reading flow test for evaluating pronoun clarity
- Added techniques to strengthen weak pronoun links
- Added guidance for paragraph and section boundaries
- Added demonstrative pronouns in technical contexts
- Added ownership pronouns in hardware descriptions
- Added technical review checklist

#### Acronyms and abbreviations (`acronyms.md`)
- Added direct expression over abbreviated Latin (for example, specifically, and so on)
- Added navigation-aware term definitions for modular content
- Added preventing word-form confusion with punctuation
- Added density versus clarity optimization for tables and diagrams

#### Units of measurement (`units-of-measurement.md`)
- Added proper notation versus keyboard approximations
- Added measurement system bridging strategies
- Added temporal interval formatting guidelines
- Added industry convention conflicts guidance

#### Punctuation

##### Parentheses (`parentheses.md`)
- Created new Parentheses file.

##### Apostrophes (`apostrophes.md`)
- Added apostrophe rules for inanimate objects, compound constructions, joint/individual ownership, and letter plurals

##### Colons (`colons.md`)
- Added "Common colon misuses" section with error-pattern teaching

##### Dashes and hyphens (`dashes-and-hyphens.md`)
- Added en dash usage for list term separators
- Added en dash usage for reference numbering (Figure, Table, Example)
- Added nonbreaking hyphens section with guidance for key combinations, product identifiers, and technical compounds

##### Periods (`periods.md`)
- Added technical terminology guidance (periods as "dots")
- Added current directory notation for Unix-like systems

##### Quotation marks (`quotation-marks.md`)
- Added "Don't use quotation marks" section for commands and technical elements
- Added guidance to use code formatting instead of quotation marks for literal text

##### Semicolons (`semicolons.md`)
- Added conjunctive adverb usage guidance
- Added "Rewrite complex semicolon lists" section with conversion examples

##### Slashes (`slashes.md`)
- Added "Why slashes create translation challenges" section explaining multiple meanings

### Updated

#### Punctuation: commas (`commas.md`)
- Replaced generic examples with Nordic-specific technical examples:
  - Firmware signature verification
  - MCU initialization
  - Status LED behavior
  - nRF Connect SDK features
  - Nordic Semiconductor contact information
  - SoC descriptions
  - ISO 8601 timestamp formatting

## [Release 0.1.0] - 2023-11-16

### Added
- Initial fork of Nordic Technical Documentation Style Guide
- Base documentation structure with comprehensive style guidance
- Grammar, punctuation, and content structure guidelines
- Planning and procedures documentation
- Writing tips and bias-free communication guidance

