# Emmy Noether — Écrits mathématiques en français

Traduction française des œuvres mathématiques réunies d’Emmy Noether (1882–1935) : les articles 1 à 43, le cours
*Algèbre des grandeurs hypercomplexes* du semestre d’hiver 1929/30 rédigé par M. Deuring, l’article de H. Kapferer et
son complément écrit avec E. Noether, ainsi que la bibliographie et les listes de communications brèves, de comptes
rendus et de livres auxquels Emmy Noether a participé. Les textes portent notamment sur les invariants, les idéaux,
les corps, les algèbres et leurs représentations. L’édition est publiée en PDF et en LaTeX modifiable.

**Trente-trois articles dans un texte plus récent (22 décembre 2026).** Les articles 1 à 16, 18 à 31, 33, 35 et 36 ont été relus en entier à côté de l’allemand et corrigés (Claude Opus 5.6, effort extra high) : [les lire en français](https://openmaths.org/editions/emmy-noether/2026-12-22/noether-selected-papers-1907-1930.pdf#page=940) dans [l’édition en allemand et en dix traductions](https://openmaths.org/editions/emmy-noether/2026-12-22/), avec un glossaire et un guide des notations en français ([LaTeX et autres fichiers](https://github.com/KokunoYumeto/emmy-noether/releases/tag/noether-selected-2026-12-22)). Les autres articles, le cours et la bibliographie sont dans l’édition complète :

[**Lire le texte de base — PDF, 496 pages**](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/01-noether-fr-texte-base.pdf) ·
[Texte avec émendations — PDF, 501 pages](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/04-noether-fr-emendations.pdf) ·
[Tous les fichiers de l’édition](https://github.com/KokunoYumeto/emmy-noether-fr/releases/tag/noether-fr-2026-11-15-r2)

[Textes de travail en LaTeX (ZIP)](working-texts/noether-fr.zip) · [Différences entre les éditions](https://github.com/KokunoYumeto/emmy-noether#known-differences-between-editions)

Les deux textes de travail proposent des lectures différentes de certaines formules et notes des articles 24, 30 et 31. Dans le PDF de l’article 35, la numérotation des notes se poursuit depuis l’article précédent.

## How this was made: AI's failure modes, and what we do about them

The original works are by Emmy Noether and the authors named in each text. Kurt Hentzelt is the author of Paper 22, edited by Noether. B. L. van der Waerden wrote up her lectures for Paper 34. Max Deuring recorded the lectures of 1929/30. Each contribution has its own rights history.

The translation and typesetting are AI-produced. The German printing is the reference for notation, formulas and footnotes. The translation has no comprehensive human review. See the [editorial account](https://github.com/KokunoYumeto/emmy-noether#how-this-was-made-ais-failure-modes-and-what-we-do-about-them) and the [paper-by-paper qualifications](https://github.com/KokunoYumeto/emmy-noether#known-differences-between-editions).

## Réalisation

La traduction française a été produite par IA, par des modèles OpenAI Codex (pour l’essentiel GPT-5.6 Sol, effort de raisonnement ultra), d’après le texte allemand des impressions originales transcrit par IA. Les corrections et la
composition sont produites par OpenAI Codex — GPT-6 Astra, effort Ultra, en octobre 2026, et par Claude Opus 5.5
(Anthropic, effort max) les 26 et 27 octobre 2026 ; ce dernier a également comparé les formules au texte allemand lu sur les pages
imprimées de Noether.

## État

L’édition contient l’ensemble des œuvres énumérées ci-dessus. La traduction n’a pas été relue par une personne et des
erreurs peuvent subsister ; quelques formules peuvent encore suivre l’ancienne transcription allemande là où la
traduction rend un passage à sa manière. Des parties des articles 24, 30, 31 et 34 contiennent des leçons d’une
traduction anglaise antérieure qui diffèrent du texte allemand. Les corrections sont bienvenues sur la
[page des tickets](https://github.com/KokunoYumeto/emmy-noether-fr/issues).

## Contenu et point de départ

L’édition comporte deux versions du texte, chacune en PDF, en un fichier LaTeX unique et en archive de sources :

| Version | PDF | LaTeX | Sources |
|---|---|---|---|
| Texte de base : conserve les leçons des impressions originales ; des notes critiques discutent les leçons concernées | [PDF, 496 p.](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/01-noether-fr-texte-base.pdf) | [LaTeX](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/02-noether-fr-texte-base.tex) | [ZIP](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/03-noether-fr-texte-base-sources.zip) |
| Texte avec émendations : applique les corrections éditoriales, chacune expliquée dans une note critique | [PDF, 501 p.](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/04-noether-fr-emendations.pdf) | [LaTeX](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/05-noether-fr-emendations.tex) | [ZIP](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/06-noether-fr-emendations-sources.zip) |

[Empreintes SHA-256](https://github.com/KokunoYumeto/emmy-noether-fr/releases/download/noether-fr-2026-11-15-r2/07-SHA256SUMS.txt).
Les mêmes fichiers se trouvent dans [`editions/2026-10-24/fr/reader-edition/`](editions/2026-10-24/fr/reader-edition/).

Chaque fichier LaTeX contient le texte intégral de sa version. Chaque archive contient les mêmes sources cumulatives,
leur organisation modulaire et un script de composition avec LuaLaTeX.

L’édition d’août 2026 (ED0014/v051) reste disponible : son lecteur PDF, ses sources et son dossier de provenance se
trouvent à la racine du dépôt et dans la
[publication ed0014-v051-r1](https://github.com/KokunoYumeto/emmy-noether-fr/releases/tag/ed0014-v051-r1). Le texte
allemand et les éditions dans d’autres langues figurent sur la [page centrale](https://kokunoyumeto.github.io/emmy-noether/),
avec les différences connues entre les éditions.

## Sources et crédits

- Les œuvres mathématiques sont d’Emmy Noether et des coauteurs nommés dans les textes : Werner Schmeidler
  (article 17), R. Brauer (article 32), R. Brauer et H. Hasse (article 38). Le cours de 1929/30 a été rédigé par
  M. Deuring. L’œuvre 45 est de H. Kapferer, avec un complément écrit avec E. Noether. Les références des publications
  originales, les signatures et les citations figurent dans les textes.
- Éditions sources : l’édition française ED0014/v051, diffusée sous le nom Manuscript Typesetting Project
  ([publication ed0014-v051-r1](https://github.com/KokunoYumeto/emmy-noether-fr/releases/tag/ed0014-v051-r1)), et
  l’édition allemande ED0014/v051. Les formules sont à vérifier dans le texte allemand comparé page par page avec les impressions
  originales ([publication noether-de-2026-10-26](https://github.com/KokunoYumeto/modern-latex-manuscripts/releases/tag/noether-de-2026-10-26)).
- [Provenance et droits](editions/2026-10-24/fr/reader-edition/RIGHTS.md) ·
  [Déclaration historique de l’édition source](editions/2026-10-24/fr/reader-edition/NOTICE_HISTORIQUE.md).

## Droits

Les textes de Noether publiés de son vivant relèvent du domaine public selon le régime général de l’Union européenne. Aux États-Unis, les publications antérieures à 1931 sont dans le domaine public. La protection des suivantes peut durer 95 ans et doit être examinée au cas par cas. Dans la mesure où l'éditeur détient des droits sur la traduction, les corrections et la composition produites par IA, il les verse au domaine public sous [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.fr). Les leçons rédigées par M. Deuring, le travail de H. Kapferer et les contributions des coauteurs nommés ne sont pas concernés par cette déclaration ; leurs droits restent à leurs auteurs ou à leurs ayants droit.