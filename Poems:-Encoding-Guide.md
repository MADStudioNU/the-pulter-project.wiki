# Poem Encoding

This step-by-step account of encoding a poem allows people without much TEI knowledge to encode texts.

To start, download [the encoding template](https://github.com/MADStudioNU/the-pulter-project/blob/develop/pulter-poems/_pulter_000.xml) from TPP’s GitHub repository. This file is the starting point for all of the encoded poems. It contains the relevant metadata fields in addition to space for 200 lines of poetry.

To help encode the project’s poems, request access to [this with metadata sheet hosted on Google Spreadsheets](https://docs.google.com/spreadsheets/d/1zv-dZ8TMdGD13u66NhCAqDNIvcUKtS8XfPKfbE4Ulvw/edit#gid=1863055128).

## Metadata
### A. Title and Number

The first task is to fill in basic poem number and title metadata, in three places. Line 11 contains the tag `<TEI>` with the attribute and `xml:id`, which gives us the name of the document. All encoded Pulter poems use the following name: `mads.pp.00`. Just replace the 00 of `mads.pp.0` with the number of whichever poem you’re working on, and you’re good to go! For example, the ID for poem 7 would look like the following: xml:id=`mads.pp.7`.

Line 15 contains the `<title>` tag: the _modern_ title for that particular poem. For most poems this is Pulter’s title with modernized spelling, but each emblem has an individualized title. See the metadata sheet for exact titles. 

Line 16 has the sub-title, which in this case is the poem number. Put the poem number after the text `Poem #`, such as in “Poem #109.”

[to add: add poem metadata to the manifest]

### B. Tags and Keywords

[to add: add poem tags and keywords to the manifest]

### C. Facsimile Images



