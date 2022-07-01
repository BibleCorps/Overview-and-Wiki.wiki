## Encoding PSFM into VPL form: 

By Treating the tags \id, \c, and \v as containers instead of markup, it is possible to convert p.sfm into a VPL (verse-per-line) form. VPL means that each verse and verseless chapter titles, and chapterless book titles form containers. These containers in VPL form begin with the p.sfm tag \id, \c, or \v, and end with the end of line marker (CR, LF, CR/LF, or EOF). That is, the only line breaks in vpl.p.sfm files occur prior to the \id, \c, or \v tag. 

But we don't strip the line endings that don't conform to this. Instead we encode them. All line endings that are valid in p.sfm but not in vpl.p.sfm are encoded as empty html tags <>. This preserves reversibility. 

Also, due to the markup oriented nature of p.sfm, some p.sfm elements that belong in each vpl.p.sfm container occur outside of actual placement of the \c and \v tags in p.sfm files.  As we convert files to and from vpl form, these elements must be pushed or pulled to be in the right place for each form of p.sfm. 

Tag | \c Chapter | \v Verse | 
----|------------|----------|
\ca |   X        |          |
\cd |   X        |          |
\cl |   X        |          |
\cp |   X        |          |
\ms#|   X        |          |
\d  |            | X        |
\m# |            | X        |
\p  |            | X        | All paragraph types included
\q# |            | X        | All poetry paragraphs included
\qa |            | X        |
\qd |            | X        |
\r  |            | X        |
\s  |            | X        |

## Visible Paragraph Encoding:

There are cases where an encoded VPL form of P.SFM allows for the transfer of text between projects using the LOOKUP function in LibreOffice/OpenOffice app. The following codes allow for paragraph styles to be transferred, and more easily processed in-transition.

Here's a list of encoded P.SFM paragraph styles. 

### Title Paragraphs
Character | Style | Tag | _Keystroke_
---------|-----|----|--------
\# | title | (\mt1)|
\#\# | title 2 | (\mt2)|
\#\#\# | title 3 |(\mt3)|
\#\#\#\# | title 4 | (\mt4) 
\#\####  |title 5 |(\mt5) |
÷ | section div 1 |(\ms1) | _alt-minus_
÷÷ |section div2 |(\ms2) | _alt-equal_
§ | Section 1 | (\s1) | _alt-period_
§§ | Section 2 | (\s2)| _alt-colon_

### Body Paragraphs
Character | Style | Tag | _Keystroke_
---------|-----|----|--------
¶ | paragraph | (\p) |
\|¶ | embedded paragraph | (\p1)
\|\|¶ | embedded paragraph 2 |(\p2)
\| | marginal paragraph | (\m)
\|\| | embedded marginal paragraph | (\m1)
\|\|\| | embedded marginal paragraph l2 | (\m2)
\* | List level 1 |(li1)
\*\* | list level 2 |(li2)
\*\*\* | list level 3|(li3)
\*\*\*\*| list level 4|(li4)

### Poetry Paragraphs
Character | Style | Tag | _Keystroke_
---------|-----|----|--------
⨕ | directive |(d) | Alt - 0 
∫ | poetry level 1 |(q1)|alt -1
∫∫ | poetry level 2 |(q2)|alt - 1
∫∫∫ | poetry level 3 |(q3)|alt - 3
∫∫∫∫ | poetry level 4 |(q4)|alt - 4 
