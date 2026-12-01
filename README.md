*2011 (!) this project was started to restore the famous Roedelheim fonts.* In 2026 first results are visible :-)

# Safa Berura

**Safa Berura** is a Hebrew typeface reconstructed from the type of the *Rödelheim Siddur* (Siddur Safa Berura, Sefat Emet), the Ashkenazi prayer book printed
in Roedelheim (near Frankfurt) and used by generations of davveners.

## About the font

- Letterforms rebuilt from high-resolution photographs of printed pages: each glyph is averaged from many samples, then vectorised and refined
- Faithful to the original: stroke weight and proportions measured against the printed page; roof and baseline strokes aligned
- Complete vocalisation (nikkud), including a distinct *qamats qatan* (U+05C7)
- Full set of cantillation marks (*te'amim*), including rare accents such as shalshelet, telisha gedola/qetana, pazer and qarney para
- Smart mark positioning via OpenType:
  - accents move one level up or down when a vowel point is present
  - meteg is set beside the vowel, not on top of it
  - furtive patah (חַ / עַ / הַּ at word end) shifted to the right
  - hiriq in ירושלַ͏ִם placed between lamed and final mem
  - extra spacing when vowels and accents would collide with neighbours
- Masora circle, varika, nun hafukha, maqaf, paseq, sof pasuq, geresh/gershayim and Yiddish ligatures (װ ױ ײ)
- Spacing and kerning derived from the original print, with extra room around narrow letters for on-screen legibility (hope so)
- Formats: OTF (desktop) and WOFF2 (web)

## Scope

Safa Berura covers Hebrew only. Digits, Latin letters and most general punctuation are not included; use a fallback font.

## Overview

![font overview](/pictures/SafaBerura.png)

## Webfont

Want to see it online? Go to [talmud.de/siddur](https://talmud.de/siddur/) 

## License

Safa Berura is licensed under the **SIL Open Font License, Version 1.1** (see `OFL.txt`), with the Reserved Font Name "Safa Berura".

You are free to use the font in any project, personal or commercial, and
to embed it in websites, apps and documents. You may study, modify and
redistribute it, as long as the font itself is not sold on its own and
derivative fonts are released under the same license. Modified versions
must use a different name. Documents created with the font are not
affected by the license.

The historical type of the Rödelheim Siddur is in the public domain;
this digital reconstruction is © 2026 Chajm Guski.

### Release Notes

First of all: nothing is broken anymore, so we get to obsess over individual dots. 
Welcome to the fine-tuning era.

### 0.30 — "The Tav Retraction"
- Turns out the tav doesn't do what we thought it did. After 0.27 and 0.28 confidently moved vowels under the tav's stem, a closer look at the actual siddur showed they sit right in the middle, dagesh or not. Reverted. Science is self-correcting; so are we, eventually.
- The dagesh in ת now sits dead centre at half height, as in the print, instead of drifting low and to the right as if trying to escape.

### 0.29 — "Dalet Joins the Club"
- Vowels under ד now always sit under the stem, with or without dagesh, just like ר. The printers in Roedelheim were consistent. We are learning.

### 0.28 — "Stem Cell Research"
- Vowels under ר always sit under the stem (יִשְׂרָאֵל, רַבָּא).
- With dagesh, all vowels under ד (and, briefly and wrongly, ת) move under the stem.

### 0.27 — "Tav, Too?"
- Extended the hiriq-under-the-stem rule to תּ. See 0.30 for how that went.

### 0.26 — "Hiriq Goes Right"
- In דּ the hiriq now sits under the stem instead of colliding visually with the dagesh, as faithfully observed in אַדִּירִים.

### 0.25 — "Holam Male, Done Properly"
- The holam on ו now sits on top of the head, right above the stem, exactly where the siddur puts it, instead of hovering at the tip of the head like an indecisive fly.

### 0.24 — "Personal Space"
- Vowels under ע moved to the right arm, so the tsere no longer flirts with the ayin's tail.
- The holam next to ל now keeps a respectful distance from the ascender.
