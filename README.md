# econ3916-lab23-fedspeak
Reading the Fed: FOMC Minutes as Data
Objective

I turned the text of 243 FOMC meeting minutes into numbers to see what the Fed's wording measures, and what it misses.

Methodology
I loaded the minutes of 243 FOMC meetings, from 2000-02-02 to 2026-07-29, and cleaned the text: lowercase, letters only, stop words removed, and words reduced to their dictionary form.
I built a TF-IDF matrix of 243 documents by 5,000 terms, keeping single words and two-word pairs.
I scored each meeting's net sentiment and uncertainty with short word lists in the style of Loughran-McDonald. Net sentiment is (positive count − negative count) divided by total tokens.
I plotted both scores over time with a 12-month rolling average, against four events: the Lehman failure, the taper remarks, the COVID meeting and the 2022 rate rise.
I wrote a function, tfidf_score(), that computes the textbook TF-IDF score of any word in any document. It reproduces my hand calculation and passes the lab's check.
Key Findings
The top terms by average TF-IDF were mostly month names: messrs, july, loan, january and october led the list. Eight of the top ten were month names. The strongest signal in the matrix is partly when a meeting happened, not what was said.
Mean net sentiment was 0.007020, and the most negative meeting was 2008-12-16 (−0.0192). 2008 and 2009 both had negative yearly means, and 16 of the 25 meetings in those two years scored below zero.
The word lists missed two events I expected them to catch. Uncertainty did not spike at the 2013 taper (0.0220 against a sample mean of 0.0217) and actually fell in 2020 (0.0181). Net sentiment stayed positive in 2022 (+0.0059), even though the Fed was raising rates. A word-count dictionary measures words, not policy.
tfidf_score() gives 0.01852 for "coronavirus" in the 15 March 2020 minutes. TF-IDF found the new topic without a word list, while the sentiment lists could not have flagged it. "Inflation" scores 0.00000 in every meeting I checked, because every set of minutes uses it.
