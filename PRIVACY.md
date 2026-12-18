# Citation Analysis privacy policy

Citation Analysis is a browser extension for Firefox and Chrome. It has no server of its own and the developers receive no data from it.

## What it reads
On web pages it reads the paper's DOI and title from the page's metadata. On a PDF it reads the DOI and the printed reference list in your browser. This is done locally and is never sent to the developers.

## What it sends, and when
Nothing is sent until you press Analyse (or open the Citations received tab). Then the paper's DOI is sent to:
- OpenAlex (api.openalex.org), to get the paper, its references and the papers that cite it.
- Crossref (api.crossref.org), for reference lists and citation counts.
- arXiv (arxiv.org), only to download the PDF of an arXiv preprint when you analyse it.
- Elsevier Scopus (api.elsevier.com), only if you have entered your own Scopus key.

If you enter an OpenAlex API key, a Scopus key or an email address in Settings, they are included in those requests as those services require. They are stored only in your browser's local extension storage and are never sent to the developers.

## What it does not do
No accounts, no analytics, no advertising, no tracking, no selling or sharing of data. Your browsing history is not collected.

## Data types, as declared in the Chrome Web Store
- Website content: the DOI, title and reference list of the publication you analyse.
- Personally identifiable information: an email address, only if you choose to enter one in Settings.
- Authentication information: an OpenAlex or Scopus API key, only if you choose to enter one in Settings.
All three are optional or limited to what is needed for the analysis. They are sent only to OpenAlex, Crossref, arXiv or Scopus, as described above, and never to the developers.

## Data from other services
OpenAlex, Crossref, arXiv and Elsevier handle requests under their own privacy policies.

## Contact
Hirushan Sajindra (hirushansajindra96@gmail.com, hsajindra@gmail.com)

Last updated: 17 December 2026
