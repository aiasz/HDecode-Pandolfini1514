# A new reading of five ciphered letters of Francesco Pandolfini, 1514–1515 (Archivio di Stato di Firenze, MAP LXXII 307, 309, 310, 311 and 322)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25509412.svg)](https://doi.org/10.5281/zenodo.25509412) (all versions; this is version 1.0: https://doi.org/10.5281/zenodo.25509413)

**Author:** Attila Kormos (aiasz) · **Version:** 1.0 · **Date:** 2026-12-22 · **DOI:** https://doi.org/10.5281/zenodo.25509413

**Project page:** the letters, their background and the readings in English: https://aiasz.hu/history/en.html (in Hungarian: https://aiasz.hu/history/).

*Magyarul: OLVASSEL.md.*

This record keeps, unchanged, what Attila Kormos (HDecode) submitted to the Cyphersolver project: the folder
`kormos_2026-12-20/` of [pull request #2947](https://github.com/dbourdeau/cyphersolver/pull/2947) (commit `5fead93`, 21 December 2026), sent as the maintainers asked
in [issue #2902](https://github.com/dbourdeau/cyphersolver/issues/2902). The maintainers merged it as submitted into their main branch (merge commit `5eebe92`) on 21
December 2026. Cyphersolver's page of these letters, which credits this folder: https://cyphersolver.com/pandolfini1514.html.

The folder here is byte for byte the same as the one submitted and merged. Its git tree hash is `8b788c9b22a8de6aee35dd85929e0b7d2afc9468` in the pull
request, in the merge and on Cyphersolver's main branch (checked on 22 December 2026). `SHA256SUMS.txt` lists the
checksum of every file.

## What it is

Five ciphered letters of Francesco Pandolfini, Florentine envoy at the French court, 1514–1515: Archivio di Stato di
Firenze, Mediceo avanti il Principato LXXII, docs 307, 309, 310, 311 and 322. For each letter the folder holds the
transcription of the signs, the reading in Italian, the English translation and the decryption. `values.tsv` gives
every sign value with its grade and its first publication. `spell.py` checks that the readings follow from the
transcription and the values. `kormos_2026-12-20/README.md` is the full description, as submitted.

## Whose work is what

- The cipher system, key v6 and the base readings are **Brice Dudout's**. **Daniel Bourdeau** found the letters.
- Several sign values were published before us by others: from Gabbrielli's key no. 120 (transcribed by Andrew
  Aymeloglu), by George Lasry and by WAINUT. `values.tsv` names the first publication of every value.
- New in this folder: the transcriptions, the new values marked "HDecode" in `values.tsv`, and the readings and
  translations. "Who did what, and the tools" in `kormos_2026-12-20/README.md` names the people and AI models.
- The maintainers asked Brice Dudout to review the reading after the merge ([#3014](https://github.com/dbourdeau/cyphersolver/pull/3014)). Corrections, if
  any, are made on Cyphersolver. This record stays the submitted version.

No image of the manuscripts is included. The images are on the archive's MAP portal, linked from the reading files.

## Run it

```
cd kormos_2026-12-20
python spell.py            # per page: signs, signs that give the reading, signs that do not
python spell.py --check    # stops with an error if decryption_*.txt or spelled_*.txt is not current
```

Python 3.8 or later, standard library only.

## Credit and citation

Please credit: Attila Kormos (aiasz), https://aiasz.hu/history/

Kormos, Attila (2026). *A new reading of five ciphered letters of Francesco Pandolfini, 1514–1515 (Archivio di Stato di Firenze, MAP LXXII 307, 309, 310, 311 and 322)* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.25509413

## Licence

Readings, transcriptions, translations, values and notes: CC BY 4.0. `spell.py`: MIT. See LICENSE.md.
