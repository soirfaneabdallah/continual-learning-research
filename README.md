# Continual Learning & Latent Representation Research

Carnet de recherche consacré à l'apprentissage continu des représentations latentes, à la stabilité-plasticité et aux architectures JEPA.

## Objectifs
- Organiser la littérature scientifique pertinente.
- Documenter les articles lus avec des fiches reproductibles.
- Formaliser les questions de recherche et les hypothèses.
- Suivre les fondements mathématiques et les métriques.
- Documenter les protocoles, expériences et résultats.

## Organisation
| Dossier | Contenu |
|---|---|
| `01_literature/` | Bibliographie classée par thème et liens vers les publications |
| `02_paper_reviews/` | Fiches de lecture détaillées |
| `03_research_questions/` | Problématique, lacunes et hypothèses |
| `04_mathematical_foundations/` | Définitions, équations et propriétés théoriques |
| `05_experiments/` | Protocoles, résultats et analyses expérimentales |
| `06_figures/` | Figures produites pour les analyses et rapports |

## Règles de travail
1. Conserver les PDF et métadonnées bibliographiques dans Zotero.
2. Ne pas ajouter de PDF soumis au droit d'auteur sans autorisation.
3. Distinguer explicitement les résultats publiés, les observations personnelles et les hypothèses.
4. Citer chaque affirmation scientifique avec une référence vérifiable.
5. Mettre à jour la matrice comparative après chaque lecture importante.

## Démarrage
- Ajouter les références dans Zotero.
- Dupliquer `02_paper_reviews/_TEMPLATE_paper_review.md` pour chaque article.
- Compléter `01_literature/reading_matrix.csv`.
- Documenter toute nouvelle hypothèse dans `03_research_questions/hypotheses.md`.

## Périmètre scientifique
**Question directrice provisoire :** comment préserver les propriétés structurelles et informatives des représentations latentes tout en permettant l'adaptation continue d'un réseau à de nouvelles distributions de données, notamment dans des architectures prédictives de type JEPA ?
