# Colons

A colon is a punctuation mark used mainly to direct attention to matter, such as a list, explanation, quotation, or amplification, or between numerical expressions.

## Use a colon

Use a colon in the following situations.

| Situation | Examples |
|-----------|----------|
| **To introduce a list** | We can create a backup of all sorts of things to make the transition easier, including:</br> • The apps you've installed on your phone.</br> • The passwords for your accounts.</br> • Your call history. |
| **Within sentences**</br> Use sparingly. Try to use 2 sentences instead | Microsoft ActiveSync does not recognize this device for one of two reasons: the device wasn't connected properly or the device is not a smartphone |
| **In titles and headings**</br> Capitalize the word after it only if it is a proper noun or starts a complete sentence | Get started with Azure IoT: an interactive developer guide</br>Appendix A: J-Link Commander reference scripts |
| **Before explanatory text**</br> Indicates the clause will be further explained | This software package was doomed from the start: Customer requirements were never defined, and management was not committed to the project |
| **After an introduction**</br> After an intro to a statement or question | Here is the choice: Do you want to save the file or delete it? |
| **With the name of a disk drive** | Insert the CD into drive **A:** and press Return |

## Do not use a colon

**Do not** use a colon in the following situations.

| Situation | Incorrect | Correct  |
|-----------|-----------|----------|
| **To introduce a figure or a table** | Figure 3–2: shows the relationship between servers and clients. | Figure 3–2 shows the relationship between servers and clients. |
| **When referring to screen elements in text**</br> Even if the onscreen label includes a colon. | The Printers: menu | The Printers menu |
| **To introduce headings** | (H2)Preinstallation Checklist</br>Before you begin the installation, verify several things about your system**:**</br>(H3)Check the Configuration | (H2)Preinstallation Checklist</br>Before you begin the installation, verify several things about your system**.**</br>(H3)Check the Configuration |
| **At the end of a procedure heading** | To Configure Your System**:** | To Configure Your System |
| **In a list that is introduced by "includes" or "are" within a sentence** | The colors used in four-color printing are**:** cyan, magenta, yellow, and black. | The colors used in four-color printing are cyan, magenta, yellow, and black. |

## Common colon misuses

Common colon misuse patterns include:

### Premature list termination

**Error pattern**: Placing a colon after "are," "include," or "such as" creates grammatical redundancy.

| Problematic | Corrected |
|-------------|-----------|
| The supported protocols are: Bluetooth LE, Thread, and Zigbee. | The supported protocols are Bluetooth LE, Thread, and Zigbee. |
| Features include: DMA, encryption, and power management. | Features include DMA, encryption, and power management. |

**Why this fails**: The verb already connects the subject to what follows. Adding a colon duplicates this function.

### Heading introduction interference

**Error pattern**: Inserting colons between body text and the next heading fragments the document hierarchy.

| Problematic | Corrected |
|-------------|-----------|
| Configure these settings:</br></br>**GPIO configuration** | Configure these settings.</br></br>**GPIO configuration** |

**Why this fails**: Headings are structural elements, not list items. Colons signal forthcoming content at the same hierarchical level, not a new section.

### UI element colon echo

**Error pattern**: Copying colons from on-screen labels into documentation prose.

| Screen shows | Do not write | Write instead |
|--------------|-------------|---------------|
| **Voltage:** | In the Voltage: field | In the Voltage field |
| **Mode:** | Select a Mode: option | Select a Mode option |

**Why this fails**: Screen labels follow different conventions than flowing text. Strip formatting artifacts when referencing UI elements.

### Figure and table announcement

**Error pattern**: Treating figure/table references as list introductions.

| Problematic | Corrected |
|-------------|-----------|
| See the following diagram: Figure 3 | See Figure 3 |
| The data appears in: Table 2-1 | The data appears in Table 2-1 |

**Why this fails**: Cross-references stand as complete statements. The figure/table number is not a list item requiring introduction.

### Fragment completion dependency

**Error pattern**: Creating sentence fragments that require list content to complete grammatical structure.

| Problematic | Better approach |
|-------------|-----------------|
| The initialization steps are:</br>1. Enable clock</br>2. Configure pins | Initialize the peripheral:</br>1. Enable clock</br>2. Configure pins |

**Why this fails**: If you remove the list, "The initialization steps are:" leaves an incomplete thought. The introduction should form a complete grammatical unit before the list begins.
