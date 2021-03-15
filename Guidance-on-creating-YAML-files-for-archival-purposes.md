### Sine qua none
1. All yaml files require a permanent link, prefereably a DOI, although arXiv identifiers should also be sufficient.
These identifiers must be present in each and every file.
2. Each file requires at least one identified "file-authors", preferable with ORCID (or perhaps some other permanent identifier) to establish a corresponding author for the dataset. This is to ensure that missing or malformed information may be corrected in the future.
3. Blank fields are not permitted. In the example of a preprint/just accepted article, with no page or volume numbers available, do not include these fields. They may be appended at a later date.
4. Sanitize strings, especially SMILES identifiers `SMILES: '[O][O]'` or `SMILES: 'N#N'` clearly identifies the code as a string, while `SMILES: [O][O]` or `SMILES: N#N` do not and may (read: all but assuredly) lead to errors.

### Thank you
1. Thank you for taking the time to format your data in an open standard that is both human- and machine-readable.
2. Thank you for contributing your data to a centralized repository so that is may be easily and freely accessed.
With enough like-minded researchers and contributors, we hope to leverage the enormous potentials of paradigmatic shifts in collaborative frameworks and open science.