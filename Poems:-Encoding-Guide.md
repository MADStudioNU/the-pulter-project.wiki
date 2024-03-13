This step-by-step account of encoding a poem allows people without much TEI knowledge to encode texts.

To start, download [the encoding template](https://github.com/MADStudioNU/the-pulter-project/blob/develop/pulter-poems/_pulter_000.xml) from TPP’s GitHub repository. This file is the starting point for all of the encoded poems. It contains the relevant metadata fields in addition to space for 200 lines of poetry.

To help encode the project’s poems, request access to [this with metadata sheet hosted on Google Spreadsheets](https://docs.google.com/spreadsheets/d/1zv-dZ8TMdGD13u66NhCAqDNIvcUKtS8XfPKfbE4Ulvw/edit#gid=1863055128).

# I. Metadata
## A. Title and Number

The first task is to fill in basic poem number and title metadata, in three places. Line 11 contains the tag `<TEI>` with the attribute and `xml:id`, which gives us the name of the document. All encoded Pulter poems use the following name: `mads.pp.00`. Just replace the 00 of `mads.pp.0` with the number of whichever poem you’re working on, and you’re good to go! For example, the ID for poem 7 would look like the following: xml:id=`mads.pp.7`.

Line 15 contains the `<title>` tag: the _modern_ title for that particular poem. For most poems this is Pulter’s title with modernized spelling, but each emblem has an individualized title. See the metadata sheet for exact titles. 

Line 16 has the sub-title, which in this case is the poem number. Put the poem number after the text `Poem #`, such as in “Poem #109.”

[to add: add poem metadata to the manifest]

## B. Tags and Keywords

[to add: add poem tags and keywords to the manifest]

## C. Facsimile Images

Next are the facsimile pages, which begin in line 118. For this you’ll need both the page numbers for each poem (column E) and the [“Index of Pulter Images” spreadsheet](https://docs.google.com/spreadsheets/d/1-m4DOgpAi2iSmTkx1R5hHFfIuTvm6bE9hSzqm9786CQ/edit#gid=0)[https://docs.google.com/spreadsheets/d/1-m4DOgpAi2iSmTkx1R5hHFfIuTvm6bE9hSzqm9786CQ/edit#gid=0](https://docs.google.com/spreadsheets/d/1-m4DOgpAi2iSmTkx1R5hHFfIuTvm6bE9hSzqm9786CQ/edit%23gid=0). Look up the page number for a poem page on the index, then copy the number in the “Leeds Photo ID” column next to it. This is the number used to identify the page in the `<facsimile>` section. Starting at line 139, there are a number of `<graphic>` tags, each corresponding to a single page. Within the tag are two attributes: “url” and “xml:id”. The former contains the link to the page image, which, in the template, is always `./document_images/7610_024.jpg`; the latter is the unique ID for that page, which reads `f7610_000`.

In both cases, replace the string of numbers with the text that you copied earlier. For example, the poem “Like Lily Leaves” is on page 16r. On the index spreadsheet that corresponds to the image ID 7610_035. If we replace the number strings in the template with this one, we end up with `url="./document_images/7610_035.jpg"` and `xml:id="f7610_035"`. Don’t forget to leave the “.jpg” part of the URL and the “f” in `xml:id`, otherwise the images won’t display correctly. Repeat this process once for each page in the poem.

## D. Editors

The `<witness>` tags from lines 127-129 contain information about the editors of each edition, as well as the last time they were updated. Leah Knight and Wendy Wall will always be listed as the editors of the transcription and Elemental Edition, but the Amplified Edition editor(s) vary. The editor’s name is usually found on the AE Google Doc of the poem or in [the main metadata Google spreadsheet](https://docs.google.com/spreadsheets/d/1zv-dZ8TMdGD13u66NhCAqDNIvcUKtS8XfPKfbE4Ulvw/edit#gid=1054832513); copy it into the `<persName>` tag for the AE edition (line 129.) In the case of multiple editors, add another `<persName>` tag for the second editor.

## E. Edition Titles

Lines roughly around the 150 mark contain the different titles for each edition within the `<rdg>` tag. The title for a poem edition can be found on its Google Doc, generally bolded at the top. However, a number of transcriptions lack a title, in which case, put “[Untitled]” in the field instead, **or** “[Emblem #]” in the case of an emblem poem.

## F. Editorial Notes

Editorial notes begin around 160, and describe how a particular editor or group of editors decided to edit their poems. The notes for transcriptions and EEs are included in the template, and notes for the AEs are at the top of each poem’s Google Doc. Simply copy and paste these into the `<note>` tag for the AE (line 176).

# II. Headnotes

Headnotes are (theoretically) brief introductions to or explanations of a poem, and thus are only present in the EE and AE. These notes begin around line 170. Again, copy these from their respective Docs into the `<note>` tag. For multi-paragraph notes, put each paragraph in a `<p>` tag. Headnotes frequently have references to other poems or bibliographic data; most of the code needed for this can be found in section IV (Any quotation can use the code found in IV.E). All code particular to headnotes can be found below.

## A. Footnotes
Sometimes, editors append footnotes to their headnotes, which will be encoded as footnotes instead of pop-up notes attached to certain words. In these cases, we use the standard method for encoding notes but attach the note to a footnote numeral. For example, the first footnote would be encoded like this:

```
<seg>1<note type="gloss">[ CONTENT OF NOTE ]</note></seg>
```

For this to appear properly on the website, the note type must be “gloss”. If there are multiple footnotes to a headnote, use different numbers for each.

## B. Images

Some editors will choose to add images to their headnotes. To encode this, simply add in this code wherever the image is included in the document.

```
<figure>
  <graphic url="/images/poems/p[ POEM NUMBER ]-1.jpg"/>
    <head>[ TITLE OF IMAGE ]</head>
    <figDesc>[ DESCRIPTION AND/OR CITATION OF IMAGE ]</figDesc>
</figure>
```

If there are multiple images, change the `p[ POEM NUMBER ]-1` to `-2`, `-3`, and so on. Images will frequently not have titles and the entire `<head>[ TITLE OF IMAGE ]</head>` portion can be cut out if so.

To insert the actual image, save it as a .jpg file with quality above .7 and resize the width to 800px (just like a Curation image). Then upload this to [this folder](https://github.com/MADStudioNU/the-pulter-project/tree/develop/pulter-site/images/poems).

## C. Block Quotations and/or Epigraphs

Most of the instructions for encoding this can be found in sections IV.E. To restate it for clarity, “wrap the tag `<cit>` and `<quote>` around the whole quoted portion (`<quote>` must be contained by `<cit>`). If the quoted content is poetry, make sure to also wrap the `<lg>` tag around the stanzas and `<l>` around each line. If there is a source statement, wrap the tag `<bibl>` around the source statement. If the source statement is a reference to another TPP page, use the standard hyperlink tag `<ref>`. Note that `<bibl>` and `<ref>` must also be contained within `<cit>`.”

The important thing to note for headnotes is that the Versioning Machine version of a poem will collapse all formatting, both for the actual content of the quotes and its citation. To circumvent this, you need to do a few things:

* surround the quote in curly quotation marks (but within the `<cit>` and `<quote>` tags);
* for block quotations, surround the citation with parentheses (but within the `<bibl>` tag. If it’s another TPP page, wrap a `<bibl>` tag around the `<ref>` tag and place parentheses between the two tags);
* for epigraphs, place an em-dash before the citation (but within the `<bibl>` tag. If it’s another TPP page, wrap a `<bibl>` tag around the `<ref>` tag and place parentheses between the two tags).

# III. Body of the Poem

## A. General Principles
It’s easier and more practical to line-by-line across all editions. First, open the documents for all three editions of your chosen poem. Then locate the start of the poem’s body code (line 192.) Each `<l>` segment represents a single line of poetry across all editions, with the attribute `n=""` indicating the line number of the poem. Copy the first line of the transcription into the tag for poem line 1, which looks like `<rdg wit="#ft">`. Do the same for the first line of the EE and AE, which go under `<rdg wit="#ee">` and `<rdg wit="#ae"`>, respectively. You should end up with three lines of code that look like this (an excerpt from “The Circle [1]”, Poem 17):

```
<l n="1">
  <app>
    <rdg wit="#ft">In Sighs and tears there is noe end</rdg>
    <rdg wit="#ee">In sighs and tears there is no end;</rdg>
    <rdg wit="#ae">In sighs and tears there is no end;</rdg>
  </app>
</l>
```

Repeat this process for each line of poetry, then delete any unneeded code at the end. On the off chance that you encode a poem longer than 200 lines, you can always add more, but don’t forget to include the correct line numbers.

## B. Multiple AEs

Some poems have more than one AE. In that case, copy and paste a new line of code for each new AE and label them “a2,” “a3,” etc. For example, the set of codes above would be:

```
<l n="1">
  <app>
    <rdg wit="#ft">In Sighs and tears there is noe end</rdg>
    <rdg wit="#ee">In sighs and tears there is no end;</rdg>
    <rdg wit="#ae">In sighs and tears there is no end;</rdg>
    <rdg wit="#a2">[CONTENT]</rdg>
    <rdg wit="#a3">[CONTENT]</rdg>
  </app>
</l>
```

Make sure to do the same thing not only with `<l>` segments (lines of poetry) but also for authors, facsimile, headnotes, and editorial notes. Check out a good example of a poem with multiple AEs: [Poem 65](https://github.com/MADStudioNU/the-pulter-project/blob/develop/pulter-poems/pulter_065.xml).

## C. Emblem Sequence Number
Every emblem has an emblem number or sequence number on the left margin of the first line. Make sure you encode this number in the transcription by inserting the code `<fw type="seqNum" place="inline">##</fw>` before the first word of the first. For example, the first line of Poem 93 (Emblem 28) looks like: `<rdg wit="#ft"><fw type="seqNum" place="inline">28</fw>Vain Erostratus was Soe fond of &ff;ame</rdg>`.

## D. Special Characters

Occasionally, you will come across two scribal quirks that we have decided to specially encode: “ff” and barred letters. The double f is used in place of a capital letter f. In order to display this properly, change all instances of “ff” at the beginning of a word to `&ff;`.

Ampersands should be encoded as `&amp;` and em-dashes as `&mdash;` (not double en-dashes). Em-dashes can also be used without encoding, just make sure the character is not an en-dash or hyphen—em-dashes are always longer. An alternate way of encoding the correct em-dash character in Oxygen is by searching for either “Em dash” or the decimal number “8212” in the character map (Edit>Insert Character from Map), selecting the right character, and clicking “Insert.” See more on this topic [here](https://github.com/MADStudioNU/the-pulter-project/wiki/Pre%E2%80%90Flight-Check-List#hyphenen-dashem-dash-comparison).

Bars over letters, which appear as “ā” in the transcription, are a contraction containing that particular letter followed by an “m” or “n” sound. These are encoded by wrapping the letter with `<hi rend="overline">`.

Quotation marks (double `“ ”` and singular `‘’`) must be encoded as the correct characters, rather than the straight single or double characters (`' "`). The macOS keyboard shortcuts for curled apostrophes/single quotation marks are option + ] and option + shift ]; for curled double quotation marks the shortcuts are option + [ and option + shift + [. Ellipses also require the correct character (`…`).

Multiple consecutive blank spaces whitespace characters are treated as one by default. In order to explicitly insert blank spaces, use this numeric entity reference `&#160;` for each blank space.

## E. Sub- and Superscript

The scribe frequently inserts letters or words into an already-composed passage, usually by putting a caret below the line and writing the text above it. In cases where sub- or superscript is clearly added, use the tag `<add place="">`, and put either “above” or “below” for super- or subscript, respectively. So, encoding a place where the scribe wrote a caret and inserted the word “breast” would look something like this (Poem 49, line 1):

```
… in my<add place="below">^</add><add place="above">Breast</add>?
```

## F. Strikethroughs and Erasures

In cases where the scribe has crossed out, erased, or otherwise tried to remove text, use the tag `<del>`. Put the tag only around the individual words or letters that have been deleted—so if the scribe wrote “Ioyes” and then crossed out the “es”, it would look like `Ioy<del>es</del>`.

## G. Abbreviations

Sometimes the scribe shortens common words and places part of them in superscript. This is a different case from where words are inserted in superscript, and is encoded very differently. First wrap the word with the tags `<w>` (word) and `<abbr>`, and add the element “lemma” to `<w>` stating what the full word is. If any part of the transcription is in superscript, mark it as `<hi rend="superscript">`. For example, if “with” is abbreviated to “w:th”, the end result would be `<w lemma="with"><abbr>w:<hi rend="superscript">th</hi></abbr></w>`.

## H. Stanzas

Certain poems are divided into stanzas of three or more lines. To group them, put the `<lg>` tag around all of the lines in the stanza. You can also add the attributes `type="stanza"` (useful if there are other kinds of breaks in the poem) and `n=""` to denote the number of the stanza. Hence the tag for the first stanza of a poem would look like `<lg type="stanza" n="1">`.
