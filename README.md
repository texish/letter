# letter

`letter` sets a letter whose address shows in the window of its envelope.

```text
\usepackage{letter}
```

It comes with texish. A project with a manifest names it, with the version that it is set with:

```sh
texish add letter
```

## A small letter

```texish
\usepackage{letter}

\address{Ann Lee \\ 4 Harbor Street \\ Portland, ME 04101}

\begin{letter}[date={May 4, 2027}, subject=Berth 12, greeting={Dear Mr. Hale,},
  closing={Yours sincerely,}]{The Harbor Office \\ Quay 2 \\ Portland, ME 04101}
The gate at berth 12 does not close. Would you have somebody look at it?

It has been so since April.
\end{letter}
```

This gives one page. The name of the sender stands large at the top left and the address at the right; under it are the address of the reader and the date, the subject in bold, the
greeting, the text, and in the right half of the page the closing and, under the room for a signature, the name of the sender.

## The sender

```text
\address{name \\ line \\ line}
```

Stands before the letters. The first line is the name; the others are the address, the telephone and the like. `\address{}` says that the paper has all that printed on it.

## The letter

```text
\begin{letter}[date=…, subject=…, greeting=…, closing=…, signature=…, enclosures=…, copies=…]{to}
…
\end{letter}
```

**to** is the address of the reader. Its first line is also at the head of the later pages. Every option can be left out. What is written with several lines has them parted by `\\`, and a value with a comma stands in braces.

| Option | What it is |
|---|---|
| `date` | the date, as it is to be printed; `date=` with nothing after it prints none. Without it the letter has the date that `\date{…}` before the letters gives, and without that the day it is set, as `\today` writes it |
| `subject` | a line in bold over the greeting |
| `greeting` | the first line, with the comma or colon that belongs after it |
| `closing` | the last line, with its comma |
| `signature` | the name under the signature. Without it, the first line of the sender |
| `enclosures` | what comes with the letter, after "encl:" |
| `copies` | who else gets it, after "cc:" |

```texish
\address{Harbor House \\ Quay 1 \\ Portland, ME 04101}
\begin{letter}[
  date={May 9, 2027},
  greeting={Dear Ms. Lee,},
  closing={Yours sincerely,},
  signature=Thomas Hale \\ Harbor master,
  enclosures=A plan of the berths \\ A key,
  copies=The night watch,
]{Ann Lee \\ 4 Harbor Street \\ Portland, ME 04101}
The gate has been mended.
\end{letter}
```

A document may have several letters. Each begins on a new page, which is page 1. A letter of several pages has a line at the head of the later ones with the reader, the date and the
number of the page, and the closing never stands on a page without some of the text.

The text may have lists, tables and all else that [`document`](https://github.com/texish/texish/blob/v0.0.5/docs/reference/packages/document.md) has.

## The envelope

The place of the address follows from the paper.

| `letterenvelope` | Used for | Where the address is |
|---|---|---|
| `american` | letter and legal paper | in the window of a number 10 envelope, the sheet folded in three |
| `din` | A4 paper | in the window of a DIN long envelope, by DIN 5008, form B. The sender's address stands small over it, and marks at the left edge show where to fold |
| `none` | any other paper | under the sender |

The default is `auto`, which chooses by the paper. To choose yourself, `\set letterenvelope {none}`.

```texish
\geometry{a4paper}
\address{Ann Lee \\ Hafenstraße 4 \\ 20457 Hamburg}
\begin{letter}[date=4. Mai 2027, greeting={Guten Tag,}, closing=Mit freundlichen Grüßen]{Hafenamt \\ Kai 2 \\ 20457 Hamburg}
Das Tor am Liegeplatz 12 schließt nicht.
\end{letter}
```

`\geometry` after `\usepackage{letter}` changes the paper and the margins.

## Settings and styles

[Styling](https://github.com/texish/texish/blob/v0.0.5/docs/styling.md) explains the names. Where two values stand for a measure, the first is for the American envelope and the second for that of DIN.

| Name | What it is | Default |
|---|---|---|
| `letterenvelope` | `auto`, `american`, `din` or `none` | `auto` |
| `letterfolds` | `true` or `false`: the marks where to fold | `false`; `true` |
| `lettersendertop` | from the top of the paper to the sender | 0.75in; 17mm |
| `lettersideleft` | from the left edge to the sender's address and the date | 5.375in; 125mm |
| `letteraddresstop`, `letteraddressbottom` | where the address begins, and where it has to end | 2.5in and 3.16in; 62.7mm and 90mm |
| `letteraddresswidth` | its width | up to 4.375in from the edge; up to 100mm |
| `letterwindowtop` | where the window begins at the highest; the sender has to end above it | 2.05in; 50mm |
| `lettertexttop` | from the top of the paper to the text | 3.75in; 98.46mm |
| `letterreturnsep` | from the small line of the sender to the address | 9pt |
| `lettersubjectbelow`, `lettergreetingbelow` | the space below them, beside that between paragraphs | 3pt, 0pt |
| `letterclosingabove`, `lettersignatureabove`, `letternotesabove` | the space above them, beside that between paragraphs | 5pt, 35pt, 0pt |
| `letterclosingindent` | how far in the closing and the signature stand | half of the text |
| `\letternamestyle` | the name of the sender | `\headingfont`, 17pt |
| `\lettersenderstyle` | the sender's address | 9pt, lines 12pt apart |
| `\letteraddressstyle` | the address | nothing |
| `\letterreturnstyle` | the small line over it | 7pt |
| `\letterdatestyle`, `\letterclosingstyle` | the date; the closing and the name | nothing |
| `\lettersubjectstyle` | the subject | bold |
| `\letternotesstyle` | enclosures and copies | nothing |
| `\letterheadstyle` | the head of the later pages | 9pt |
| `\letterheadlayout{to}{date}{page}{last}` | its arrangement | the reader and the date at the left, the page at the right |
| `\letterreturn` | the small line of the sender | the first three lines of `\address` |
| `\letterpagename`, `\letterofname` | the words in that head | Page, of |
| `\letterenclosuresname`, `\lettercopiesname` | the words under the letter, before a colon | encl, cc |

Type and spaces are those of LaTeX's class `letter`: the text is 10pt, with lines 12pt apart, 0.7em between paragraphs, which are not indented, and 0.4em more around a list. The text is 345pt wide, or less on narrow paper. It stands in the middle of the paper;
in a letter for a DIN envelope it begins 25mm from the left edge, where the address has to begin. The margins above and below are 1in. `\geometry{left=1in, right=1in}` makes the text wider.

`\setmainfont{EB Garamond}` has all of the letter in that typeface.

## Messages

**`there is no \address before it`**. Write one, or `\address{}` for paper with a printed head.

```texish error
\begin{letter}{Ann Lee}
Text.
\end{letter}
```

```text
Warning: \begin{letter}: there is no \address before it; \address{} says that the paper has one printed (line 1, column 1):
```

**`there is no address in its braces, so the window of the envelope shows none`**. The address stands in braces after `\begin{letter}` and its options.

**`the sender has 9 lines, and the last would be seen in the window of the envelope`** and **`the address has 9 lines, and the window of the envelope shows …`**. Leave lines out, or
choose `\set letterenvelope {none}`.

## What it does not do

- It does not print envelopes or labels.
- It has no picture of a signature. Put an `\includegraphics` into `signature`.
- It has no page number on a letter of one page.
