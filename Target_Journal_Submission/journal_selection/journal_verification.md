# Journal verification log

_24 December 2026_

## How acceptance times were measured

1. **Crossref** (Springer Nature, IOP, Taylor & Francis, most Wiley titles): these publishers deposit received and accepted
   dates. Up to 200 recent 2026 papers per journal were read; 57 journals gave usable samples.
2. **Printed dates** (AIP, IEEE, Elsevier, Oxford): these do not deposit dates. Recent papers with a legal repository or
   open-access copy were found through OpenAlex, and dates were read from the first pages. The eight files in `evidence/`
   list every paper used, with DOI, dates and source.
3. Medians have bootstrap 95% intervals for the finalists: Physics of Fluids 64-79, Smart Agricultural Technology 62-110,
   IEEE OJ Computer Society 58-107 days.

**Limitations.** Repository samples over-represent institutions with open-access mandates. Some samples are very small
(J-STARS 4, JCDE 5, AI in Agriculture 5) and support only a rough reading.

## Errors found and corrected while measuring

- A first J-STARS attempt returned zero dated papers because of a parsing and sampling fault, not because dates were absent.
- JCDE prints dates without spaces and AIP uses "Submitted" instead of "Received"; the parser was corrected and rerun.
- One OJ-VT "277-day" record came from body text about a clinical study and was removed.

## Discrepancy to be aware of

AIP states a 54-day average to acceptance; the 44-paper sample gives a mean of 76.5 and a median of 70.5 days. AIP does not
say whether time spent by authors on revision is counted. Plan for roughly 55 to 95 days.

## Please check by hand (pages that refuse automated access)

| What | Where |
|---|---|
| JCR quartile in both categories | Clarivate JCR, ISSN 1070-6631 |
| Current author instructions, length rules, cover-letter rule | https://pubs.aip.org/aip/pof/pages/manuscript |
| Open special topic on scientific machine learning in fluid mechanics (deadline) | https://publishing.aip.org/publications/journals/special-topics/phf/ |
