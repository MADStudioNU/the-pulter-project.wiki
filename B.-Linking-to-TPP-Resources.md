Below are the conventions used for linking to TPP resources (poems, <em>Curations</em>, <em>Explorations</em>) within the site.

<img width="259" alt="Screenshot 2024-03-11 at 2 58 13 PM" src="https://github.com/MADStudioNU/the-pulter-project/assets/2558705/b04ace6d-8448-4510-9f07-eb4dfc94638a">

<img width="233" alt="Screenshot 2024-03-11 at 2 59 19 PM" src="https://github.com/MADStudioNU/the-pulter-project/assets/2558705/8d57813c-a1b7-458c-8525-cadb8d8fea4b">

***

## From a Poem
Poems are encoded as XML documents with TEI schema. Generally, a link would be represented with a `tei:ref` tag.
Reference Object | Example
-- | --
Another TPP poem | `<ref type="pp-poem-ref" corresp="6">Universal Dissolution</ref>`
_Curation_ (in the same poem) | `<ref type="pp-curations-ref" target="#ctxs">Seventeenth-Century English Views of Russians</ref>`
_Curation_ (in a different poem) | `<ref type="pp-curation-ref" target="/poems/ae/upon-the-death-of-my-dear-and-lovely-daughter/#the-hunted-deer">The Hunted Deer</ref>`
_Exploration_ | `<ref target="//pulterproject.northwestern.edu/#hester-pulter-and-english-blazon" type="pp-exploration-ref">Hester Pulter and the Blazon in Early Modern England</ref>`
TPP Site Page | `<ref target="/about-project-conventions.html#top" type="new-window-url">See full conventions for the transcriptions here.</ref>`
_Sounding_ | —

***

## From a Connection
Connections are encoded as HTML pages. Links are marked up with the `<a></a>` tag.

Reference Object | Example
-- | --
Poem | `<a class="pp-poem-ref" href="/poems/78" title="Read “This Vast Leviathan” (Emblem 12)" target="_blank"><span class="t">This Vast Leviathan (Emblem 12)</span><span class="idx">78</span></a>`
_Curation_ (any) | `<a class="pp-curation-ref" href="/poems/ae/this-was-written-in-1648-when-i-lay-in-with-my-son-john/#lying-in" target="_blank">Lying-In</a>`
_Exploration_ | `<a class="pp-exploration-ref" href="/#hester-pulter-and-english-blazon" target="_blank">Hester Pulter and the Blazon in Early Modern England</a>`
TPP Site Page | `<a href="/about-the-project.html" target="_blank">What is The Pulter Project?</a>`
_Sounding_ | —

***

## ⚠️ Important Notes
1. For non emblems, **do not** include the poem number or print “(Poem X)” in the body of a poem link;
2. For the emblems (Poem 67 - 119), **do** include the emblem number in parenthesis (Emblem X);
3. **Do not** include any quotation marks around the poem or connection title;
4. For external links, omit the protocol (`http:` or `https:`).

**Incorrect**
* ⛔ `<ref type="pp-poem-ref" corresp="44">A Solitary Discourse (Poem 44)</ref>`
* ⛔ `<ref type="pp-poem-ref" corresp="44">“A Solitary Discourse”</ref>`
* ⛔ `<ref type="pp-curations-ref" target="#ctxs">"Phalaris and Perillus in Early Modern Print"</ref>`
* ⛔ `<ref target="http://www.westminster-abbey.org/abbey-commemorations/commemorations/robert-devereux-3rd-earl-of-essex" type="new-window-url">St John the Baptist’s chapel</ref>`

**Correct**
* 👌🏻 `<ref type="pp-poem-ref" corresp="79">The Porcupine (Emblem 13)</ref>`
* 👌🏻 `<ref type="pp-curations-ref" target="#ctxs">Attitudes to Essex</ref>`
* 👌🏻 `<ref target="//www.westminster-abbey.org/abbey-commemorations/commemorations/robert-devereux-3rd-earl-of-essex" type="new-window-url">St John the Baptist’s chapel</ref>`